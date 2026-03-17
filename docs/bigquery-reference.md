# BigQuery Reference

## Connection Details

- **Billing project**: `madhub-480310` (all queries run through this)
- **Data project**: `freecash-data` (all tables live here)
- **Credentials**: `./google-credentials.json` (service account)

### Query Pattern

Always use fully qualified table names:

```sql
SELECT * FROM `freecash-data.<dataset>.<table>` WHERE ...
```

---

## CRITICAL: Currency & Units

All monetary values in the database are stored in **Freecash points**, NOT USD.

**Conversion: 1,000 points = $1 USD**

| Field | Example raw value | Actual USD |
|-------|------------------|------------|
| `user_balance` | 11525 | $11.53 |
| `total_withdrawn` | 5000 | $5.00 |
| `total_user_purchases` | 3990 | $3.99 |
| `total_user_deposits` | 0 | $0.00 |
| `total_user_ad_revenues` | 26100 | $26.10 |
| `total_almedia_revenue` | 26100 | $26.10 |
| `coins` (offers/withdrawals/tasks) | 500 | $0.50 |
| `coins_charged` (chargebacks) | 1000 | $1.00 |

This applies to ALL `coins`, `amount`, `balance`, `revenue`, `purchases`, `deposits`, and `withdrawn` fields across all tables. Always divide by 1000 to get USD.

---

## Stage 1 — Fraud Analysis Agent Flow

### How it works

1. **Input**: A Freecash user ID
2. **Data fetch**: Run the queries below against BigQuery to collect all relevant data points for that user
3. **Analysis**: The AI agent applies the fraud rules documented in `docs/fraud-detection.md` against the fetched data
4. **Output**:
   - **Verdict**: Fraudulent or not
   - **Explanation**: Which signals triggered, what evidence supports the conclusion
   - **Recommended action**: e.g. ban, freeze, flag for review — with justification for why that action fits

### Queries

#### Q1 — General User Information

**Purpose**: Check basic data of the user and have a general overview.

**Tables**: `core.users`, `freecash.fingerprints`

```sql
SELECT
  u.user_name,
  u.is_banned,
  u.is_verified,
  u.user_email,
  u.user_country,
  f.timezone,
  u.signup_date,
  u.user_balance,
  u.is_verified,
  u.chargeback_rate,
  u.total_user_purchases,
  u.total_user_deposits,
  u.total_withdrawn,
  u.total_user_ad_revenues,
  u.total_almedia_revenue
FROM `freecash-data.core.users` u
LEFT JOIN `freecash-data.freecash.fingerprints` f
  ON u.user_id = f.gainid
WHERE u.user_id = @user_id
LIMIT 1
```

**Returns**: Username, ban/verification status, email, country, timezone, signup date, balance, chargeback rate, financial totals (purchases, deposits, withdrawals, ad revenue, almedia revenue).

---

#### Q2 — Account Status: Ban History

**Purpose**: Check if user is or was banned.

**Tables**: `freecash.banned`

```sql
SELECT *
FROM `freecash-data.freecash.banned`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: Full ban history for the user — ban reasons, dates, whether currently active or lifted.

---

#### Q3 — Account Status: Freeze History

**Purpose**: Check if user is or was frozen in the past.

**Tables**: `freecash.frozen`

```sql
SELECT *
FROM `freecash-data.freecash.frozen`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: Full freeze history for the user — freeze reasons, dates, current status.

---

#### Q4 — User Verification: ID Verification

**Purpose**: Check user status of ID Verification if requested.

**Tables**: `freecash.id_verifications`

```sql
SELECT gainid, reason, status, req_type, created_at, updated_at
FROM `freecash-data.freecash.id_verifications`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: ID verification attempts — reason, status, request type, timestamps.

---

#### Q5 — User Verification: KYC Verification

**Purpose**: Check status of KYC Verification if requested.

**Tables**: `freecash.kyc_verifications`

```sql
SELECT gainid, reason, status, created_at, updated_at
FROM `freecash-data.freecash.kyc_verifications`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: KYC verification attempts — reason, status, timestamps.

---

#### Q6 — Risk Flags

**Purpose**: Check if the user has any registered risk flags. Note: Risk flags are old and definitions are not updated.

**Tables**: `freecash.flags`

