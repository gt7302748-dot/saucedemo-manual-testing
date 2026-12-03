# Manual Testing – SauceDemo E-Commerce Website

Manual QA project for [SauceDemo](https://www.saucedemo.com), a demo online shop. It covers the full testing flow: **test plan → test case design → execution → bug reporting → summary report.**

## Results at a glance

| Metric | Result |
|---|---|
| Test cases written | **38** |
| Executed | **38** |
| Passed | **30** |
| Failed | **8** |
| Pass rate | **78.9%** |
| Bugs reported | **8** (2 Critical, 3 Major, 3 Minor) |

## Bugs found

| ID | Bug | Severity |
|---|---|---|
| [BUG_01](bug-reports/BUG_01.md) | Item total shows a floating-point error ($59.980000000000004) | Minor |
| [BUG_02](bug-reports/BUG_02.md) | Postal Code accepts letters and special characters | Minor |
| [BUG_03](bug-reports/BUG_03.md) | Order can be placed with an empty cart ($0.00) | Major |
| [BUG_04](bug-reports/BUG_04.md) | problem_user: every product shows the same wrong image | Major |
| [BUG_05](bug-reports/BUG_05.md) | problem_user: 3 products can't be added to cart; Remove doesn't work | **Critical** |
| [BUG_06](bug-reports/BUG_06.md) | problem_user: sorting has no effect | Major |
| [BUG_07](bug-reports/BUG_07.md) | problem_user: Last Name input overwrites First Name, blocking checkout | **Critical** |
| [BUG_08](bug-reports/BUG_08.md) | Reset App State leaves "Remove" buttons on products | Minor |

## Scope

| Module | What was tested | Cases | Failed |
|---|---|---|---|
| Login | Valid/invalid credentials, empty fields, locked-out user, case sensitivity, direct URL access | 10 | 1 |
| Products | Product list, all 4 sort options, product detail page | 8 | 1 |
| Cart | Add/remove items, badge count, persistence after refresh | 7 | 1 |
| Checkout | End-to-end order, required fields, boundary inputs, order total, empty cart | 10 | 4 |
| Menu | Logout, Reset App State, navigation | 3 | 1 |

**Test accounts:** `standard_user`, `locked_out_user`, `problem_user` (password `secret_sauce`)
**Browser:** Google Chrome (desktop)

## Testing types

- **Smoke testing:** login → add to cart → complete one order
- **Functional testing:** every feature in the scope table
- **Negative & boundary testing:** empty fields, wrong credentials, special characters, 200-character input, empty cart
- **Exploratory testing:** unscripted session with `problem_user` (found BUG_04 – BUG_07)

## Test design techniques

- **Equivalence partitioning:** valid / invalid / empty credentials
- **Boundary value analysis:** 200-character name, empty cart, special characters in postal code
- **Error guessing:** direct URL access while logged out, refreshing mid-flow, Reset App State with items in cart

## Repository contents

```
├── README.md
├── Test_Plan.md               # scope, approach, environment, entry/exit criteria
├── SauceDemo_Test_Cases.xlsx  # 38 test cases with results, live summary, bug log
├── Test_Summary_Report.md     # results, defects, recommendations
├── bug-reports/               # BUG_01 – BUG_08 (+ template)
└── screenshots/               # evidence for every bug
```

## Author

**Gaurav Tyagi** – B.Tech CSE, Lovely Professional University · [LinkedIn](https://www.linkedin.com/in/Gauravtygi)
