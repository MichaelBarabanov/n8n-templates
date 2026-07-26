# AI Text Scorer (Lite) — free n8n template

A webhook you can POST any text to. Claude returns an overall quality score (0-100) and a short comment. Call it from curl, Zapier, your own app, or any script.

Only standard n8n nodes — runs the same on n8n Cloud and self-hosted.

## What you need

- An n8n instance (Cloud or self-hosted)
- An Anthropic API key for Claude (pay-as-you-go)
- Any way to send an HTTP POST (curl, Postman, code)

## Setup

1. Import `workflow-lite.json`.
2. Add your Anthropic API key as a **Header Auth** credential (header name `x-api-key`) on "Score with Claude".
3. Activate the workflow, open the Webhook node, copy the **Production URL**.
4. POST to it:

```
curl -X POST <your-production-url> \
  -H "Content-Type: application/json" \
  -d '{"content": "Your text here"}'
```

Response: `{ "score": 0-100, "comment": "..." }`

## Want the full version?

This lite template returns one overall score. The paid version — **AI Content Quality Scorer** — adds:

- Configurable scoring **dimensions** (clarity, structure, persuasiveness, grammar, or your own)
- A score **per dimension**, not just one number
- Concrete **strengths** and actionable **improvements**
- Input validation (clear 400 on missing content instead of a crash)
- API-failure handling (a clean error response instead of a hang)
- A full setup guide + support

→ Link in my creator profile / bio.

---

*Split reference (internal): Lite = single overall score + comment. Premium keeps configurable dimensions, per-dimension scores, strengths/improvements, input validation, API fallback, docs & support.*
