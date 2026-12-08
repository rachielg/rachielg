# SauceDemo Manual Test Cases

Use `standard_user` and the valid demo password shown on the SauceDemo login page unless the case specifies otherwise. For checkout, use synthetic data only.

| ID | Scenario | Starting state and data | Steps | Expected result |
|---|---|---|---|---|
| TC-01 | Valid login | Login page with empty fields | Enter the valid demo credentials and click **Login**. | **Products** opens. |
| TC-02 | Invalid password | Login page. Username `standard_user`, password `wrong-password`. | Enter the credentials and click **Login**. | A login error appears and the login page stays open. |
| TC-03 | Add backpack | Signed in on **Products** with an empty cart | Add **Sauce Labs Backpack** and open the cart. | The cart contains one **Sauce Labs Backpack** with quantity **1**. |
| TC-04 | Remove backpack | Cart contains one **Sauce Labs Backpack** | Click **Remove** next to the backpack. | The backpack disappears and the cart is empty. |
| TC-05 | Open checkout | Cart contains one **Sauce Labs Backpack** | Click **Checkout**. | **Checkout: Your Information** opens. |
| TC-06 | Continue with valid information | **Checkout: Your Information** | Enter First Name `Ana`, Last Name `Reyes`, ZIP `12345`, and click **Continue**. | **Checkout: Overview** opens and shows the backpack. |
| TC-07 | Validate blank Last Name | **Checkout: Your Information** | Enter First Name `Ana` and ZIP `12345`. Leave Last Name blank and click **Continue**. | A Last Name required error appears and the information form stays open. |
| TC-08 | Finish checkout | **Checkout: Overview** shows one backpack | Click **Finish**. | The confirmation page shows **“Thank you for your order!”** |

TC-07 checks the empty side of the required-field boundary with exactly **0 characters** in Last Name.
