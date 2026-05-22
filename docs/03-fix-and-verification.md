# 🛠️ Fix & Verification

---

## 1. Fixes Applied (by Development Team)

| Fix ID | Description | Layer | Status |
|---|---|---|---|
| FIX-01 | Add persistent `"Purchasing for: [number]"` label on all bundle purchase screens | Frontend | ☐ Done |
| FIX-02 | Add confirmation modal before eSIM number assignment with explicit warning text | Frontend | ☐ Done |
| FIX-03 | Backend validation: block bundle purchase if number has no registered active device | Backend | ☐ Done |
| FIX-04 | Reset active number context to primary after eSIM activation completes or is cancelled | Frontend | ☐ Done |
| FIX-05 | Add number switcher on purchase screen when customer has multiple numbers | Frontend | ☐ Done |

---

## 2. QA Verification Checklist

> All items below must pass before the fix is approved for production release.

### Core Fix Verification

```
[ ] TC-04  Accidental eSIM entry no longer affects roaming bundle context
[ ] TC-05  Bundle purchase blocked on inactive/uninstalled eSIM number
[ ] TC-06  Confirmation modal appears before number assignment
[ ] TC-07  Active number label visible on purchase screen
[ ] TC-08  Cancel at any step leaves no side effects (no number, no charge)
[ ] TC-09  App defaults to primary number when multiple numbers exist
```

### Regression Verification

```
[ ] TC-15  Roaming bundle purchase on primary number still works after fix
[ ] TC-16  Primary number correctly identified as default active number
[ ] TC-17  Purchase history shows correct number for each transaction
```

### Original Incident Verification

```
[ ] BUG-4471  Exact customer scenario replayed step by step — no longer reproducible
[ ] BUG-4471  Bundle purchase now shows active number label clearly
[ ] BUG-4471  System blocks or warns before bundle on eSIM number with no device
```

---

## 3. Smoke Test After Production Deploy

| Check | Expected |
|---|---|
| Open app → go to Roaming Bundles | Active number label visible |
| Open app → Travel eSIM → Cancel → Roaming Bundles | Primary number shown |
| Purchase roaming bundle | Confirmation receipt shows correct number |
| Check purchase history | Number column populated correctly |

---

## 4. Customer Resolution Steps

```
1. [ ] Identify all affected customers via support tickets and purchase logs
2. [ ] Verify each case: bundle purchased on eSIM number, not primary
3. [ ] Process refund for each affected purchase
4. [ ] Apply equivalent bundle to correct (primary) number
5. [ ] Flag accounts in CRM with note: "Affected by BUG-4471 — resolved [date]"
6. [ ] Send written apology and explanation to each affected customer
7. [ ] Monitor support queue for 30 days post-fix for similar reports
```

---

## 5. Sign-Off

| Role | Name | Sign-Off Date |
|---|---|---|
| QA Engineer | | |
| Dev Lead | | |
| Product Owner | | |
| Release Manager | | |
