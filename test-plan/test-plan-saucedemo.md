# Test Plan — Sauce Demo web shop

| | |
|---|---|
| **Product** | Sauce Demo — https://www.saucedemo.com |
| **Version under test** | production build as of the test date |
| **Author** | Oleksiy Didenko, QA Engineer |
| **Status** | Final |

## 1. Purpose
Verify that a customer can find products, manage the cart and complete a purchase, and that the application handles invalid input and different user types correctly.

## 2. Scope

**In scope**
- Authentication: login, logout, locked user, validation messages, access to protected pages
- Product catalog: list, product details, sorting (name A–Z / Z–A, price low–high / high–low)
- Cart: add / remove items, badge counter, persistence after reload
- Checkout: customer info form, order overview (subtotal, tax, total), order completion
- Special demo accounts: `problem_user`, `performance_glitch_user`, `error_user`, `visual_user`

**Out of scope**
- Real payment processing (the demo has no payment provider)
- Load and stress testing
- Backend / database checks (no access)

## 3. Test approach

| Level / type | How |
|---|---|
| Smoke | critical path after every deploy: login → add to cart → checkout |
| Functional | checklists + detailed test cases (manual) |
| Regression | automated UI suite in **qa-ui-automation**, runs daily in CI |
| Negative | invalid / empty input, locked user, direct URL access |
| UI / UX | layout, texts, error messages, images |
| Cross-browser | Chrome (primary), Firefox, Edge, latest versions |
| Responsive | 1920×1080, 1366×768, 390×844 (mobile) |

## 4. Environment
- Windows 11, macOS 14; Android 14 / iOS 17 for responsive checks
- Chrome / Firefox / Edge, latest stable
- Test accounts: `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user` (password `secret_sauce`)

## 5. Entry criteria
- Build deployed and reachable
- Smoke test passed
- Test accounts available

## 6. Exit criteria
- 100% of planned test cases executed
- No open **Critical** defects; **Major** defects have an agreed fix date
- ≥ 95% pass rate on the regression suite
- Test summary report shared with the team

## 7. Deliverables
Test plan, checklists, test cases, bug reports, test summary report, automated regression suite with CI report.

## 8. Risks and mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Demo site is down or changed | tests blocked | retry later, monitor via scheduled CI run |
| Test data shared between testers | flaky results | every test starts with a fresh session, cart reset |
| Not enough time for full regression | missed defects | prioritise smoke + high-risk areas (checkout, totals) |

## 9. Defect management
Bugs are logged in Jira with: summary, environment, steps to reproduce, expected / actual result, severity, priority, attachments (screenshot / video / HAR). Lifecycle: *New → Open → In Progress → Fixed → Retest → Closed / Reopened*.
