# Applicability Tables — Canonical BigQuery Sources

This file maps each talking-point pattern to the **canonical BigQuery table** that authoritatively answers "does this apply to merchant X?" — a shop-level yes/no, not a guess from call transcripts.

**Rule:** before surfacing any talking point, Step 6.5 of the skill MUST look up the pattern in this table and run the applicability query for each matched merchant. If the pattern is not listed here, add it — do not silently fall back to transcript inference.

**Bridge from Salesforce to shops:** `shopify-dw.sales.sales_accounts` → `primary_shop_id` + `organization_id`. For multi-store orgs, fan out by `organization_id` to cover sibling shops.

---

## 1. New Markets Platform Migration (Markets 2.0 / Markets Home)

**Premise:** shop has NOT yet migrated to Markets 2.0.

**Canonical table:** `sdp-prd-merchandising.markets_intermediate.markets_api_migration_shop_status_latest`

**Key columns:**
| Column | Meaning |
|---|---|
| `has_markets_home_flag` | `TRUE` = migrated; `FALSE` = still on legacy |
| `has_markets_home_killswitch` | `TRUE` = migration reverted; treat as not-migrated |
| `is_shop_safe` | `TRUE` = no unsafe apps blocking migration |
| `num_unsafe_public_apps`, `unsafe_public_app_names_array` | Named apps blocking migration |
| `num_unsafe_custom_apps`, `unsafe_custom_app_names_array` | Custom apps blocking migration |
| `shop_saftey_status_reason` | Human-readable status (e.g. "3. Unsafe - Only Public Apps with deprecated calls") |
| `has_completed_migration_in_last_30d` | Recently migrated — celebrate, don't re-raise |
| `is_managed_markets_merchant` | Uses Managed Markets add-on |
| `has_b2b_gmv_l365d`, `has_pos_gmv_l365d` | B2B / POS usage (for cross-topic filtering) |
| `has_functions`, `has_flow`, `has_checkout_ui`, `has_themes` | Markets-aware customisations (migration complexity) |

**Applicability rule:**
- **Applicable** if `has_markets_home_flag = FALSE` (or no row — check before concluding).
- **Drop** if `has_markets_home_flag = TRUE` and `has_markets_home_killswitch = FALSE/NULL`.
- **Enrich** with unsafe-app names when `is_shop_safe = FALSE` — tell the CSM exactly what's blocking.

**Example query:**
```sql
SELECT shop_id, shop_name, has_markets_home_flag, is_shop_safe,
       unsafe_public_app_names_array, shop_saftey_status_reason,
       has_b2b_gmv_l365d, has_pos_gmv_l365d
FROM `sdp-prd-merchandising.markets_intermediate.markets_api_migration_shop_status_latest`
WHERE shop_id IN UNNEST(@shop_ids)
```

---

## 2. Scripts Editor → Functions Deprecation

**Premise:** shop actively uses Checkout Scripts.

**Canonical table:** `shopify-dw.mart_build_ecosystem.scripts_shop_migration_daily_snapshot`

**Key columns:**
| Column | Meaning |
|---|---|
| `migration_state` | `fully_migrated` / `partially_migrated` / `not_migrated` / `non_user_*` |
| `published_script_count` | Currently published scripts |
| `total_scripts_success_count_l30d` | Script executions in last 30d |
| `is_scripts_active` | Has published + recent runs |
| `is_functions_active` | Using Functions equivalent |

**Applicability rule:**
- **Applicable** if `migration_state IN ('not_migrated', 'partially_migrated')`.
- **Drop (with "already migrated" note)** if `migration_state = 'fully_migrated'`.
- **Drop (not applicable)** if shop is absent from the table OR `migration_state LIKE 'non_user_%'` — they've never meaningfully used Scripts.

**Caveat:** table only includes Plus shops that have used Scripts at least once since 2023-01-01. Absence = never used Scripts, not a data gap.

**Example query:**
```sql
SELECT shop_id, migration_state, published_script_count,
       is_scripts_active, is_functions_active
FROM `shopify-dw.mart_build_ecosystem.scripts_shop_migration_daily_snapshot`
WHERE shop_id IN UNNEST(@shop_ids)
  AND date = (SELECT MAX(date) FROM `shopify-dw.mart_build_ecosystem.scripts_shop_migration_daily_snapshot`)
```

---

## 3. PayPal SOAP → REST Migration

**Premise:** shop has PayPal enabled.

**Canonical tables:**
- `shopify-dw.money_products.payment_gateway_daily_snapshot` — shop-level gateway enablement
- `shopify-dw.money_products.payment_gateway_integration` — gateway name + type lookup

**Applicability rule:**
- **Applicable** if any enabled gateway matches `LOWER(name) LIKE '%paypal%'` (catches `"paypal"`, `"Connected PayPal Extensions"`, etc).
- **Drop** if no PayPal gateway enabled on any shop in the org.

**Example query:**
```sql
SELECT pg.shop_id, pgi.payment_gateway_integration_name AS gateway_name
FROM `shopify-dw.money_products.payment_gateway_daily_snapshot` pg
JOIN `shopify-dw.money_products.payment_gateway_integration` pgi
  ON pg.provider_id = pgi.payment_gateway_integration_id
WHERE pg.shop_id IN UNNEST(@shop_ids)
  AND pg.is_enabled = TRUE
  AND pg.snapshot_date = (SELECT MAX(snapshot_date) FROM `shopify-dw.money_products.payment_gateway_daily_snapshot`)
  AND LOWER(pgi.payment_gateway_integration_name) LIKE '%paypal%'
```

