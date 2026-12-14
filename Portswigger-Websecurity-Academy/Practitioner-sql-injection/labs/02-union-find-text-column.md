# Lab Report: SQL injection UNION attack, finding a column containing text

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Data-type compatibility |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The application reflects UNION query results. The exercise supplies a marker string and asks the tester to identify which output column can contain text.

## Vulnerability summary

A UNION query needs compatible data types in corresponding output positions. A column that accepts a string marker can be useful for retrieving text-based values in later exercises.

## Lab methodology

1. Capture the category-filter request and send it to Repeater.
2. Establish the number of columns using the previous technique.
3. Place the lab-provided marker string in one UNION output position while keeping the remaining positions as NULL.
4. Move the marker through the remaining positions, preserving the total column count.
5. Identify the position where the marker is accepted and appears in the response.

## Key observation

A UNION query needs compatible data types in corresponding output positions. A column that accepts a string marker can be useful for retrieving text-based values in later exercises.

## Root cause

The application builds a database query using user-controlled input and returns results without safely isolating the input as data.

## Potential impact

Once a compatible text position is identified, additional database content may be retrievable depending on permissions and query behavior.

## Recommended remediation

Use prepared statements and avoid building SQL through concatenation. Review database permissions and do not expose unnecessary query results.

## Key takeaway

Matching the number of columns is only half the UNION requirement; corresponding data types must also be compatible.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection UNION attack, finding a column containing text](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text)
