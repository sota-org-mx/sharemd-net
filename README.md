# sharemd: share markdown as a link

**The link for what your agent produces.** [sharemd.net](https://sharemd.net) turns markdown into a clean page with a link anyone can open: tables, code, Mermaid diagrams and math render as they should.

## Save a document with one request

```bash
curl -s https://api.sharemd.net/v1/documents -H "Content-Type: text/markdown" --data-binary @report.md
```

The answer is JSON; `url` is the link to share. Nothing to install, and it works from any agent or terminal.

- **No account, no key.** For whoever saves and for whoever reads.
- **Permanent by default.** The link keeps working until its author deletes the document; it is removed only for abuse.
- **Optional expiry.** Add `?expires_in_days=15` (1 to 365) to the address and the document is deleted on that date.

To read a document without JavaScript, add `.md` to its link: `https://sharemd.net/d/{id}.md` returns the markdown as saved.

## What is in this repository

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
