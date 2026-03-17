# Withdrawal Approval Process

How to evaluate whether a withdrawal should be approved, denied, or escalated.

> Back to [Fraud Detection](fraud-detection.md)

---

## Account Takeover Withdrawal Detection

The primary risk at withdrawal time is an **account takeover** — a fraudster who accessed someone else's account and attempts to withdraw funds to their own financial instruments.

### Profile of a Hacked Account
- **Established account**: Usually ~6+ months old
- **High XP**: Typically 10,000+ XP (legitimately earned)
- **BigQuery**: `user_xp` and `signup_date` in `core.users`

### Three Key Signals to Check

#### 1. New & Suspicious IP
- New IPv4 B-class (first two blocks, e.g., `176.0.%`) never seen before in the account
- Most proxy IPs are IPv4 (`176.0.56.172`) not IPv6 (`2a02:3032:8:6281:...`)
- Known proxy range: `174.211.%`
- IPs first seen 1-2 days before withdrawal are still suspicious ("peek" behavior)
- **BigQuery**: `freecash.userip` joined with `freecash.ipdata`

#### 2. New & Suspicious Device
- New resolution never seen in the account
- PC-like resolution (e.g., 900x1600) on a previously phone-only account
- Different timezone from account history
- New fingerprint profile (platform + browser + timezone + resolution)
- "Peek" device appearing 1-2 days before withdrawal
- **BigQuery**: `freecash.fingerprints`

#### 3. New & Risky Withdrawal Address
- Withdrawal to **Stake, Crypto, or ACH** using an address never seen in this account
- Fraudsters prefer untraceable methods
- Some now use ACH to bypass defenses
- **BigQuery**: `freecash.withdrawals` — check `type` and `address` history

---

## Decision Rules

### BLOCK withdrawal if ALL THREE occur:
1. New suspicious IP
2. New suspicious device
3. New withdrawal address (Stake/Crypto/ACH)

**Required actions:**
- Require **new ID verification**
- **Manual agent approval** before withdrawal

### ESCALATE to manual review:
- Borderline cases (only 2 of 3 signals present)
- Especially when withdrawal amount is **$100 or more**

### APPROVE:
- Known IP, known device, known withdrawal address
- Or: sufficient history to confirm account owner is making the withdrawal

---

## Withdrawal Risk Assessment Data

### freecash.withdrawals schema

| Column | Type | Notes |
|--------|------|-------|
| `id` | INT64 | Withdrawal ID |
| `gainid` | INT64 | User ID |
| `type` | STRING | Withdrawal method (Stake, Crypto, PayPal, ACH, etc.) |
| `provider_name` | STRING | Provider |
| `coins` | INT64 | Amount in coins |
| `amount` | NUMERIC | Dollar amount |
| `address` | STRING | Withdrawal destination |
| `approval_status` | STRING | Current status |
| `reviewer_id` | INT64 | Who reviewed |
| `created_at` | DATETIME | When requested |
| `reviewed_at` | DATETIME | When reviewed |
| `rejection_reason` | STRING | Why rejected (if applicable) |

### Cashout Method Risk Levels

| Method | Risk Level | Reason |
|--------|-----------|--------|
| PayPal | Lower | Sent to confirmed email, traceable |
| ACH | Medium | Newer fraud vector |
| Stake | Higher | Untraceable addresses |
| Crypto | Higher | Untraceable addresses |

### Shared Address Detection
- If withdrawal address appears in **another account that is banned** (`freecash.banned`) → **very high risk**
- Especially if ban was by a mod (`reviewer_id <> 58`) or reason = *"Your account has been banned due to a violation of our Terms of Service"*

---

## Example BigQuery Query

Full query for pulling withdrawal decision data (IP window, device window, address history):

