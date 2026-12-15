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
