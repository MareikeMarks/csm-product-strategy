# /product-strategy — Weekly Merchant Talking Points

**For: Large Accounts CSMs**
**Time to run: ~2 minutes Monday morning**
**What you get: a personalised briefing of the 2-3 product strategy topics worth bringing up with each merchant you're meeting this week, filtered out of things you've already discussed.**

---

## What it does for you

Every Monday (or whenever you run it), this skill:

1. Looks at **your Google Calendar** for the week and picks out every merchant meeting.
2. Matches each meeting to a merchant in **your portfolio** (from the Salesforce CSM assignment table).
3. For each merchant, pulls:
   - Attributes: GMV, region, plan, B2B/DTC, POS, vertical, launch status, risk flags.
   - The last 90 days of your actual interactions: call summaries & transcripts (from Google Meet), emails, extracted goals and pain points.
4. Scans three product strategy sources for what's worth talking about right now:
   - **CSM Product Priorities** (the initiatives product and GTM teams need our attention on)
   - **Shopify Changelog** (public launches, last 14 days)
   - **CSM Pulse** (per-merchant deep dives, linked in the output)
5. Scores each candidate topic on relevance to the merchant (region, service model, attributes, launch window, whether it's a Forced Change).
6. **Drops anything you've already discussed** with that merchant (semantic match against the 90-day interaction history).
7. Adds a benchmark and a merchant-specific number to each surviving topic.
8. Delivers a briefing organised by meeting, in chronological order.

## How to run it

In your Qlaw chat, type:

```
/product-strategy
```

The first time you run it, Qlaw will ask permission for:
- **BigQuery** (read your portfolio, merchant attributes, activity history)
- **Google Calendar** (read your upcoming meetings)
- **Google Drive** (fallback for very recent Meet transcripts not yet in BigQuery)

After that it just runs. ~60-90 seconds for a full weekly digest.

### Options

- `/product-strategy` — full week ahead
- `/product-strategy today` — just today's meetings
- `/product-strategy for {merchant name}` — single merchant deep dive

Or just ask in natural language: "what should I talk to Micasa about tomorrow" also works.

## What you'll see

For each meeting this week:

- **Meeting context** — when, who, plan + region + ARR
- **Talking points** — 2-3 items, each with:
  - Why it matters for this merchant (1-2 lines)
  - A benchmark + a merchant-specific data point
  - Link to the engagement plan or relevant Slack channel
- **Already covered (last 90d)** — short list of what you've discussed, so you can see what's been filtered out
- **Deep dive** — direct link to CSM Pulse for the merchant

Plus at the end of the digest:
- **Unmatched meetings** — external meetings we couldn't auto-resolve to a portfolio account. Correct us if needed.
- **Cross-portfolio highlights** — 2-3 items that matter for your whole book (e.g. Forced Changes).

## What it will not do

- It **will not** post anything to Slack.
- It **will not** send an email to the merchant.
- It **will not** share your output with your manager or other CSMs.
- It **will not** invent numbers. If a benchmark isn't verified it says `[check live]`.
- It **will not** show you merchants outside your own portfolio.

Everything stays in your Qlaw unless you explicitly ask for something else.

## Accuracy reality check

- **Your portfolio**: read from the current CSM assignment table. If you've picked up or dropped an account mid-quarter and it's not synced, tell Qlaw and the correction holds for that run.
- **Prior discussions**: across all 8 CSMs in Elena's team, ~79% of accounts have calls in the last 90 days and ~97% have email activity. Where we have a Google Meet transcript we use the summary + speaker-level text. Where we don't, we fall back to email subjects + bodies + Gong extractions where they exist.
- **Very recent meetings**: if a meeting happened in the last 24-48 hours and isn't in BigQuery yet, Qlaw fetches the transcript, summary, and action items live from the Google Calendar event (Google Meet attaches them as a Drive doc).

## Known gaps (v1)

- **Upcoming Weekly Releases (Data Studio)** isn't integrated — Looker Studio has no public API. If you want it in, share the underlying BigQuery table or a Sheets mirror.
- **Scheduled delivery** — v1 is on-demand. v2 will auto-run Monday morning if you enable notifications via `/notifications`.
- **Benchmark library** — currently pulls numbers from the initiative `whyItMatters` field and the changelog text. A dedicated "Large Accounts benchmarks" doc would strengthen the numbers.

## Data sources (for the curious)

| What | Where |
|---|---|
| Your portfolio | `shopify-dw.sales.sales_account_customer_success_manager_assignment` |
| Merchant attributes | `shopify-dw.sales.sales_accounts` |
| Business model (B2B/DTC/Retail) | `shopify-dw.sales.sales_transcripts_account_attributes` |
| Your meetings this week | Google Calendar (primary) |
| Calls, transcripts, Google Meet summaries | `shopify-dw.sales.sales_calls_v1` |
| Emails | `shopify-dw.sales.sales_emails` |
| Extracted goals & pain points | `shopify-dw.sales.sales_transcript_extracted_merchant_goals` / `_merchant_pain_points` |
| Candidate topics — initiatives | https://csm-product-priorities.quick.shopify.io/data/initiatives.json |
| Candidate topics — public launches | https://shopify.dev/changelog/feed.xml |
| Per-merchant deep dive | https://csm-pulse.quick.shopify.io/ |

## Running it in Claude instead

If you prefer Claude (desktop, Claude Code in terminal, or Claude.ai), the same logic works. You'll need:

1. **BigQuery access** via an MCP server or a local `bq` CLI that Claude can call.
2. **Google Calendar + Drive access** via MCP or a local OAuth setup.
3. **The skill instructions** as a system prompt.

To get the system prompt, open the skill files in Qlaw and copy them:
- `/skills/product-strategy/SKILL.md`
- `/skills/product-strategy/references/queries.md`
- `/skills/product-strategy/references/sources.md`

Paste all three into your Claude project (or Claude Code's `CLAUDE.md`) and you'll get the same behaviour, as long as the tool calls resolve. In Claude Code specifically, the BigQuery and Google MCP servers are already available if you've set them up for other workflows.

Honest note: Qlaw is the easiest path because BigQuery, Calendar and Drive are wired up by default. Porting to Claude is doable but needs a one-time MCP setup.

## Feedback

This is v1 — it will get better. If a talking point lands well (or badly), or a de-dupe filter lets through something you've already covered, tell Qlaw directly. Corrections are saved to memory and improve future runs. Or ping Elena.
