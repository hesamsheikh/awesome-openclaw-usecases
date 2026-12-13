# Bounded SEO & AI Search (AEO) Site Auditor

AI search engines (`ChatGPT`, `Perplexity`, `Claude`, and Google AI Overviews) stop indexing pages reliably when `robots.txt` blocks their crawlers or when malformed Schema.org JSON-LD contains duplicate keys that overwrite structured metadata. This use case schedules a lightweight, strictly read-only audit before and after every static site deploy.

Instead of letting an autonomous agent hold deploy credentials or edit production HTML directly, OpenClaw separates read-only inspection from human-approved fixes.

## What It Does

- Fetches your live `robots.txt` and flags `Disallow` rules targeting `GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, or `Google-Extended`.
- Inspects every `<script type="application/ld+json">` block across priority landing pages using a duplicate-key-rejecting parser (`object_pairs_hook`), catching silent metadata overrides before search crawlers see them.
- Outputs a structured health summary so your team reviews and approves changes manually or routes validated notifications to a deterministic workflow (such as `n8n`).

## Pain Point

- AI crawler rules and JSON-LD syntax errors rarely throw visible browser errors, causing pages to silently disappear from AI citations for weeks.
- Giving an open-ended agent write access to production HTML or Cloudflare tokens creates unnecessary blast-radius risk.

## Skills You Need

- Read-only `web_fetch` or scheduled cron execution (`openclaw` local runner / Python 3 standard library).
- No third-party API keys or production CMS credentials required.

## How to Set It Up

1. Download or clone the read-only auditor utility [`openclaw-seo-aeo-auditor`](https://github.com/tfpslg-web/openclaw-seo-aeo-auditor).
2. Run a read-only check against your production domain:

```bash
python3 auditor.py https://yourdomain.com https://yourdomain.com/robots.txt
```

3. Prompt OpenClaw on a weekly cron schedule to run the check and summarize only actionable regressions:

```text
Run a read-only SEO/AEO health check on our listed landing pages and robots.txt.
Report only blocked AI bots, non-200 status codes, or duplicate JSON-LD keys.
Do not modify files or trigger deploys automatically; wait for human review.
```

## Key Insights

- **Keep agents bounded**: Run OpenClaw strictly as an inspector/reporter while keeping deploys, webhooks, and CRM routing in deterministic code or `n8n`.
- **Catch duplicate JSON-LD keys early**: Standard `json.loads()` silently drops duplicate keys in structured data; strict pair checking ensures `Service`, `FAQPage`, and `Organization` schemas remain intact for AI parsers.

## Related Links

- [openclaw-seo-aeo-auditor (GitHub)](https://github.com/tfpslg-web/openclaw-seo-aeo-auditor)
- [Bounded OpenClaw + n8n Agency Ops Architecture](https://hivve.studio/openclaw-strategy)
- [AI Search & Answer Engine Optimization Architecture](https://hivve.studio/ai-search-aeo-agency)
