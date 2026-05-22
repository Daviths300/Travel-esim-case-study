# 📱 Travel eSIM — QA Case Study

> A complete, real-world QA lifecycle case study based on a Telecom company's Travel eSIM feature launch that resulted in customer complaints due to an activation and number-context defect.

---

## 📋 Case Overview

| Field | Detail |
|---|---|
| **Product** | Travel eSIM — in-app activation & roaming bundle purchase |
| **Defect Type** | UX/Flow defect — number context mismatch |
| **Severity** | Critical |
| **Phase Missed** | Requirements Analysis & Test Planning |
| **Discovery** | Production — customer negative feedback |

### What Happened

A customer opened the Telecom app to buy a **roaming bundle for their primary number**. During the process, they accidentally triggered the **Travel eSIM activation flow**, received a **new number**, and purchased the roaming bundle on that new number — not their real one. They traveled abroad with no roaming service.

---

## 📁 Repository Structure

```
travel-esim-case-study/
│
├── README.md                        ← You are here
│
├── docs/
│   ├── 01-requirements-analysis.md  ← User stories, AC, risk register
│   ├── 02-test-strategy.md          ← Test plan, scope, types
│   └── 03-fix-and-verification.md   ← Dev fixes + QA verification checklist
│
├── test-cases/
│   ├── TC-happy-path.md             ← Positive scenario test cases
│   ├── TC-negative-paths.md         ← Negative / error path test cases
│   ├── TC-boundary-edge.md          ← Edge and boundary cases
│   └── TC-regression.md             ← Regression test cases for existing flows
│
├── bug-reports/
│   └── BUG-4471-wrong-number-bundle.md  ← Full bug report
│
└── rca/
    └── RCA-travel-esim-incident.md  ← Root Cause Analysis (5 Whys + Fishbone)
```

---

## 🔍 Key Findings

### Root Cause (Short Version)
> The app silently switched the active number context to the newly created eSIM number during activation. The roaming bundle purchase screen inherited that context with **no warning, no confirmation, and no visible indicator** to the user.

### What Was Missing in Planning

- No **accidental user path** scenarios modeled during analysis
- No **active number context** requirement defined in the UX spec
- No **cross-feature impact review** when Travel eSIM was introduced alongside the existing roaming bundle flow
- No **negative test cases** covering confused-user journeys
- No **end-to-end regression** on the roaming bundle flow after the new feature shipped

---

## 🧪 Test Coverage Summary

| Category | Count | Status Before Fix |
|---|---|---|
| Happy Path | 3 | ✅ Existed |
| Negative / Error Path | 7 | ❌ Missing |
| Boundary & Edge | 4 | ❌ Missing |
| Regression | 3 | ❌ Missing |

---

## 🛠️ Fix Summary

| Fix | Area |
|---|---|
| Persistent "Purchasing for: [number]" label on all purchase screens | Frontend |
| Confirmation modal before new number assignment | Frontend |
| Block bundle purchase on number with no active device | Backend |
| Reset active number context to primary after eSIM flow exits | Frontend |
| Number switcher on purchase screen for multi-number customers | Frontend |

---

## 📚 QA Concepts Demonstrated

- Requirements Analysis & Risk Register
- Acceptance Criteria writing
- Test Strategy planning
- Positive, Negative, Boundary & Regression test case design
- Bug reporting with reproduction steps and root cause
- Root Cause Analysis — 5 Whys & Fishbone
- Fix verification checklist
- Customer resolution process

---

## 👤 Author

**Davit Gvasalia** — QA Automation Engineer  
GitHub: [@Daviths300](https://github.com/Daviths300)

---

*This case study is based on a realistic Telecom product scenario used for QA portfolio and interview preparation purposes.*
