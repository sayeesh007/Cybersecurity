# Lab Report: 2FA broken logic

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | The second-factor verification step is not correctly bound to the identity and login transaction. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Review the two-factor workflow and identify whether the account being verified is controlled by client-influenced state rather than server-side pending-authentication state.

## Vulnerability summary

The second-factor verification step is not correctly bound to the identity and login transaction.

## Lab methodology

Log in with the supplied training account and map the transition from primary authentication to the second-factor page. Inspect the request and state that identify which account the code is associated with. In the lab, changing the account identifier used by the verification step demonstrates that the workflow can generate or validate a code for a different user. Test only within this intentionally vulnerable lab and complete its verification exercise.

## Key observation

The second-factor endpoint accepts account identity from a client-controlled value and does not adequately prove that the same account completed the primary credential step in the current transaction.

## Root cause

The application does not maintain a server-side pending-authentication record that binds the verified primary identity, MFA challenge, and current session transaction.

## Security impact

An attacker may bypass the intended first-factor requirement or complete MFA for an account they did not authenticate as, potentially resulting in account takeover.

## Recommended remediation

Keep pending-authentication state server-side and bind it to one principal and one login transaction. Never let a request parameter or cookie choose the account whose MFA code is checked. Enforce short expiry, attempt limits, replay prevention, and one-time use.

## Quick recap question

**What data must be bound together in a secure two-factor login transaction?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[2FA broken logic](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
