# Banning & Unbanning Process

When and how to ban or unban Freecash.com users.

> Back to [Fraud Detection](fraud-detection.md)

---

## Action Hierarchy

The fraud team uses four action levels, from most to least severe:

```
ban → freeze → flag_for_review → no_action
```

- **ban** — Permanent account ban. User loses access. Reversible only via unban appeal.
- **freeze** — Temporary restriction. Account is locked pending investigation or ID verification. Lifted once resolved.
- **flag_for_review** — No automated action. Case goes to human fraud team for manual review.
- **no_action** — User appears legitimate. No restrictions.

The Head of Fraud reviews all ban/freeze recommendations and can **only downgrade** (move to a less severe action), never upgrade. See [Fraud Detection — Downgrade Rules](fraud-detection.md#action-hierarchy--downgrade-rules) for the full downgrade table.

---

## When to Recommend a Ban

A ban should be recommended when **multiple strong fraud signals** are present. No single signal (except extremely strong ones) should lead to a ban alone.

### Strong ban indicators (combination required)
- Multiple skipped offers (`min_complete_time`, `missing_required_task`, `wrong_geo_complete`)
- Bogus/spam email + other signals
- Strong duplicate with a banned account
- Shared withdrawal address with a banned user
- Impossible completion speeds (high earnings in days 0-3 with no spending)
- Location spoofing confirmed (`wrong_device_timezone_v3` flag) + other signals

### Ban with high confidence
- Shared withdrawal address with account banned by mod or for ToS violation
- Strong duplicate rules (not just IP) linking to banned account
- Clear evidence of scripting/modded apps (impossible offer completion times)

---

## Ban Sources

Bans are tracked in `freecash.banned`:
- `gainid` = user ID
- Ban triggered by mod (`reviewer_id <> 58`) = stronger signal
- Ban reason: *"Your account has been banned due to a violation of our Terms of Service"* = strong signal

---

## Unban Support Process

When users are banned, they can appeal by contacting support (Intercom). These tickets are routed to the **Fraud ID/Unban folder**.

> The Fraud ID/Unban folder also contains users in the ID verification process. Always identify which process the user is currently involved in before proceeding.

### Step-by-Step Flow

#### 1. Ban Determination
Read the user's **profile notes** to understand why they were banned. Common reasons:
- Duplicate profiles
- Failed ID checks
- VPN abuse
- High chargeback %
- Other ToS violations

> Staff should always leave proper readable ban notes. By cross-checking ban notes with profile data, you should be able to clearly understand why the user was banned.

#### 2. Was the Ban Correct?
Verify if the ban was justified or if an error occurred.

- **Ban was correct** → go to "Fraudulent Activity Check"
- **Ban was incorrect** → go to "Compliant User Profile Check"

Cross-reference with supporting guidelines:
- [VPN Handling](vpn-handling.md) — VPN user categories and decision tree
- High Chargeback % — check chargebacks (Q15)
- Duplicate accounts — check duplicates (Q7 when available)

#### 3. Compliant User Profile Check
Does the user's profile match Freecash user standards and comply with rules?

Check for:
- Offer exploits
- Duplicate accounts
- VPN/proxy usage
- Any other potential abuse

- **Compliant** → Unban the user immediately
- **Not compliant** → go to "Fraudulent Activity Check"

#### 4. Unban User
Unban (or unfreeze) the account. **Enter detailed notes** in the user profile explaining why the ban has been reversed. Reply to the user's ticket with the update.

#### 5. Fraudulent Activity Check
Has the user displayed any fraudulent activity?

Examples: multiple accounts, VPN use, unrealistic completion times with no IAP, etc.

- **Fraudulent activity found** → **Final Ban** (change status to final ban, add detailed notes explaining why)
- **No fraud found** → Request **ID verification** from the user, then re-evaluate

#### 6. ID Verification from Unban Flow
Users exhibiting questionable behavior (but not clear fraud) are sent to ID verification. A successful ID check helps establish the legitimacy of the user's profile data. See [ID/KYC Verification](id-kyc-verification.md) for details.

#### 7. Close the Ticket
Before closing, verify:
- Was the user properly banned/unbanned?
- Did they appear legitimate?
- Did they need an ID check?
- Does the user have any other questions or concerns?

### Summary Decision Tree

```
Ban Appeal Received
  │
  ├─ Read profile notes → determine ban reason
  │
  ├─ Ban correct?
  │   ├─ NO → Profile compliant?
  │   │         ├─ YES → Unban immediately + notes + reply
  │   │         └─ NO → Fraudulent activity check
  │   │
  │   └─ YES → Fraudulent activity check
  │              ├─ Fraud found → Final Ban + notes
  │              └─ No fraud → Request ID verification
  │                             ├─ Passes → Warn + unban
  │                             └─ Fails/fraud → Final Ban
  │
  └─ Close ticket
```

---

## Final Ban

Reserved for users who clearly display:
- Fraudulent activity
- Exploits and cheating
- Repeated ToS violations after warnings

**Always add detailed notes** explaining why the user has been final banned. Check for duplicate accounts from the same user — actions should be replicated across all accounts found.

---

## Related
- [Fraud Detection](fraud-detection.md) — Full list of fraud signals and their strength
- [Withdrawal Approval](withdrawal-approval.md) — Withdrawal-specific fraud checks
- [ID/KYC Verification](id-kyc-verification.md) — Verification requirements and Veriff edge cases
- [VPN Handling](vpn-handling.md) — VPN/proxy user categories and handling process
