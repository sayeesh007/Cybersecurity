# Lab Report: Blind SQL injection with conditional responses

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Boolean-based inference |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The application uses a tracking cookie in a database query but does not show query results or errors. A visible page marker appears when the query returns a row. The goal is to infer the administrator password in the controlled lab.

## Vulnerability summary

A true/false response difference can reveal one bit of information per query. The page marker functions as a boolean oracle even though the underlying query result is never directly returned.

## Lab methodology

1. Capture a baseline request containing the tracking cookie.
2. Compare controlled true and false conditions and observe whether the response marker changes.
3. Confirm the signal is stable across repeat requests.
4. Use a condition to test the length of the target lab value.
5. Test characters at individual positions with the marker as the oracle.
6. Verify the lab objective through the Academy login flow.

## Key observation

A true/false response difference can reveal one bit of information per query. The page marker functions as a boolean oracle even though the underlying query result is never directly returned.

## Root cause

The tracking-cookie value is incorporated into a query without parameter binding, and application behavior depends on whether the query returns rows.

## Potential impact

An attacker may infer sensitive values through repeated yes/no questions, even when the application hides SQL results and errors.

## Recommended remediation

Parameterize cookie-derived values, avoid using analytics cookies in SQL without safe binding, minimize query privileges, and rate-limit/monitor suspicious repeated patterns.

## Key takeaway

A blind SQLi test is about a reliable side channel. Record the exact response feature used to distinguish true from false.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[Blind SQL injection with conditional responses](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-responses)