```sql
SELECT gainid, type, firstflagged, lastflagged
FROM `freecash-data.freecash.flags`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: Risk flag types and when first/last flagged.

---

#### Q7 — Duplicate Accounts

**Purpose**: Check if the user has duplicates.

**Tables**: `freecash.duplicates` — **NOT AVAILABLE in BigQuery** (table not synced; exists in production DB / Retool only)

```sql
-- BLOCKED: table does not exist in freecash-data BigQuery project
-- Original query (from Retool):
SELECT userid2, date_created, date_updated, rules
FROM `freecash-data.freecash.duplicates`
WHERE userid2 = @user_id
LIMIT 100
```

**Returns**: Duplicate account matches — linked user ID, dates, matching rules (e.g. `["device"]`) that triggered the duplicate detection.

---

#### Q8 — User Offers

**Purpose**: List of offers the user has completed and how much they earned.

**Tables**: `freecash.user_offers`

```sql
SELECT gainid, txid, offername, coins, bonus, date, skipped, held, payout, datereleased
FROM `freecash-data.freecash.user_offers`
WHERE gainid = @user_id
-- Optional: filter by specific offer
-- AND offer_id = @offer_id
```

**Returns**: Completed offers — transaction ID, offer name, coins earned, bonus, date, skip/hold status, payout amount, release date.

---

#### Q9 — User Payout

**Purpose**: How much user has earned over time.

**Tables**: `freecash.user_offers`

```sql
SELECT *
FROM `freecash-data.freecash.user_offers`
WHERE gainid = @user_id
-- Optional: filter by specific offer
-- AND offer_id = @offer_id
LIMIT 100
```

**Returns**: Full user offer records showing earnings over time (all columns).

---

#### Q10 — User In-App Purchases History

**Purpose**: User in-app purchases history.

**Tables**: `freecash.user_in_app_actions`, `intermediate.offers`

```sql
SELECT
  uia.gainid,
  uia.offer_id,
  o.offer_name,
  uia.type,
  uia.event_name,
  uia.value,
  uia.value_local,
  uia.local_currency,
  uia.date,
  uia.geo
FROM `freecash-data.freecash.user_in_app_actions` uia
LEFT JOIN `freecash-data.intermediate.offers` o ON uia.offer_id = o.offer_id
WHERE uia.gainid = @user_id
  AND uia.type = 'purchase'
-- Optional: filter by specific offer
-- AND uia.offer_id = @offer_id
```

**Returns**: In-app purchase events — offer name, event name, value (USD and local currency), date, geo.

---

#### Q11 — User Deposit History

**Purpose**: User deposit history.

**Tables**: `freecash.user_in_app_actions`, `intermediate.offers`

```sql
SELECT
  uia.gainid,
  uia.offer_id,
  o.offer_name,
  uia.type,
  uia.event_name,
  uia.value,
  uia.value_local,
  uia.local_currency,
  uia.date,
  uia.geo
FROM `freecash-data.freecash.user_in_app_actions` uia
LEFT JOIN `freecash-data.intermediate.offers` o ON uia.offer_id = o.offer_id
WHERE uia.gainid = @user_id
  AND uia.type = 'deposit'
-- Optional: filter by specific offer
-- AND uia.offer_id = @offer_id
```

**Returns**: Deposit events — offer name, event name, value (USD and local currency), date, geo.

---

#### Q12 — User Withdrawals History

**Purpose**: User withdrawals history.

**Tables**: `freecash.withdrawals`

```sql
SELECT
  gainid,
  type,
  coins,
  amount,
  approval_status,
  reviewer_id,
  sent_status,
  sent_at
FROM `freecash-data.freecash.withdrawals`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: Withdrawal requests — type, coins/amount, approval status, reviewer, sent status, timestamp.

---

#### Q13 — Support Tickets

**Purpose**: Support tickets sent through Intercom from the user.

**Tables**: `freecash.offer_support_tickets`

```sql
SELECT gainid, intercom_ticket_id, offer_id, offer_task_id, offer_completed_date, comments, status, credit_status, created_at
FROM `freecash-data.freecash.offer_support_tickets`
WHERE gainid = @user_id
-- Optional: filter by specific offer
-- AND offer_id = @offer_id
LIMIT 100
```

**Returns**: Support tickets — Intercom ticket ID, offer/task context, completion date, comments, status, credit status, timestamp.

---

#### Q14 — User Device Information

**Purpose**: User device information.

**Tables**: `freecash.fingerprints`, `freecash.user_agents`

```sql
SELECT
  f.gainid,
  f.platform,
  ua.browser,
  ua.browser_version,
  ua.os,
  ua.os_version,
  ua.device_vendor,
  ua.device_model,
  ua.device_type,
  f.timezone,
  f.resolution,
  f.language,
  f.visitorid,
  f.firstseen,
  f.lastseen
FROM `freecash-data.freecash.fingerprints` f
LEFT JOIN `freecash-data.freecash.user_agents` ua ON f.user_agent_id = ua.id
WHERE f.gainid = @user_id
LIMIT 100
```

**Returns**: Device/fingerprint data — platform, browser, OS, device vendor/model/type, timezone, screen resolution, language, visitor ID, first/last seen timestamps.

---

#### Q15 — Chargebacks

**Purpose**: Detailed chargeback records for the user. Chargebacks are a direct fraud signal — high chargeback rates or patterns indicate offer exploitation or abuse.

