# Fraud Detection Knowledge Base

How to identify fraudulent or bad-quality users on Freecash.com.

> **Core principle**: Fraud detection rarely relies on a single signal. Decisions should be based on a **combination of indicators**. No individual signal (except extremely strong ones) should lead to a ban on its own. Evaluate the **overall pattern of behavior**.

## Related Process Documents
- [Fraud Agent Architecture](fraud-agent-architecture.md) — How the AI agent uses these rules (two-phase approach)
- [Withdrawal Approval](withdrawal-approval.md) — How to evaluate and approve/deny withdrawals
- [Banning & Unbanning](banning-unbanning.md) — When and how to ban/unban users
- [ID/KYC Verification](id-kyc-verification.md) — When to request identity verification

---

## Use Cases

| # | Use Case | Description |
|---|----------|-------------|
| 1 | New account, high earning | Fraudsters earn a lot quickly via scripts, modded apps, bugs |
| 2 | Account takeover | Fraudsters access someone else's account to withdraw funds |
| 3 | New account, high spending | Campaign fraud, survey fraud, cashback abuse |

---

## Fraud Signals

### 1. New Account Indicators
- Accounts usually <30 days old
- Fraudsters sometimes "age" accounts — open them, keep dormant for months, then activate
- **Detection**: `user_xp < 1000` indicates very low historical activity (likely dormant/aged account)
- **BigQuery**: `user_xp` and `signup_date` in `core.users`

### 2. Bogus & Spam Emails

#### Bogus email usernames
- Meaningless strings, random number combinations (not years/dates)
- Repeating letters, repeating digits
- Emails often don't actually exist (bounced emails are a strong signal)
- Examples: `ah0560555@gmail.com`, `gurtmcfurt@gmail.com`, `c61441166@gmail.com`
- Reference: See hex project for bogus email detection

#### Spam email domains
- Disposable email providers not used by genuine users
- Examples: `yopmail.com`, `keecs.com`, `eubonus.com`, `virgilian.com`, `airsworld.net`
- With spam domains, the username matters less — the domain itself is the signal

