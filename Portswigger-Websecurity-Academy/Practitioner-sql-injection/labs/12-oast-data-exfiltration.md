# Lab Report: Blind SQL injection with out-of-band data exfiltration

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Out-of-band data exfiltration |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The asynchronous query does not affect the visible page response, but the database can initiate an external interaction. The database contains a users table, and the lab demonstrates that a value can be carried in the external interaction.

## Vulnerability summary

This extends OAST from interaction detection to demonstrating that database-derived content can be transferred through an external callback. It is a more serious impact than a generic DNS lookup.

## Lab methodology

1. Confirm the tracking-cookie injection point in the designated Academy lab.
2. Establish a controlled Collaborator endpoint supplied by Burp.
3. Use the lab-specific database technique to make a selected value influence the outbound callback name or request.
4. Poll Collaborator and inspect the DNS/HTTP interaction details.
5. Verify that the callback contains the expected lab-derived evidence, then complete the Academy account objective.
6. Keep evidence sanitized: redact session data, unique callback identifiers, and credentials from public write-ups.

## Key observation

This extends OAST from interaction detection to demonstrating that database-derived content can be transferred through an external callback. It is a more serious impact than a generic DNS lookup.

## Root cause

Untrusted cookie input is incorporated into a SQL query, and the database context allows an external interaction that includes query-derived data.

## Potential impact

Sensitive database values may be exposed outside the application even when the page response is unchanged.

## Recommended remediation

Use parameterized SQL, restrict database egress, disable unneeded external lookup functions, segment database networks, and monitor DNS/HTTP egress.

## Key takeaway

Distinguish proof of callback from proof of data transfer. This Academy lab requires the default public Burp Collaborator server and Burp Suite Professional according to the lab instructions.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[Blind SQL injection with out-of-band data exfiltration](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration)
