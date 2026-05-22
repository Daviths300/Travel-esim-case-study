# ❌ Negative / Error Path Test Cases

> These are the **scenarios that were MISSING** from the original test plan. These cases directly represent the failure mode that reached production.

---

## TC-04 — Accidental eSIM Entry Does Not Affect Roaming Context

| Field | Detail |
|---|---|
| **ID** | TC-04 |
| **Title** | User enters eSIM flow accidentally then navigates to roaming bundle |
| **Priority** | Critical |
| **Type** | Negative / Cross-feature |
| **Preconditions** | User is logged in with one primary number. No eSIM activated. |

**Steps:**
1. Open app
2. Navigate to Travel eSIM section
3. Begin activation but do NOT complete it
4. Tap Back / Cancel
5. Navigate to Roaming Bundle purchase screen
6. Observe the active number shown on the purchase screen

**Expected Result:**
- Purchase screen shows the **primary number** — not an eSIM or partial number
- No number assignment has occurred due to the incomplete flow
- User can proceed with bundle purchase on primary number normally

**Actual Result (Before Fix):**
- ❌ App context may have shifted; purchase screen could reflect wrong number

---

## TC-05 — Bundle Purchase Blocked on Inactive eSIM Number

| Field | Detail |
|---|---|
| **ID** | TC-05 |
| **Title** | Purchase roaming bundle on newly created eSIM number with no active device |
| **Priority** | Critical |
| **Type** | Negative / Validation |
| **Preconditions** | eSIM number has been assigned but NOT installed on any device. |

**Steps:**
1. Activate eSIM — receive new number
2. Do NOT install eSIM on device
3. Navigate to Roaming Bundle purchase
4. Attempt to purchase a bundle with eSIM number as active context

**Expected Result:**
- System detects no active device on this number
- Purchase is **blocked**
- Warning displayed: `"No active device registered on this number. Please install your eSIM first."`
- Option to contact support is shown

**Actual Result (Before Fix):**
- ❌ Purchase completed silently on inactive eSIM number

---

## TC-06 — Confirmation Modal Appears Before Number Assignment

| Field | Detail |
|---|---|
| **ID** | TC-06 |
| **Title** | Verify confirmation modal is shown before new number is assigned |
| **Priority** | High |
| **Type** | Negative / UX Validation |
| **Preconditions** | User is in the eSIM activation flow. |

**Steps:**
1. Open app
2. Navigate to Travel eSIM
3. Tap Activate
4. Observe UI **before** tapping confirm

**Expected Result:**
- A modal dialog appears BEFORE any number is assigned
- Modal clearly states: `"A new number will be assigned to you: +XXX XXX XXX. This is different from your current number."`
- Two buttons visible: "Confirm" and "Cancel"
- No number is assigned until "Confirm" is tapped

**Actual Result (Before Fix):**
- ❌ Number could be assigned without explicit heavyweight confirmation

---

## TC-07 — Active Number Label Visible on Purchase Screen

| Field | Detail |
|---|---|
| **ID** | TC-07 |
| **Title** | Active number indicator present on roaming bundle purchase screen |
| **Priority** | High |
| **Type** | UI / UX Validation |
| **Preconditions** | User is logged in. |

**Steps:**
1. Open app
2. Navigate to Roaming Bundle purchase screen
3. Inspect the screen layout

**Expected Result:**
- A persistent label is visible **above the fold** showing: `"Purchasing for: +995 5XX XXX XXX"`
- Label is styled to be prominent (not small grey text)
- Label reflects the actual active number, not a placeholder

**Actual Result (Before Fix):**
- ❌ No active number label existed on the purchase screen

---

## TC-08 — Cancel eSIM Activation Midway Leaves No Side Effects

| Field | Detail |
|---|---|
| **ID** | TC-08 |
| **Title** | Cancel eSIM flow at step 2 of 3 — no number assigned, no charge |
| **Priority** | High |
| **Type** | Negative / Cancellation |
| **Preconditions** | User is in eSIM activation flow, has reached step 2. |

**Steps:**
1. Enter eSIM activation flow
2. Complete step 1 (enter details)
3. Reach step 2 (review)
4. Tap Cancel
5. Check active number context
6. Check account for new numbers
7. Check billing for any charges

**Expected Result:**
- No new number assigned to account
- Active context remains as primary number
- No charges applied
- User returned to the previous screen

---

## TC-09 — App Defaults to Primary Number When Multiple Numbers Exist

| Field | Detail |
|---|---|
| **ID** | TC-09 |
| **Title** | Customer with primary + eSIM number — purchase screen defaults to primary |
| **Priority** | High |
| **Type** | Negative / Default State |
| **Preconditions** | Customer has both a primary number and an active eSIM number. |

**Steps:**
1. Log in as a customer with primary + eSIM number
2. Navigate directly to Roaming Bundle purchase
3. Observe which number is shown as active

**Expected Result:**
- Purchase screen defaults to **primary number**
- eSIM number is available as an alternative option via number switcher
- User must explicitly choose to switch to eSIM number

---

## TC-10 — Bundle Purchase on Never-Used Number Shows Warning

| Field | Detail |
|---|---|
| **ID** | TC-10 |
| **Title** | Attempt roaming bundle purchase on number with zero usage history |
| **Priority** | Medium |
| **Type** | Negative / Edge Validation |
| **Preconditions** | eSIM number created, never had any activity or calls. |

**Steps:**
1. Create eSIM number
2. Do not use it — no calls, no data, no app activity
3. Attempt bundle purchase on that number

**Expected Result:**
- System displays a warning: `"This number has no usage history. Are you sure you want to purchase a roaming bundle for it?"`
- Purchase is not blocked but user must explicitly confirm
