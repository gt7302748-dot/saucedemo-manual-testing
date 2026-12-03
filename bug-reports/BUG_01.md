# BUG_01: Item total on checkout overview shows a floating-point error ($59.980000000000004)

| Field | Value |
|---|---|
| **Bug ID** | BUG_01 |
| **Module** | Checkout |
| **Related test case** | TC_CHK_07 |
| **Severity** | Minor |
| **Priority** | Medium |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `standard_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `standard_user` / `secret_sauce`
3. Add **Sauce Labs Bike Light** ($9.99) and **Sauce Labs Fleece Jacket** ($49.99) to the cart
4. Open the cart → click **Checkout**
5. Enter John / Doe / 110001 → click **Continue**
6. Look at **Price Total** on the overview page

## Expected result
Item total is shown rounded to 2 decimals: **$59.98**

## Actual result
Item total is shown as **$59.980000000000004**. Tax ($4.80) and Total ($64.78) are correct.

## Evidence
![BUG_01_item_total](../screenshots/BUG_01_item_total.jpg)

## Notes
Reproducible every time with this item combination. Likely the total is calculated with floating-point numbers and not formatted to 2 decimals before display. Customers see an unprofessional price.
