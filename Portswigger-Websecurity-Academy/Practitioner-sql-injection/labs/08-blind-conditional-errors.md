# Lab Report: Blind SQL injection with conditional errors

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Conditional error oracle |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The application suppresses query results and does not vary its response based on returned rows, but a database error creates a custom error response. The training database contains a users table.

## Vulnerability summary

The error response is used as a boolean signal. The lab uses Oracle-specific syntax; a condition can be made to trigger a database error only when it evaluates true.

## Lab methodology

1. Capture a request containing the tracking cookie and establish the normal response.
2. In the lab, test whether carefully controlled syntax changes can produce a detectable error.
3. Construct a syntactically valid conditional expression using the database-specific behavior introduced in the lesson.
4. Compare a true condition with a false condition and observe error/no-error behavior.
5. Use the error signal to infer the presence/value of the target lab data.
6. Validate the result through the Academy login workflow.

## Key observation

The error response is used as a boolean signal. The lab uses Oracle-specific syntax; a condition can be made to trigger a database error only when it evaluates true.

## Root cause

The cookie value affects a SQL statement, and the application returns an observable error distinction that depends on database evaluation.

## Potential impact

Sensitive data can be inferred through repeated conditional tests; verbose error handling also gives attackers useful implementation details.

## Recommended remediation

Use parameterized queries, avoid exposing database errors, keep error details in protected logs, and limit the database account’s data access.

## Key takeaway

Do not confuse this with verbose error-based SQLi: here, the key signal is whether an error occurs for a tested condition.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[Blind SQL injection with conditional errors](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-errors)
