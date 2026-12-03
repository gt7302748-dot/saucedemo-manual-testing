# BUG_03: Order can be placed with an empty cart ($0.00)

| Field | Value |
|---|---|
| **Bug ID** | BUG_03 |
| **Module** | Checkout |
| **Related test case** | TC_CHK_08 |
| **Severity** | Major |
| **Priority** | High |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `standard_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `standard_user` / `secret_sauce`
3. Make sure the cart is empty → open the cart
4. Click **Checkout**, enter John / Doe / 110001 → **Continue**
5. Click **Finish**

## Expected result
Checkout button is disabled (or shows an error) when the cart is empty

## Actual result
Overview page shows no items and **Total: $0.00**. Clicking Finish shows **"Thank you for your order!"**, so an empty order is placed.

## Evidence
![BUG_03_empty_cart_checkout](../screenshots/BUG_03_empty_cart_checkout.jpg)

## Notes
Business-logic defect: creates empty orders in the system.
