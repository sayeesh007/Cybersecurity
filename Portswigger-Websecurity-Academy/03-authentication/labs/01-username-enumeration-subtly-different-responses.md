# Lab Report: Username enumeration via subtly different responses

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | Subtle response-body differences disclose whether a username exists. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Identify a valid username from a candidate list, then verify the issue by using the lab-provided password list and completing the sign-in flow.

## Vulnerability summary

Subtle response-body differences disclose whether a username exists.

## Lab methodology

Capture a normal failed login in Burp Proxy and send the request to Repeater/Intruder in the training lab. Compare responses for candidate usernames using body length and a focused response-text extraction. Inspect outliers closely; a subtle formatting difference such as a trailing space or punctuation can be the account-existence signal. Once the valid username is isolated, assess the password behavior using only the lab-provided candidates.

## Key observation

One account produces a subtly different error response even though the visible message appears almost identical. A follow-up successful authentication confirms the valid account and password in the lab.

## Root cause

The authentication handler returns account-dependent response content for invalid credentials, allowing an external observer to distinguish a valid username from an invalid one.

## Security impact

An attacker can build a list of valid accounts, reduce uncertainty for password attacks, and target specific users with phishing or credential stuffing.

## Recommended remediation

Return the same public message, status, response structure, and broadly comparable processing path for all failed logins. Keep detailed diagnostics in protected logs. Apply layered throttling and monitoring.

## Quick recap question

**Why can a single trailing space or punctuation difference become an authentication vulnerability?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
