# SMOKE-001 — Sauce Demo Smoke Test Suite

## Objective

Quickly assess whether critical e-commerce
functionality is operational before proceeding
with broader testing.

## Scope

- Authentication
- Shopping cart
- End-to-end checkout
- Logout and session validation

## Test Suite

| Order | Test Case | Feature | Priority |
|---|---|---|---|
| 1 | TC-001 | Successful login | High |
| 2 | TC-008 | Add product to cart | High |
| 3 | TC-011 | End-to-end checkout | High |
| 4 | TC-006 | Logout and session validation | High |

Refer to the [test case inventory](../test-cases.md)
for detailed steps, preconditions and expected results.

## Selection Rationale

The learner selected tests covering the critical
customer journey from authentication through
checkout and logout.

The initial proposal included TC-013, containing
eight checkout decision table scenarios.

Following AI-assisted peer review, TC-013 was
reserved for broader regression testing to reduce
smoke execution time.

The refined suite contains four test cases.

TC-001 and TC-008 are retained separately despite
overlap with TC-011 to support failure isolation.

## Entry Criteria

- Application is accessible.
- Valid test credentials are available.
- Required test data is available.
- Test case preconditions can be established.

## Exit Criteria

- All four smoke tests have been executed.
- Actual results and verdicts are recorded.
- Critical failures and evidence discrepancies
  have been investigated.
- A recommendation for further testing is recorded.

## Failure Handling

1. Investigate the failed functionality.
2. Attempt to reproduce the failure.
3. Collect relevant evidence.
4. Report confirmed defects.
5. Assess whether broader testing should proceed.

## Execution History

- [2026-12-19 smoke execution](../executions/2026-12-19-smoke.md)

## Context

This suite was designed for a simulated build
verification exercise using real manual testing
of Sauce Demo.

No new application deployment was independently
verified.
