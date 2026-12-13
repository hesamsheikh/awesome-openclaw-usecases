# China OTC Fund Portfolio & 0%-Fee Guard

## Pain Point
Managing China OTC (off-exchange) mutual funds manually makes it easy to miss the punitive `<7-day 1.5%` short-term redemption fee, hold overlapping underlying equities across funds, or overpay subscription fees when cheaper wallet channels are available — while giving an AI autonomous trading access feels too risky without strict guardrails.

## What It Does
Uses the official open-source Tonghuashun iFund skill (**ThsFund-Skill**) with OpenClaw to run read-only portfolio diagnostics, flag `<7-day 1.5%` redemption-fee pitfalls, and execute 0%-fee Tonghuashun wallet subscriptions on most China OTC funds only after explicit human double confirmation and per-order cap checks. Optionally pairs with `Hithink-Tech-Org/Financial-API` for upstream market research.

## Prompts
- "Check my current iFund holdings in read-only mode, summarize holding periods, and flag any position under 7 days that would trigger the 1.5% redemption fee."
- "Preview a Tonghuashun wallet subscription order with 0% subscription fee for fund `XXXXXX` — show all fee/limit details and wait for my explicit confirmation before submitting."

## Skills Needed
- [ThsFund-Skill](https://github.com/Hithink-Tech-Org/ThsFund-Skill) — Official Tonghuashun iFund (同花顺爱基金) skill (read-only diagnostics, one-shot CLI without blind retries, mandatory human confirmation, and per-order caps).
- [Financial-API](https://github.com/Hithink-Tech-Org/Financial-API) *(optional)* — Official Tonghuashun financial data API/skills for pre-trade fund screening.

## Related Links
- [ThsFund-Skill Repository](https://github.com/Hithink-Tech-Org/ThsFund-Skill)
- [Financial-API Repository](https://github.com/Hithink-Tech-Org/Financial-API)
