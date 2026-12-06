# GetKonnektED — Find & book South African businesses (MCP server)

[![mcptry](https://mcptry.com/badge/com.getkonnekted/sa-business-booking)](https://mcptry.com/servers/com.getkonnekted/sa-business-booking)

Remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets an AI assistant **find and book South African businesses**: barbers and salons, trades and repairs, property agencies and law firms. By [GetKonnektED](https://getkonnekted.com) (Konnektivity (Pty) Ltd t/a GetKonnektED, reg. 2026/363576/07).

**Server URL:** `https://getkonnekted.com/api/mcp/business`. It uses Streamable HTTP, is free, and needs **no sign-in or key**.

Listed on the [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.getkonnekted/sa-business-booking`.

Only businesses that **chose** to be found through AI assistants are listed. Each business switches this on itself and can switch it off at any time.

## Tools

| Tool | What it does |
|---|---|
| `find_businesses` | Find listed businesses by what is needed and where (town, suburb or province) |
| `get_business` | Public details of one business: services and prices (if shown), hours, town, website |
| `check_availability` | Free appointment times on a date, from the business's own booking diary |
| `list_properties` | Published sale and rental listings of a listed property agency |
| `book_appointment` | Book an appointment (two steps: preview, then confirm with the person's consent) |
| `request_quote` | Send a quote request to a business (two steps, with consent) |
| `request_viewing` | Request a viewing of a property listing (two steps, with consent) |

The first four tools only read. The three request tools always show a preview first, and nothing is sent until the person agrees.

## Connect

- **Claude:** Settings → Connectors → add a custom connector with the server URL.
- **ChatGPT:** Settings → Apps & Connectors → developer mode → create a connector with the server URL (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/Getkonnekted-AI/getkonnekted-find-book-mcp`, or `gemini mcp add --transport http getkonnekted-find-book https://getkonnekted.com/api/mcp/business`
- **Claude Code:** `claude mcp add --transport http getkonnekted-find-book https://getkonnekted.com/api/mcp/business`

See [`examples/`](examples/) for client configuration files.

## Example questions

- "Find a barber in Johannesburg and show me free times on Saturday."
- "I need a quote for a new fence in Pretoria — who can help?"
- "Show me rentals under R12 000 from an agency in Gauteng and ask for a viewing."
- "Find an attorney in Gqeberha for a consultation."

## Terms and privacy

- Terms: https://getkonnekted.com/terms.html
- Privacy: https://getkonnekted.com/privacy.html
- Support: support@getkonnekted.com

This repository holds listing files only (server metadata, a Gemini CLI extension manifest and client examples). The server itself is hosted by GetKonnektED.
