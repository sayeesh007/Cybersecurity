# Lab Report: Broken brute-force protection, IP block

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | A flawed IP-level failure counter can be reset by a successful login. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Understand why a nominal IP block does not reliably constrain repeated password guesses in the training lab.

## Vulnerability summary

A flawed IP-level failure counter can be reset by a successful login.

## Lab methodology

Inspect the login flow and identify the block threshold after consecutive failures. The lab demonstrates that a successful login to a separate valid test account resets the shared failure counter. In the designated lab only, the exercise alternates the known-good test login with a candidate attempt against the target account, keeping requests sequential so the reset is processed before the next guess.

## Key observation

The protection counts consecutive failures rather than maintaining a robust failure budget for the target account. A successful login unrelated to the target can reset the counter and permit further attempts.

## Root cause

The rate-limiter state is scoped or reset incorrectly. Success for one principal clears the IP-wide failure count even though attempts against another principal are still ongoing.

## Security impact

An attacker can continue credential guessing without reaching the intended block threshold. Similar logic can also produce unfair lockouts or inconsistent security decisions.

## Recommended remediation

Track attempts using multiple dimensions, including the target account and risk signals. A successful login for one user must not erase another account’s failure history. Use progressive delays, anomaly detection, MFA, and carefully tested proxy-aware source identification.

## Quick recap question

**Why should success for Account A never clear failed-login history for Account B?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
