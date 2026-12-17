# Sauce Demo — Authentication Test Summary Report

## Objective

To verify that Sauce Demo's login, logout and
authentication validation functionality behaves
as expected.

## Testing Period

December 15–16, 2026.

## Scope

- TC-001 — Successful login with valid credentials
- TC-002 — Login with incorrect password
- TC-003 — Login with empty username
- TC-004 — Login with empty password
- TC-005 — Login with locked-out user
- TC-006 — Logout and session validation

## Test Environment

| Field | Value |
|---|---|
| Application | Sauce Demo |
| URL | https://www.saucedemo.com/ |
| Application Version | Not recorded |
| Browser | Google Chrome where confirmed |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Result Source | Learner-reported |

## Execution Summary

| Metric | Result |
|---|---:|
| Planned Test Cases | 6 |
| Executed | 6 |
| Passed | 6 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 0 |
| Execution Rate | 100% |
| Pass Rate | 100% |

## Individual Test Results

| Test Case | Scenario | Status |
|---|---|---|
| TC-001 | Valid login | PASS |
| TC-002 | Incorrect password | PASS |
| TC-003 | Empty username | PASS |
| TC-004 | Empty password | PASS |
| TC-005 | Locked-out user | PASS |
| TC-006 | Logout and session validation | PASS |

## Defect Summary

No defects were reported during the execution
of the six authentication test cases.

## Limitations and Residual Risks

Testing was limited to six manual authentication
scenarios.

Other application features, cross-browser
compatibility, performance and comprehensive
security testing were outside the scope.

Exact browser versions were not recorded,
and no screenshots were provided.

Defects may remain in untested functionality
or environments.

## Conclusion

All six test cases passed, and no defects were
identified within the tested scope.

Authentication behaved as expected for the
executed scenarios. Further testing is required
to assess overall application quality.

## Supporting Documentation

- [Test Cases](test-cases.md)
- [December 15 Execution Report](executions/2026-12-15-authentication.md)
- [December 16 Execution Report](executions/2026-12-16-authentication.md)
