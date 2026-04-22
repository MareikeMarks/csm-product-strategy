---
name: product-strategy
description: Weekly Monday digest of product strategy talking points for a Large Accounts CSM, matched to the meetings they have that week. For each merchant the CSM will meet with, surfaces relevant launches, initiatives, and product priorities filtered by merchant attributes (GMV, region, B2B/DTC, POS, plan, vertical) and de-duplicated against topics already discussed with that merchant via email, calls, and meeting transcripts. Use when a CSM triggers /product-strategy, asks for "weekly talking points", "what should I talk to my merchants about this week", or "product strategy digest".
triggers:
  - /product-strategy
---

# /product-strategy — Weekly Merchant Talking Points

## Purpose
Help the CSM running this skill walk into every meeting that week with the 2-3 most relevant product strategy topics for that specific merchant, with practical numbers and an explicit check that nothing has already been covered.

## Who runs this
A Large Accounts CSM, on Monday morning (or any day — on-demand). The skill scopes everything to the logged-in CSM's own portfolio, meetings, emails, and calls. It never reads another CSM's data and never posts anything externally without confirmation.

Currently rolled out to the 8 Large Accounts EMEA CSMs on Elena Garcia's team: Adam Finan, Adrien Briel, Claudia Slutzkin, Debora Arieta, Maya Marks, Roger Herbert, Timea Gremsperger, Vicki Crowe. The same skill works for any CSM in the assignment table — no per-user config needed.

## Required access
- BigQuery (`shopify-dw`) — portfolio, merchant attributes, activity history
- Google Calendar (`calendar.readonly`) — upcoming meetings
- Google Drive (`drive.readonly`) — optional, Meet transcripts as fallback

Call `auth_request` for these scopes on first run if not already granted.

---

## Workflow — execute in order

### Step 1. Identify the running CSM

The skill always runs for the person triggering it — never for someone else, never for a whole team.

1. Call `user_info` to get `userEmail` and `fullName` of the person running the skill.
2. Query the assignment table to confirm they're a CSM and pull their identity:
   ```sql
   SELECT csm_name, csm_manager_name, service_model, csm_region
   FROM `shopify-dw.sales.sales_account_customer_success_manager_assignment`
   WHERE LOWER(csm_name) = LOWER(@csm_name)
     AND valid_from <= CURRENT_DATE() AND valid_to >= CURRENT_DATE()
   GROUP BY csm_name, csm_manager_name, service_model, csm_region
   LIMIT 1
   ```

   ⚠️ **Parameter-binding gotcha:** The `dw_query` tool in Qlaw **does not support named parameters** (`@csm_name` etc.) — it returns `"Named parameters are not supported"`. Interpolate the value into the SQL string after **strict sanitization**: strip everything except letters, spaces, hyphens, periods, apostrophes (names only), then wrap in single quotes and escape any embedded quote. For IDs (account_id etc.), allow only `[A-Za-z0-9_-]`. Never accept raw user input into SQL without this scrub.
3. If `fullName` doesn't match any `csm_name`, try variations (first.last → "First Last"). If still no match, ask: "I don't see a portfolio assigned to {fullName}. Are you running this for another CSM, or is your assignment not yet synced?" — then run with their answer or stop.
4. If a manager is running it (e.g. Elena Garcia appears as `csm_manager_name` but not `csm_name`), ask which CSM on their team to pull for. Never silently aggregate across a team.

### Step 2. Pull the CSM's merchant meetings for the week

Call Google Calendar for the CSM's primary calendar, this week (Monday 00:00 through Friday 23:59 local). Use `events.list` on `primary`.

Filter to merchant meetings by excluding:
- Internal 1:1s (attendees all `@shopify.com`)
- Focus time / blocks (no external attendees)
- Standing team syncs (recurring, title contains "standup", "team", "pod")

For each remaining event, extract:
- Event title, start time, duration
- External attendee email domains (e.g. `@bodyshop.com`)
- Any agenda/description text

### Step 3. Match meetings to merchant accounts

For each external domain, resolve to a `salesforce_account_id` in the CSM's current portfolio:

