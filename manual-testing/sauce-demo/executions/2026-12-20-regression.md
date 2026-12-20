# REG-001 — Regression Execution Report

## Execution Details

| Field | Value |
|---|---|
| Execution Date | 2026-12-20 |
| Application | Sauce Demo |
| Test Suite | [REG-001](../suites/regression-suite.md) |
| Development Ticket | DEV-001 (simulated) |
| Browser | Google Chrome |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Initial Execution Duration | 5 minutes |
| Result Source | Learner-reported |
| Final Status | PASS |

## Execution Results

| Test Case | Actual Result | Verdict |
|---|---|---|
| TC-001 | Valid credentials permitted login | PASS |
| TC-008 | Correct product, quantity, price and cart badge | PASS |
| TC-009 | Product removed, cart empty, badge disappeared, inventory button restored | PASS |
| TC-011 | Successful checkout, correct totals, confirmation displayed, cart empty | PASS |
| TC-013 | All eight decision rules matched expected outcomes | PASS |
| TC-006 | Logout succeeded and unauthorized inventory access was denied | PASS |

## Cart Verification

| Verification | Actual Result |
|---|---|
| Selected product identity matched | Yes |
| Inventory price | $29.99 |
| Cart price | $29.99 |
| Quantity | 1 |
| Cart badge after addition | 1 |
| Cart empty after removal | Yes |
| Badge disappeared after removal | Yes |
| Inventory button after removal | Add to cart |

## Checkout Verification

| Verification | Actual Result |
|---|---|
| Product | Sauce Labs Backpack |
| Quantity | 1 |
| Subtotal | $29.99 |
| Tax | $2.40 |
| Total | $32.39 |
| Arithmetic consistency | Verified |
| Order confirmation displayed | Yes |
| Cart empty after checkout | Yes |

Confirmation URL:

https://www.saucedemo.com/checkout-complete.html

Arithmetic consistency was verified. The applicable
tax rate was not independently validated.

## Decision Table Results

| Rule | Expected | Actual | Validation Observed | Verdict |
|---|---|---|---|---|
| R1 | Accept | Accepted | Successful checkout reported | PASS |
| R2 | Reject | Rejected | Postal Code is required | PASS |
| R3 | Reject | Rejected | Last name is required | PASS |
| R4 | Reject | Rejected | Last name required; paraphrased | PASS |
| R5 | Reject | Rejected | First Name is required | PASS |
| R6 | Reject | Rejected | First name required; paraphrased | PASS |
| R7 | Reject | Rejected | First name required; paraphrased | PASS |
| R8 | Reject | Rejected | First name required; paraphrased | PASS |

Rejected scenarios remained on checkout-step-one.html.

The learner reported multiple error conditions for
R4, R6, R7 and R8, with one textual validation message
identifying the first missing field.

Observed textual validation precedence:

1. First name
2. Last name
3. Postal code

This precedence is an observed behavior rather than
a formally documented requirement.

Exact message capitalization and wording were not
independently verified for every scenario.

## Session Validation

- Logout returned the learner to the login page.
- Login form inputs were cleared.
- Direct inventory access was attempted and denied.
- Resulting address was reported as saucedemo.com.

Exact reported validation message:

> Epic sadface: You can only access '/inventory.html' when you are logged in.

## Verdict Review

The initial execution report assigned FAIL to TC-001
and decision rules R2 through R8.

During AI-assisted peer review, these eight verdicts
were corrected to PASS because the reported actual
outcomes matched the expected outcomes.

Successful authentication was expected for TC-001.

Rejection of invalid checkout data was expected
for R2 through R8.

An application rejecting invalid input does not
constitute a failed negative test when rejection
is the expected result.

Supplementary evidence clarification established
the remaining cart, checkout and session results.

## Execution Summary

| Metric | Result |
|---|---|
| Planned scenarios | 13 |
| Executed scenarios | 13 |
| Passed | 13 |
| Failed | 0 |
| Blocked | 0 |
| Pass Rate | 100% |
| Overall Verdict | PASS |

## Conclusion

No unexpected functional failure was confirmed
within the executed regression scope.

The results support continued testing of the
application within the tested baseline.

This was a real baseline rerun performed within
a simulated regression testing exercise.

No actual code change or deployment was verified.

## Evidence Limitations

- Results are learner-reported.
- Screenshots were not provided.
- Browser version and operating system were not recorded.
- Initial execution duration excludes evidence review.
- Coverage was limited to selected regression scenarios.
- No actual application change was independently verified.

## Defects

No defects confirmed during this execution.
