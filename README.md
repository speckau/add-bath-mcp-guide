# ADD BATH MCP client example

This read-only Node.js example checks public service information from [ADD BATH](https://add-bath.com/) in Washington state. It sends MCP requests over Streamable HTTP.

## Shower leaks in Everett, WA

A ceiling stain below the upstairs shower is a reason to ask when the water appears. The answer can help distinguish a leak during the shower from one that shows up when the tub drains. [ADD BATH’s water damage page](https://add-bath.com/water-damage/) describes how the team checks the source before planning bathroom repairs.

## Run the example

Use Node.js 22 or later with an internet connection. The client has no package dependencies. Run this command in the folder containing [example.mjs](./example.mjs).

```sh
node example.mjs
```

The client connects only to `https://add-bath.com/mcp`. It accepts no arguments and rejects redirects. It uses the JSON responses from this endpoint.

1. Send `initialize` with protocol version `2025-11-25`, then `notifications/initialized`.
2. Read `tools/list` and check the read-only annotation before calling a tool.
3. Call `check_service_area` with `{"zip":"98201"}`. A `listed` result identifies Everett by ZIP code. The company still needs to confirm the specific location and type of work.
4. If the server advertises `answer_service_question`, call it with the fixed question below. Earlier versions such as 1.4.0 finish after the coverage check.

```json
{
  "question": "shower leaking through ceiling"
}
```

The example uses a short search phrase. Look for a follow-up question about when the wet spot appears.

The script prints JSON with the server version and `coverage`. When available, `service` includes the question, `status`, `answer`, `follow_up` and `source`. Use the linked source to check scope and pricing. A budget is preliminary.

## Homeowner questions

- [How to trace a leak above an Everett kitchen](https://add-bath.com/questions/#ceiling)
- [Repair costs for a leaking shower in Lynnwood](https://add-bath.com/questions/#cost)

[Browse the questions](https://add-bath.com/questions/) or use MCP `resources/read` with the full URL of the [Markdown guide](https://add-bath.com/questions.md) or [JSON catalog](https://add-bath.com/questions.json). The JSON field `alternativePhrasings` groups related searches under one answer. Use the record’s `url` to cite it. The [Schema.org feed](https://add-bath.com/feeds/questions.jsonl) contains one question and its answer per line.

## Public references

- [Service descriptions](https://add-bath.com/services.md) and [coverage](https://add-bath.com/service-areas.md)
- [Pricing and estimate guidance](https://add-bath.com/pricing.md)
- [Server documentation](https://add-bath.com/docs/) and [MCP server card](https://add-bath.com/.well-known/mcp/server-card.json)
- [Latest ADD BATH entry in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.add-bath%2Fhomepage/versions/latest)