```sql
SELECT s.account_id, s.name, s.domain_clean, s.website
FROM `shopify-dw.sales.sales_accounts` s
JOIN `shopify-dw.sales.sales_account_customer_success_manager_assignment` a
  ON a.salesforce_account_id = s.account_id
WHERE LOWER(a.csm_name) = LOWER(@csm_name)
  AND a.valid_from <= CURRENT_DATE() AND a.valid_to >= CURRENT_DATE()
  AND (LOWER(s.domain_clean) IN UNNEST(@domains)
       OR EXISTS (
         SELECT 1 FROM UNNEST(@domains) d
         WHERE LOWER(s.website) LIKE CONCAT('%', d, '%')
       ))
```

If a meeting has no matching account in the portfolio:
- Try fuzzy match on the event title against `s.name`
- If still no match, list the meeting under an "Unmatched meetings" section and skip content generation for it

### Step 4. Pull merchant attributes for each matched account

See [references/queries.md](references/queries.md) for the full attribute query. Key fields used for relevance matching:

| Attribute | Source column | Used to match |
|-----------|---------------|---------------|
| GMV | `annual_total_revenue_usd` | size-gated features, pricing changes |
| Region / country | `account_subregion`, `billing_country` | geo expansion, Managed Markets |
| Plan | `plan_name`, `plus_status` | Plus-specific features |
| B2B / DTC / Retail | `account_priority_*`, `is_b2b`/`is_d2c`/`is_retail` from `sales_transcripts_account_attributes` | B2B, POS, Retail releases |
| POS | `pos_solution`, `pos_platform` | POS launches, retail features |
| Vertical / industry | `industry`, `territory_vertical` | vertical-specific launches |
| In-launch | `is_in_launch` | onboarding-phase content |
| Risk | `why_at_risk` | risk-relevant retention content |

### Step 5. Pull prior discussion history per merchant

Goal: know what's already been covered so we don't repeat it.

Pull the last **90 days** of:

1. **Calls, transcripts & Google Meet summaries** — `shopify-dw.sales.sales_calls_v1` (primary source). This table consolidates Salesloft calls and Google Meet recordings. Each row has:
   - `transcript_summary.text` — Google-generated meeting summary
   - `transcript_details` — full structured transcript (array of speaker/text blocks)
   - `call_title`, `event_start`, `call_duration_minutes`, `call_sentiment`, `call_disposition`
   - `has_transcript` — quick filter
   - `event_id` — matches the Google Calendar event ID (useful for cross-referencing)

2. **Extracted merchant goals** — `shopify-dw.sales.sales_transcript_extracted_merchant_goals` (Gong-era extractions, partial coverage — still useful when present)

3. **Extracted pain points** — `shopify-dw.sales.sales_transcript_extracted_merchant_pain_points` (same caveat)

4. **Email subjects + cleaned bodies** — `shopify-dw.sales.sales_emails` where `primary_salesforce_account_id = @account_id` and `delivered_at >= 90 days ago`. Only outbound or two-way threads (skip scale outreach: `is_scale_outreach = FALSE`).

   ⚠️ **IAP-role access limitation:** `subject` / `cleaned_subject` / `body` are protected by the `SHOPIFY_PRIVACY_ANNOTATIONS : MESSAGE_CONTENTS` policy tag. CSMs running via IAP (most of us) will get `403 Access Denied` on these columns. **Always try the query first** — if it fails with the privacy-tag error, fall back to:
   - Source #5 (touchpoint rollup) for coverage-only signal, and
   - Query just the non-content columns: `delivered_at`, `is_inbound`, `is_scale_outreach`, `primary_salesforce_account_id`, thread/counterpart IDs — to know *that* email happened without *what* it said.
   
   Document the degraded corpus in the output caveat block so the CSM knows de-dupe is call-only.

5. **Touchpoint rollup** — `shopify-dw.sales.sales_account_touchpoints` for coverage sanity check.

**Live fallback via Google Calendar** — for very recent meetings (last 48 hours) that may not be in BigQuery yet, fetch the calendar event directly. Google Meet attaches the transcript doc, recording, and AI summary to the event. Call `events.get` with the event ID, then read `conferenceData.notes` or the attached Drive doc via `drive.files.get` + `documents.get`. Use `drive.readonly` scope.

