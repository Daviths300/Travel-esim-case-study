# 🐛 Bug Report — BUG-4471

---

## Summary

**Customer able to purchase roaming bundle on eSIM number without any warning, confirmation, or active number indicator — resulting in no roaming service on their primary number while traveling.**

---

## Bug Details

| Field | Value |
|---|---|
| **Bug ID** | BUG-4471 |
| **Title** | Roaming bundle silently purchased on eSIM number instead of primary number |
| **Severity** | Critical |
| **Priority** | High |
| **Status** | Open |
| **Feature** | Travel eSIM / Roaming Bundle Purchase |
| **Environment** | Production (also reproducible on Staging) |
| **Reported By** | Customer Support (escalated from ticket #CC-8821) |
| **Reported Date** | [Date] |
| **Assigned To** | [Dev Team] |

---

## Steps to Reproduce

1. Log in to the app with a primary number account
2. Navigate to the **Travel eSIM** section
3. Begin the activation flow — do NOT fully read or notice the confirmation step
4. A new eSIM number gets assigned
5. Navigate back to **Roaming Bundles**
6. Select a roaming bundle and complete the purchase
7. Observe the confirmation

**Result:** Bundle is purchased for the **eSIM number**, not the primary number.

---

## Expected Result

- The purchase screen must display which number the bundle will be purchased for: `"Purchasing for: +995 5XX XXX XXX"`
- A warning must appear if the active number is different from the primary number
- The system must block or warn before a bundle is applied to a number with no active registered device
- The user must be able to clearly identify and control which number they are buying for

---

## Actual Result

- No active number label is displayed on the purchase screen
- The app silently uses the eSIM number as the active context after eSIM activation
- The bundle is applied to the eSIM number without any warning
- The customer travels abroad and has no roaming — the bundle is on the wrong number
- Customer calls support, raising ticket #CC-8821

---

## Root Cause (Preliminary)

Two compounding issues:

1. **No active number context indicator** on the roaming bundle purchase screen. The screen does not show the user which number they are buying for.

2. **No validation** preventing bundle purchase on a number that has no active registered device or eSIM profile installed.

Additionally: the eSIM activation flow does not clearly reset the active number context to the primary number upon exit or cancellation.

---

## Impact

| Impact Type | Detail |
|---|---|
| **Customer** | Paid for roaming that didn't work on their primary number |
| **Financial** | Refund required + goodwill gesture |
| **Reputation** | Negative app store review / social media complaint possible |
| **Support Cost** | Agent time on ticket #CC-8821 + escalation |

---

## Attachments

- [ ] Screen recording of reproduction steps
- [ ] Customer complaint ticket #CC-8821
- [ ] App logs showing number context at time of purchase

---

## Linked Items

- Related Test Cases: TC-04, TC-05, TC-06, TC-07
- Related User Stories: US-02, US-03, US-04
- RCA Document: `rca/RCA-travel-esim-incident.md`
- Fix Document: `docs/03-fix-and-verification.md`
