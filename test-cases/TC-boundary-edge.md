# 🔲 Boundary & Edge Case Test Cases

---

## TC-11 — Network Drop During eSIM Activation

| Field | Detail |
|---|---|
| **ID** | TC-11 |
| **Title** | Network connection lost during eSIM activation process |
| **Priority** | Medium |
| **Type** | Boundary / Resilience |
| **Preconditions** | User is in the eSIM activation flow. |

**Steps:**
1. Start eSIM activation
2. At the moment of number assignment, simulate network loss (airplane mode)
3. Observe app behavior

**Expected Result:**
- Graceful error message shown: `"Activation failed. Please try again."`
- No partial number assigned (all-or-nothing)
- No charge applied
- User can retry from the beginning

---

## TC-12 — Customer Has 3 Numbers (Primary + 2 eSIMs)

| Field | Detail |
|---|---|
| **ID** | TC-12 |
| **Title** | Purchase screen clearly identifies all numbers when 3 exist |
| **Priority** | Medium |
| **Type** | Boundary / Multi-number |
| **Preconditions** | Customer has 1 primary + 2 eSIM numbers. |

**Steps:**
1. Log in as customer with 3 numbers
2. Navigate to Roaming Bundle purchase
3. Inspect number switcher

**Expected Result:**
- All 3 numbers listed clearly with labels (e.g., "Primary", "Travel eSIM 1", "Travel eSIM 2")
- Default selection is Primary number
- Switching between numbers updates the active context label immediately

---

## TC-13 — eSIM Activated But Not Installed on Device

| Field | Detail |
|---|---|
| **ID** | TC-13 |
| **Title** | eSIM number exists in system but profile not installed on any physical device |
| **Priority** | High |
| **Type** | Boundary / State Validation |
| **Preconditions** | eSIM number assigned but eSIM profile download not completed. |

**Steps:**
1. Assign eSIM number (begin activation)
2. Do NOT download/install the eSIM profile
3. Navigate to Roaming Bundle and attempt purchase

**Expected Result:**
- System detects eSIM profile status = not installed
- Bundle purchase blocked
- Message: `"Please complete eSIM installation on your device before purchasing a bundle."`
- Link to eSIM installation guide provided

---

## TC-14 — Customer Realizes Wrong Number After Purchase — Refund Flow

| Field | Detail |
|---|---|
| **ID** | TC-14 |
| **Title** | Support agent can identify number mismatch and process refund |
| **Priority** | High |
| **Type** | Boundary / Support Flow |
| **Preconditions** | Bundle has been purchased on incorrect eSIM number. |

**Steps:**
1. Customer contacts support after purchasing bundle on wrong number
2. Agent opens customer account in CRM
3. Agent views bundle purchase history
4. Agent identifies the number the bundle was purchased on
5. Agent processes refund and applies bundle to correct number

**Expected Result:**
- CRM clearly shows which number each purchase was made on
- Refund process can be initiated from the purchase record
- Bundle can be re-applied to primary number by support
- Customer receives confirmation of correction
