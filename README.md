# SauceDemo Manual QA Portfolio

I designed and executed eight manual test cases for the SauceDemo purchase flow. The suite covers login, cart behavior, checkout validation, and order confirmation. It includes successful paths, invalid login, and a required-field boundary check.

## Test scope

| Area | Checks |
|---|---|
| Login | Sign in with valid demo credentials. Verify that an invalid password shows an error and keeps the user on the login page. |
| Cart | Add one backpack and verify the item and quantity. Remove it and verify the cart is empty. |
| Checkout | Open checkout, continue with valid information, verify the Last Name required error, and complete the order. |

## Test results

I ran all eight test cases in Chrome. All eight passed, and I found no defects in the flows I tested. Cross-browser testing is still pending.
**Result:** 8 passed, 0 failed, 0 blocked in the recorded run.

No defects were observed during this run. The purchase flow met the smoke-test criteria in the recorded test environment. Any browser outside the recorded run still needs verification before cross-browser sign-off.

## Boundary check

In **TC-07**, I tested the empty side of the required Last Name field by leaving it at **0 characters** while entering a valid first name and ZIP. I expected a Last Name required error and the form to stay on **Checkout: Your Information**. The case passed.

## Portfolio files

| File | What it shows |
|---|---|
| [Test plan](./test-plan.md) | Scope, test environment, release blockers, and release criteria |
| [Test cases](./test-cases.md) | Eight cases with starting states, test data, steps, and expected results |
| [Execution report](./execution-report.md) | Actual results and pass, fail, or blocked status for each case |
| [Sample defect report](./sample-defect-report.md) | A simulated defect with reproduction steps and expected versus actual results |

## How to reproduce the run

1. Open [SauceDemo](https://www.saucedemo.com/) and use the demo credentials shown on the login page.
2. Open the [test cases](./test-cases.md) and set up the starting state for each case.
3. Follow
