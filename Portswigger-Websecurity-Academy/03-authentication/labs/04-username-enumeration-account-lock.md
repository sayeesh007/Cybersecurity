# Lab Report: Username enumeration via account lock

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | Account-lock behavior can act as an oracle for valid usernames. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Identify how the lockout workflow reveals a valid account and how the lab's response differences expose the password result.

## Vulnerability summary

Account-lock behavior can act as an oracle for valid usernames.

## Lab methodology

Compare the behavior of invalid and candidate usernames under the lab’s lockout policy. Repeated attempts cause an account-specific lockout message for a valid username, while invalid usernames follow a different response path. The exercise then uses the lab-provided candidate password set to validate the identified account. Allow the temporary lock to expire before the final lab login.

## Key observation

One candidate username produces a lockout-specific response and a distinct response length/message, identifying an existing account. The password phase exposes a separate response difference when the correct credential is supplied.

## Root cause

Lockout state and error handling are tied to account existence and are externally observable. The lockout mechanism is therefore leaking identity information.

## Security impact

An attacker can enumerate accounts and may also deliberately lock legitimate users out, creating a denial-of-service condition.

## Recommended remediation

Avoid account-specific public lockout messages. Apply risk-based throttling and generic errors. Avoid permanent or easily triggered account lockouts; provide secure recovery and alert users about suspicious attempts.

## Quick recap question

**How can an account-lock feature create both an enumeration flaw and a denial-of-service risk?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Username enumeration via account lock](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
