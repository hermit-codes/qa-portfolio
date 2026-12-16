
## TC-006 — Logout and Session Validation

| Field | Value |
|---|---|
| Execution Date | 2026-12-16 |
| Test Case | [TC-006](../test-cases.md#tc-006--logout-and-session-validation) |
| Browser | Google Chrome |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Status | PASS |
| Result Source | Learner-reported |

### Expected Result

The user is redirected to the login page after
logout. Access to the protected inventory page
without authentication is denied.

### Actual Result

After clicking Logout, the application redirected
the user to the login page with both login fields
cleared.

Attempting to access the inventory page directly
resulted in redirection to the login page and
the display of a red authentication error alert.

> Epic sadface: You can only access '/inventory.html' when you are logged in.

### Evidence

Written observations provided by the learner.
No screenshot was provided.

### Verdict Rationale

The actual result matched the expected result.
Logout succeeded and subsequent unauthenticated
access to the protected inventory page was denied.

### Defects

No defects identified during this execution.
