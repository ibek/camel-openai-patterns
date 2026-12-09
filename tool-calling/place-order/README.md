# Place Order (Tool Calling + Kaoto Data Mapper)

**The Goal:** Let the model turn a request into a bounded order intent, then let a deterministic **Kaoto Data Mapper** (XSLT 3.0) reshape that intent into the exact order your backend consumes.

> ### The teaching point
>
> A tool's `argSchema` should be shaped for what the model *reliably produces*, not for what your *backend consumes*. Bridge the two with a deterministic Data Mapper. Not a second LLM call, and not brittle inline string-building.

The model's only job is turning natural language into a small, structured intent: who, how fast, where, and which catalog items. Everything that must not be hallucinated gets filled by the mapper. That means prices, product names, shipping codes, line totals, the order total, the order id, and the timestamp. The same two JSON Schemas drive both sides. `place-order.args.schema.json` constrains the model and is the Data Mapper's source. `order.schema.json` is the Data Mapper's target and the backend's contract. One schema pair, two consumers.

This is the deterministic counterpart to *Generative Parsing*, placed in *Tool Calling* because that is where the gap between model and backend is sharpest. The model fills tool arguments, and those arguments are almost never the backend's request shape.

### The anti-pattern it kills

When the model's JSON isn't the backend's JSON, two fixes tempt you and both are traps.

The first is a second LLM call to "convert" the first JSON. Now you pay twice, add latency, and hand the model another chance to hallucinate prices and totals on the way through.

The second is inline `setBody` string-building, hand-concatenating the backend JSON from headers. It breaks the moment a customer's name contains a quote or a newline, and it buries business rules like prices and codes inside template strings.

The Data Mapper replaces both with one declarative, testable XSLT that you design visually and run headless.

### The two schemas, side by side

| | Model schema (`place-order.args.schema.json`) | Backend schema (`order.schema.json`) |
|---|---|---|
| Shaped for | reliable generation | the backend's request |
| Shape | flat, free text plus enums | nested, coded |
| Prices and totals | absent | required |
| Names and codes | `shippingSpeed: express` | `fulfillment.method: EXP_2DAY`, catalog `name` |
| ids and timestamps | absent | `orderId`, `createdAt` required |
| `sku` | enum of the known catalog | passthrough |

### The mapping

Every row is a reason not to let the model emit the final shape.

| Target field | Source | Transformation |
|---|---|---|
| `customer.fullName` | `args.customerName` | flat to nested |
| `fulfillment.method` | `args.shippingSpeed` | enum to backend code |
| `fulfillment.address` | `args.shippingAddress` | flat to nested |
| `lineItems[].sku` | `args.items[].sku` | passthrough |
| `lineItems[].name` | `catalog.items[sku]` | join against the catalog source |
| `lineItems[].unitPrice` | `catalog.items[sku]` | join against the catalog source |
| `lineItems[].lineNo` | — | `position()` |
| `lineItems[].lineTotal` | unitPrice × quantity | computed |
| `orderTotal` | Σ lineTotal | aggregation |
| `orderId` | exchange id | deterministic id |
| `createdAt` | — | `current-dateTime()` |
| `channel` | — | constant `ASSISTANT` |

Prices, product names, and the `standard|express|overnight` to `STD_GROUND|EXP_2DAY|OVN_1DAY` map come from a **second Data Mapper source**, [`catalog.json`](catalog.json) (bound to [`catalog.schema.json`](catalog.schema.json)). The mapper joins the model's SKUs against it with an XPath predicate. This is authoritative business data the model never sees and cannot invent. A real deployment would load it from a catalog service or database; here it is a committed JSON source so the example stays self-contained.

### How the Data Mapper runs

The tool is declared with `argumentsAsBody: true`, so `camel-openai` puts the raw tool-call arguments JSON straight onto the message body. It already matches `place-order.args.schema.json`, so there is nothing to rebuild. The route then does three things.

1. It loads the catalog. `catalog.json` is read from the classpath into a `catalog` header (the mapper's business-data source) with a `constant` resource expression, which fills the header without touching the body, so the args JSON stays put.
2. It runs the mapper. The intent rides the body, and `catalog` and `orderId` ride as parameters. `xslt-saxon:order-mapping.xsl` is called with `useJsonBody: true`, so the component runs `json-to-xml()` on the body and hands the stylesheet the intent as its context document. The stylesheet reads that context plus the `$catalog` and `$orderId` params, maps in the XML domain, and emits the canonical order with `xml-to-json(...)`.
3. It submits to the stub backend (`direct:order-service`), which returns an acceptance envelope. That envelope, not the raw order, flows back so the model confirms the outcome in prose using only server-assigned values.

The `.xsl` and the `.kaoto` sidecar are what Kaoto's Data Mapper emits when you draw this mapping against the schemas (`place-order.args.schema.json` and `catalog.schema.json` as sources, `order.schema.json` as target). The committed files are that output. Re-open the folder in Kaoto to edit the mapping visually.

### What keeps it bounded

| Knob | Where | What it limits |
|------|-------|----------------|
| `tags=orders` | `openai:chat-completion` | which tools the model can see |
| `maxToolIterations=3` | `openai:chat-completion` | how many tool-call passes before it stops |
| `argSchema` (classpath JSON Schema) | `ai-tool` route | the shape and allowed values of the intent (`enum`, `required`, `additionalProperties: false`) |
| `order-mapping.xsl` | the Data Mapper | everything the model must not produce: prices, codes, totals, ids, timestamps |

## Run examples

> Needs the Camel Launcher 4.24+ and an OpenAI-compatible endpoint (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL`). See the repository [README](../../README.md).

```bash
export OPENAI_LOG=info

# A straightforward order. The model calls place_order, the mapper fills prices, codes, and totals.
echo "I'm Jane Doe, 123 Main St. Send me 2 bottles and a mug, express please." | camel run --source-dir=./

# Free text with quotes and commas. The arguments arrive as valid JSON and the XSLT handles the rest.
echo 'Order 3 tote bags for O'"'"'Brien, "Big" Tom at 42 Elm St, overnight.' | camel run --source-dir=./

# Unknown product. The model declines instead of inventing a SKU.
echo "Ship me a hoodie to 9 Oak Ave, standard. I'm Sam Lee." | camel run --source-dir=./
```

Run with `--logging-level=INFO` to watch the loop pick the tool. Raise the log level on the `order-mapping` steps to see the canonical order the mapper builds before it reaches the backend.
