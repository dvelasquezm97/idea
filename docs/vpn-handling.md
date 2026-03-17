# VPN & Proxy User Handling

How to detect and handle users who use VPN or proxy connections on Freecash.com.

> **Purpose**: Ensure users complete offers from their real location. VPN/proxy abuse lets users access higher-paying offers from other regions, violating ToS.

## Related Documents
- [Fraud Detection](fraud-detection.md) — Fraud signals including VPN/proxy indicators (section 7)
- [Banning & Unbanning](banning-unbanning.md) — Ban/unban process (VPN users may enter unban flow)
- [ID/KYC Verification](id-kyc-verification.md) — ID verification triggered for some VPN users

---

## VPN User Categories

### One-Time VPN User
- **Characteristics**: Sporadic VPN login, no consistent pattern
- **Detection**: New or established user with occasional VPN login. A few "switching countries" or "wrong timezone" flags may be visible
- **Risk**: Low-medium — may be accidental or privacy-related

### Multiple-Time VPN User
- **Characteristics**: Consistent VPN logins showing a repetitive pattern
- **Detection**: Usually indicates fraud — pretending to be in another country for better offers. Check device info and flags for corroborating indicators
- **Risk**: High — likely deliberate geo-spoofing for offer abuse

### Proxy User
- **Characteristics**: Appears to connect via local ISPs, but logins from 2 different countries on the same day (impossible unless neighboring countries), or first login from a different country
- **Detection**: Usually lower-level users. Check device info and flags for indicators. Example: first login from Nigeria (NG), subsequent logins from UK via Cable/DSL — indicates user is in NG pretending to be in UK
- **Risk**: High — deliberate location spoofing

---

## How to Identify VPN/Proxy

### VPN Detection
Check the **IP tab** in user profile:
- **ISP**: Hosting/data center providers (M247, GTHost, etc.) instead of consumer ISPs
- **Type**: "Corporate" connection type on multiple IPs
- **Pattern**: All IPs from same state/region but different hosting providers

### Proxy Detection
Check **User IP tab** for:
- Logins from **2 different countries on the same day** (e.g., NG and GB)
- First login from a developing country, subsequent from developed country
- **Device info** usually confirms: device timezone/language doesn't match claimed location

### BigQuery Queries
- **Q16** (`freecash.userip`) — Full IP login history with firstseen/lastseen
- **Q17** (`userip` + `ipdata` join) — IP metadata: country, ISP, connection_type, VPN/proxy detection, fraud_score
- **Q14** (`freecash.fingerprints`) — Device timezone, resolution, platform (cross-reference with IP location)
- **Q6** (`freecash.flags`) — System flags: `platform_ip`, `wrong_device_timezone_v3`

---

## Handling Process

### Step 1: Identify VPN Usage Type

Review the IP and Device tabs carefully. Also read **previous notes** — if user was previously warned for VPN usage, they are a **repeat offender** (treat as multi-time).

- **One-time VPN user** → Step 2
- **Multi-time VPN user or Proxy user** → Step 3

### Step 2: One-Time VPN — ID Verified?

- **ID verified** (valid ID) → Freeze account + issue VPN warning
  - User accepts ToS → Reinstate account + note
  - User refuses ToS → Final Ban
- **Not ID verified** → Freeze account + trigger ID check
  - ID passes → Freeze + issue VPN warning (same as above)
  - ID fails due to fraud → Final Ban

> **Warning macro**: Use the "FRAUD - VPN warning to users" Intercom macro.

### Step 3: Multi-Time / Proxy — High Level User?

**High level user** = level 500+ AND $200+ in In-App Purchases (IAP). Some flexibility if lower level but higher IAP or vice versa. When in doubt, escalate for a second opinion.

- **High level user** → Check VPN frequency
  - **Only recent usage** → Treat as one-time (Step 2)
  - **Continuous usage** → Final Ban
- **Not high level** → Final Ban

### Action Downgrade for VPN Cases

The Head of Fraud reviews all ban/freeze actions and frequently **downgrades** VPN-related cases:

| Senior Recommends | Head Downgrades To | Scenario |
|-------------------|-------------------|----------|
| `ban` | `freeze` or `flag_for_review` | One-time VPN user — always downgrade |
| `ban` | `freeze` | Multi-time VPN, high-level user (level 500+, $200+ IAP), only recent usage |
| `ban` | `ban` (approved) | Multi-time VPN, low-level user, no mitigating factors |
| `freeze` | `flag_for_review` | Weak VPN signals, possible legitimate privacy use |

See [Fraud Detection — Downgrade Rules](fraud-detection.md#action-hierarchy--downgrade-rules) for the full hierarchy.

### Step 4: Final Ban

- Final ban the user with clear notes
- Inform in Intercom if open conversation exists
- **Check for duplicate accounts** — VPN abusers likely have duplicates as part of a fraud pattern. Replicate actions across all accounts found

### Step 5: Reinstate Account

Once a one-time VPN user confirms and understands ToS regarding VPN usage:
- Unban/unfreeze the account
- Add note: "user warned about VPN usage"

---

## Decision Tree

```
VPN/Proxy Detected
  │
  ├─ One-time VPN user?
  │   ├─ ID verified?
  │   │   ├─ YES → Freeze + VPN warning
  │   │   │         ├─ Accepts ToS → Reinstate + note
  │   │   │         └─ Refuses ToS → Final Ban
  │   │   └─ NO → Freeze + ID check
  │   │            ├─ Passes → Freeze + VPN warning (above)
  │   │            └─ Fails/fraud → Final Ban
  │   │
  │   └─ Multi-time VPN / Proxy user
  │       ├─ High level user? (lvl 500+ AND $200+ IAP)
  │       │   ├─ YES → Recent VPN only? → Treat as one-time
  │       │   │        Continuous? → Final Ban
  │       │   └─ NO → Final Ban
  │       │
  │       └─ Always check for duplicate accounts
  │          Replicate actions across all accounts
```

---

## Key Thresholds

| Parameter | Threshold | Notes |
|-----------|-----------|-------|
| High level user | Level 500+ AND $200+ IAP | Flexible — can be lower level with higher IAP or vice versa |
| Veriff link expiry | 30 days | Users with expired links need re-trigger |
| One-time vs multi-time | Pattern-based | Check both Offer IP and User IP tabs |
| Proxy detection | 2 countries same day | Impossible unless neighboring countries |

---

## Important Notes

- **Previous warnings matter**: If user was warned before for VPN → treat as multi-time offender
- **Duplicate accounts**: VPN abusers often have multiple accounts. Always check and replicate actions
- **Device info confirms location**: When IP suggests VPN/proxy, device timezone/language often reveals real location
- **Connection type "Corporate"** from hosting providers (M247, GTHost, etc.) is a strong VPN indicator
- **Known proxy range**: IP range `174.211.%` is known for open proxies
