# AI Urgent Email Detector (Lite) — free n8n template

Watches your inbox over IMAP and asks Claude whether each new email is urgent. If it is, you get an instant email notification with a one-line reason why. FYI/non-urgent mail is skipped silently.

Only standard n8n nodes — runs the same on n8n Cloud and self-hosted.

## What you need

- An n8n instance (Cloud or self-hosted)
- An email account with IMAP + SMTP access (app password required for Gmail/Outlook)
- An Anthropic API key for Claude (pay-as-you-go)

## Setup

1. Import `workflow-lite.json`.
2. Add your IMAP credential on the trigger, and an SMTP credential on "Send Urgent Alert".
3. Add your Anthropic API key as a **Header Auth** credential (header name `x-api-key`) on "Is it Urgent?".
4. Set your own address in the two email fields of "Send Urgent Alert".
5. Activate. New urgent mail now pings you within one check interval.

It never auto-replies to anyone, and it won't loop on its own alerts (own "URGENT:" notifications are ignored).

## Known limitation on n8n Cloud Trial/Starter plans

The IMAP trigger opens a live connection to your mail server and parses the full message (headers, body, encoding), which is noticeably more memory-hungry than a typical webhook or HTTP-based workflow. On n8n Cloud's Trial and Starter plans (320MB RAM per instance, ~180MB of which n8n itself already uses), this can trigger an "out of memory" error on the trigger node, independent of the email's size.

If you hit this: try a Pro plan or a self-hosted instance with more available memory (both have more headroom and shouldn't have this issue). This is a resource limit of the smaller Cloud plans, not a bug in the workflow.

## Want the full version?

This lite template only flags urgency. The paid version — **AI Inbox Triage & Auto-Draft Reply** — adds:

- Full 3-way triage: urgent / needs-a-reply / FYI-or-spam
- A ready-to-use **draft reply** emailed to you for every email that needs one
- Configurable business context & reply tone
- Built-in API-failure handling (a bad Claude call never means a lost email)
- A full step-by-step setup guide + support

→ Link in my creator profile / bio.

---

*Split reference (internal): Lite = urgent-only detection, loop-safe. Premium keeps 3-way triage, draft replies, config node, error fallback, docs & support.*
