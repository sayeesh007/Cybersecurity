# Lab Report: Username enumeration via response timing

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | A measurable timing side channel reveals valid usernames. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Determine whether login response time differs depending on whether the submitted username belongs to an existing account, then complete the authorized lab exercise.

## Vulnerability summary

A measurable timing side channel reveals valid usernames.

## Lab methodology

Record repeated baseline login requests and compare the response-time distribution for candidate usernames while keeping other request data controlled. The lab makes processing time depend on password handling for a valid account. Its rate-limit behavior is also part of the scenario; any header manipulation should remain confined to the deliberately vulnerable lab. Repeat candidate outliers to distinguish a stable signal from network noise.

## Key observation

A valid username creates a repeatable response-time difference compared with invalid usernames. The timing signal can be used to narrow the candidate list before checking the lab password candidates.

## Root cause

The application performs materially different work for valid and invalid usernames, such as invoking password-hash verification only after account lookup succeeds.

## Security impact

Even when response messages are identical, an attacker may infer valid usernames and improve the efficiency of targeted attacks.

## Recommended remediation

Reduce account-dependent timing differences, use consistent verification paths where practical, apply account-aware throttling, and monitor anomalous authentication patterns. Never trust arbitrary client-supplied forwarded-IP headers; accept them only from trusted reverse proxies.

## Quick recap question

**How do you distinguish a real timing side channel from normal network jitter?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
