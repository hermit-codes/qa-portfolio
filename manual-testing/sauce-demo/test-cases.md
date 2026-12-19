# Sauce Demo — Test Cases

## TC-001 — Successful Login with Valid Credentials

| Field | Value |
|---|---|
| Test Case ID | TC-001 |
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Feature | Authentication |
| Test Type | Positive functional testing |
| Execution Method | Manual |
| Preconditions | User is logged out and the login page is accessible |

### Test Data

Public demonstration credentials:

- Username: `standard_user`
- Password: `secret_sauce`

### Test Steps

1. Navigate to the Sauce Demo login page.
2. Enter the valid username.
3. Enter the valid password.
4. Click Login.

### Expected Result

The user is successfully authenticated and
redirected to the inventory page.

---

## TC-002 — Login with Incorrect Password

| Field | Value |
|---|---|
| Test Case ID | TC-002 |
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Feature | Authentication |
| Test Type | Negative functional testing |
| Execution Method | Manual |
| Preconditions | User is logged out and the login page is accessible |

### Test Data

- Username: `standard_user`
- Password: `wrong_password`

### Test Steps

1. Navigate to the Sauce Demo login page.
2. Enter the valid username.
3. Enter an incorrect password.
4. Click Login.

### Expected Result

Authentication is denied, an appropriate error message
is displayed, and the user remains on the login page.

---

## TC-003 — Login with Empty Username

| Field | Value |
|---|---|
| Test Case ID | TC-003 |
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Feature | Authentication |
| Test Type | Negative functional testing |
| Execution Method | Manual |
| Preconditions | User is logged out and the login page is accessible |

### Test Data

- Username: Empty
- Password: `secret_sauce`

### Test Steps

1. Navigate to the Sauce Demo login page.
2. Leave the username field empty.
3. Enter the valid password.
4. Click Login.

### Expected Result

The application displays a message indicating that
the username is required, denies authentication,
and keeps the user on the login page.

---

## TC-004 — Login with Empty Password

| Field | Value |
|---|---|
| Test Case ID | TC-004 |
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Feature | Authentication |
| Test Type | Negative functional testing |
| Execution Method | Manual |
| Preconditions | User is logged out, login page is accessible, and both login fields are empty |

### Test Data

- Username: `standard_user`
- Password: Empty

### Test Steps

1. Navigate to the Sauce Demo login page.
2. Enter the valid username.
3. Leave the password field empty.
4. Click Login.

### Expected Result

The application denies authentication, keeps the
user on the login page, and displays a validation
message indicating that a password is required.

---

## TC-005 — Login with Locked-Out User

| Field | Value |
|---|---|
| Test Case ID | TC-005 |
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Feature | Authentication |
| Test Type | Negative functional testing |
| Execution Method | Manual |
| Preconditions | User is logged out, login page is accessible, and both login fields are empty |

### Test Data

- Username: `locked_out_user`
- Password: `secret_sauce`

### Test Steps

1. Navigate to the Sauce Demo login page.
2. Enter the valid username.
3. Enter the valid password.
4. Click Login.

### Expected Result

The application denies authentication, keeps the
user on the login page, and displays an error
message indicating that the account is locked out.

---

## TC-006 — Logout and Session Validation

| Field | Value |
|---|---|
| Test Case ID | TC-006 |
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Feature | Authentication |
| Test Type | Functional testing |
| Test Technique | State transition testing |
| Execution Method | Manual |
| Preconditions | User is authenticated and the inventory page is accessible |

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- Protected page: https://www.saucedemo.com/inventory.html

### Test Setup

Log in using valid demonstration credentials.

### Test Steps

1. Open the navigation menu on the inventory page.
2. Click Logout.
3. Verify that the login page is displayed.
4. Navigate directly to the protected inventory URL.
5. Observe whether access is granted or denied.

### Expected Result

The application returns the user to the login page
after logout. Subsequent attempts to access the
protected inventory page without authentication
are denied.

---

## TC-007 — Inventory Sorting by Price (Low to High)

