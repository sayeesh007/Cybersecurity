# Lab Report: Visible error-based SQL injection

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Verbose error leakage |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The application uses a tracking cookie in a database query. Query results are not returned, but a verbose SQL error can expose useful information. The lab task is to retrieve the administrator password through the error behavior.

## Vulnerability summary

Database errors may contain query fragments, type information, or values involved in failed conversions. An error message that echoes database-derived data can become an information-disclosure channel.

## Lab methodology

1. Capture the home-page request and identify the tracking cookie.
2. Send the request to Repeater and observe the baseline response.
3. Make a controlled malformed-input test in the designated lab and inspect whether a verbose database error is returned.
4. Determine whether the error reveals the query context or can be influenced to disclose a value.
5. Confirm the lab objective using the evidence exposed by the error and the Academy login workflow.

## Key observation

Database errors may contain query fragments, type information, or values involved in failed conversions. An error message that echoes database-derived data can become an information-disclosure channel.

## Root cause

The application exposes detailed database error content to the user instead of handling it generically.

## Potential impact

An attacker may learn the SQL structure, database type, schema details, or sensitive values.

## Recommended remediation

Return generic errors to clients; log details securely; parameterize queries; prevent user input from affecting SQL syntax; review exception handling in shared middleware.

## Key takeaway

A generic error response is safer. Hiding the message alone does not repair the unsafe query.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[Visible error-based SQL injection](https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based)
