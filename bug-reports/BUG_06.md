# BUG_06: problem_user: choosing a sort option has no effect

| Field | Value |
|---|---|
| **Bug ID** | BUG_06 |
| **Module** | Products |
| **Related test case** | TC_PRD_08 |
| **Severity** | Major |
| **Priority** | Medium |
| **Status** | Open |
| **Environment** | Google Chrome (desktop), 1024x768 viewport |
| **Test account** | `problem_user` |
| **Date found** | 03-12-2026 |

## Steps to reproduce
1. Open https://www.saucedemo.com
2. Log in as `problem_user` / `secret_sauce`
3. Choose **Price (high to low)** in the sort dropdown

## Expected result
Products re-order from most to least expensive, and the dropdown shows the chosen option

## Actual result
Product order does not change ($29.99, $9.99, $15.99 …) and the dropdown goes back to **Name (A to Z)**.

## Evidence
![BUG_06_sort_not_working](../screenshots/BUG_06_sort_not_working.jpg)

## Notes
All 4 sort options work correctly with `standard_user`.
