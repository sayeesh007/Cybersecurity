# Lab Report: Password reset poisoning via middleware

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | An untrusted forwarded-host header influences the absolute password-reset URL. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Determine how middleware and request headers affect the host used to generate a password-reset link.

## Vulnerability summary

An untrusted forwarded-host header influences the absolute password-reset URL.

## Lab methodology

Request a reset for the supplied training account and inspect the generated email link. Review whether the application accepts a forwarded-host header when constructing the absolute URL. In the lab, direct the reset-link host to the controlled exploit-server domain, trigger the workflow for the designated test user, and inspect the lab access log for the reset token. Complete the reset only within the Academy environment.

## Key observation

The generated reset URL uses a host value supplied in the request rather than a canonical trusted origin. A user following the poisoned link can send the reset token to the wrong host.

## Root cause

The application or middleware trusts an attacker-influenced `X-Forwarded-Host` (or equivalent) value when constructing security-sensitive absolute URLs.

## Security impact

A victim may disclose a password-reset token to an attacker-controlled domain, enabling account takeover if the token remains valid and is accepted.

## Recommended remediation

Build reset URLs from a canonical origin stored in trusted configuration. Configure reverse proxies to overwrite forwarding headers and accept them only from trusted proxy hops. Allowlist hostnames, use single-use high-entropy short-lived tokens, and invalidate tokens after use.

## Quick recap question

**Why should password-reset links be generated from trusted configuration rather than arbitrary request headers?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Password reset poisoning via middleware](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
