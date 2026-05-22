# 🔁 Regression Test Cases

> These test cases verify that the **existing roaming bundle flow** was not broken by the introduction of the Travel eSIM feature. All of these should have been executed before Travel eSIM shipped to production.

---

## TC-15 — Roaming Bundle Purchase on Primary Number Still Works

| Field | Detail |
|---|---|
| **ID** | TC-15 |
| **Title** | Existing roaming bundle purchase on primary number functions correctly after eSIM feature deployed |
| **Priority** | Critical |
| **Type** | Regression |
| **Preconditions** | Travel eSIM feature deployed. User has primary number only (no eSIM). |

**Steps:**
1. Log in as user with primary number
2. Navigate to Roaming Bundles
3. Select any available bundle
4. Complete purchase
5. Verify bundle activation status

**Expected Result:**
- Purchase flow behaves identically to pre-eSIM behavior
- Bundle is applied to primary number
- No new screens, modals, or UI elements disrupt the existing flow unexpectedly
- Bundle activates correctly

---

## TC-16 — App Correctly Identifies Primary Number After eSIM Feature Deployed

| Field | Detail |
|---|---|
| **ID** | TC-16 |
| **Title** | Primary number is correctly identified as default active number after deploy |
| **Priority** | High |
| **Type** | Regression |
| **Preconditions** | Travel eSIM feature deployed. Customer has primary number only. |

**Steps:**
1. Log in as existing customer
2. Navigate through: home screen, account overview, roaming bundle purchase
3. Check which number is shown as active on each screen

**Expected Result:**
- Primary number is shown as active on all screens
- No eSIM-related number is shown unless explicitly activated
- Number display format matches pre-deploy behavior

---

## TC-17 — Bundle Purchase History Shows Correct Number

| Field | Detail |
|---|---|
| **ID** | TC-17 |
| **Title** | Purchase history correctly distinguishes which number each bundle was purchased for |
| **Priority** | High |
| **Type** | Regression |
| **Preconditions** | At least one bundle has been purchased before and after eSIM feature deploy. |

**Steps:**
1. Log in as customer with purchase history
2. Navigate to Purchase History / Transaction History
3. Locate roaming bundle purchases
4. Verify each purchase record shows the number it was purchased for

**Expected Result:**
- Each purchase record clearly shows the number associated with it
- Pre-eSIM purchases show primary number
- Post-eSIM purchases show the correct number (primary or eSIM depending on intent)
- No purchase records show `null`, `undefined`, or a blank number field
