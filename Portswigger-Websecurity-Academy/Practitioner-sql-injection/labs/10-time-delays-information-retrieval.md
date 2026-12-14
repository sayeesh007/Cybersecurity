# Lab Report: Blind SQL injection with time delays and information retrieval

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection |
| Difficulty | Practitioner |
| Progress | Included in the learner-reported 51/51 completed learning path |
| Main concept | Time-based inference |
| Primary tool | Burp Suite (Proxy / Repeater; Intruder or Collaborator where required) |

## Objective

The application executes a SQL query containing the tracking cookie synchronously, but the result and errors do not affect the response. A conditional database delay can be used as an inference channel.

## Vulnerability summary

If the query is synchronous, a database delay can create a measurable difference in HTTP response time. Conditional delay allows boolean inference even when result rows and errors are invisible.

## Lab methodology

1. Capture a baseline request and measure typical response time over several attempts.
2. In the authorized lab, verify that a controlled unconditional delay is reflected in response time.
3. Compare a true condition with a false condition to validate conditional timing.
4. Use the timing oracle to test the target record and determine the value length.
5. Test characters at each position with controlled requests, observing response timing.
6. Complete the lab objective through the Academy login workflow.

## Key observation

If the query is synchronous, a database delay can create a measurable difference in HTTP response time. Conditional delay allows boolean inference even when result rows and errors are invisible.

## Root cause

The tracking cookie is used unsafely in a database query that can execute a time-delay function.

## Potential impact

Repeated timing tests can disclose sensitive values. Time-based exploitation can also consume server resources and cause availability impact if abused.

## Recommended remediation

Use parameterized SQL, limit query execution time, minimize DB privileges, monitor unusual repeated requests, and avoid synchronous work where it is not needed.

## Key takeaway

Timing is noisy. Compare multiple baselines and test samples, keep request volume low, and do not interpret one slow response as proof.

## Evidence to add from your own lab run

- [ ] Sanitized baseline request/response (remove session cookies and unique tokens).
- [ ] Sanitized test request and the specific response difference / Collaborator evidence.
- [ ] One-sentence confirmation of the Academy lab completion state.
- [ ] Any troubleshooting note or database-specific behavior you observed.

## Official lab

[Blind SQL injection with time delays and information retrieval](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays-info-retrieval)
