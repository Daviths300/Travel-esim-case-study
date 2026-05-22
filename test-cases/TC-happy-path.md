# ✅ Happy Path Test Cases

> These are the **positive scenarios** — what should work correctly when the user follows the intended flow.

---

## TC-01 — Successful eSIM Activation

| Field | Detail |
|---|---|
| **ID** | TC-01 |
| **Title** | Successful Travel eSIM Activation |
| **Priority** | High |
| **Type** | Functional |
| **Preconditions** | User is logged in. User has one active primary number. |

**Steps:**
1. Open app
2. Navigate to Travel eSIM section
3. Tap "Activate Travel eSIM"
4. Read and confirm the new number modal
5. Complete activation

**Expected Result:**
- New eSIM number is assigned
- Confirmation screen shown with new number clearly displayed
- Primary number remains unchanged
- App returns to home screen with primary number as active context

---

## TC-02 — Buy Roaming Bundle on Primary Number

| Field | Detail |
|---|---|
| **ID** | TC-02 |
| **Title** | Roaming bundle purchase on primary number |
| **Priority** | High |
| **Type** | Functional |
| **Preconditions** | User is logged in. No eSIM activated. |

**Steps:**
1. Open app
2. Navigate to Roaming Bundles
3. Observe the active number label on the purchase screen
4. Select a bundle
5. Confirm purchase

**Expected Result:**
- Purchase screen shows: `"Purchasing for: [primary number]"`
- Bundle is applied to primary number
- Confirmation receipt shows primary number

---

## TC-03 — Buy Roaming Bundle on eSIM Number (Intentional)

| Field | Detail |
|---|---|
| **ID** | TC-03 |
| **Title** | Intentional roaming bundle purchase on eSIM number |
| **Priority** | Medium |
| **Type** | Functional |
| **Preconditions** | User has an active Travel eSIM number with a registered device. |

**Steps:**
1. Open app
2. Navigate to Roaming Bundles
3. Switch active number to eSIM number using the number switcher
4. Observe active number label updates
5. Select a bundle and confirm purchase

**Expected Result:**
- Active number label shows the eSIM number
- Bundle is applied to the eSIM number
- Confirmation receipt shows eSIM number
- Primary number is unaffected
