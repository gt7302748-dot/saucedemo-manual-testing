# BUG_02: Postal Code field accepts letters and special characters (abc@#)

| Field | Value |
|---|---|
| **Bug ID** | BUG_02 |
| **Module** | Checkout |
| **Related test case** | TC_CHK_05 |
| **Severity** | Minor |
| **Priority** | Medium |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `standard_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `standard_user` / `secret_sauce`
3. Add any product → open cart → **Checkout**
4. Enter First Name `John`, Last Name `Doe`, Postal Code `abc@#`
5. Click **Continue**

## Expected result
Validation error for an invalid postal code; user stays on the information page

## Actual result
No validation. The user moves to the Checkout: Overview page and can finish the order.

## Evidence
![BUG_02_postal_code_form](../screenshots/BUG_02_postal_code_form.jpg)

![BUG_02_postal_code_accepted](../screenshots/BUG_02_postal_code_accepted.jpg)

## Notes
Only an empty Postal Code is rejected. Any text is accepted, so wrong addresses could be saved.
