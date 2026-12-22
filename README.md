# byke MCP server

[![mcptry](https://mcptry.com/badge/dev.byke/byke)](https://mcptry.com/servers/dev.byke/byke)

**byke: AI agents that read the web.** byke's MCP server gives your AI assistant the web:

- it searches, and reads any page as Markdown, through a real browser when the page needs one;
- it calls APIs, with your secrets filled in by byke and never shown to the model;
- it builds, tests and runs byke agents, batches and schedules.

> **There is no server code in this repository.** byke's MCP server is hosted at `https://api.byke.dev/mcp`. This
> repository holds its documentation and its [MCP Registry](https://registry.modelcontextprotocol.io) entry,
> [`server.json`](server.json) (`dev.byke/byke`).

## Connect

| | |
| --- | --- |
| Endpoint | `https://api.byke.dev/mcp` |
| Transport | MCP Streamable HTTP, stateless |
| Sign-in | OAuth from your client, or `Authorization: Bearer <your byke API key>` |
| Free | Connecting and listing the tools needs no sign-in. Tool calls do. |

Get a free API key at https://www.byke.dev/register.

**Claude (claude.ai and the desktop app).** Add `https://api.byke.dev/mcp` as a custom connector. Claude opens byke's
sign-in page, where you paste your API key once. Claude gets a token, never the key; revoking the key ends it.
[Step by step](https://www.byke.dev/mcp/claude)

**ChatGPT.** ChatGPT adds remote MCP servers as plugins, on the web. It can't send an API key as a header, so it
signs in with OAuth: you paste your key once on byke's page.
[Step by step](https://www.byke.dev/mcp/chatgpt)

**Claude Code.**

```sh
claude mcp add --transport http byke https://api.byke.dev/mcp \
  --header "Authorization: Bearer byke_…"
```

**Cursor, and any client that reads a `.mcp.json`.** [Cursor step by step](https://www.byke.dev/mcp/cursor)

```json
{
  "mcpServers": {
    "byke": {
      "type": "http",
      "url": "https://api.byke.dev/mcp",
      "headers": { "Authorization": "Bearer ${BYKE_API_KEY}" }
    }
  }
}
```

## Tools

59 tools. Each one carries read-only and destructive hints, so your client can tell a read from a write.

**The web**

| Tool | What it does |
| --- | --- |
| `search` | Search Google, Bing, DuckDuckGo or Brave: ranked results with titles, URLs and snippets. Filter by site, recency, file type, language or country. |
| `scrape` | Read a page as Markdown (or HTML, or blocks), through a real browser when it needs one. Long pages come in parts. With `network: true`, it lists the data requests the page made. |
| `extract` | A page or file raw: the HTML as the browser had it, a file's exact bytes, the status and headers, or a screenshot. |
| `bridge_get` | Read an API, a feed or a file (GET or HEAD): the exact status and body, never cached. |
| `bridge_request` | Send any HTTP request, such as a webhook or an API write, with `{{secrets.NAME}}` filled in by byke. |

**Agents:** `list_agents`, `get_agent`, `validate_agent`, `test_agent`, `test_stage`, `save_agent`, `run_agent`,
`get_run`, `list_runs`, `get_audit`, `list_tools`, `evaluate_jq`, `optimise_scrapes`, `list_working_copies`,
`get_working_copy`, `save_working_copy`

**Batches, schedules and triggers:** `run_batch`, `get_batch`, `list_batch_files`, `download_batch_file`,
`save_schedule`, `list_schedules`, `delete_schedule`, `get_schedule_storage`, `query_schedule_storage`,
`download_schedule_file`, `clear_schedule_storage`, `save_trigger`, `list_triggers`, `delete_trigger`

**Connectors and connections:** `list_connectors`, `get_connector`, `import_connector`, `save_connector`,
`test_connector`, `list_connections`, `connect`, `bind_connection`

**Models:** `list_llm_providers`, `list_llm_models`

**Packs** (agents and connectors grouped, exported and posted as one): `list_packs`, `get_pack`, `save_pack`,
`delete_pack`

**Marketplace and bundles:** `list_marketplace`, `get_listing`, `install_listing`, `post_listing`, `my_listings`,
`export_bundle`, `import_bundle`

**Docs:** `list_docs`, `read_doc`, `search_docs`

The full reference, with each tool's arguments and answers: https://www.byke.dev/api-docs/mcp

## Things to ask your assistant

- "Search for the latest release of rust-lang/rust and sum up what changed."
- "Read https://www.byke.dev/pricing and tell me what a page read in a headless browser costs."
- "Build a byke agent that posts new releases of three GitHub repositories to Slack every weekday at 8, and test it."

## What it costs

- **Free:** connecting and listing the tools.
- **A tool call** costs what the same call costs from byke's API: a search 2 credits (0 on tynnex, byke's own index),
  a page 1 to 20 by how it was read, a screenshot 10 more.
- **Failed calls** are free.
- **The demo:** byke is a free demo. You get 5,000 credits to start, topped back up to 2,000 a month, no card.
  See https://www.byke.dev/pricing.

## Links

- byke: https://www.byke.dev
- The MCP server: https://www.byke.dev/mcp
- The MCP reference: https://www.byke.dev/api-docs/mcp
- What's new: https://www.byke.dev/changelog
- byke bridge, to reach your private network (open source): https://github.com/byke-project/bridge
- Questions: office@byke.dev

## License

The documentation and `server.json` in this repository are under the [MIT License](LICENSE).
