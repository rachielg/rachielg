# SauceDemo Test Plan

## Scope

Test the core purchase flow using the `standard_user` demo account and synthetic checkout information. Cover valid and invalid login, adding and removing a backpack, checkout navigation, required Last Name validation, and order confirmation.

## Planned environment

Chrome, Edge, Firefox, and Safari. Start each browser run in a clean session and record the browsers and versions actually tested in the execution report.

## Release criteria

Recommend release only if the planned checks pass in every required browser. Hold release if a shopper with valid credentials cannot reach Products, the cart fails to reflect the correct item or quantity, or checkout fails to confirm a valid order. Record the browser, failing step, and actual result for any failure.
