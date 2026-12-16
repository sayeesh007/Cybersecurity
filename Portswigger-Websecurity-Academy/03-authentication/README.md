# Authentication vulnerabilities — Practitioner

A structured study and lab-report collection for the **PortSwigger Web Security Academy — Authentication vulnerabilities** Practitioner learning path.

**Progress recorded:** 55/55 learning checkpoints completed (learner-reported). The learning path contains lessons and labs; it is not a list of 55 separate practical labs. The current official path lists nine Practitioner-labelled labs, all documented individually in this folder.

## Start here

1. [Quick revision](QUICK-REVISION.md) — high-yield concepts and defensive controls.
2. [Detailed notes](notes.md) — explanations of password-based login, MFA, persistent authentication, password recovery, and secure design.
3. [Learning-path checklist](LEARNING-PATH-CHECKLIST.md) — all 55 checkpoints grouped exactly as shown in the learning path.
4. [Practitioner lab reports](labs/) — one concise report per Practitioner-labelled lab.

## Lab report index

| # | Practitioner lab | Main concept | Report |
|---:|---|---|---|
| 1 | Username enumeration via subtly different responses | Response content differences | [Open](labs/01-username-enumeration-subtly-different-responses.md) |
| 2 | Username enumeration via response timing | Timing side channel | [Open](labs/02-username-enumeration-response-timing.md) |
| 3 | Broken brute-force protection, IP block | Incorrect failure-counter logic | [Open](labs/03-broken-brute-force-protection-ip-block.md) |
| 4 | Username enumeration via account lock | Lockout behavior as an oracle | [Open](labs/04-username-enumeration-account-lock.md) |
| 5 | 2FA broken logic | Identity binding between authentication steps | [Open](labs/05-2fa-broken-logic.md) |
| 6 | Brute-forcing a stay-logged-in cookie | Weak persistent-login token construction | [Open](labs/06-brute-forcing-stay-logged-in-cookie.md) |
| 7 | Offline password cracking | Weak password hash exposure | [Open](labs/07-offline-password-cracking.md) |
| 8 | Password reset poisoning via middleware | Host-header trust in reset URLs | [Open](labs/08-password-reset-poisoning-via-middleware.md) |
| 9 | Password brute-force via password change | Password-change workflow side channel | [Open](labs/09-password-brute-force-via-password-change.md) |

## Existing Apprentice material

The parent directory contains the earlier Apprentice [notes](../notes.md) and [lab reports](../labs/). Those files are retained and are not repeated here.

## Key areas covered

- Username enumeration through message differences, timing, and account lock behavior.
- Brute-force defenses and their failure modes.
- Multi-factor authentication flow integrity.
- Persistent login and remember-me cookies.
- Password storage and offline cracking risk.
- Password reset token handling and reset-link poisoning.
- Password-change workflow weaknesses.
- Defensive design, monitoring, and secure implementation.

## Ethical and reporting notes

All testing must remain within PortSwigger's deliberately vulnerable training labs, systems you own, or systems for which you have explicit written authorization. Do not test real users' accounts or reuse lab techniques against third-party services. Never commit real passwords, session cookies, reset tokens, hashes, email addresses, or private screenshots to a public repository.

Lab reports describe the vulnerable behavior and the learning objective. Add your own sanitized screenshots, exact observations, and timestamps only when useful; do not present generic expected behavior as personal evidence.

## Official resources

- [Authentication vulnerabilities learning path](https://portswigger.net/web-security/learning-paths/authentication-vulnerabilities)
- [Authentication topic](https://portswigger.net/web-security/authentication)
- [Authentication labs](https://portswigger.net/web-security/all-labs#authentication)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
