# Lab Report: SQL Injection Vulnerability Allowing Login Bypass

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection (SQLi) |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | The username field changes the logic of the authentication SQL query |
| Tool used in the lab | Burp Suite (Proxy / Repeater) |

## Objective

Demonstrate that the vulnerable login function can be made to authenticate as the lab's administrator account by modifying the username parameter.

## Vulnerability summary

The login function uses SQL to locate a user and verify the submitted credentials. Because the username value is concatenated into the SQL query unsafely, the supplied value can change query logic and cause the application to accept a login without the intended password check.

## Lab methodology

1. Open the lab login page and submit a normal test login.
2. Intercept the login request in Burp Suite and identify the username parameter.
3. Send the request to Repeater so that the input can be modified and compared with the baseline.
4. In the PortSwigger training lab, use the SQL comment-based input demonstrated by the exercise to alter the query structure for the administrator account.
5. Send the request and inspect the application's response and authenticated session behavior.
6. Confirm that the lab has authenticated the session as the intended administrator account.

The official lab solution uses the username value `administrator'--`. This example is for the designated PortSwigger lab only.

## Finding / observation

The application granted an authenticated session even though the normal password verification was not performed as intended. The username input changed the SQL statement's logic.

## Root cause

The application treated untrusted username input as SQL syntax by concatenating it directly into the login query. The remaining query condition could be neutralized by the injected comment syntax.

## Impact

An attacker may bypass authentication and impersonate another user. If privileged accounts are affected, the result may include unauthorized access to administrative functionality and sensitive data.

## Recommended remediation

- Use parameterized SQL for both username and password-related lookups.
- Never concatenate credentials into a SQL statement.
- Store passwords using a modern password-hashing algorithm and verify hashes in application code.
- Apply least privilege to the database account.
- Add tests that ensure malformed input cannot change query structure.
- Monitor authentication anomalies and protect session creation.

## Key learning

Authentication logic must not depend on user input being syntactically harmless. Prepared statements preserve the separation between SQL instructions and user-supplied values.

## Reference

[PortSwigger lab: SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass)
