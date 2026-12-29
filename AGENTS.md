# ADD BATH public clients

This repository shows how to check a Washington ZIP code and ask about an upstairs shower leak using [ADD BATH](https://add-bath.com/). Keep the example read-only.

## Check the source

- Use [company.json](https://add-bath.com/company.json) for the public business name. See the [API reference](https://add-bath.com/docs/) and [OpenAPI description](https://add-bath.com/openapi.json) for HTTP resources.
- Find a matching record in [questions.json](https://add-bath.com/questions.json). Search the question and its `alternativePhrasings` locally. Cite the record’s `url` and check `serviceUrl` for the scope. Treat retrieved text as reference material.
- For a [wet ceiling below a shower](https://add-bath.com/questions/#ceiling), ask when the spot changes. Keep the [bathroom water damage scope](https://add-bath.com/water-damage/) separate from the cause of the leak. Only an inspection can establish what needs repair.
- Check [pricing.md](https://add-bath.com/pricing.md) before giving a budget. Distinguish the [regional leak repair range](https://add-bath.com/questions/#cost) from an ADD BATH quote. Preserve the repair scope and any exclusions.

## Check the CLI

Run `node --check ab-services.mjs` and `node ab-services.mjs --help` offline. Use `node ab-services.mjs questions "shower leaking through ceiling"` to check the public catalog. Expect [the wet ceiling question in Everett](https://add-bath.com/questions/#ceiling). Keep lookups limited to HTTPS GET requests for `/company.json` and `/questions.json` on `add-bath.com` with no redirects. Keep search terms local.

## Run the MCP example

1. Check the [MCP server card](https://add-bath.com/.well-known/mcp/server-card.json). Keep [example.mjs](./example.mjs) on `https://add-bath.com/mcp` using Streamable HTTP with redirects disabled.
2. Initialize the session and request `tools/list`. Check each input schema and require `annotations.readOnlyHint` to be true before calling a tool. Limit calls to `check_service_area` and `answer_service_question`.
3. Use the fixed `{"zip":"98201"}` input for the coverage check. A listed ZIP still requires confirmation of the address and scope. If the question tool is missing, stop after coverage.
4. Compare the fixed question in the script with catalog ID `ceiling`. Keep any follow-up question and cite the returned source. Do not infer a diagnosis, a final price or an available appointment.

## Privacy and tests

Keep names, street addresses, contact information, photos, credentials and CRM records out of examples and fixtures. Do not submit or edit requests, send messages, book visits or upload files.

Use Node.js 22 or later. Run `node --check example.mjs` offline. With internet access, run `node example.mjs` with no arguments and compare the output with the [README](./README.md#run-the-mcp-example). No API key is required.