| Field | Value |
|---|---|
| Test Case ID | TC-007 |
| Application | Sauce Demo |
| Feature | Inventory sorting |
| Test Type | Functional |
| Execution Method | Manual |
| Preconditions | User authenticated; multiple products displayed |

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`

### Test Steps

1. Observe the displayed products and prices.
2. Open the product sorting dropdown.
3. Select Price (low to high).
4. Record all displayed prices in their resulting order.
5. Verify ascending numerical price order.
6. Verify that no products are missing or duplicated.

### Expected Result

All products are displayed in ascending numerical
price order, with no missing or duplicated products.

---

## TC-008 — Add Product to Shopping Cart

| Field | Value |
|---|---|
| Test Case ID | TC-008 |
| Application | Sauce Demo |
| Feature | Shopping cart |
| Test Type | Functional |
| Priority | High |
| Execution Method | Manual |
| Preconditions | User authenticated; inventory accessible; cart empty |

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- Product: Sauce Labs Backpack

### Test Steps

1. Locate the Sauce Labs Backpack.
2. Record its displayed inventory price.
3. Click Add to cart.
4. Verify that the button changes to Remove.
5. Verify that the cart badge displays one item.
6. Open the shopping cart.
7. Verify the product name, quantity and price.

### Expected Result

The selected product is added successfully.
The button changes to Remove, the cart badge
displays one item, and the product name,
quantity and price match the expected values.

---

## TC-009 — Remove Product from Shopping Cart

| Field | Value |
|---|---|
| Test Case ID | TC-009 |
| Application | Sauce Demo |
| Feature | Shopping cart |
| Test Type | Functional |
| Priority | High |
| Execution Method | Manual |
| Preconditions | User authenticated; cart contains only the Sauce Labs Backpack |

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- Product: Sauce Labs Backpack

### Test Steps

1. Verify that the cart contains one product.
2. Open the shopping cart.
3. Click Remove for the Sauce Labs Backpack.
4. Verify that the product is no longer displayed.
5. Verify that the cart badge disappears.
6. Verify that the shopping cart is empty.
7. Click Continue Shopping.
8. Verify that the backpack button displays Add to cart.

### Expected Result

The product is successfully removed, the cart
becomes empty, the cart badge disappears, and
the inventory button returns to Add to cart.

---

## TC-010 — Checkout Required-Field Validation

| Field | Value |
|---|---|
| Test Case ID | TC-010 |
| Application | Sauce Demo |
| Feature | Checkout |
| Test Type | Negative functional |
| Test Design Technique | Equivalence partitioning |
| Priority | High |
| Execution Method | Manual |
| Preconditions | User authenticated; cart contains only the Sauce Labs Backpack |

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- First Name: Empty
- Last Name: Tester
- Zip/Postal Code: 12345

### Test Steps

1. Open the shopping cart.
2. Click Checkout.
3. Leave First Name empty.
4. Enter Tester in Last Name.
5. Enter 12345 in Zip/Postal Code.
6. Click Continue.
7. Observe the validation message.
8. Verify that checkout progression is prevented.

### Expected Result

The application displays a validation error
indicating that the first name is required.
The user remains on the checkout information
page and cannot proceed to the checkout overview.

### Requirement Basis

Expected behavior is based on conventional
required-field validation rather than a formal
requirements specification.

---

## TC-011 — Successful Checkout with Valid Information

| Field | Value |
|---|---|
| Test Case ID | TC-011 |
| Application | Sauce Demo |
| Feature | End-to-end checkout |
| Test Type | Positive functional / E2E |
| Priority | High |
| Execution Method | Manual |
| Preconditions | Application accessible; valid account; initially empty cart |

### Test Design

Initial test design proposed independently by
the learner and refined through AI-assisted
peer review before execution.

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- Product: Sauce Labs Backpack
- First Name: Alex
- Last Name: Tester
- Zip/Postal Code: 12345

### Test Steps and Expected Results

| Step | Action | Expected Result |
|---|---|---|
| 1 | Log in with valid credentials | Inventory page displayed |
| 2 | Record backpack price and add product | Product added; cart badge displays 1 |
| 3 | Open shopping cart | Correct product, quantity and price |
| 4 | Click Checkout | Checkout information page displayed |
| 5 | Enter valid checkout information | Input fields accept values |
| 6 | Click Continue | Checkout overview displayed |
| 7 | Review order details | Correct product, quantity and price |
| 8 | Verify price calculations | Subtotal plus tax equals total |
| 9 | Click Finish | Checkout completion page displayed |
| 10 | Verify order confirmation | Successful order confirmation displayed |
| 11 | Verify cart state | Shopping cart is empty |

### Expected Result

The complete checkout workflow succeeds.
Product details remain consistent, order
calculations are correct, confirmation is
displayed, and the shopping cart is cleared.

### Requirement Basis

Expected behavior is based on conventional
e-commerce functionality rather than a formal
requirements specification.

Tax-rate correctness is outside the scope
of this test. Only arithmetic consistency
is verified.

---

## TC-012 — Checkout First Name Boundary Validation

| Field | Value |
|---|---|
| Test Case ID | TC-012 |
| Application | Sauce Demo |
| Feature | Checkout input validation |
| Test Type | Positive and negative functional |
| Test Design Technique | Three-value Boundary Value Analysis |
| Priority | High |
| Execution Method | Manual |
| Preconditions | Authenticated user; cart contains Sauce Labs Backpack |

### Test Design

Boundary inputs and expected outcomes were
proposed independently by the learner and
refined through AI-assisted peer review.

### Fixed Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- Product: Sauce Labs Backpack
- Last Name: Tester
- Zip/Postal Code: 12345

### Boundary Test Matrix

| Scenario | First Name | Length | Expected Result |
|---|---|---|---|
| TC-012-A | Empty | 0 | Rejected |
| TC-012-B | A | 1 | Accepted |
| TC-012-C | Al | 2 | Accepted |

### Test Steps

1. Log in using valid credentials.
2. Ensure the cart contains only the backpack.
3. Open the cart and click Checkout.
4. Enter the first name for the current scenario.
5. Enter the fixed last name and postal code.
6. Click Continue.
7. Record the resulting page and validation message.
8. Reset the checkout workflow as needed.
9. Repeat for the remaining scenarios.

### Expected Results

- Empty input produces a required-field validation
  error and prevents checkout progression.
- One-character and two-character inputs permit
  progression to the checkout overview.

Order completion is outside the scope of this test.

### Requirement Basis

The assumed minimum length of one character
is based on conventional required-field behavior
and prior observations from TC-010.

No formal minimum or maximum length specification
was available. This test investigates the assumed
lower boundary only.

---

## TC-013 — Checkout Decision Table Testing

| Field | Value |
|---|---|
| Test Case ID | TC-013 |
| Application | Sauce Demo |
| Feature | Checkout input validation |
| Test Type | Positive and negative functional |
| Test Design Technique | Decision table testing |
| Priority | High |
| Execution Method | Manual |
| Preconditions | Authenticated user; cart contains Sauce Labs Backpack |

### Test Design

The learner independently determined the expected
acceptance and rejection outcomes for all eight
condition combinations. Validation expectations
were refined through AI-assisted peer review.

### Test Data

- Username: `standard_user`
- Password: `secret_sauce`
- Product: Sauce Labs Backpack
- First Name: Alex
- Last Name: Tester
- Zip/Postal Code: 12345

### Decision Table

Present fields use the specified test data.
Absent fields are left empty.

| Condition / Action | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| First name present | Yes | Yes | Yes | Yes | No | No | No | No |
| Last name present | Yes | Yes | No | No | Yes | Yes | No | No |
| Postal code present | Yes | No | Yes | No | Yes | No | Yes | No |
| Accept checkout | Yes | No | No | No | No | No | No | No |
| Reject checkout | No | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

### Expected Validation

| Rule | Expected Behavior |
|---|---|
| R1 | Proceed to checkout overview without error |
| R2 | Reject; postal code required |
| R3 | Reject; last name required |
| R4 | Reject; required-field validation |
| R5 | Reject; first name required |
| R6 | Reject; required-field validation |
| R7 | Reject; required-field validation |
| R8 | Reject; required-field validation |

Validation message precedence for combinations
with multiple missing fields is unspecified.

### Test Steps

1. Log in using valid credentials.
2. Ensure the cart contains only the backpack.
3. Open the cart and click Checkout.
4. Populate or clear fields according to the rule.
5. Click Continue.
6. Record navigation and validation behavior.
7. Compare actual and expected results.
8. Reset the checkout form.
9. Repeat for all remaining rules.

Order completion is outside the scope of this test.

### Requirement Basis

The working requirement assumes all three
checkout information fields are mandatory.

No formal requirements specification was
available. Validation precedence and visual
error indicators are supplementary observations,
not independently established requirements.

### Coverage

Three binary conditions produce eight possible
combinations. The decision table covers all eight.
