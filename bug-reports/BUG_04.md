# BUG_04: problem_user: every product shows the same wrong image (dog photo)

| Field | Value |
|---|---|
| **Bug ID** | BUG_04 |
| **Module** | Products |
| **Related test case** | TC_LGN_10 |
| **Severity** | Major |
| **Priority** | Medium |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `problem_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `problem_user` / `secret_sauce`
3. Look at the product images on the Products page

## Expected result
Each product shows its own image (backpack, bike light, t-shirt …)

## Actual result
All 6 products show the same dog image (`sl-404` file).

## Evidence
![BUG_04_wrong_product_images](../screenshots/BUG_04_wrong_product_images.jpg)

## Notes
With `standard_user` the correct images load, so the problem is specific to this account's data.
