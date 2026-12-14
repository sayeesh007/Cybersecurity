# Lab Report: SQL injection UNION attack, retrieving data from other tables

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Cross-table retrieval |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The product-category filter exposes UNION results. The training database contains a users table with username and password fields. The task is to retrieve the lab data and authenticate as the designated administrator account.

## Vulnerability summary

UNION can append a result set from another table when the column count and data types align. This turns an injection point in one feature into access to data from a different table.

## Lab methodology

1. Intercept the category-filter request and work in Repeater.
2. Confirm the original query column count.
3. Identify which output positions accept text.
4. In the lab context, use a UNION SELECT that requests the specified fields from the training users table.
5. Inspect the response for the returned rows and verify the intended account record.
6. Complete the lab objective using the Academy-provided account flow.

## Key observation

UNION can append a result set from another table when the column count and data types align. This turns an injection point in one feature into access to data from a different table.

## Root cause

Untrusted category input is concatenated into a query, while the application exposes the combined result set.

## Potential impact

Sensitive user data can be disclosed, potentially enabling account compromise if credentials or other secrets are stored in retrievable form.

## Recommended remediation

Parameterize values; restrict DB account access to only required tables/columns; store passwords using a strong password hash; keep credential verification in application logic.

## Key takeaway

A vulnerable read query can expose data beyond the feature that supplied the injection point.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection UNION attack, retrieving data from other tables](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)