Build a "discussed topics" string per merchant — concat call summaries + transcript excerpts + goals + pain points + email subjects + key phrases from email bodies. This is the **exclusion corpus**.

Coverage across Elena's team: 224 of 285 accounts (~79%) have calls in the last 90 days, 432 transcripts total. Emails cover ~97%. If a merchant has zero data in all sources, flag it: "No recent interaction signal — talking points may repeat things already covered".

### Step 6. Pull the candidate talking points

Three sources, all pulled fresh each run:

1. **CSM Product Priorities** — fetch `https://csm-product-priorities.quick.shopify.io/data/initiatives.json`. Each item has:
   - `title`, `summary`, `whyItMatters`
   - `requestType` (Forced Change / Early Access / New Product / Geo Expansion / Adoption / Pricing)
   - `regions`, `serviceModels` — filter by the CSM's region (EMEA) and service model (Large)
   - `status` — **keep only** `In Execution`, `Approved`, `In Progress`, `Upcoming`, `Active`. **Drop** `Done`, `Completed`, `On Hold`, `Deferred / Declined`, `Inbox`, `In Triage` (these are either already-shipped or not-yet-ready; surfacing them generates noisy talking points that don't have an engagement plan the CSM can action). Also respect `displayMode: "completed"`.
   - `msmStartDate`/`msmEndDate` — keep items active this week or launching in the next 4 weeks
   - `engagementPlanLink`, `slackChannel` — include in output

2. **Shopify Merchant Changelog** — fetch `https://changelog.shopify.com/feed`. This is the **merchant-facing** product changelog (Checkout, POS, Analytics, B2B, etc.) — **not** `shopify.dev/changelog` which is the API/developer changelog and irrelevant to most CSM conversations. The feed is **~1.6MB** of XML — don't JSON-parse or DOM-parse the whole thing. Fetch with `save_as`, then:
   1. Split on `</item>` and keep only entries whose `<pubDate>` falls in the last 14 days (regex match on the first ~500 chars of each chunk).
   2. Parse *just* the surviving entries to extract `title`, `description` (CDATA), `pubDate`, `link`, `<category>` tags (Checkout, POS, Markets, B2B, Analytics, etc. — match these to merchant attributes).

3. **CSM Pulse** — per-merchant Pulse page at `https://csm-pulse.quick.shopify.io/?account={account_id}` (the Pulse app generates AI summaries per merchant on demand, not a static feed). Include a direct link per merchant in the output so the CSM can deep-dive if a talking point lands.

### Step 6.5. Applicability lookup via canonical data tables (MANDATORY — run before Step 7)

For every candidate talking point from Step 6, look up its **canonical BigQuery table** in [references/applicability-tables.md](references/applicability-tables.md) and run the applicability query for each matched merchant's shop(s).

**This step is non-negotiable.** Call transcripts lie or omit. Merchants say "we migrated" when they haven't; they forget which payment providers are live; they describe intent ("we want B2B") when the data says "they already have B2B GMV". The data tables are the source of truth.

**Procedure:**
1. Resolve each merchant's shop IDs: `sales_accounts.primary_shop_id` + fan out by `organization_id` for multi-store orgs.
2. For each candidate talking point, classify its **premise** (what the merchant must be doing/using for the point to matter).
3. Look the premise up in [references/applicability-tables.md](references/applicability-tables.md).
4. Run the canonical query for that premise against the merchant's shop IDs.
5. Tag each candidate with one of:
   - **Confirmed applicable** — table says yes. Enrich the talking point with the specific data detail (e.g. blocker app name, payment provider, migration state). Present as action.
   - **Not applicable** — table says no. Drop and log in the "Filtered out" section with a one-liner of evidence (e.g. "`scripts_shop_migration_daily_snapshot` has no row → never used Scripts").
   - **No canonical table for premise** — document in the output footer, fall back to transcript inference, tag as "To confirm". **Also:** add a TODO in `references/applicability-tables.md` so v-next covers this topic natively.

**Never skip this step** even for "obviously applicable" items (e.g. a Plus + B2B merchant + a B2B feature). The data might still surprise you — that's the point.

### Step 7. Rank, check applicability, and filter talking points per merchant

Three filters, applied in order: **(a) relevance score**, **(b) applicability check**, **(c) de-dupe**. An item must survive all three.

#### 7a. Relevance score (0-10)
- +4 if the source item's region includes EMEA (or no region restriction)
- +3 if service model includes Large (or no restriction)
- +2 per matching merchant attribute (e.g. POS feature → merchant has POS; Managed Markets → merchant sells cross-border; B2B feature → `is_b2b = true`)
- +2 if `requestType = Forced Change` (they need to know)
- +1 if within 14 days of launch/release date

#### 7b. Applicability check (use Step 6.5 results)

Step 6.5 has already run the canonical applicability query for every candidate. This filter just applies the outcome:

- **Confirmed applicable** (Step 6.5 table said yes) → keep. The data detail attached (blocker app name, gateway name, migration state, etc.) becomes part of the talking point.
- **Not applicable** (Step 6.5 table said no) → drop. Logged in "Filtered out" section with evidence.
- **No canonical table for premise** → keep only if high-stakes (Forced Change / imminent deadline), phrase as a confirmation question, tag `Applicability: to confirm`. Also ensure a TODO was added to [references/applicability-tables.md](references/applicability-tables.md).

**Never override Step 6.5's "not applicable" verdict based on call transcripts.** Transcripts are for de-dupe (Step 7c), not applicability. If a transcript says one thing and a data table says another, the data wins — but flag the discrepancy in the footer for the CSM to verify in the meeting.

#### 7c. De-dupe filter
- Embed the talking point title + summary and the merchant's "discussed topics" corpus. If cosine similarity > 0.75, drop it.
- Also drop if any material keyword (feature name, product name, initiative title) appears literally in the exclusion corpus.

Keep the top 2-3 surviving points per merchant. If fewer than 2 survive, surface 1 with a note "(light week for this merchant)". **Never pad with items that failed applicability** — better to show 1 solid point than 3 with one irrelevant one.

### Step 8. Enrich with numbers

For each surviving talking point, add:

- **Benchmark** — pull from `whyItMatters` in the initiative or from the changelog description. If none, omit rather than fabricate.
- **Merchant-specific number** — one relevant stat from `sales_accounts` or a follow-up BigQuery. Examples:
  - Managed Markets → "{merchant} currently ships to {billing_country}; {annual_total_revenue_usd} ARR"
  - B2B → "{merchant} has B2B priority = {account_priority_b2b}"
  - POS → "{merchant} currently on {pos_solution}"
- Never invent numbers. Use `[check live]` if a number isn't available.

### Step 9. Render the output

Structure as a Monday-morning briefing. One section per meeting, in chronological order.

```markdown
# Product Strategy — Week of {Monday date}

Hey {first name} — here's what's worth bringing up this week, filtered to what's new and not-yet-discussed.

---

## 📅 Monday, {date} — {time} — {Merchant Name}
**Meeting:** {event title}
**Context:** {plan_name}, {account_subregion}, {annual_total_revenue_usd} ARR{, B2B/DTC tags if set}

### Talking points

1. **{Initiative title}** ({requestType})
   Why it matters for {Merchant}: {1-2 lines}
   Applicability: {Confirmed — {evidence} | To confirm — {what to verify in-meeting}}
   Numbers: {benchmark} · {merchant-specific stat}
   Next step: {engagement plan link or slack channel}

2. **{Changelog entry title}** (shipped {date})
   Why it matters: {1-2 lines tied to merchant attributes}
   Applicability: {Confirmed — {evidence} | To confirm — {…}}
   Link: {url}

### Already covered (last 90d) — skipped
- {bullet list, max 5 items} _(so the CSM knows we're not repeating)_

### Filtered out — not applicable
- {initiative} — {one-liner evidence, e.g. "Already migrated to Markets 2.0 on 1 Apr (per Mar 28 call)"} _(optional; omit section if empty)_

### Deep dive
👉 [Open CSM Pulse for {Merchant}](https://csm-pulse.quick.shopify.io/?account={account_id})

---

## 📅 Tuesday, {date} — {time} — {Next Merchant}
...
```

End with:
- **Unmatched meetings** (external meetings we couldn't resolve to a portfolio account) — list them so the CSM can correct us.
- **This week's cross-portfolio highlights** (2-3 items that matter for the whole book, e.g. Forced Changes affecting every merchant).

### Step 10. Save & deliver

1. Write the digest to `/product-strategy/{YYYY-MM-DD}.md` (Monday of the week) in the CSM's own VFS.
2. Offer to: (a) open a preview in the side panel, (b) email the digest to the CSM themselves, (c) save a copy to their Second Brain if they have one.
3. Never post to Slack, never email the merchant, never share with another CSM or with the CSM's manager without explicit confirmation from the CSM running the skill.

---

## Reference files

| Topic | File |
|-------|------|
| BigQuery queries (portfolio, attributes, history) | [references/queries.md](references/queries.md) |
| Candidate sources & their schemas | [references/sources.md](references/sources.md) |
| **Applicability tables** (canonical per-talking-point BigQuery sources) | [references/applicability-tables.md](references/applicability-tables.md) |

---

## Rules (must follow)

- **Accuracy over completeness.** If a number isn't verified, write `[check live]` — do not invent.
- **Always de-dupe.** If the merchant already discussed it in the last 90d (email subject match or semantic similarity > 0.75), drop it.
- **Never post externally without confirmation.** Slack, email-to-merchant, etc. all require explicit OK from the CSM.
- **Respect pod/team boundaries.** Only surface merchants in the running CSM's portfolio. Never cross-attribute.
- **EMEA / Large Accounts first.** When filtering sources, prefer items tagged EMEA + Large. Include "All Regions" / "All Service Models" items too.
- **No fabricated dates.** If a launch date is unclear, say "date TBD", don't guess.

## Known gaps (v1)

- **Upcoming Weekly Releases (Data Studio)** — no public API, not yet integrated. Elena to share underlying source if available, otherwise the CSM can link their own.
- **Scheduled Monday delivery** — v1 is on-demand (`/product-strategy`). v2 will auto-run Monday morning if the CSM opts in via `/notifications`.
- **Benchmark library** — v1 pulls from initiative `whyItMatters` and changelog. A dedicated benchmark doc/deck would make v2 stronger — ask Elena to point at one.
- **Same-day meetings** — meetings today may not have transcripts yet in BigQuery. Live Google Calendar + Drive fallback covers this but only for meetings that have already happened.

## Changelog

- **2026-04-22 (later still)** — Promoted applicability from transcript-inference to **canonical BigQuery tables**. Maya ran the actual queries and found the skill had been wrong about which merchants needed Markets migration, Scripts deprecation, PayPal SOAP→REST, and Active Merchant sunset — the call transcripts didn't say or said the wrong thing. New mandatory **Step 6.5** looks up each talking point in [references/applicability-tables.md](references/applicability-tables.md) and runs its canonical query (e.g. `markets_api_migration_shop_status_latest.has_markets_home_flag`) before any relevance scoring happens. Step 7b is now a pass-through of those results. Maintenance rule: new talking-point patterns without a canonical table must be added to the reference file — no silent transcript fallback.

- **2026-04-22 (later)** — Added **applicability check** (Step 7b) after Maya flagged that talking points were being surfaced without checking if the merchant had already done the thing (e.g. New Markets migration for a merchant who's already migrated). Skill now verifies each candidate's implicit premise against call corpus + merchant attributes, and either (a) keeps with "Confirmed" evidence, (b) keeps high-stakes unverified items as "To confirm" questions, or (c) drops with a one-liner in a new "Filtered out" footer section. Output template updated accordingly. (_Superseded 2026-04-22 later still — transcript inference replaced by canonical tables._)

- **2026-04-22** — Patched after first dry run (Maya Marks):
  - Step 1: documented `dw_query` named-parameter limitation + sanitization rule for string interpolation.
  - Step 3: replaced non-standard `LIKE ANY (SELECT ...)` with `EXISTS (SELECT 1 ...)` for BigQuery compatibility.
  - Step 5.4: flagged `MESSAGE_CONTENTS` policy-tag 403 for IAP roles on `sales_emails.subject/body` — added fallback to touchpoints + non-content columns.
  - Step 6.1: tightened initiative status filter (drop `On Hold`, `Deferred / Declined`, `Inbox`, `In Triage` in addition to `Done`/`Completed`).
  - Step 6.2: added chunked-parsing strategy for the 2.5MB changelog feed.