**Tables**: `freecash.chargebacks`

```sql
SELECT
  gainid,
  surveyid,
  date,
  was_held,
  status,
  chargeback_rate,
  effect_on_profit,
  original_date,
  reviewer_name,
  coins_charged
FROM `freecash-data.freecash.chargebacks`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: Chargeback records — date, whether offer was held, status (cancel/active), chargeback rate at time of event, profit impact, reviewer, coins charged back.

---

#### Q16 — User IP History

**Purpose**: All IPs the user has been seen on, with first/last seen timestamps. Used to detect geo changes, new IPs, and cross-reference with IP metadata for VPN/proxy detection.

**Tables**: `freecash.userip`

```sql
SELECT
  gainid,
  ip,
  firstseen,
  lastseen
FROM `freecash-data.freecash.userip`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: IP addresses used by the user with first/last seen timestamps.

---

#### Q17 — IP Metadata (VPN/Proxy/Fraud Score)

**Purpose**: Enrich user IPs with fraud intelligence — VPN, proxy, Tor detection, fraud score, ISP, connection type, and geo. Critical for detecting users hiding behind VPNs or using datacenter IPs.

**Tables**: `freecash.userip`, `freecash.ipdata`

```sql
SELECT
  uip.gainid,
  uip.ip,
  uip.firstseen,
  uip.lastseen,
  ipd.country_code,
  ipd.region,
  ipd.city,
  ipd.fraud_score,
  ipd.isp,
  ipd.vpn,
  ipd.proxy,
  ipd.tor,
  ipd.connection_type
FROM `freecash-data.freecash.userip` uip
LEFT JOIN `freecash-data.freecash.ipdata` ipd ON uip.ip = ipd.ip
WHERE uip.gainid = @user_id
LIMIT 100
```

**Returns**: User IPs enriched with fraud intelligence — country, region, city, fraud score, ISP, VPN/proxy/Tor flags, connection type (Cable/DSL, datacenter, etc.).

---

#### Q18 — Restrictions History

**Purpose**: Full restriction history (bans and freezes combined) with rule/trigger details. More detailed than Q2/Q3 — includes whether restriction was manual or automated, the rule that triggered it, and public reason.

**Tables**: `freecash.restrictions`

```sql
SELECT
  gainid,
  modgainid,
  type,
  date,
  reason,
  rule,
  trigger,
  public_reason,
  lifted_id
FROM `freecash-data.freecash.restrictions`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: All restrictions — type (ban/freeze), moderator who applied it, reason, automation rule, trigger method (manual/auto), public reason shown to user, whether it was lifted.

---

#### Q19 — Lifted Restrictions

**Purpose**: History of restrictions that were lifted/removed. Shows when and why bans/freezes were reversed — useful for understanding past decisions and account recovery patterns.

**Tables**: `freecash.lifted_restrictions`

```sql
SELECT
  gainid,
  modgainid,
  type,
  date,
  reason,
  rule
FROM `freecash-data.freecash.lifted_restrictions`
WHERE gainid = @user_id
LIMIT 100
```

**Returns**: Lifted restrictions — type (ban/freeze), moderator who lifted it, date, reason for lifting, associated rule.

---

#### Q20 — Internal Notes

**Purpose**: Internal moderator notes on the user. Provides context from past reviews — skip crediting reasons, manual observations, escalation notes.

**Tables**: `freecash.notes`

```sql
SELECT
  gainid,
  note,
  modgainid,
  date
FROM `freecash-data.freecash.notes`
WHERE gainid = @user_id
ORDER BY date DESC
LIMIT 100
```

**Returns**: Internal notes — note text, moderator who wrote it, date. Ordered most recent first.

---

#### Q21 — Signup Data

**Purpose**: How and where the user signed up. Includes signup IP, country, campaign attribution, traffic source. Useful for detecting suspicious signup patterns and comparing signup context with current behavior.

**Tables**: `freecash.signup_data`

```sql
SELECT
  gainid,
  ip,
  country,
  session_id,
  app,
  refcode,
  campaign_id,
  campaign_source,
  campaign_name,
  campaign_medium,
  campaign_category,
  campaign_platform,
  created_at
FROM `freecash-data.freecash.signup_data`
WHERE gainid = @user_id
LIMIT 1
```

**Returns**: Signup context — IP at signup, country, session, referral code, campaign attribution (source, name, medium, category, platform), signup timestamp.

---

#### Q22 — Auth Profiles

**Purpose**: Login/authentication methods linked to the account. Shows if user signed up via Google, email, etc. Useful for detecting account sharing or takeover (e.g. auth method changed).

**Tables**: `freecash.auth_profiles`

```sql
SELECT
  gainid,
  type,
  external_id,
  last_login_at,
  created_at,
  deleted_at
