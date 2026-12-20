# Checklist — Cart & Checkout

## Cart
| # | Check | Result |
|---|---|---|
| 1 | "Add to cart" changes to "Remove" and the badge shows 1 | ✅ Pass |
| 2 | Badge counts several different products correctly | ✅ Pass |
| 3 | Removing from the catalog page decreases the badge | ✅ Pass |
| 4 | Removing the last item hides the badge | ✅ Pass |
| 5 | Cart page lists the name, description, price and quantity of each item | ✅ Pass |
| 6 | Remove from the cart page | ✅ Pass |
| 7 | Cart is kept after page reload and after logout/login | ✅ Pass |
| 8 | "Continue Shopping" returns to the catalog | ✅ Pass |
| 9 | Checkout with an **empty cart** is possible | ⚠️ Allowed — should be blocked (see BUG-UI-04) |

## Checkout — Your information
| # | Check | Result |
|---|---|---|
| 10 | Empty First Name → "First Name is required" | ✅ Pass |
| 11 | Empty Last Name → "Last Name is required" | ✅ Pass |
| 12 | Empty Postal Code → "Postal Code is required" | ✅ Pass |
| 13 | Only spaces in the fields are accepted | ⚠️ Accepted — no trim validation |
| 14 | "Cancel" returns to the cart, items are kept | ✅ Pass |

## Checkout — Overview & complete
| # | Check | Result |
|---|---|---|
| 15 | Item total = sum of item prices | ✅ Pass |
| 16 | Tax = 8% of item total, rounded to cents | ✅ Pass |
| 17 | Total = item total + tax | ✅ Pass |
| 18 | "Finish" shows "Thank you for your order!" and empties the cart | ✅ Pass |
| 19 | "Back Home" returns to the catalog with an empty cart | ✅ Pass |
| 20 | Browser Back after order complete | ⚠️ Returns to the Overview step instead of the catalog (UX note) |
