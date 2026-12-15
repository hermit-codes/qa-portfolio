# Authentication — Test Execution Report

## TC-001 — Successful Login with Valid Credentials

| Field | Value |
|---|---|
| Execution Date | 2026-12-15 |
| Test Case | [TC-001](../test-cases.md#tc-001--successful-login-with-valid-credentials) |
| Browser | Google Chrome |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Status | PASS |
| Result Source | Learner-reported |

### Expected Result

The user is authenticated and redirected
to the inventory page.

### Actual Result

After entering valid credentials and clicking Login,
the user was redirected to the inventory page.

### Observations

No unexpected behavior or visual issues were reported.

### Evidence

Written test execution report provided by the learner.
No screenshot was captured or provided.

### Defects

No defects identified during this execution.

---

## TC-002 — Login with Incorrect Password

| Field | Value |
|---|---|
| Execution Date | 2026-12-15 |
| Test Case | [TC-002](../test-cases.md#tc-002--login-with-incorrect-password) |
| Browser | Google Chrome |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Status | PASS |
| Result Source | Learner-reported |

### Expected Result

Authentication is denied, an appropriate error message
is displayed, and the user remains on the login page.

### Actual Result

Authentication was denied. A red error alert appeared
on the login page with the following message:

> Epic sadface: Username and password do not match any user in this service

The username field, password field, and Login button
remained visible.

### Evidence

Written observations provided by the learner.
No screenshot was provided.

### Defects

No defects identified during this execution.

---

## TC-003 — Login with Empty Username

| Field | Value |
|---|---|
| Execution Date | 2026-12-15 |
| Test Case | [TC-003](../test-cases.md#tc-003--login-with-empty-username) |
| Browser | Not confirmed |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Status | PASS |
| Result Source | Learner-reported |

### Expected Result

The application displays a required username
validation message, denies authentication,
and keeps the user on the login page.

### Actual Result

The user remained on the login page and was denied
access. An error message appeared beneath the
password input.

> Epic sadface: Username is required

### Evidence

Written observations provided by the learner.
No screenshot was provided.

### Verdict Rationale

All expected outcomes were satisfied.
Authentication was correctly denied.

### Defects

No defects identified during this execution.

---

## TC-004 — Login with Empty Password

| Field | Value |
|---|---|
| Execution Date | 2026-12-15 |
| Test Case | [TC-004](../test-cases.md#tc-004--login-with-empty-password) |
| Browser | Google Chrome |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Status | PASS |
| Result Source | Learner-reported |

### Expected Result

Authentication is denied, the user remains on
the login page, and a required password validation
message is displayed.

### Actual Result

After clicking Login with a valid username and
an empty password, a red validation alert appeared
beneath the password input.

> Epic sadface: Password is required

Authentication was denied, and the user remained
on the login page.

### Evidence

Written observations provided by the learner.
No screenshot was provided.

### Verdict Rationale

The actual result matched the expected result.
All three acceptance criteria were satisfied.

### Defects

No defects identified during this execution.

---

## TC-005 — Login with Locked-Out User

| Field | Value |
|---|---|
| Execution Date | 2026-12-15 |
| Test Case | [TC-005](../test-cases.md#tc-005--login-with-locked-out-user) |
| Browser | Google Chrome |
| Browser Version | Not recorded |
| Operating System | Not recorded |
| Execution Method | Manual |
| Status | PASS |
| Result Source | Learner-reported |

### Expected Result

The application denies authentication, keeps the
user on the login page, and displays an error
message indicating that the account is locked out.

### Actual Result

After attempting to log in with valid credentials
for the locked-out account, a red error alert appeared.

> Epic sadface: Sorry, this user has been locked out.

Authentication was denied, and the user remained
on the login page.

### Evidence

Written observations provided by the learner.
No screenshot was provided.

### Verdict Rationale

The actual result matched the expected result.
The application correctly enforced the account
lockout restriction despite valid credentials.

### Defects

No defects identified during this execution.
