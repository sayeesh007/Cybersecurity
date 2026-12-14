# Lab Report: SQL injection with filter bypass via XML encoding

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | XML entity encoding / filter discrepancy |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The stock-check feature sends XML. A SQL injection flaw is present in a value inside the XML request, but a WAF blocks obvious SQL syntax. The exercise demonstrates an XML-encoding approach to bypass that filter and validate the SQLi.

## Vulnerability summary

The filter and the XML parser may interpret the same data at different stages. If filtering occurs before decoding while SQL execution occurs after decoding, an encoding mismatch can allow blocked syntax to reach the database.

## Lab methodology

1. Inspect the stock-check request and confirm that the relevant value is transmitted inside XML.
2. Send the request to Repeater and test whether the value is evaluated by the application.
3. Establish the query result shape using safe, controlled probes in the lab.
4. Observe the filter response when obvious SQL syntax is sent.
5. Encode the test expression using XML entities through the lab-recommended encoding workflow.
6. Verify that the parser decodes the value downstream and the SQL query processes it.
7. Use the established one-column result context to validate the lab’s intended data-retrieval objective.

## Key observation

The filter and the XML parser may interpret the same data at different stages. If filtering occurs before decoding while SQL execution occurs after decoding, an encoding mismatch can allow blocked syntax to reach the database.

## Root cause

The application relies on a fragile keyword/filter control and still concatenates the parsed XML value into SQL.

## Potential impact

Bypassing a filter can permit retrieval of sensitive records. The lab also demonstrates why a WAF is not a substitute for fixing the query-construction flaw.

## Recommended remediation

Parse and normalize input consistently before validation; use parameterized SQL; avoid blacklist filters; apply allowlists to expected business values; treat WAF controls as defense in depth.

## Key takeaway

The security failure is not “XML encoding is dangerous”; it is the mismatch between filter processing and downstream parsing combined with unsafe SQL construction.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[SQL injection with filter bypass via XML encoding](https://portswigger.net/web-security/sql-injection/lab-sql-injection-with-filter-bypass-via-xml-encoding)
