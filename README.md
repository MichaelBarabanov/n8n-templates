# n8n-templates
<img width="2560" height="1440" alt="cover-inbox-triage" src="https://github.com/user-attachments/assets/784701ea-a17c-438c-b1c1-313cafc42bf5" />

Free, single-purpose n8n + Claude automation templates. Tested on real workflows, not just exported and uploaded.

No mega-bundles here each template does one job well, has a short setup guide, and a paid full version with more features and support if you want it.

## Templates

### [ai-inbox-triage-lite](./ai-inbox-triage-lite)
Watches your inbox over IMAP and asks Claude whether each new email is urgent. If it is, you get an instant email notification with a one-line reason why.

Full version (3-way triage, ready-to-use draft replies, configurable tone): https://barabanov26.gumroad.com/l/ai-inbox-triage

### [ai-content-scorer-lite](./ai-content-scorer-lite)
A webhook you can POST any text to. Claude returns an overall quality score (0-100) and a short comment.

Full version (configurable scoring dimensions, per-dimension scores, strengths & fixes): https://barabanov26.gumroad.com/l/ai-content-scorer

## Requirements

- An n8n instance (Cloud or self-hosted)
- An Anthropic API key for Claude
- For the inbox template: an email account with IMAP + SMTP access

## License

Free to use and modify for personal or commercial projects.
