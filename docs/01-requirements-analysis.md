# 📋 Requirements & Analysis

## Feature: Travel eSIM — In-App Activation & Bundle Purchase

---

## 1. User Stories

| ID | User Story |
|---|---|
| US-01 | As a customer, I want to activate a Travel eSIM so I can use a separate number abroad |
| US-02 | As a customer, I want to always see which number I am currently acting on inside the app |
| US-03 | As a customer, I want a clear confirmation before a new number is assigned to me |
| US-04 | As a customer, I want to be prevented from buying a bundle on a number that has no active device |
| US-05 | As a customer, I want to cancel the eSIM activation at any point without side effects |

---

## 2. Acceptance Criteria

### US-02 — Active Number Context Display

- A persistent label must be visible on every purchase-related screen showing: `"Purchasing for: +995 5XX XXX XXX"`
- Label must update immediately if the active number context changes
- Label must be visible without scrolling (above the fold)

### US-03 — Confirmation Before Number Assignment

- A modal dialog MUST appear before any new number is assigned
- Modal must display: the new number to be assigned, a warning that this is different from the primary number, an explicit "Confirm" button (not just dismissal)
- Modal must NOT auto-close or auto-confirm after a timer

### US-04 — Prevent Bundle on Inactive Number

- The system must check whether the target number has an active registered device before allowing bundle purchase
- If no active device is found: purchase must be blocked, a clear error message must be displayed, a support contact option must be offered

### US-05 — Clean Cancellation

- Cancelling at any step of the eSIM flow must: assign no number, apply no charge, return the user to their previous screen
- Active number context must revert to the primary number after cancellation

---

## 3. Risk Register

| Risk ID | Risk Description | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| RSK-01 | User confuses eSIM flow with roaming bundle flow | High | High | Clear UI separation + persistent number context label |
| RSK-02 | User buys bundle on wrong number | Medium | High | Active number indicator + confirmation gate on purchase |
| RSK-03 | User cannot reverse accidental eSIM activation | Medium | High | Clean cancellation flow + support escalation path |
| RSK-04 | Bundle purchased on inactive/unregistered number | Low | High | Backend validation before purchase API completes |
| RSK-05 | New feature regresses existing roaming bundle flow | Medium | High | Full regression suite on roaming flow after deploy |
| RSK-06 | Multi-number customer (primary + eSIM) cannot switch context | Low | Medium | Number switcher on purchase screen |

---

## 4. Cross-Feature Impact Analysis

> ⚠️ This section was **missing** from the original planning — it is included here as a corrective measure.

The Travel eSIM feature interacts with the following existing features:

| Existing Feature | Interaction Risk | Action Required |
|---|---|---|
| Roaming Bundle Purchase | Active number context shared between flows | Define context ownership rules |
| Account Overview | Must distinguish primary vs eSIM numbers clearly | UI update required |
| Purchase History | Must tag each transaction with the correct number | Backend schema check |
| Support / CRM | Agent must see which number the bundle was purchased on | CRM integration check |

---

## 5. Definition of Done

- [ ] All user stories have written Acceptance Criteria
- [ ] Risk Register reviewed and mitigations assigned
- [ ] Cross-feature impact analysis completed
- [ ] Accidental/confused user paths documented as negative scenarios
- [ ] UX spec includes active number context display requirement
- [ ] Confirmation modal requirement included in eSIM flow spec
