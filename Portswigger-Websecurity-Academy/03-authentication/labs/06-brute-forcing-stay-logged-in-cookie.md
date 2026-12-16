# Lab Report: Brute-forcing a stay-logged-in cookie

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | A persistent-login cookie derived from a predictable password hash can be guessed. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Inspect the remember-me cookie construction and understand why a reproducible, password-derived cookie is not a secure persistent credential.

## Vulnerability summary

A persistent-login cookie derived from a predictable password hash can be guessed.

## Lab methodology

Enable the lab’s Stay logged in option on the supplied account and inspect the cookie in Burp Inspector/Decoder. The lab reveals a Base64-wrapped value containing the username and a fast password hash. Confirm the format using the test account, then assess the candidate values in the authorized lab and use the authenticated-only account-page response as the success indicator.

## Key observation

The cookie is predictable from a username and a fast password hash. A candidate password can therefore be transformed into a candidate cookie without interacting with the normal password form.

## Root cause

The application uses a deterministic, weakly protected value as a long-lived authentication credential instead of a random, server-verifiable token.

## Security impact

A guessed or exposed cookie can provide persistent account access and may remain useful beyond the original browser session.

## Recommended remediation

Generate high-entropy random tokens independent of passwords. Store a verifier or token hash server-side, rotate tokens, support revocation, expire them, and set Secure, HttpOnly, and appropriate SameSite attributes. Avoid MD5/SHA-1 and never place password hashes in cookies.

## Quick recap question

**Why is a random server-side remember-me token safer than Base64(username + password hash)?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Brute-forcing a stay-logged-in cookie](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
