---
name: share-to-sharemd
description: Save markdown to sharemd.net and give the user a link to a clean, readable page. Use when the user asks to share, save or publish a result (a report, plan, answer, notes, code walkthrough) as a link, or says "save this to sharemd" or "share this as a link". Needs only one web request; no account and no key.
---

# Share to sharemd

sharemd.net is the link for what your agent produces: it turns markdown into a page that renders cleanly (tables, code, Mermaid, math) and gives back a link anyone can open.

## When to use

- The user asks to share, save or publish something you wrote as a link.
- The user says "save this to sharemd" or asks for a link they can send to someone.

Do not use it for secrets, credentials or private data: anyone with the link can read the document.

## Save

If the sharemd MCP tools are available (`save_document`), use them. Otherwise make one web request with the complete markdown:

```bash
curl -s -X POST https://api.sharemd.net/v1/documents \
  -H "Content-Type: text/markdown" \
  --data-binary @report.md
```

For text that is not in a file, send JSON instead: `{"content": "# Title\n\n..."}` with `Content-Type: application/json`.

The answer is JSON:

```json
{
  "url": "https://sharemd.net/d/AbC123xYz789",
  "expires_at": null,
  "update_key": "…24 characters…",
  "id": "AbC123xYz789",
  "update_url": "https://api.sharemd.net/v1/documents/AbC123xYz789"
}
```

Give the user `url`, and tell them that anyone with the link can read the document. Keep `update_key` in the conversation to change the same document later; do not publish it.

## Expiry

Documents are permanent by default. Only if the user wants the document to expire, add `"expires_in_days": 15` (1 to 365) to the JSON, or `?expires_in_days=15` to the URL. `expires_at` then carries the date.

## Change the same document

```bash
curl -s -X PUT https://api.sharemd.net/v1/documents/AbC123xYz789 \
  -H "Authorization: Bearer $UPDATE_KEY" \
  -H "Content-Type: text/markdown" \
  --data-binary @report.md
```

Same link, same expiry.

## Delete

```bash
curl -s -X DELETE https://api.sharemd.net/d/AbC123xYz789 -H "X-Write-Token: $UPDATE_KEY"
```

## Limits and errors

Errors are JSON with `error` and `message`: 413 when the content is over 500 KB, 403 when the update key does not match, 429 when the service is busy (wait a minute and try again), 503 when saving from agents is paused.

More: https://sharemd.net/connect · Privacy: https://sharemd.net/privacy · Support: support@sharemd.net
