# demo-web-shop-register-module-testing
# Demo Web Shop – Register Module: Manual Testing Documentation

A complete set of manual QA deliverables for the **Register (new user sign-up) module** of the [Demo Web Shop](https://demowebshop.tricentis.com/register) application: test plan, test scenarios, test cases with execution results, requirement traceability matrix (RTM) and defect reports.

## 📁 Repository Structure

```
demo-web-shop-register-module-testing/
├── README.md
├── 01-test-plan/
│   └── TestPlan_Register_Module.docx
├── 02-test-scenarios/
│   └── TestScenarios_Register_Module.docx
├── 03-test-cases/
│   └── TestCases_Register_Module.xlsx
├── 04-traceability-matrix/
│   └── RTM_Register_Module.xlsx
└── 05-defect-reports/
    └── Defects_Logged_for_Register_Module.docx
```

| Document | What it contains |
|---|---|
| [Test Plan](01-test-plan/TestPlan_Register_Module.docx) | Plan ID `TPREG001`: scope, test approach, test types, environments, deliverables, schedule and approvals |
| [Test Scenarios](02-test-scenarios/TestScenarios_Register_Module.docx) | 36 high-level scenarios grouped into 8 areas (functional, usability, performance, security, compatibility, UI, API, database) |
| [Test Cases](03-test-cases/TestCases_Register_Module.xlsx) | 38 detailed test cases (TC001–TC039, TC026 not used) with preconditions, steps, test data, expected/actual results and status |
| [Requirement Traceability Matrix](04-traceability-matrix/RTM_Register_Module.xlsx) | Maps 12 requirements (Req001–Req012) to all 38 test cases |
| [Defect Reports](05-defect-reports/Defects_Logged_for_Register_Module.docx) | 2 defects (D001, D002) with steps to reproduce, severity, priority and environment |

---

## 🎯 Scope

**In scope:** functional, performance, security, compatibility, UI, API and database testing of the Register page.

**Out of scope:** payment gateway, shopping cart and other modules unrelated to registration.

### Test types planned
Smoke · Functional · Regression · Integration · Compatibility · Security · Performance (load and stress) · UI · API · Database

### Test environment
| Item | Details |
|---|---|
| Environments | QA (functional/UI), Performance (load/stress), UAT (final validation) |
| Browsers | Chrome, Edge, Firefox |
| Devices | Desktop, Mobile, Tablet |
| Operating systems | Windows 10, Android, iOS |
| Defect-run environment | Windows 10, Chrome v123, laptop, stable broadband |

### Schedule (from the test plan)
Test case preparation 1 week · Execution 1 week · Defect fix and retest 3–5 days · Final report and approval 2 days · **Total ≈ 2–3 weeks**

---

## 🧪 Test Case Coverage

| Area | Test Case IDs | Count |
|---|---|---|
| Functional and field validation | TC001 – TC010 | 10 |
| Usability and UI | TC011 – TC013, TC029, TC030 | 5 |
| Performance (load time, response time, load, stress) | TC014 – TC017 | 4 |
| Security (SQL injection, XSS, password encryption, HTTPS, error exposure) | TC018 – TC022 | 5 |
| Compatibility (browsers, mobile, tablet) | TC023 – TC025, TC027, TC028 | 5 |
| API (200, 400 and 409 responses, special characters) | TC031 – TC034 | 4 |
| Database (record creation, nulls, duplicates, encryption, rollback) | TC035 – TC039 | 5 |
| **Total** | | **38** |

**Priority split:** P1 – 31 · P2 – 6 · P3 – 1

---

## 📊 Execution Summary

| Total | Passed | Failed | Pass rate |
|:---:|:---:|:---:|:---:|
| 38 | 36 | 2 | 94.7% |

### Failed test cases
| TC ID | Test case | Result |
|---|---|---|
| TC008 | Verify registration with duplicate email | Expected message "Email already exists" is not displayed |
| TC015 | Verify registration response time | Registration takes more than 2 seconds |

---

## 🐞 Defects Logged

| ID | Summary | Severity | Priority | Linked test case |
|---|---|---|---|---|
| D001 | Duplicate email registration: no "Email already exists" error shown, and the details are saved | S2 (Major) | P1 | TC008 |
| D002 | Registration response time exceeds the 2-second requirement | S3 (Moderate) | P1 | TC015 |

Both defects were found on version **v1.0.0** in the **Register** module. Full steps to reproduce, expected and actual results are in the [defect report](05-defect-reports/Defects_Logged_for_Register_Module.docx).

---

## 🔗 Requirements Traceability

| Req ID | Requirement | Type | Test cases |
|---|---|---|---|
| Req001 | Valid registration | Functional | TC001, TC031 |
| Req002 | Field validation | Validation | TC002 – TC007, TC032 |
| Req003 | Duplicate email handling | Validation | TC008, TC033, TC037 |
| Req004 | Redirection after registration | Functional | TC009, TC010 |
| Req005 | UI/UX – usability and UI consistency | Usability | TC011 – TC013, TC029, TC030 |
| Req006 | Performance – load and response time | Performance | TC014 – TC017 |
| Req007 | Security – SQL injection and XSS | Security | TC018, TC019 |
| Req008 | Data integrity – DB validation | Data Integrity | TC020, TC035 – TC039 |
| Req009 | Cross-browser compatibility | Compatibility | TC023 – TC025 |
| Req010 | Mobile and tablet responsiveness | Compatibility | TC027, TC028 |
| Req011 | API – request and response handling | API | TC031 – TC034 |
| Req012 | Security – HTTPS and error handling | Security | TC021, TC022 |

All 38 test cases are mapped to at least one requirement.

---

## 🚀 How to Use This Repository

1. Start with the **Test Plan** to understand scope and approach.
2. Read the **Test Scenarios** for the high-level conditions being validated.
3. Open the **Test Cases** sheet for step-by-step execution details and results.
4. Use the **RTM** to confirm every requirement has test coverage.
5. Review the **Defect Reports** for issues found during execution.

---

## 👤 Author

**Narasimha Meda** – QA Engineer (Manual and Automation)