---

## 4. Active Merchant Gateway Deprecation

**Premise:** shop has a gateway classified as `"Active Merchant"` integration type.

**Canonical tables:** same as #3 — `payment_gateway_daily_snapshot` + `payment_gateway_integration`.

**Applicability rule:**
- **Applicable** if any enabled gateway has `payment_gateway_integration_type = 'Active Merchant'`.
- **Drop** if all gateways are `"Native Shopify"` (Shopify Payments), `"Native Third Party"`, or `"Payments Platform Application"`.
- **Enrich** with the specific AM gateway names. Note: some AM-type rows are manual methods (Bank Deposit, Cash on Delivery) — surface those as cleanup opportunities but distinguish from "legacy connector" language.

**Example query:**
```sql
SELECT pg.shop_id, pgi.payment_gateway_integration_name AS gateway_name,
       pgi.payment_gateway_integration_type AS gateway_type
FROM `shopify-dw.money_products.payment_gateway_daily_snapshot` pg
JOIN `shopify-dw.money_products.payment_gateway_integration` pgi
  ON pg.provider_id = pgi.payment_gateway_integration_id
WHERE pg.shop_id IN UNNEST(@shop_ids)
  AND pg.is_enabled = TRUE
  AND pg.snapshot_date = (SELECT MAX(snapshot_date) FROM `shopify-dw.money_products.payment_gateway_daily_snapshot`)
  AND pgi.payment_gateway_integration_type = 'Active Merchant'
```

---

## 5. Shop Campaigns (pricing, adoption, any Campaigns-specific topic)

**Premise:** shop is currently running (or has recently run) a Shop Campaign.

**Canonical table:** `sdp-prd-shop-ml.mart.mart__shop_campaigns__campaign_1p_shop_summary`

**Key columns:**
| Column | Meaning |
|---|---|
| `has_active_campaign` | Currently live campaign |
| `has_active_campaign_in_previous_period` | Active last period — still relevant |
| `active_campaign_count`, `active_campaign_daily_budget_amount_usd` | Size of commitment |
| `grow_sales_shop_campaign_total_sales_usd` | Measurable impact |

**Applicability rule:**
- **Applicable** if any row exists for the shop in last 60d AND `has_active_campaign = TRUE` in the most recent period.
- **Drop** if no rows exist (never ran a campaign) or latest row has `has_active_campaign = FALSE`.

**Example query:**
```sql
SELECT shop_id, period_date, has_active_campaign,
       active_campaign_count, active_campaign_daily_budget_amount_usd
FROM `sdp-prd-shop-ml.mart.mart__shop_campaigns__campaign_1p_shop_summary`
WHERE shop_id IN UNNEST(@shop_ids)
  AND is_full_period = TRUE
  AND period_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY)
ORDER BY shop_id, period_date DESC
```

---

## 6. B2B features (Checkout Blocks order limits, B2B tax, B2B catalogs, etc.)

**Premise:** shop has B2B GMV.

**Canonical table (fast path):** `sdp-prd-merchandising.markets_intermediate.markets_api_migration_shop_status_latest` → `has_b2b_gmv_l365d` boolean.

**Applicability rule:**
- **Applicable** if `has_b2b_gmv_l365d = TRUE`.
- Cross-check with `has_b2b_exclusive_products` for "publishing-only to B2B" merchants.

---

## 7. POS / Retail features

**Premise:** shop has POS GMV.

**Canonical table (fast path):** `sdp-prd-merchandising.markets_intermediate.markets_api_migration_shop_status_latest` → `has_pos_gmv_l365d` boolean.

**Applicability rule:**
- **Applicable** if `has_pos_gmv_l365d = TRUE`.
- **Drop** otherwise (no POS → no point talking retail features).

---

## 8. GMV Rewards / Plus tier-gated features

**Premise:** shop is on Plus AND hits the GMV band threshold.

**Canonical table:** `sdp-prd-merchandising.markets_intermediate.markets_api_migration_shop_status_latest` → `simplified_plan_name = 'plus'` + `gmv_band` / `gmv_usd_l365d`. (Falls back to `sales_accounts.annual_total_revenue_usd` for the dollar number.)

**Applicability rule:** plan + GMV threshold as specified by the initiative.

---

## 9. Agentic Storefronts (AI-native discovery, Sidekick-adjacent)

**Premise:** vertical + AI-friendliness. Currently no canonical per-shop applicability table — this is an **attribute-inferred** topic.

**Applicability rule (interim):**
- **Applicable** if merchant's vertical is high-intent (supplements, apparel, consumer goods) AND calls show prior Sidekick / AI engagement.
- Tag as "To confirm" in output — do not present as data-confirmed.
- **TODO:** when per-shop Agentic eligibility ships (likely a `sdp-prd-*.agentic_*` table), add it here.

---

## Adding new talking-point patterns

When a new Forced Change / Early Access / launch appears in `csm-product-priorities.quick.shopify.io/data/initiatives.json` whose premise isn't covered above:

1. Search data-portal MCP: `search_data_platform({ search_text: "<premise keywords> per shop status" })`.
2. Pick the table whose grain is shop-level or org-level, with a direct applicability boolean.
3. Call `get_entry_metadata` to verify columns.
4. Add a section here following the template above (premise / table / rule / example query).
5. Commit to https://github.com/elenagarciamontero/csm-product-strategy.

If no canonical table exists yet, document that explicitly and tag the topic as "To confirm" in every digest until one ships.
