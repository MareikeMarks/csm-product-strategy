# Candidate Talking-Point Sources — /product-strategy

## 1. CSM Product Priorities

**URL:** https://csm-product-priorities.quick.shopify.io/
**Data endpoint:** https://csm-product-priorities.quick.shopify.io/data/initiatives.json (public JSON, ~53 items)

### Schema (per item)
- `id`, `title`, `summary`, `whyItMatters`
- `status` — `In Progress`, `Upcoming`, `Done`, `On Hold`
- `displayMode` — `ongoing`, `upcoming`, `completed`
- `requestType` — `Forced Change`, `Early Access/Beta`, `New Product / Launch`, `Geo Expansion`, `Adoption Campaign`, `Pricing / Packaging`
- `csmAsk` — what the CSM needs to do
- `regions` — array, e.g. `["EMEA"]` or `[]` (empty = all)
- `serviceModels` — array, e.g. `["Large", "Enterprise"]` or `[]`
- `msmStartDate`, `msmEndDate` — ISO dates
- `categories` — e.g. `["MS", "CS"]`
- `slackChannel`, `engagementPlanLink`
- `lastSyncedAt`

### Filter logic
```js
items.filter(i =>
  i.status !== 'Done' && i.displayMode !== 'completed' &&
  (i.regions.length === 0 || i.regions.includes('EMEA')) &&
  (i.serviceModels.length === 0 || i.serviceModels.includes('Large')) &&
  i.categories.includes('CS')
)
```

## 2. Shopify Changelog (public)

**Feed:** https://shopify.dev/changelog/feed.xml (RSS/Atom)

Parse RSS and keep entries from the last **14 days**. Fields:
- `title`, `description` (HTML, strip tags)
- `pubDate` — ISO
- `link` — deep link
- `category` — tags like `online-store`, `checkout`, `b2b`, `markets`, `pos`, `api`

### Matching hints (map category → merchant attribute)
| Changelog category | Merchant attribute signal |
|---|---|
| `markets`, `international` | merchant ships cross-border (multiple `billing_country`s or markets config) |
| `b2b`, `wholesale` | `is_b2b = true` or `account_priority_b2b` set |
| `pos`, `retail` | `pos_solution` not null or `account_priority_retail` set |
| `checkout`, `payments` | all merchants |
| `api`, `admin`, `cli` | flag as technical — still surface if merchant has dev partner |

## 3. CSM Pulse (per-merchant)

**URL pattern:** https://csm-pulse.quick.shopify.io/?account={salesforce_account_id}

Pulse generates AI summaries on demand per merchant, not a static feed. Treat as a deep-dive link in the output — do not try to scrape.

## 4. Upcoming Weekly Releases (Data Studio) — GAP

**URL:** https://datastudio.google.com/u/0/reporting/f20d42d4-705f-42ef-9c03-3e426271e118/page/tEnnC

Looker Studio has no public API. Options:
- Ask Elena for the underlying BigQuery source (likely `mart_rollouts_and_optimization` or similar)
- Ask the report owner for a Sheets/CSV export mirror
- v1 skips this. Note it in the output so the CSM knows.

## 5. Merchant interaction history (exclusion corpus)

See [queries.md](queries.md) §3–§6. Build a single text blob per merchant from:
- Transcript-extracted `merchant_goals` (last 90d)
- Transcript-extracted `merchant_pain_points` (last 90d)
- Email `cleaned_subject` + first 500 chars of body (last 90d, non-scale)

Use this as the de-dupe reference when scoring candidate talking points.
