# Lab Report: SQL injection attack, querying the database type and version on MySQL and Microsoft

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Database fingerprinting |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The category filter is injectable and the response displays UNION query results. The goal is to display the database version string.

## Vulnerability summary

Database fingerprinting helps identify which SQL dialect, functions, comments, and catalog views are likely to work. MySQL and Microsoft SQL Server commonly expose `@@version`, but the overall query context still matters.

## Lab methodology

1. Intercept the category-filter request and send it to Repeater.
2. Establish the original column count and locate a text-compatible output position.
3. Use syntax supported by the candidate engine to request the version string.
4. In this lab, verify the version expression against the MySQL / Microsoft SQL syntax described in the Academy material.
5. Confirm that the version value appears in the rendered response.

## Key observation

Database fingerprinting helps identify which SQL dialect, functions, comments, and catalog views are likely to work. MySQL and Microsoft SQL Server commonly expose `@@version`, but the overall query context still matters.

## Root cause

The same unsafe string construction that enables other UNION attacks allows a database-specific expression to be included in the query.

## Potential impact

Engine and version information can make subsequent database-specific attacks easier and reveal implementation details.

## Recommended remediation

Use parameterized statements, suppress detailed SQL errors, reduce database privileges, and avoid exposing diagnostic/version details to untrusted clients.

## Key takeaway

Fingerprint only as far as needed to understand the authorized test; do not overclaim an exact engine based on one ambiguous signal.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection attack, querying the database type and version on MySQL and Microsoft](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft)
