# Lab Report: SQL injection attack, listing the database contents on non-Oracle databases

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Schema enumeration |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The injectable category filter returns UNION query results. The goal is to locate the table and columns that contain user credentials, then verify the designated administrator login in the training environment.

## Vulnerability summary

Non-Oracle engines commonly expose schema metadata through `information_schema.tables` and `information_schema.columns`. Metadata enumeration makes it possible to discover unknown table and column names rather than guessing them.

## Lab methodology

1. Determine the original query column count and identify text-compatible positions.
2. Query the non-Oracle metadata catalog to enumerate table names.
3. Identify the lab table that appears to hold user credentials.
4. Query metadata for the columns belonging to that table.
5. Retrieve only the fields required by the lab objective and inspect the response.
6. Validate the exercise using the Academy account workflow.

## Key observation

Non-Oracle engines commonly expose schema metadata through `information_schema.tables` and `information_schema.columns`. Metadata enumeration makes it possible to discover unknown table and column names rather than guessing them.

## Root cause

User-controlled input is incorporated into a SQL query whose result set is returned to the client; the DB account can read more schema/data than the feature should expose.

## Potential impact

Schema and credential disclosure may lead to account takeover or broader data exposure.

## Recommended remediation

Use prepared statements and least-privilege database identities. Separate application roles and avoid granting broad metadata/data access where it is unnecessary.

## Key takeaway

Database catalog views differ by engine. Identify the dialect before choosing enumeration syntax.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection attack, listing the database contents on non-Oracle databases](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-non-oracle)
