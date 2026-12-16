# Lab Report: Offline password cracking

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Learning path | Authentication vulnerabilities — Practitioner |
| Difficulty | Practitioner |
| Completion | Included in learner-reported 55/55 path completion |
| Main concept | A stolen cookie exposes a weak password hash that can be attacked offline; the lab chains this with stored XSS. |
| Primary tool | Burp Suite (Proxy, Repeater, and where appropriate Intruder/Decoder) |

## Objective

Understand how a weak password-derived cookie can expose a password hash and why offline guessing bypasses application-side login throttling.

## Vulnerability summary

A stolen cookie exposes a weak password hash that can be attacked offline; the lab chains this with stored XSS.

## Lab methodology

Inspect the Stay logged in cookie using the supplied account. The lab shows that it contains a username and a fast hash of the password. The scenario also includes a stored-XSS flaw in comments, which is used inside the training environment to demonstrate exposure of a victim cookie to the exploit server. Decode the lab cookie and assess the weak hash in the context of the exercise. Never collect or crack real user credentials.

## Key observation

The persistent cookie exposes a password verifier built with a fast general-purpose hash. After the lab’s cookie exposure, password guesses can be tested offline without sending requests to the login endpoint.

## Root cause

The application stores a password-derived value in a client-accessible cookie and uses an unsuitable fast hash. A separate XSS flaw enables the lab’s cookie exposure chain.

## Security impact

An attacker who obtains the hash can perform offline guessing at high speed, potentially recovering the password and gaining direct account access. XSS can also enable user-context actions even where cookies are HttpOnly.

## Recommended remediation

Store passwords with Argon2id, scrypt, or bcrypt using unique salts and suitable cost settings. Do not expose password hashes in cookies. Use random, revocable persistent tokens and prevent XSS with context-aware output encoding, safe templating, and robust sanitization where needed. Add CSP as defense in depth.

## Quick recap question

**Why does offline cracking bypass online login rate limiting, and why is a fast hash a poor password-storage choice?**

## Personal evidence / notes

- Screenshot or evidence reference (sanitized): _Add your own evidence if useful._
- Important request/response observation: _Add the behavior you personally observed._
- What I would test next: _Add one follow-up test or regression check._

## Official lab

[Offline password cracking](https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking)

> **Scope reminder:** This report is for the deliberately vulnerable PortSwigger training lab. Do not reproduce credential guessing, token collection, or account-access testing against real users or third-party systems without explicit written authorization. Never publish real credentials, cookies, password hashes, reset tokens, or personal data.
