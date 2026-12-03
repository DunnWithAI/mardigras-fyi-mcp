# Mardi Gras FYI: MCP server

[![mcptry](https://mcptry.com/badge/fyi.mardigras/mardi-gras)](https://mcptry.com/servers/fyi.mardigras/mardi-gras)

<img src="assets/icon-512.png" alt="" width="96" height="96">

New Orleans Mardi Gras parade schedules, route maps, Carnival Score walkability, local advice and calendar downloads for Orleans Parish, inside your AI assistant. Free, no account, read-only.

- **Connector URL:** `https://mardigras.fyi/mcp` (Streamable HTTP, no authentication)
- **Official MCP Registry name:** `fyi.mardigras/mardi-gras`
- **Website:** https://mardigras.fyi/
  - 2027 parade schedule: https://mardigras.fyi/parades/2027
  - Key Carnival dates: https://mardigras.fyi/dates
  - Carnival Score: https://mardigras.fyi/score
  - API and developer docs: https://mardigras.fyi/developers
- **Setup steps for each assistant:** https://mardigras.fyi/connect
- **Privacy:** https://mardigras.fyi/privacy · **Terms:** https://mardigras.fyi/terms · **Support:** https://mardigras.fyi/support

This repository describes the hosted server. It does not contain the server's source.

## What you can ask

- "What parades are happening January 29-31, 2027?"
- "Show me the route for Rex in 2027."
- "Which parades pass Napoleon and St. Charles?"
- "Where along the St. Charles route is good with kids?"
- "Download the second-weekend parades to my calendar."

Dates and times are New Orleans local time. A parade's time is when it leaves the start of its route, not when it reaches your block. When a 2027 date or time is tentative or not yet confirmed, the answer says so and names the source. Coverage is Orleans Parish. There is no booking, hotel search or live parade tracking.

## Install

- **Claude:** Settings → Connectors → Add custom connector, paste the URL.
- **ChatGPT (web):** Plugins → + → Add custom MCP server, paste the URL, no authentication.
- **Grok:** grok.com/connectors → New Connector → Custom, paste the URL.
- **Claude Code:** `claude mcp add --transport http mardi-gras https://mardigras.fyi/mcp`
- **Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mardi-gras&config=eyJ1cmwiOiJodHRwczovL21hcmRpZ3Jhcy5meWkvbWNwIn0%3D), or add `{"mcpServers": {"mardi-gras": {"url": "https://mardigras.fyi/mcp"}}}` to `~/.cursor/mcp.json`.
- **VS Code:** in `.vscode/mcp.json`: `{"servers": {"mardi-gras": {"type": "http", "url": "https://mardigras.fyi/mcp"}}}`
- **Anything else:** add `https://mardigras.fyi/mcp` as a remote Streamable HTTP server with no authentication.

## Tools

Version 0.9.0 has 14 tools. All tools are read-only. Only `get_walking_directions` reaches outside the dataset (it returns a Google Maps link). No tool takes your coordinates.

| Tool | What it does |
| --- | --- |
| `find_events` | Search parades by year, name, krewe, date, date range, area or parade weekend |
| `get_event` | One parade's local date, time, area and route availability |
| `get_parade_route` | The route as GeoJSON, with the streets in order |
| `find_parades_on_street` | Parades that run along a street, or cross it at a corner |
| `find_parades_near_intersection` | Parades passing near a street corner in the next few hours |
| `get_krewe` | A krewe's details and its parades |
| `search_carnival_guide` | Local advice on kids, arrival, crossing routes, food, restrooms, throws and weather |
| `export_calendar` | An .ics file of selected parades in New Orleans time |
| `get_walking_directions` | A Google Maps walking link to a point on a route |
| `open_carnival_calendar` | Opens the calendar and map view in hosts that show MCP App views |
| `search_mentions` | Parade lookup used by that view's composer |
| `get_carnival_score` | Carnival Score (0-100) and walking minutes to nearby parades and traditions for a street corner |
| `compare_locations` | Side-by-side Carnival Score comparison for 2-6 New Orleans street corners |
| `open_score_lookup` | Opens the private address Carnival Score lookup card without sending the address to the model |

## Data

Schedules come from krewes, the City of New Orleans and local press. Each parade carries a status (confirmed, tentative, unverified or disputed) with its source and the date it was last checked. The same data is on the website and in a public REST API documented at https://mardigras.fyi/developers.

Mardi Gras FYI is independent and not affiliated with the City of New Orleans or any krewe.
