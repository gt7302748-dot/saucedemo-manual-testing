# BUG_08: Reset App State clears the cart badge but product buttons still show "Remove"

| Field | Value |
|---|---|
| **Bug ID** | BUG_08 |
| **Module** | Menu |
| **Related test case** | TC_MNU_02 |
| **Severity** | Minor |
| **Priority** | Low |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `standard_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `standard_user` / `secret_sauce`
3. Add **Sauce Labs Backpack** and **Sauce Labs Bike Light** to the cart
4. Open the menu (☰) → click **Reset App State**
5. Close the menu and look at the products

## Expected result
Cart badge disappears **and** all buttons change back to "Add to cart"

## Actual result
Cart badge disappears, but both products still show **Remove**. Clicking Remove then changes it to "Add to cart" without anything being in the cart.

## Evidence
![BUG_08_reset_app_state](../screenshots/BUG_08_reset_app_state.jpg)

## Notes
The page state and the cart data are out of sync until the page is refreshed.