#### Amplifying factor
- If `email username == account username` → stronger signal (user didn't bother changing it)
- Users with bogus/spam email domain are **much more suspicious** than others

**BigQuery**: `user_email` in `core.users`

### 3. Suspicious Offer Completion

#### High-risk offers
- Some offers are more attractive to fraudsters (easier to manipulate or higher payout)
- Known examples: Dice Dreams, Domino Dreams, Disney Solitaire
- This is **dynamic and trend-oriented** — different offers get targeted at different times

#### Abnormal earning speed (zero/low spending)
- Average legitimate earnings by time bucket (2025 data, non-spenders):

| Days from start | Avg earnings (coins) | Avg USD |
|-----------------|---------------------|---------|
| 0-1 | 403 | ~$0.40 |
| 1-3 | 625 | ~$0.63 |
| 3-7 | 1,102 | ~$1.10 |
| 7-14 | 1,542 | ~$1.54 |
| 14-30 | 2,904 | ~$2.90 |
| 30-60 | 2,922 | ~$2.92 |
| 60-90 | 2,622 | ~$2.62 |
| 90+ | 7,351 | ~$7.35 |

> **1000 coins = $1 USD**

- **Red flag**: Earning $10+ in days 0-3 with no/low in-app purchases is **highly suspicious**
- **Strong red flag**: Earning $20-$30+ in days 0-3 with no/low spending

**BigQuery**: `user_task_days_from_start` and `coins` on `core.user_tasks`, joined with `total_user_purchases` from `core.users`

### 4. Skipped Tasks
- Tasks are "skipped" when they don't meet minimum completion time criteria
- Skip reasons and their risk level:
  - `skip_crediting_reason = min_complete_time` → **High risk**
  - `skip_crediting_reason = missing_required_task` → Risky (especially with multiple skips)
  - `skip_crediting_reason = wrong_geo_complete` → Risky (especially with multiple skips)
- **Multiple skips for a given user = strong signal**

### 5. Risky Cashout Methods
- **PayPal**: Considered safer (sent to confirmed email = verified identity)
- **Stake / Crypto**: Riskier — users can generate many untraceable addresses
- **Not fraud by itself** (many good users use crypto), but an **amplifying indicator**

**BigQuery**: `type` on `freecash.withdrawals`

#### Shared withdrawal addresses with banned accounts
- If an account shares a withdrawal address with a banned account (`freecash.banned`) → **very high risk**
- Especially when the ban was triggered by a mod (`reviewer_id <> 58`) or with reason: *"Your account has been banned due to a violation of our Terms of Service"*

### 6. Duplicate Accounts
- Checked in `freecash.duplicates` (copied from `freeskins.duplicates`)
- Duplicate rule strength varies:

| Rule | Strength | Notes |
|------|----------|-------|
| `userip` only | Weak | IPs can be shared between people |
| `referrer` only | Weak | Only means one referred the other |
| IP + another rule | Medium | Combination makes it stronger |
| Multiple strong rules | Strong | High probability same person |

- Users with duplicates linked to **banned accounts** → **highly risky**
- Users with **many duplicates** → riskier than average

> **Important**: Duplicates on `userip` from **2026-02-04 to 2026-02-19** are unreliable and should be **ignored**.

### 7. Risky Geographies & Location Spoofing
- Many fraudsters from developing world (especially **Bangladesh**)
- Often spoof location to appear in USA/Europe
- **System flag**: `wrong_device_timezone_v3` in `freecash.flags` — identifies accounts with device timezone in developing world but appearing in developed world

#### VPN/Proxy indicators
- **Connection type "corporate"**: Query `connection_type` on `freecash.userip` joined with `freecash.ipdata`
- **System flag**: `platform_ip` in `freecash.flags`
- **IP country jumping**: User appears in different `country_code` (from `ipdata`) in short time periods
- **Known proxy ranges**: IP range `174.211.%` is known for open proxies
- **IPv4 B-class analysis**: New IPv4 B-class (first two blocks, e.g., `176.0.%`) never seen before for the account

#### VPN User Categories
- **One-time VPN**: Sporadic usage, no pattern — lower risk, may warrant warning + ID check
- **Multi-time VPN**: Consistent pattern of VPN logins — high risk, usually indicates geo-spoofing for better offers
- **Proxy user**: Appears to use local ISPs but logins from 2+ countries same day — high risk, deliberate location spoofing

#### High-Level User Exception
Users with **level 500+ AND $200+ IAP** who are multi-time VPN users get additional consideration before final ban. See [VPN Handling](vpn-handling.md) for the full decision tree.

> **Full VPN/proxy handling process**: See [VPN Handling](vpn-handling.md) for detection methods, user categories, and the complete decision tree for one-time vs multi-time vs proxy users.

### 8. Suspicious IP Patterns (Account Takeover)
- Fraudsters use proxies/VPNs to match the account's usual location
- **New IPv4 B-class**: If account historically used `73.12.%`, `73.15.%`, `73.24.%` but suddenly appears from `176.0.%` → suspicious
- IPs first seen only 1-2 days before withdrawal may still be suspicious ("peek" behavior)

**BigQuery**: `freecash.userip` (`gainid` = user_id)

### 9. Suspicious Device Fingerprints (Account Takeover)
- Fraudsters introduce new devices to hacked accounts
- Suspicious device characteristics:
  - New resolution never seen in the account
  - PC-like resolution (e.g., 900x1600) vs phone-like (852x393)
  - Different timezone from account history (e.g., "America/Halifax" → "America/Toronto")
  - New fingerprint profile (platform + browser + timezone + resolution)
- Devices may appear 1-2 days before withdrawal ("peek")

**BigQuery**: `freecash.fingerprints` (`gainid` = user_id)

### 10. Verification Status
- Users sent for verification + approval status in `freecash.id_verifications` and `freecash.kyc_verifications`
- **Users who pass verification are considered less risky**
- Fraudsters bypass verification via:
  - Using their own real identity (burns it for future use)
  - Third-party (friend/family) — sometimes visible in Veriff video
  - Identity farms (people paid to pass verifications)
  - Photo of person + ID (usually caught by provider)
  - Media injection (usually caught)

---

## Action Hierarchy & Downgrade Rules

When the fraud team makes a decision, the recommended action follows a strict hierarchy from most severe to least severe:

```
ban → freeze → flag_for_review → no_action
```

| Action | Meaning | Reversibility |
|--------|---------|---------------|
| `ban` | Permanent account ban — user loses access | Reversible via unban appeal process |
| `freeze` | Temporary account restriction — pending investigation or ID verification | Lifted once resolved |
| `flag_for_review` | No automated action — case sent to human fraud team for manual review | Human decides next step |
| `no_action` | User appears legitimate — no restrictions applied | N/A |

### Downgrade Rules (Head of Fraud)

The Head of Fraud is the only agent who can modify the recommended action, and **can only move DOWN the hierarchy** (less severe), never up:

| Senior Recommends | Head Can Change To | When |
|-------------------|-------------------|------|
| `ban` | `freeze`, `flag_for_review`, or `no_action` | Evidence is weaker than claimed, mitigating factors exist, or false positive risk |
| `freeze` | `flag_for_review` or `no_action` | Signals don't justify account restriction |

The Head **cannot upgrade** — if the Senior said `flag_for_review`, the Head cannot change it to `ban` or `freeze`. This protects legitimate users from over-enforcement.

### When Each Action Is Appropriate

| Action | Use When |
|--------|----------|
| `ban` | Multiple strong signals confirmed, no mitigating factors (e.g., shared withdrawal address with banned account + impossible completion speeds + bogus email) |
| `freeze` | Strong signals but user has mitigating factors: verified, has in-app purchases, first offense. Or: one-time VPN user needing ID check |
| `flag_for_review` | Medium-strength signals, confidence below 80%, could have legitimate explanations, or Senior isn't sure |
| `no_action` | No fraud indicators found, or evidence is clearly insufficient |

---

## Signal Strength Summary

### Weak Indicators
Common among legitimate users.
- Duplicate on IP only
- Crypto/Stake withdrawal

### Medium Indicators
Suspicious but still common.
- Multiple duplicate accounts on IP + another rule
- Risky country
- VPN usage

### Strong Indicators
Rare in legitimate users.
- Multiple skipped offers
- Bogus/spam email
- Strong duplicate with banned account
- Shared withdrawal address with banned user
- Impossible completion speeds (high earnings in days 0-3 with no spending)

---

## BigQuery Tables Reference

| Table | Key Columns | Used For |
|-------|------------|----------|
| `core.users` | `user_id`, `user_xp`, `signup_date`, `user_email`, `total_user_purchases` | Account age, XP, email, spending |
| `core.user_tasks` | `user_id`, `user_task_days_from_start`, `coins`, `offer_type`, `offer_id`, `skipped`, `skip_crediting_reason`, `completion_date` | Earning speed, skipped tasks |
| `freecash.withdrawals` | `gainid`, `type`, `address`, `amount`, `approval_status`, `created_at` | Withdrawal patterns |
| `freecash.banned` | `gainid` | Ban status |
| `freecash.duplicates` | — | Duplicate account detection |
| `freecash.userip` | `gainid`, `ip`, `firstseen`, `lastseen` | IP history |
| `freecash.ipdata` | `ip`, `country_code`, `connection_type` | IP metadata |
| `freecash.fingerprints` | `gainid`, `resolution`, `timezone`, `platform`, `browser`, `visitorid`, `firstseen`, `lastseen` | Device fingerprints |
| `freecash.flags` | — | System flags (`wrong_device_timezone_v3`, `platform_ip`) |
| `freecash.id_verifications` | — | ID verification status |
| `freecash.kyc_verifications` | — | KYC verification status |
| `freecash.offerip` | — | Offer-level IP data |
