# Test Cases — Sauce Demo

Precondition for all cases unless stated otherwise: browser opened at https://www.saucedemo.com, password `secret_sauce`.

| ID | Title | Priority | Steps | Test data | Expected result | Auto |
|---|---|---|---|---|---|---|
| TC-01 | Successful login | High | 1. Enter username 2. Enter password 3. Click **Login** | standard_user | Products page opens, title "Products" | ✅ |
| TC-02 | Locked user cannot log in | High | Same as TC-01 | locked_out_user | Error "Sorry, this user has been locked out.", stays on login | ✅ |
| TC-03 | Wrong password | High | Same as TC-01 with wrong password | standard_user / wrong_password | Error "Username and password do not match…" | ✅ |
| TC-04 | Required fields on login | Medium | Click **Login** with empty username, then with empty password | — | "Username is required" / "Password is required" | ✅ |
| TC-05 | Protected page without login | High | Open `/inventory.html` directly | — | Error "You can only access '/inventory.html' when you are logged in" | ✅ |
| TC-06 | Logout | Medium | Log in → menu ☰ → **Logout** → Back | standard_user | Login page; Back does not show products | ✅ |
| TC-07 | Catalog content | High | Log in, look at the catalog | standard_user | 6 products, each has image, name, description, price > 0 | ✅ |
| TC-08 | Sort by name A→Z / Z→A | Medium | Select sorting option | az, za | Names in alphabetical / reverse order | ✅ |
| TC-09 | Sort by price low→high / high→low | Medium | Select sorting option | lohi, hilo | Prices ascending / descending | ✅ |
| TC-10 | Product details | Medium | Click a product name | Sauce Labs Backpack | Details page shows same name, price and image as catalog | ✅ |
| TC-11 | Add one product to cart | High | Click **Add to cart** | Backpack | Button → "Remove", badge = 1, product in cart | ✅ |
| TC-12 | Add several products | High | Add 3 products | Backpack, Bike Light, Onesie | Badge = 3, all 3 in cart | ✅ |
| TC-13 | Remove product from cart page | Medium | Add 2 → open cart → **Remove** one | Backpack, Bike Light | 1 item left, badge = 1 | ✅ |
| TC-14 | Cart persists after reload | Medium | Add product → F5 | Backpack | Badge still 1 | ✅ |
| TC-15 | Checkout form validation | High | Cart → Checkout → leave one field empty → Continue | each field in turn | Matching "… is required" error, stays on step 1 | ✅ |
| TC-16 | Order totals | Critical | Add 2 products → checkout → fill info → Continue | Backpack $29.99 + Bike Light $9.99 | Item total $39.98, Tax $3.20, Total $43.18 | ✅ |
| TC-17 | End-to-end purchase | Critical | Login → add 2 → checkout → fill info → Finish | Oleksiy / Didenko / 79000 | "Thank you for your order!", cart empty | ✅ |
| TC-18 | problem_user product images | Low | Log in as problem_user | problem_user | Each product has its own image → **Fails, BUG-UI-01** | ✅ xfail |
| TC-19 | problem_user sorting | Medium | Log in as problem_user → sort by price | problem_user | Sorted → **Fails, BUG-UI-02** | ✅ xfail |
| TC-20 | problem_user checkout | Critical | problem_user → checkout → fill all fields | problem_user | Can continue → **Fails, BUG-UI-03** | ✅ xfail |
