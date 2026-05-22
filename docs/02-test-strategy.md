# 🧪 Test Strategy — Travel eSIM Feature

---

## 1. Scope

### In Scope
- Travel eSIM activation flow (end-to-end)
- Roaming bundle purchase flow (full regression)
- Cross-feature interaction between eSIM activation and bundle purchase
- Active number context display across all purchase screens
- Cancellation and error path behavior
- Multi-number customer scenarios

### Out of Scope
- eSIM hardware/device compatibility testing
- Network carrier provisioning (handled by separate team)
- Payment gateway internals

---

## 2. Test Types Required

| Test Type | Purpose | Priority |
|---|---|---|
| Functional Testing | Verify each feature works as specified | High |
| Negative / Error Path Testing | Verify system handles accidental and incorrect user actions | High |
| End-to-End Journey Testing | Verify full user journey across combined flows | High |
| Regression Testing | Verify existing roaming bundle flow not broken | High |
| Boundary / Edge Case Testing | Verify system handles limits and unusual states | Medium |
| Usability / UX Review | Verify a non-tech-savvy user can distinguish flows | Medium |
| Exploratory Testing | Unscripted testing with confused-user mindset | Medium |

---

## 3. Test Environments

| Environment | Purpose |
|---|---|
| Staging | Primary test execution |
| Production (smoke only) | Post-deploy verification |

---

## 4. Entry & Exit Criteria

### Entry Criteria
- All User Stories have Acceptance Criteria documented
- Feature deployed to Staging environment
- Test cases reviewed and approved

### Exit Criteria
- All High priority test cases executed
- Zero open Critical or High severity bugs
- Regression suite passed
- Original incident scenario (BUG-4471) verified as fixed
- All negative path scenarios pass

---

## 5. Risk-Based Testing Priority

```
PRIORITY 1 — MUST TEST
├── Active number context visible on purchase screen
├── Confirmation modal before number assignment
├── Bundle blocked on inactive eSIM number
├── Accidental eSIM entry does not affect roaming context
└── Regression: roaming bundle on primary number still works

PRIORITY 2 — SHOULD TEST
├── Cancellation at each step of eSIM flow
├── Multi-number customer can distinguish numbers
├── Purchase history correctly tagged per number
└── Number context resets to primary after eSIM exit

PRIORITY 3 — NICE TO HAVE
├── Network drop during activation
├── Session timeout during purchase
└── Accessibility of confirmation modal
```

---

## 6. Exploratory Testing Charter

> **Charter:** Explore the Travel eSIM activation and roaming bundle purchase flows as a confused, non-tech-savvy user who does not understand the difference between an eSIM number and their primary number.

**Goal:** Find scenarios where the app silently changes state without user awareness.

**Time Box:** 2 hours

**Areas to focus on:**
- What happens if I tap "Travel eSIM" by accident and then go back?
- What number does the purchase screen show after I enter and exit the eSIM flow?
- Can I buy a roaming bundle on a number I just created without ever using it?
- Is there any screen that clearly tells me which number I am "on" right now?
