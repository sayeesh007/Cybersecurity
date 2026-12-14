# Lab Report: SQL injection UNION attack, retrieving multiple values in a single column

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | String concatenation |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

This exercise demonstrates a case where the injectable query exposes only one useful output column. Multiple fields must be combined into one string so they can be observed together.

## Vulnerability summary

When only one column is available, concatenation can package multiple fields into one returned string. Concatenation syntax is database-dependent, and delimiter choice matters.

## Lab methodology

1. Identify the category-filter injection point and confirm the result-set shape.
2. Determine that only one returned column is useful for text output.
3. Use the database engine’s supported string-concatenation method to combine the required fields.
4. Add a delimiter between values so the returned string can be parsed unambiguously.
5. Inspect the lab response and verify that the values are distinguishable.

## Key observation

When only one column is available, concatenation can package multiple fields into one returned string. Concatenation syntax is database-dependent, and delimiter choice matters.

## Root cause

The application returns results from a query whose structure can be modified by untrusted input.

## Potential impact

Multiple sensitive fields can be exposed even when only one output column is suitable for displaying text.

## Recommended remediation

Prevent SQL injection with parameterized queries. Restrict access to sensitive columns and avoid returning unnecessary fields.

## Key takeaway

Remember the engine-specific concatenation operators: `||`, `+`, and `CONCAT()` are not interchangeable.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection UNION attack, retrieving multiple values in a single column](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column)
