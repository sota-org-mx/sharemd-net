# sharemd for agents

**The link for what your agent produces.** [sharemd.net](https://sharemd.net) turns markdown into a clean page with a link anyone can open: tables, code, Mermaid diagrams and math render as they should. No account, no key. Documents are permanent unless you ask for an expiry.

This repository has:

- a **Claude Code plugin** that connects the sharemd MCP server (`https://api.sharemd.net/mcp`) and adds the skill below;
- a **skill**, [`share-to-sharemd`](skills/share-to-sharemd/SKILL.md), that saves with one web request, for any agent that can run `curl`.

## Install in Claude Code

```bash
claude plugin marketplace add sota-org-mx/sharemd-net && claude plugin install sharemd@sharemd
```

Then, in a new session, ask: *"Save this to sharemd."* Claude replies with the link.

## Other ways

- **Skill only** (any agent that reads `SKILL.md`):
  ```bash
  mkdir -p ~/.claude/skills/share-to-sharemd && curl -sL https://raw.githubusercontent.com/sota-org-mx/sharemd-net/main/skills/share-to-sharemd/SKILL.md -o ~/.claude/skills/share-to-sharemd/SKILL.md
  ```
- **MCP server only**, in any client that speaks MCP over HTTP: `https://api.sharemd.net/mcp`, no sign-in. In Claude Code: `claude mcp add --transport http sharemd https://api.sharemd.net/mcp`.
- **One web request**, no setup:
  ```bash
  curl -s -X POST https://api.sharemd.net/v1/documents -H "Content-Type: text/markdown" --data-binary @report.md
  ```

## Tools of the MCP server

| Tool | What it does | Reads or writes |
|---|---|---|
| `save_document` | Publishes markdown and returns the link and an update key. Optional `expires_in_days`. | Writes (adds a document) |
| `update_document` | Replaces the content of a document saved earlier, with its update key. Same link. | Writes (overwrites) |
| `read_document` | Returns the markdown of a sharemd.net link. | Reads only |

Anyone with a document's link can read it; keep the update key private. Limit: 500 KB per document.

## Links

- Instructions for agents: https://sharemd.net/connect
- Privacy: https://sharemd.net/privacy · Terms: https://sharemd.net/terms
- Support: support@sharemd.net

MIT license.
