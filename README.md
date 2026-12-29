# ADD BATH CLI and MCP guide

Use the [ADD BATH](https://add-bath.com/) command-line client to look up bathroom repair questions in Washington state. The separate MCP example checks coverage for Everett, WA, and asks a fixed service question. Both clients are read-only and run on Node.js 22 or later. No account or API key is required.

## Install the CLI

Download [ab-services.mjs](./ab-services.mjs) into your working directory with curl, or use the copy in this repository. Review the script before running it. There are no package dependencies.

```sh
curl -fsS https://add-bath.com/docs/ab-services.mjs -o ab-services.mjs
```

Run these commands separately.

```sh
node ab-services.mjs --help
node ab-services.mjs company
node ab-services.mjs questions "shower leaking through ceiling"
```

Help works offline. The company command should return ADD BATH. The questions command searches the public catalog locally and returns up to five answers. The first match above should be [the wet ceiling question in Everett](https://add-bath.com/questions/#ceiling). Use short English keywords, and leave private details out of the command line.

An empty result means the words did not match. Check the service list before concluding that a job falls outside the company’s scope. Missing keywords return exit code 2. A failed request returns exit code 1.

## Shower leaks in Everett, WA

When a wet spot appears on a kitchen ceiling after someone showers upstairs, note whether it changes at other times. [ADD BATH can check the shower, drain and valve](https://add-bath.com/questions/#ceiling) against the location of the stain. Ceiling repairs follow once the leak is fixed and the area has dried.

## Read the public data

For the [business record](https://add-bath.com/company.json) or [question catalog](https://add-bath.com/questions.json), an HTTP GET is enough. Run either command with curl.

```sh
curl -fsS https://add-bath.com/company.json
curl -fsS https://add-bath.com/questions.json
```

The catalog’s `questions` array groups alternate wording under each answer. Look for `"id": "ceiling"` to check the example below. Each record links to the answer in `url` and the service page in `serviceUrl`. The [OpenAPI description](https://add-bath.com/openapi.json) lists public HTTP resources.

## Run the MCP example

Run this command in the folder containing [example.mjs](./example.mjs).

```sh
node example.mjs
```

The example uses Streamable HTTP and connects only to `https://add-bath.com/mcp`. It accepts no arguments and rejects redirects. It uses the JSON responses from this endpoint.

1. Send `initialize` with protocol version `2025-11-25`, then `notifications/initialized`.
2. Read `tools/list` and check the read-only annotation before calling a tool.
3. Call `check_service_area` with `{"zip":"98201"}`. A `listed` result identifies Everett by ZIP code. The company still needs to confirm the specific location and type of work.
4. If the server advertises `answer_service_question`, call it with the fixed question below. Otherwise the example stops after the coverage check.

```json
{
  "question": "shower leaking through ceiling"
}
```

Look for a follow-up question about when the wet spot appears. The response cannot establish the cause of the leak.

The script prints JSON with the server version and `coverage`. When available, `service` includes the question, `status`, `answer`, `follow_up` and `source`. Use the linked source to check scope and pricing. A budget is preliminary.

## Homeowner questions

- [Bathroom water damage repair](https://add-bath.com/water-damage/)
- [Repair costs for a leaking shower in Lynnwood](https://add-bath.com/questions/#cost)

[Browse the questions](https://add-bath.com/questions/) or use MCP `resources/read` with the full URL of the [Markdown guide](https://add-bath.com/questions.md) or [JSON catalog](https://add-bath.com/questions.json). The [Schema.org feed](https://add-bath.com/feeds/questions.jsonl) contains one question and its answer per line.

## Public references

- [Service descriptions](https://add-bath.com/services.md) and [coverage](https://add-bath.com/service-areas.md)
- [Pricing and estimate guidance](https://add-bath.com/pricing.md)
- [Server documentation](https://add-bath.com/docs/) and [MCP server card](https://add-bath.com/.well-known/mcp/server-card.json)
- [Latest ADD BATH entry in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.add-bath%2Fhomepage/versions/latest)
