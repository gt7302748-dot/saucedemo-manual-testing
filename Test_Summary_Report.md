# Test Summary Report – SauceDemo

**Tested by:** Gaurav Tyagi
**Test date:** 03-12-2026
**Browser:** Google Chrome (desktop), 1024x768 viewport
**Test accounts:** standard_user, locked_out_user, problem_user

## 1. Execution summary
| Metric | Count |
|---|---|
| Total test cases | 38 |
| Executed | 38 |
| Passed | 30 |
| Failed | 8 |
| Blocked | 0 |
| Pass rate | 78.9% |

## 2. Results by module
| Module | Test cases | Passed | Failed |
|---|---|---|---|
| Login | 10 | 9 | 1 |
| Products | 8 | 7 | 1 |
| Cart | 7 | 6 | 1 |
| Checkout | 10 | 6 | 4 |
| Menu | 3 | 2 | 1 |
| **Total** | **38** | **30** | **8** |

## 3. Defects by severity
| Severity | Count | Bugs |
|---|---|---|
| Critical | 2 | BUG_05, BUG_07 |
| Major | 3 | BUG_03, BUG_04, BUG_06 |
| Minor | 3 | BUG_01, BUG_02, BUG_08 |
| Trivial | 0 | – |

## 4. Key defects
| Bug ID | Title | Severity |
|---|---|---|
| BUG_07 | problem_user: Last Name input overwrites First Name, checkout impossible | Critical |
| BUG_05 | problem_user: 3 products can't be added; Remove doesn't work | Critical |
| BUG_03 | Order can be placed with an empty cart ($0.00) | Major |
| BUG_01 | Item total shows $59.980000000000004 | Minor |

## 5. What worked well
- All login validations show clear error messages (empty fields, wrong password, locked-out user)
- Protected pages redirect to login when the user is logged out, including after Logout + Back
- All 4 sort options, cart add/remove and cart persistence work correctly for `standard_user`
- Required-field checks on checkout work; tax is correctly 8% and the final Total is correct

## 6. Exploratory testing notes
- **Session 1 – problem_user (30 min):** found 4 defects (BUG_04 – BUG_07). This account breaks images, cart, sorting and the checkout form, so a real user like this could never buy anything.
- **Session 2 – standard_user edge cases:** found BUG_03 (empty-cart order) and BUG_08 (Reset App State).
- **Observation:** opening an inner page directly (e.g. `/inventory.html`) returns HTTP status 404 before the app loads and redirects. Users are not affected, but monitoring tools and search engines would see these pages as missing.
- Username spaces are not trimmed (`" standard_user "` fails to log in). Not logged as a bug, but worth confirming with the product team.

## 7. Recommendations
1. Fix BUG_05 and BUG_07 first: they block purchasing completely for affected users.
2. Disable the Checkout button when the cart is empty (BUG_03).
3. Format all prices to 2 decimal places (BUG_01) and validate the Postal Code format (BUG_02).
4. Make Reset App State also reset the product buttons (BUG_08).
5. Re-run the regression suite on Firefox and Edge, and on a mobile viewport, after the fixes.

## 8. Conclusion
The main flow works for `standard_user`, but the app is **not ready for release**: 2 critical defects block the checkout flow for affected users, and the empty-cart order is a business-logic risk. The Checkout module is the most at-risk area (4 of 10 cases failed).
