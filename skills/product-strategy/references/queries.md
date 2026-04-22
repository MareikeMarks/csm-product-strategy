# BigQuery Queries — /product-strategy

All queries are against `shopify-dw` in BigQuery. All use `@csm_name` (full name, e.g. "Maya Marks") and/or `@account_id` parameters.

## 1. Portfolio for a CSM (current quarter)

```sql
SELECT
  a.salesforce_account_id,
  a.csm_name,
  a.service_model,
  a.csm_region,
  s.name AS merchant_name,
  s.domain_clean,
  s.website,
  s.annual_total_revenue_usd,
  s.plan_name,
  s.plus_status,
  s.account_subregion,
  s.billing_country,
  s.industry,
  s.territory_vertical,
  s.pos_solution,
  s.is_in_launch,
  s.account_priority_b2b,
  s.account_priority_retail,
  s.account_priority_d2c,
  s.why_at_risk
FROM `shopify-dw.sales.sales_account_customer_success_manager_assignment` a
JOIN `shopify-dw.sales.sales_accounts` s
  ON s.account_id = a.salesforce_account_id
WHERE LOWER(a.csm_name) = LOWER(@csm_name)
  AND a.valid_from <= CURRENT_DATE() AND a.valid_to >= CURRENT_DATE()
ORDER BY s.annual_total_revenue_usd DESC
```

## 2. Extended merchant attributes (transcript-derived)

```sql
SELECT
  salesforce_account_id, business_model, is_b2b, is_d2c, is_retail,
  ecommerce_platform, annual_revenue_range, annual_revenue_usd,
  location_count, pos_platform, product_count, years_in_business,
  most_recent_transcript_date
FROM `shopify-dw.sales.sales_transcripts_account_attributes`
WHERE salesforce_account_id = @account_id
```

## 3a. Prior discussion — calls, summaries, transcripts (last 90d)

Primary source. `sales_calls_v1` consolidates Salesloft + Google Meet and is keyed to calendar `event_id`.

```sql
SELECT
  c.event_id,
  c.event_start,
  c.call_title,
  c.call_duration_minutes,
  c.call_sentiment,
  c.call_disposition,
  c.has_transcript,
  c.transcript_summary.text AS meeting_summary,
  -- Flatten the transcript into a single text blob (cap per-block length)
  (
    SELECT STRING_AGG(CONCAT(b.speaker_name, ': ', SUBSTR(b.speaker_text, 1, 300)), '\n' ORDER BY b.sequence_number)
    FROM UNNEST(c.transcript_details) t, UNNEST(t.full_transcript) b
  ) AS transcript_text,
  ARRAY(SELECT a.attendee_email FROM UNNEST(c.attendee_details) a WHERE NOT a.is_shopify_employee) AS merchant_attendees
FROM `shopify-dw.sales.sales_calls_v1` c
WHERE EXISTS (SELECT 1 FROM UNNEST(c.salesforce_account_ids) aid WHERE aid = @account_id)
  AND c.event_start >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
ORDER BY c.event_start DESC
```

Tip: `transcript_summary.text` is usually enough for the exclusion corpus — only pull the full transcript if the summary is empty.

## 3b. Prior discussion — extracted merchant goals (last 90d)

```sql
SELECT transcript_date, transcript_channel, merchant_goals, extraction_evidence
FROM `shopify-dw.sales.sales_transcript_extracted_merchant_goals`
WHERE salesforce_account_id = @account_id
  AND transcript_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
ORDER BY transcript_date DESC
```

## 4. Prior discussion — merchant pain points (last 90d)

```sql
SELECT transcript_date, transcript_channel, merchant_pain_points, extraction_evidence
FROM `shopify-dw.sales.sales_transcript_extracted_merchant_pain_points`
WHERE salesforce_account_id = @account_id
  AND transcript_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
ORDER BY transcript_date DESC
```

## 5. Prior discussion — emails (last 90d, two-way only)

```sql
SELECT
  delivered_at, cleaned_subject, is_inbound,
  SUBSTR(body, 1, 500) AS body_excerpt
FROM `shopify-dw.sales.sales_emails`
WHERE primary_salesforce_account_id = @account_id
  AND delivered_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
  AND is_scale_outreach = FALSE
ORDER BY delivered_at DESC
LIMIT 100
```

## 6. Touchpoint coverage sanity check

```sql
SELECT
  MAX(touchpoint_timestamp) AS last_touch,
  COUNT(*) AS touches_90d,
  COUNT(DISTINCT DATE(touchpoint_timestamp)) AS active_days_90d
FROM `shopify-dw.sales.sales_account_touchpoints`
WHERE account_id = @account_id
  AND touchpoint_timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
```

## 7. Resolve an email domain to a portfolio account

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

## Notes

- `valid_to` is **not** NULL for current assignments — filter with `valid_from <= CURRENT_DATE() AND valid_to >= CURRENT_DATE()`.
- `account_id` in `sales_accounts` == `salesforce_account_id` in the assignment table.
- Transcript extraction runs on Gong transcripts. Large Accounts team has ~55% coverage; treat absence as "no signal" not "no discussion".
- `sales_emails.body_data_source` can be `salesloft`, `mozart`, or `salesforce` — all are usable.
