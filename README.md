# 📋 QA Test Documentation — Sauce Demo & Restful-Booker

![Manual QA](https://img.shields.io/badge/Manual_QA-test_design-8A2BE2)
![Docs](https://img.shields.io/badge/docs-Markdown-000000?logo=markdown)
![Bugs](https://img.shields.io/badge/bugs_reported-6-red)

A full set of manual testing artefacts for two public demo products:

- **[Sauce Demo](https://www.saucedemo.com)**, an e-commerce web app (login → catalog → cart → checkout)
- **[Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html)**, a hotel-booking REST API

The automated part lives in **[qa-ui-automation](https://github.com/JettFire/qa-ui-automation)** and **[qa-api-automation](https://github.com/JettFire/qa-api-automation)**. This repo shows the *thinking before the code*: what to test, why, and how defects are reported.

## 📂 Contents

| Artefact | Description |
|---|---|
| 📄 [Test Plan](test-plan/test-plan-saucedemo.md) | scope, approach, test levels & types, environments, entry/exit criteria, risks |
| ✅ [Checklist: Login](checklists/login.md) | quick checks for the login form, incl. security and UX |
| ✅ [Checklist: Cart & Checkout](checklists/cart-checkout.md) | cart behaviour, checkout form, order totals |
| 🧪 [Test Cases: Sauce Demo](test-cases/saucedemo-test-cases.md) | 20 detailed test cases with steps, data and expected results |
| 🧪 [Test Cases: Booking API](test-cases/booking-api-test-cases.md) | API test cases: status codes, contract, auth, negative cases |
| 🐞 [Bug Reports](bug-reports/README.md) | 6 bug reports with severity / priority, steps, expected vs actual, evidence |

## 🧠 Test design techniques used

- **Equivalence partitioning & boundary values**: form fields, IDs, prices
- **Decision tables**: login outcomes by user type and credentials
- **State transitions**: cart → checkout step 1 → step 2 → complete
- **Error guessing**: empty / whitespace / very long input, direct URL access, reload, back button
- **Positive / negative / security** checks for the API (no token, invalid token)

## 🗂 Severity & priority scale

| Severity | Meaning |
|---|---|
| **Critical** | blocks a core flow (cannot log in / pay), no workaround |
| **Major** | core feature works incorrectly, workaround is hard |
| **Minor** | non-core feature broken or core one with easy workaround |
| **Trivial** | cosmetic: text, alignment, colour |
