# EXP-001 — Exploratory Session Report

## Session Details

| Field | Value |
|---|---|
| Session ID | EXP-001 |
| Execution date | 2026-12-20 |
| Application | Sauce Demo |
| Browser | Google Chrome |
| Browser version | Not recorded |
| Operating system | Not recorded |
| Duration | Not recorded |
| Testing method | Manual exploratory testing |
| Evidence source | Learner-reported |
| Session status | Completed |

## Test Charter

[EXP-001 — Shopping cart and checkout integrity](EXP-001-charter.md)

## Areas Investigated

- Authentication and logout
- Multiple-product cart management
- Product removal in different orders
- Checkout cancellation
- Pricing integrity
- Order completion

## Actual Observations

| Area | Observed Behavior |
|---|---|
| Login | Valid credentials permitted authentication |
| Product addition | Multiple distinct products added successfully |
| Cart badge | Updated as products were added |
| Product removal | Successful in different orders |
| Checkout cancellation | Returned to inventory from checkout information page |
| Pricing integrity | No inconsistencies reported |
| Order completion | Confirmation message displayed |
| Logout | Returned to login page with cleared form |

## Investigation Narrative

The learner authenticated using the standard test
account and added multiple distinct products to
the shopping cart.

The cart badge updated as products were added.

The learner opened the cart and experimented with
removing products in different orders.

Checkout was initiated using the Checkout button.

During the session, checkout was cancelled from
checkout-step-one.html, returning the learner to
the inventory page.

A checkout workflow was also completed using valid
customer information.

The learner reviewed pricing on the checkout overview
page and completed the simulated order using Finish.

The order confirmation page displayed a thank-you
message.

Logout returned the learner to the login page with
blank input fields.

## Pricing Evidence

| Field | Observed Value |
|---|---:|
| Item subtotal | $55.97 |
| Tax | $4.48 |
| Order total | $60.45 |

Arithmetic verification:

$55.97 + $4.48 = $60.45

The reported subtotal and tax correctly sum to the
reported order total.

Individual product prices were not retained.
The subtotal and applicable tax rate were not
independently validated.

## Findings

| ID | Finding | Classification |
|---|---|---|
| OBS-001 | No multiple-unit product selection | Usability concern / requirement question |
| OBS-002 | Cart quantities cannot be edited | Usability concern / requirement question |
| OBS-003 | Multiple-unit pricing cannot be exercised | Coverage limitation |

See the [observation register](observations.md)
for detailed findings.

## Overall Assessment

The learner reported no unexpected functional
failures within the explored workflows.

Multiple-product addition, removal, checkout
cancellation and order completion behaved as
reasonably expected.

The learner identified opportunities to improve
individual product quantity management.

These findings do not establish that the entire
application is defect-free.

## Evidence Limitations

- Results are learner-reported.
- Session duration was not recorded.
- Screenshots were not provided.
- Browser version and operating system were not recorded.
- Individual product prices were not retained.
- Tax rate correctness was not independently verified.
- Refresh and browser history behavior were not recorded.
- Formal quantity-management requirements were unavailable.
- Session termination security was not independently retested.

## Session Summary

| Metric | Result |
|---|---:|
| Exploratory sessions completed | 1 |
| Usability concerns | 2 |
| Coverage limitations | 1 |
| Confirmed defects | 0 |

Exploratory observations are not counted as additional
scripted test case passes.

## Conclusion

The exploratory mission was completed within the
recorded investigation scope.

No confirmed defects were identified.
Quantity-management observations warrant
requirements clarification or enhancement consideration.
