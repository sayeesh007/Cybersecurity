# Lab Report: Blind SQL injection with out-of-band interaction

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | OAST / DNS interaction |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The application executes a query containing the tracking cookie asynchronously and does not expose useful output in the normal response. The goal is to trigger a DNS lookup to the Academy-supported Collaborator domain.

## Vulnerability summary

OAST provides a signal outside the browser response. A DNS callback demonstrates that the vulnerable query caused an external interaction, even if the query runs asynchronously.

## Lab methodology

1. Capture the request containing the tracking cookie.
2. Configure the Academy lab and Collaborator workflow as required.
3. Use a database-specific expression in the lab that attempts a controlled external name lookup.
4. Insert the Collaborator-provided domain into the designated lab request.
5. Poll the Collaborator client and inspect whether a DNS interaction was received.
6. Record the interaction type and time, without publishing private callback tokens.

## Key observation

OAST provides a signal outside the browser response. A DNS callback demonstrates that the vulnerable query caused an external interaction, even if the query runs asynchronously.

## Root cause

The application passes untrusted input into a query that can invoke a database feature capable of generating an external interaction.

## Potential impact

The flaw may enable internal network discovery or information disclosure through a controlled callback channel.

## Recommended remediation

Parameterize inputs, restrict database network egress, disable unnecessary database network functions, enforce egress allowlists, and monitor unexpected DNS/HTTP traffic.

## Key takeaway

A callback proves interaction only. It does not prove that arbitrary data was exfiltrated. Some Academy OAST labs require Burp Suite Professional / Collaborator.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[Blind SQL injection with out-of-band interaction](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band)
