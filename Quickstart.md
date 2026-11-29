# Quickstart

## Import

1. In Postman choose **Import → Link** and paste both URLs:
   - `https://raw.githubusercontent.com/kaneliu120/opendata-postman-collection/main/opendata-best.postman_collection.json`
   - `https://raw.githubusercontent.com/kaneliu120/opendata-postman-collection/main/opendata-best.postman_environment.json`
2. Select the **OpenData Best** environment.
3. Create an API key at [https://shop.opendata.best/pages/account/ai](https://shop.opendata.best/pages/account/ai) and paste it into the secret variable `opendataApiKey`.

## Folders

| Folder | Endpoint | Auth | Billing |
|---|---|---|---|
| 1. MCP with API key | `POST https://ai.opendata.best/mcp` | `Authorization: Bearer odk_...` | Per delivered row from your prepaid account |
| 2. Free catalog MCP | `POST https://ai.opendata.best/public/mcp` | None | Free (catalog only) |
| 3. Keyless REST over x402 | `POST https://x402.opendata.best/s/<site>/v1/<endpoint>` | None | Per call in USDC |
| 4. Discovery | OpenAPI, agent card, server card, `/.well-known/x402`, `llms.txt` | None | Free |

Folder 1 runs `initialize`, `tools/list`, the free `search_sources` and `describe_source`, one `run_extraction` per vertical with `maxResults: 3`, `get_job_results` and `get_account_usage`. Folder 3 returns `402 Payment Required` with the price quote; Postman cannot sign x402 payments, so use an x402 client to complete a paid call.

## Command line

```bash
npx newman run opendata-best.postman_collection.json \
  -e opendata-best.postman_environment.json \
  --env-var opendataApiKey=odk_your_key
```

## Use the data in an AI assistant

The same sources are available to Claude and Gemini CLI through the remote MCP server `https://ai.opendata.best/mcp`. Setup: [Claude and Gemini MCP setup](https://github.com/kaneliu120/opendata-best-mcp/wiki/Claude-and-Gemini-MCP-Setup) · official guides [Claude](https://shop.opendata.best/pages/ai#ai-client-claude) and [Gemini](https://shop.opendata.best/pages/ai#ai-client-gemini).
