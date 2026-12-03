# BUG_07: problem_user: typing in Last Name overwrites First Name, so checkout cannot be completed

| Field | Value |
|---|---|
| **Bug ID** | BUG_07 |
| **Module** | Checkout |
| **Related test case** | TC_CHK_10 |
| **Severity** | Critical |
| **Priority** | High |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `problem_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `problem_user` / `secret_sauce`
3. Add a product → open cart → **Checkout**
4. Type `John` in First Name, `Doe` in Last Name, `110001` in Postal Code
5. Click **Continue**

## Expected result
Fields keep the typed values and the Overview page opens

## Actual result
First Name shows **Doe**, Last Name stays empty. Clicking Continue shows **"Error: Last Name is required"**, so the user can never finish the order.

## Evidence
![BUG_07_last_name_overwrites_first_name](../screenshots/BUG_07_last_name_overwrites_first_name.jpg)

## Notes
Typed with the real keyboard. Blocks the whole checkout flow for this user.
