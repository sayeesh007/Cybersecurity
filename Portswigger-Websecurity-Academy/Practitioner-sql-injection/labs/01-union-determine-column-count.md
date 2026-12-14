# Lab Report: SQL injection UNION attack, determining the number of columns returned by the query

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Column-count discovery |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The product-category filter is vulnerable to SQL injection and the query results are reflected in the response. The exercise is to determine how many columns the original SELECT returns.

## Vulnerability summary

A UNION query must return the same number of columns as the original query. A mismatch generally causes an error or another observable change. NULL is useful during this phase because it is compatible with many column types.

## Lab methodology

1. Capture the normal category-filter request and identify the parameter.
2. Send it to Burp Repeater to preserve a stable baseline.
3. Use a controlled UNION SELECT with NULL expressions and increase the number of expressions until the response behavior indicates a matching column count.
4. Alternatively, use ORDER BY index probes and observe where the query behavior changes.
5. Record the inferred count and verify the result with a repeat request.

## Key observation

A UNION query must return the same number of columns as the original query. A mismatch generally causes an error or another observable change. NULL is useful during this phase because it is compatible with many column types.

## Root cause

Unsafe incorporation of the category value into SQL allows query structure to be altered.

## Potential impact

Information disclosure may follow once the result-set shape is known and other conditions are met.

## Recommended remediation

Use parameterized SQL for category values. Keep dynamic query structure server-controlled and restrict the database account to required permissions.

## Key takeaway

Do not start enumerating tables until the original result-set width is understood.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection UNION attack, determining the number of columns returned by the query](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns)
