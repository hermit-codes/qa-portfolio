# REG-001 — Shopping Cart Regression Suite

## Objective

Assess existing shopping cart functionality and
dependent workflows within a simulated regression
testing exercise.

## Simulated Development Ticket

**DEV-001 — Refactor shopping cart functionality**

The proposed change modifies internal shopping cart
product management logic without intending to change
customer-facing behavior.

No actual source code change or deployment was verified.

## Change Impact Analysis

| Feature | Change Exposure | Business Impact |
|---|---|---|
| Shopping cart | Direct | High |
| Checkout | Indirect | High |
| Authentication | Dependency | High |
| Session management | Potential dependency | High |

Shopping cart addition and removal have the most
direct exposure to the proposed change.

Successful checkout represents a critical downstream
business transaction.

## Regression Test Suite

| Order | Test Case | Feature | Scenarios |
|---|---|---|---:|
| 1 | TC-001 | Successful login | 1 |
| 2 | TC-008 | Add product to cart | 1 |
| 3 | TC-009 | Remove product from cart | 1 |
| 4 | TC-011 | End-to-end checkout | 1 |
| 5 | TC-013 | Checkout decision table | 8 |
| 6 | TC-006 | Logout and session validation | 1 |
| | | Total | 13 |

Detailed procedures and expected results are available
in the [test case inventory](../test-cases.md).

## Requirements Traceability Matrix

| Acceptance Criterion | Test Coverage |
|---|---|
| Products can be added | TC-008 |
| Products can be removed | TC-009 |
| Quantities and prices remain accurate | TC-008, TC-011 |
| Checkout remains operational | TC-011, TC-013 |
| Authentication remains unaffected | TC-001 |
| Session behavior remains unaffected | TC-006 |

This matrix provides baseline coverage rather than
exhaustive verification of every possible condition.

## Selection Rationale

The learner selected TC-001, TC-008, TC-009,
TC-011 and TC-013 based on the proposed change
and its dependent workflows.

Following AI-assisted peer review, TC-006 was added
to address the session behavior acceptance criterion.

## Excluded Test Cases

| Test Cases | Rationale |
|---|---|
| TC-002 through TC-005 | Lower priority authentication scenarios |
| TC-007 | Inventory sorting is outside the primary change scope |
| TC-010 | Required-field coverage overlaps with TC-013 |
| TC-012 | Additional boundary coverage is lower priority |

Excluded tests remain available for broader regression
testing when required.

## Coverage

- Existing test cases: 13
- Existing scenarios: 22
- Selected test cases: 6
- Selected scenarios: 13
- Scenario inventory selected: 59.1%
- Scenarios excluded: 9

## Entry Criteria

- Application is accessible.
- Required test data is available.
- Existing test case preconditions can be established.
- Regression scope has been reviewed.

## Exit Criteria

- Selected scenarios have been executed.
- Actual results and verdicts are documented.
- Discrepancies have been investigated.
- Confirmed defects, if any, have been reported.
- A final suite verdict has been recorded.

## Execution History

- [2026-12-20 regression execution](../executions/2026-12-20-regression.md)