```sql
WITH params AS (
  SELECT <USER_ID> AS uid
),

last_w AS (
  SELECT
    id, gainid, type, provider_name, address, amount, currency,
    approval_status,
    TIMESTAMP(created_at) AS created_ts,
    TIMESTAMP(initiated_at) AS initiated_ts,
    TIMESTAMP(confirmed_at) AS confirmed_ts
  FROM freecash.withdrawals
  WHERE gainid = (SELECT uid FROM params)
  ORDER BY created_at DESC
  LIMIT 1
),

addr_hist AS (
  SELECT
    w.type, w.address,
    COUNT(*) AS total_uses,
    COUNTIF(TIMESTAMP(w.created_at) < (SELECT created_ts FROM last_w)) AS previous_uses,
    MIN(TIMESTAMP(w.created_at)) AS first_used_at,
    MAX(IF(TIMESTAMP(w.created_at) < (SELECT created_ts FROM last_w), TIMESTAMP(w.created_at), NULL)) AS last_used_before_current
  FROM freecash.withdrawals w
  WHERE w.gainid = (SELECT uid FROM params)
    AND w.address IS NOT NULL AND w.address <> ''
  GROUP BY w.type, w.address
),

ip_window AS (
  SELECT
    ip,
    TIMESTAMP(firstseen) AS first_seen,
    TIMESTAMP(lastseen) AS last_seen,
    CASE
      WHEN REGEXP_CONTAINS(ip, r'^\d+\.\d+\.\d+\.\d+$')
      THEN REGEXP_EXTRACT(ip, r'^(\d+\.\d+)\.')
      ELSE NULL
    END AS ipv4_class_b
  FROM freecash.userip
  WHERE gainid = (SELECT uid FROM params)
    AND (
      TIMESTAMP(firstseen) BETWEEN TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
        AND TIMESTAMP_ADD((SELECT created_ts FROM last_w), INTERVAL 1 HOUR)
      OR
      TIMESTAMP(lastseen) BETWEEN TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
        AND TIMESTAMP_ADD((SELECT created_ts FROM last_w), INTERVAL 1 HOUR)
    )
),

ip_eval AS (
  SELECT
    iw.*,
    REGEXP_CONTAINS(iw.ip, r'^\d+\.\d+\.\d+\.\d+$') AS is_ipv4,
    iw.ip LIKE '174.211.%' AS is_known_proxy_range,
    (SELECT COUNT(*) FROM freecash.userip u
     WHERE u.gainid = (SELECT uid FROM params) AND u.ip = iw.ip
       AND TIMESTAMP(u.firstseen) < TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
    ) AS ip_seen_before_window,
    (SELECT COUNT(*) FROM freecash.userip u
     WHERE u.gainid = (SELECT uid FROM params)
       AND REGEXP_CONTAINS(u.ip, r'^\d+\.\d+\.\d+\.\d+$')
       AND REGEXP_EXTRACT(u.ip, r'^(\d+\.\d+)\.') = iw.ipv4_class_b
       AND TIMESTAMP(u.firstseen) < TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
    ) AS class_b_seen_before_window
  FROM ip_window iw
),

fp_window AS (
  SELECT
    TIMESTAMP(firstseen) AS first_seen,
    TIMESTAMP(lastseen) AS last_seen,
    visitorid, id, user_agent_id, platform, browser,
    resolution, timezone, language,
    CAST(memory AS STRING) AS memory,
    CAST(cpucores AS STRING) AS cpucores,
    CAST(gpu AS STRING) AS gpu,
    CAST(network_type AS STRING) AS network_type,
    CAST(network_effective_type AS STRING) AS network_effective_type
  FROM freecash.fingerprints
  WHERE gainid = (SELECT uid FROM params)
    AND (
      TIMESTAMP(firstseen) BETWEEN TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
        AND TIMESTAMP_ADD((SELECT created_ts FROM last_w), INTERVAL 1 HOUR)
      OR
      TIMESTAMP(lastseen) BETWEEN TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
        AND TIMESTAMP_ADD((SELECT created_ts FROM last_w), INTERVAL 1 HOUR)
    )
),

fp_eval AS (
  SELECT
    fw.*,
    (SELECT COUNT(*) FROM freecash.fingerprints f
     WHERE f.gainid = (SELECT uid FROM params) AND f.visitorid = fw.visitorid
       AND TIMESTAMP(f.firstseen) < TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
    ) AS visitor_seen_before_window,
    (SELECT COUNT(*) FROM freecash.fingerprints f
     WHERE f.gainid = (SELECT uid FROM params)
       AND COALESCE(f.platform,'') = COALESCE(fw.platform,'')
       AND COALESCE(f.browser,'') = COALESCE(fw.browser,'')
       AND COALESCE(f.resolution,'') = COALESCE(fw.resolution,'')
       AND COALESCE(f.timezone,'') = COALESCE(fw.timezone,'')
       AND COALESCE(f.language,'') = COALESCE(fw.language,'')
       AND COALESCE(CAST(f.memory AS STRING),'') = COALESCE(fw.memory,'')
       AND COALESCE(CAST(f.cpucores AS STRING),'') = COALESCE(fw.cpucores,'')
       AND TIMESTAMP(f.firstseen) < TIMESTAMP_SUB((SELECT created_ts FROM last_w), INTERVAL 72 HOUR)
    ) AS same_profile_seen_before_window
  FROM fp_window fw
)

-- Results: withdrawal details, IP evaluation, device evaluation
SELECT 'withdrawal' AS section, * FROM last_w
  LEFT JOIN addr_hist ah ON last_w.type = ah.type AND last_w.address = ah.address
UNION ALL
SELECT 'ip_window' AS section, * FROM ip_eval
UNION ALL
SELECT 'device_window' AS section, * FROM fp_eval
ORDER BY section;
```
