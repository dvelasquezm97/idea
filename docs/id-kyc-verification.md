# ID/KYC Verification Process

When to request identity verification and how to evaluate verification status.

> Back to [Fraud Detection](fraud-detection.md)

---

## When to Request Verification

### At withdrawal time (Account Takeover scenario)
Request **new ID verification** when ALL THREE conditions occur:
1. New suspicious IP
2. New suspicious device
3. New withdrawal address (Stake/Crypto/ACH)

### General verification triggers
- Most users attempting a withdrawal are sent for verification (ID+selfie or selfie only)
- Verification status tracked in `freecash.id_verifications` and `freecash.kyc_verifications`

---

## Verification as a Trust Signal

**Users who pass verification are considered less risky.**

However, verification is not foolproof. Fraudsters bypass it via:

| Bypass Method | Detection Difficulty | Notes |
|--------------|---------------------|-------|
| Own real identity | Hard to detect | "Burns" the identity for future use |
| Third-party (friend/family) | Sometimes visible | Can be spotted in Veriff video |
| Identity farms | Hard to detect | People from developing world paid to pass verifications |
| Photo of person + ID | Usually caught | Verification provider detects most cases |
| Media injection | Usually caught | Provider catches most cases |

---

## Verification Status in Analysis

When evaluating a user's fraud risk:
- **Verified user** → reduces overall risk score (but doesn't eliminate it)
- **Unverified user** → neutral (many legitimate users haven't been asked yet)
- **Failed verification** → increases risk score
- **Pending verification** → hold withdrawal until resolved

---

## Veriff — ID Verification Provider

Freecash uses **Veriff** for ID verification. Verification links are valid for **30 days**.

### Verification Statuses
- **Requested** — Verification triggered, user hasn't started
- **Started** — User began but hasn't completed
- **Expired** — Link expired (30 days) or session timed out
- **Failed/Declined** — Verification rejected (fraud, unsupported ID, underage, etc.)
- **Completed/Approved** — User passed verification

---

## Miscellaneous Verification Cases

### 1. Underage Users (Under 16)

Freecash ToS requires users to be **16 or older**. Veriff automatically rejects underage users with reason "person is underage", which triggers an automatic ban.

**Handling:**
- Verify the account is banned due to failed verification
- Confirm in Veriff that the user is under 16 on their ID document
- Inform the user: ToS only allows users 16+, account remains banned until legal age
- Add note: "user is underage, to remain banned until of legal age"
- **Do NOT unban** — user can contact again when of legal age

### 2. Expired Verification Links

Users with old/expired verification links contact support for a new one.

**Handling:**
- Confirm the ID verification status is expired in the account
- Trigger a new verification link in the Ban/Unban panel with note "ID retrig"
- Inform the user that a new link was issued

### 3. Failed/Unsupported ID in Veriff

Users may have unsupported ID types or face technical issues during verification.

> Some users may claim false issues to avoid ID verification. If suspected, escalate the case. **Never reinstate a user marked for ID verification without some form of ID document.**

**Handling:**
- Check if account is banned/frozen and the verification status (Failed/Declined/Expired/Started/Requested)
- Search Veriff backoffice by userID for verification sessions
- **No session found**: Trigger new ID verification in Ban/Unban panel, or send active session link
- **Session found and manually acceptable** (e.g., unsupported but legit-looking ID + video selfie):
  1. Verify the ID photos and video selfie appear legitimate in Veriff
  2. Go to **Freecash.ai → Verification + Review** → select the category → enter username → Approve
  3. Ensure the account is unbanned/unfrozen after approval

> Manual approval is a last resort — only for cases where users claim to have no other valid ID type and the info looks legitimate (common with Japanese users who only have a driver's license).

### 4. Veriff Status Mismatch (Expired session, but "Started/Requested" in Freecash)

Rare system bug where Veriff shows "expired" but Freecash shows "Started" or "Requested".

**Handling:**
- Go to the ID verification session in Veriff → click on the session
- Confirm status mismatch between Veriff and Freecash
- Go to **Webhooks** tab in Veriff → click **Resend**
- Freecash status should now correctly update to "expired"
- Trigger a new ID verification in the Ban/Unban panel
- Inform the user to try again with the new link
- Escalate to management if issues persist

### 5. Potential Account Hack / Unauthorized Activity

Users reporting unauthorized withdrawals or activity they didn't perform.

**Handling:**
- Gather as much info as possible: transaction amount, dates, withdrawal method, etc.
- **Freeze the account immediately** as a safety measure
- Add note: "possible hacked account, escalated to management for review"
- Instruct user to change their passwords
- Escalate to management for investigation

---

## BigQuery Tables

| Table | Purpose |
|-------|---------|
| `freecash.id_verifications` | ID verification attempts and status |
| `freecash.kyc_verifications` | KYC verification attempts and status |

---

## Related
- [Fraud Detection](fraud-detection.md) — Full list of fraud signals
- [Withdrawal Approval](withdrawal-approval.md) — Decision rules that trigger verification
- [Banning & Unbanning](banning-unbanning.md) — When banning is more appropriate than verification
- [VPN Handling](vpn-handling.md) — VPN users may be sent for ID verification