FROM `freecash-data.freecash.auth_profiles`
WHERE gainid = @user_id
LIMIT 10
```

**Returns**: Auth profiles — login type (Google, email, etc.), external ID, last login, creation date, whether deleted.

---

#### Q23 — User Offer Tasks

**Purpose**: Individual task completions within offers. Shows completion timing and task types — critical for detecting impossible completion speeds (e.g. $10+ in days 0-3 with no spending) and skip patterns.

**Tables**: `freecash.user_offer_tasks`

```sql
SELECT
  gainid,
  offer_task_id,
  coins,
  max_complete_days,
  type,
  created_at,
  updated_at
FROM `freecash-data.freecash.user_offer_tasks`
WHERE gainid = @user_id
LIMIT 200
```

**Returns**: Task completions — task ID, coins earned, max allowed days, task type, creation/update timestamps.

---

#### Q24 — Activity Log

**Purpose**: User login/activity history with IP addresses. Shows when the user was active and from which IPs — useful for detecting unusual activity patterns, new IPs, or sudden geo changes.

**Tables**: `freecash.activity`

```sql
SELECT
  gainid,
  ip,
  date
FROM `freecash-data.freecash.activity`
WHERE gainid = @user_id
ORDER BY date DESC
LIMIT 100
```

**Returns**: Activity records — IP address and timestamp for each activity event. Ordered most recent first.

---

#### Q25 — Last Known IP

**Purpose**: Quick lookup of the user's most recent IP address. Useful as a fast check before running the full IP history.

**Tables**: `intermediate.last_user_ip`

```sql
SELECT
  user_id,
  last_user_ip,
  last_seen_ts
FROM `freecash-data.intermediate.last_user_ip`
WHERE user_id = @user_id
LIMIT 1
```

**Returns**: User's last known IP address and when it was last seen.

---

## Monitoring Queries (Q26-Q40) — Aggregate/Batch

These queries scan across all users (no `@user_id` parameter). Used by the proactive monitoring team (Stage 1.5).

### Earning & Behavior Monitor

| Query | Name | Purpose |
|-------|------|---------|
| Q26 | High Earners Above Baseline | Non-spenders earning 3x+ normal for their account age bucket (last 7 days) |
| Q27 | Offer-Level Anomalies | Offers paying out too much across users in 24h |
| Q28 | Impossible Completion Speeds | Users earning $5+ in <24h of task activity |
| Q34 | Ring: Shared Withdrawal Addresses | Clusters of users sharing withdrawal addresses |
| Q35 | Ring: Shared IPs | Users completing same offers from same IPs |
| Q36 | Ring: Shared Device Fingerprints | Users sharing device fingerprints (visitorId, resolution+timezone+platform) |
| Q37 | Skipped Tasks | Users with 3+ skipped tasks (min_complete_time) in 7 days |
| Q38 | Dormant Account Activation | Accounts 60+ days old with XP <1000 that suddenly started earning |

### Purchase Monitor

| Query | Name | Purpose |
|-------|------|---------|
| Q29 | Unusual Purchase Frequency | 10+ purchases or $200+ total in 7 days |
| Q30 | High Single Purchases | Individual purchases of $100+ in 7 days |
| Q40 | Purchase + Chargeback Correlation | Users with high purchases AND chargebacks in 30 days |

### Withdrawal Monitor

| Query | Name | Purpose |
|-------|------|---------|
| Q31 | Excessive Withdrawals | $20+ or 5+ withdrawals in 7 days |
| Q32 | Shared Addresses with Banned Users | Non-banned users sharing withdrawal address with banned users |
| Q33 | New Account Withdrawals | Accounts <7 days old with withdrawal activity in 24h |
| Q39 | New Withdrawal Addresses | Established accounts (30+ days) using never-before-seen addresses, cross-referenced with new IP/device |

> Full SQL for Q26-Q40 is in `server/monitoring/monitoring-queries.ts`

---

## Datasets Overview

| Dataset | Purpose |
|---------|---------|
| `freecash` | **Primary** — raw/synced production tables (users, offers, withdrawals, bans, etc.) |
| `core` | Curated views — users, offers, campaigns, daily stats |
| `intermediate` | Computed/joined tables — user metrics, offer metrics, aggregations |
| `endpoints` | Tables powering internal API endpoints and dashboards |
| `marketing` | UA campaigns, retargeting, country profitability |
| `advertiser` | Advertiser stats, offer payouts, game revenue |
| `deprecated` | Old tables — avoid using |

---

## Query Cost Notes

- BigQuery charges per bytes scanned — always use `SELECT <specific_columns>` instead of `SELECT *`
- Use `WHERE` clauses on partitioned columns (usually date fields) to reduce scan size
- Use `LIMIT` during exploration
- Check partition/clustering info with `INFORMATION_SCHEMA.TABLE_OPTIONS`
