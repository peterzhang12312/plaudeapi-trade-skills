<!-- mcp-name: io.github.peterzhang12312/plaudeapi-trade-public-facts -->
# PlaudeAPI Trade: public-facts MCP server

A read-only [Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28) server (revision 2026-07-28, official Python SDK `mcp` 2.x). It serves dates, sources and guide links from the free guides at [plaudeapi.com/trade/guides](https://plaudeapi.com/trade/guides/). It accepts no user facts and stores nothing.

General information only, not legal advice. Using it does not create an attorney-client relationship. Published by Bandi Mori & Minamoto LLP. Every answer points to the free check at <https://plaudeapi.com/trade/> or the US$495 Trade diagnostic described on the public site.

## Tools

| Tool | Input | Returns |
|---|---|---|
| `list_guides` | none | The public guides with page links and the date each records as verified or updated |
| `get_rule_dates` | `guide`: `foreign-ior` or `ieepa-refund` | The dated milestones the guide publishes, each with its source citation (for example the foreign importer-of-record rule: effective 2027-01-05, FR Doc. 2026-22735) |
| `get_sources` | `guide`: `foreign-ior`, `ieepa-refund` or `cf28` (`eu` has no Primary authorities section yet) | The primary authorities the guide cites, with links, and the date they were read |

Every result carries the disclaimer, `attribution` ("Bandi Mori & Minamoto LLP"), `verified` / `updated` dates, `snapshot_generated`, `age_days` and `stale` (over 14 days; a stale result starts with a notice line), and `next_step` links. Results have an `outputSchema` and a matching text copy. All tools are annotated read-only, non-destructive, idempotent, closed-world. Inputs are enums only, so a client cannot submit facts about a matter. See [SECURITY.md](SECURITY.md).

Dates are as the guides publish them; rules change. Check the primary source before relying on a date.

## Install

Requires Python 3.10+ (tested on 3.14).

```bash
cd mcp
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install .
plaudeapi-trade-mcp          # stdio
```

Once published to PyPI (not yet published) the same server runs with `uvx plaudeapi-trade-mcp`.

**Claude Desktop** (`claude_desktop_config.json`):

```json
{ "mcpServers": { "plaudeapi-trade": { "command": "plaudeapi-trade-mcp" } } }
```

Use the full path to the executable in the venv if it is not on PATH.

**Claude Code:** `claude mcp add plaudeapi-trade -- plaudeapi-trade-mcp`

**Cursor, VS Code, Codex and other clients:** add a stdio server whose command is `plaudeapi-trade-mcp` (or `python -m plaudeapi_trade_mcp.server`) in that client's MCP settings.

Streamable HTTP for local testing: `plaudeapi-trade-mcp --http --port 8000` (see SECURITY.md before exposing it).

## Data

`src/plaudeapi_trade_mcp/snapshot.json` is generated from the public pages only (the guides index and each guide):

```bash
python scripts/build_snapshot.py     # reads https://plaudeapi.com/trade/guides/ and each listed guide
```

No private data, no Firm App, no credentials. The builder reads the fee from the live `/trade/` page and stops if it is missing or not $495, and stops if a dated guide's verified date is over 14 days old (override: `MCP_FRESHNESS_ACK=<reason>`, recorded in the snapshot). Review the diff of the regenerated file before committing; bump the version when it changes.

## Tests

```bash
pip install ".[test]" && pytest
```

No network: an in-memory MCP client runs against the bundled snapshot, and the builder is tested against saved copies of public pages in `tests/fixtures/`.

## Registry metadata

[`server.json`](server.json) is a draft for the official MCP Registry (preview). The namespace `io.github.peterzhang12312/...` needs GitHub-account verification, or use a DNS-verified `com.plaudeapi/...` namespace. Publishing needs a PyPI release first. Both are maintainer steps; nothing has been published or registered.

## Licence

MIT (see [LICENSE](LICENSE)). Test fixtures are copies of plaudeapi.com pages, see `tests/fixtures/NOTICE`. Legal authorities cited are public law; verify them before relying on them.
