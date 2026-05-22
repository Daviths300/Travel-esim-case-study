# 🔎 Root Cause Analysis — Travel eSIM Incident

**Incident:** Customer purchased roaming bundle on eSIM number instead of primary number  
**Ticket:** #CC-8821  
**Bug:** BUG-4471  
**Date of Incident:** [Date]  
**RCA Conducted By:** QA Team  

---

## 1. Problem Statement

A customer opened the Telecom mobile app intending to purchase a roaming bundle for their primary number before international travel. After accidentally entering the Travel eSIM activation flow, a new number was silently assigned. The customer then navigated to the roaming bundle screen and completed a purchase — which was applied to the new eSIM number, not their primary number. The customer traveled with no roaming on their primary number.

---

## 2. Timeline

| Time | Event |
|---|---|
| T+0 | Customer opens app, navigates to Travel eSIM section accidentally |
| T+2 min | eSIM activation flow begins, new number assigned |
| T+3 min | Customer exits eSIM flow, navigates to Roaming Bundles |
| T+4 min | Customer purchases roaming bundle — applied to eSIM number |
| T+1 day | Customer travels abroad, discovers no roaming on primary number |
| T+1 day | Customer contacts support — ticket #CC-8821 opened |
| T+2 days | Engineering escalated — BUG-4471 created |

---

## 3. Five Whys Analysis

| # | Why | Answer |
|---|---|---|
| 1 | Why did the customer buy roaming on the wrong number? | The active number context in the app switched to the eSIM number after activation, without the customer realizing it |
| 2 | Why did the context switch without the customer realizing? | There was no persistent, visible indicator on the purchase screen showing which number was active |
| 3 | Why was there no such indicator? | The requirement was never written — the UX spec assumed users always know which number they are acting on |
| 4 | Why was the requirement never written? | The analysis phase did not model accidental or confused-user scenarios for the new eSIM feature |
| 5 | Why wasn't that modeled? | There was no structured user journey risk analysis or cross-feature impact review conducted before development began |

### ✅ Root Cause
> **Missing user journey risk analysis and cross-feature impact review during the planning and analysis phase.**

---

## 4. Fishbone Diagram (Cause & Effect)

```
                      WRONG NUMBER BUNDLE PURCHASE
                                  |
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
       PROCESS                  PRODUCT                TESTING
          │                       │                       │
    No risk analysis         No number context       No negative
    in planning phase        shown in UI             scenarios written
          │                       │                       │
    No cross-feature         No confirmation         No E2E journey
    impact review            gate before number      test across flows
                             assignment
          │                       │                       │
    New feature treated      Bundle purchasable      QA scope was
    in isolation             on inactive number      feature-level only
                                   │                       │
                             eSIM context           No regression on
                             not reset on exit      roaming flow
```

---

## 5. Direct Cause

The app **transferred the active number context** to the newly created eSIM number during activation. The roaming bundle purchase screen **inherited that context silently** — no warning, no confirmation, no visible indicator to the user.

---

## 6. Contributing Causes

### Product / UX
- No persistent "Purchasing for: [number]" label on any purchase screen
- No heavyweight confirmation modal with explicit warning before number assignment
- No guard or validation preventing bundle purchase on a number with no registered device
- eSIM context not reset to primary on flow exit or cancellation

### Process
- No user story written for accidental activation scenarios
- No cross-feature impact analysis when Travel eSIM was introduced
- New feature treated in complete isolation from adjacent existing flows
- Risk register not used during planning phase

### Testing
- Test cases written only for the happy path
- No exploratory testing charter for confused-user scenarios
- No end-to-end regression on roaming bundle flow after eSIM feature added
- Exit criteria for the feature did not require negative path coverage

---

## 7. Corrective Actions

### Immediate (Hotfix)
| Action | Owner | Target |
|---|---|---|
| Add persistent active number label to purchase screen | Frontend Dev | Sprint N |
| Add confirmation modal before number assignment | Frontend Dev | Sprint N |
| Block bundle purchase on numbers with no active device | Backend Dev | Sprint N |
| Reset active context to primary on eSIM flow exit | Frontend Dev | Sprint N |

### Short-Term
| Action | Owner | Target |
|---|---|---|
| Write and execute missing negative test cases (TC-04 to TC-10) | QA | Sprint N |
| Execute full regression on roaming bundle flow | QA | Sprint N |
| Replay exact customer scenario (BUG-4471) to verify fix | QA | Sprint N+1 |

### Systemic / Process
| Action | Owner | Target |
|---|---|---|
| Make user journey risk analysis a mandatory planning artifact for new features | Product + QA Lead | Process update |
| Require cross-feature impact review before new product is added to app | Product + Engineering | Process update |
| Add "negative scenario coverage" to feature exit criteria template | QA Lead | Process update |
| Add exploratory testing charter to regression checklist for all new features | QA Lead | Process update |

---

## 8. Lessons Learned

> **Functionality passing ≠ product working correctly for real users.**

1. A bug can exist in the **gap between two features** — where neither feature is individually broken, but their interaction is.
2. **Accidental user paths** are as real as intended ones. A confused user is a normal user.
3. **New features always need cross-feature impact review** — especially when they share state (like "active number context") with existing features.
4. **The QA engineer's job during planning** is to ask: *"What happens if a user ends up in this flow by accident?"* — that question was never asked.

---

## 9. Customer Resolution

| Step | Action |
|---|---|
| 1 | Identify affected customer from ticket #CC-8821 |
| 2 | Verify via system logs that bundle was purchased on eSIM number |
| 3 | Process full refund for incorrectly purchased bundle |
| 4 | Apply equivalent bundle to primary number as goodwill gesture |
| 5 | Flag account in CRM so next agent sees full context |
| 6 | Close ticket with written explanation and apology |
| 7 | Monitor for similar complaints in the next 30 days |
