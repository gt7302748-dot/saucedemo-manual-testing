# Test Plan – SauceDemo

## 1. Objective
Check that a user can log in, browse and sort products, manage the cart and place an order, and find defects before they reach users.

## 2. Application under test
- **URL:** https://www.saucedemo.com
- **Type:** Web application (e-commerce demo)

## 3. Scope
**In scope:** Login, Products (list, sort, detail), Cart, Checkout, Side menu (Logout, Reset App State, All Items)
**Out of scope:** Performance, security, API, payment gateway, mobile apps

## 4. Approach
| Type | When |
|---|---|
| Smoke | First, to confirm the build is testable |
| Functional | All 38 test cases |
| Negative / Boundary | Login and checkout fields |
| Regression | Re-check of high-priority cases after exploratory findings; full cross-browser run (Firefox, Edge) planned after fixes |
| Exploratory | 2 time-boxed sessions (30 min): `problem_user`, and `standard_user` edge cases |

## 5. Test environment
| Item | Value |
|---|---|
| Browser | Google Chrome (desktop), 1024x768 viewport |
| Test date | 03-12-2026 |
| Test data | `standard_user`, `locked_out_user`, `problem_user` / `secret_sauce` |

## 6. Entry criteria
- Site is reachable and the login page loads
- Test cases are reviewed and ready

## 7. Exit criteria
- All High-priority test cases executed
- Every failed case has a bug report with a screenshot
- Summary report completed

## 8. Deliverables
Test plan, test cases (Excel), bug reports, screenshots, test summary report

## 9. Defect severity definitions
| Severity | Meaning |
|---|---|
| Critical | Blocks a main flow (cannot log in or place an order) |
| Major | Feature works incorrectly, no easy workaround |
| Minor | Feature works but with a visible problem; workaround exists |
| Trivial | Cosmetic: text, alignment, spelling |

## 10. Risks
- Demo site may change without notice → note the date tested
- Behaviour may differ by browser → record browser for every result
