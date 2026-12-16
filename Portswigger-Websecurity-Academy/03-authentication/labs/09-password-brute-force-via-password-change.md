# Lab Report: Password brute-force via password change

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | Password-change validation differences reveal whether a current-password guess is correct. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Inspect the password-change flow and identify whether validation order or error messages expose the validity of the current password.

## Vulnerability summary

Password-change validation differences reveal whether a current-password guess is correct.

## Lab methodology

Log in with the supplied training account and capture the password-change request. Inspect which fields identify the target account and how the application responds to different validation failures. In the lab, the request contains a client-supplied username and produces different messages for an incorrect current password versus a correct current password with mismatched new-password fields. Use only the provided candidate set and the designated lab request.

## Key observation

A response such as “New passwords do not match” indicates that the supplied current password passed its check, while another response indicates it did not. This creates an oracle for password guessing.

## Root cause

The endpoint performs validation in an order that leaks the current-password check and trusts a client-supplied identity field rather than deriving the account solely from the authenticated session.

## Security impact

An attacker may infer a victim’s current password through the password-change endpoint and then authenticate as that user.

## Recommended remediation

Derive the principal from server-side session state; ignore client-supplied username fields for identity decisions. Use consistent public error behavior, strict account-aware rate limits, re-authentication or step-up MFA, secure session handling, and alerting for suspicious password-change attempts.

## Quick recap question

**How can validation order and error messages turn a password-change endpoint into a password oracle?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Password brute-force via password change](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
