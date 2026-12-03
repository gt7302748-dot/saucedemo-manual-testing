# BUG_05: problem_user: 3 products cannot be added to the cart and Remove does not work

| Field | Value |
|---|---|
| **Bug ID** | BUG_05 |
| **Module** | Cart |
| **Related test case** | TC_CRT_07 |
| **Severity** | Critical |
| **Priority** | High |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `problem_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `problem_user` / `secret_sauce`
3. Click **Add to cart** on every product
4. Then click **Remove** on the products that were added

## Expected result
All 6 products can be added; Remove takes the product out of the cart

## Actual result
**Sauce Labs Bolt T-Shirt**, **Sauce Labs Fleece Jacket** and **Test.allTheThings() T-Shirt (Red)** stay on "Add to cart"; the badge does not change. For the 3 products that were added, clicking **Remove** does nothing (badge stays at 3).

## Evidence
![BUG_05_add_to_cart_not_working](../screenshots/BUG_05_add_to_cart_not_working.jpg)

## Notes
Confirmed with a real mouse click, not only scripted clicks. Blocks purchasing half of the catalogue.
