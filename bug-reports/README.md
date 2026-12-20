# 🐞 Bug Reports

| ID | Summary | Severity | Priority | Status |
|---|---|---|---|---|
| [BUG-UI-01](#bug-ui-01) | All products show the same image for `problem_user` | Minor | Medium | Open |
| [BUG-UI-02](#bug-ui-02) | Sorting does not change product order for `problem_user` | Major | Medium | Open |
| [BUG-UI-03](#bug-ui-03) | Cannot type into Last Name on checkout for `problem_user` | Critical | High | Open |
| [BUG-UI-04](#bug-ui-04) | Checkout can be completed with an empty cart | Major | High | Open |
| [BUG-API-01](#bug-api-01) | `POST /auth` returns 200 for invalid credentials | Minor | Medium | Open |
| [BUG-API-02](#bug-api-02) | `POST /booking` returns 500 when a required field is missing | Major | High | Open |

---

## BUG-UI-01
**Summary:** All products show the same image for `problem_user`
**Environment:** Chrome 131, Windows 11, https://www.saucedemo.com
**Severity / Priority:** Minor / Medium

**Steps to reproduce**
1. Open https://www.saucedemo.com
2. Log in as `problem_user` / `secret_sauce`
3. Look at the product images in the catalog

**Expected:** each product shows its own image.
**Actual:** all 6 products show the same placeholder image (`sl-404.jpg`).
**Notes:** reproducible 100%, not reproducible for `standard_user`. Covered by `test_problem_user_sees_unique_product_images`.

---

## BUG-UI-02
**Summary:** Sorting does not change product order for `problem_user`
**Environment:** Chrome 131, Windows 11
**Severity / Priority:** Major / Medium

**Steps to reproduce**
1. Log in as `problem_user`
2. In the sort dropdown choose **Price (low to high)**

**Expected:** products are sorted by price ascending.
**Actual:** the order does not change; the dropdown stays on "Name (A to Z)".
**Notes:** same for all four sort options. Covered by `test_problem_user_can_sort_by_price`.

---

## BUG-UI-03
**Summary:** Cannot type into Last Name field on checkout for `problem_user`
**Environment:** Chrome 131, Windows 11
**Severity / Priority:** Critical / High (purchase is blocked)

**Steps to reproduce**
1. Log in as `problem_user`
2. Add any product to the cart → open cart → **Checkout**
3. Enter First Name "Oleksiy", then click Last Name and type "Didenko"
4. Enter Postal Code "79000" → **Continue**

**Expected:** Last Name contains "Didenko", user goes to the Overview step.
**Actual:** Last Name stays empty; every typed letter overwrites the First Name field instead (it ends up as "o", the last letter of "Didenko"); error "Last Name is required" appears and the order cannot be completed.
**Notes:** no workaround found. Covered by `test_problem_user_can_complete_checkout`.

---

## BUG-UI-04
**Summary:** Checkout can be completed with an empty cart
**Environment:** Chrome 131, Windows 11
**Severity / Priority:** Major / High

**Steps to reproduce**
1. Log in as `standard_user`, make sure the cart is empty
2. Open the cart → click **Checkout**
3. Fill in the form → **Continue** → **Finish**

**Expected:** Checkout button is disabled or shows "Your cart is empty".
**Actual:** order is "completed" with $0.00 total and "Thank you for your order!" is shown.

---

## BUG-API-01
**Summary:** `POST /auth` returns `200 OK` for invalid credentials
**Environment:** https://restful-booker.herokuapp.com, Postman / pytest
**Severity / Priority:** Minor / Medium

**Request**
```http
POST /auth
Content-Type: application/json

{"username": "admin", "password": "wrong-password"}
```
**Expected:** `401 Unauthorized`.
**Actual:** `200 OK` with body `{"reason": "Bad credentials"}`.
**Impact:** clients have to parse the body to detect failed login; monitoring cannot count failed auth by status code.

---

## BUG-API-02
**Summary:** `POST /booking` returns `500` when a required field is missing
**Environment:** https://restful-booker.herokuapp.com
**Severity / Priority:** Major / High

**Request**
```http
POST /booking
Content-Type: application/json

{"lastname": "Didenko", "totalprice": 100, "depositpaid": true,
 "bookingdates": {"checkin": "2026-01-01", "checkout": "2026-01-05"}}
```
**Expected:** `400 Bad Request` with a message that `firstname` is required.
**Actual:** `500 Internal Server Error`, body "Internal Server Error".
**Notes:** same for `lastname`, `totalprice`, `bookingdates`. Covered by `test_create_booking_without_required_field_returns_400`.
