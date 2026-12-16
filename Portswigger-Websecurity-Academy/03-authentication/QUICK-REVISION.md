# Authentication vulnerabilities — Quick Revision

A fast recap of the highest-value ideas from the Practitioner learning path.

## 1. One-line definitions

| Concept | Remember it as |
|---|---|
| Authentication | Proving who a user is |
| Authorization | Deciding what that identity may access or do |
| Username enumeration | Learning whether an account identifier exists |
| Brute force | Repeatedly testing credential candidates |
| Password spraying | Testing a small set of common passwords across many accounts |
| Credential stuffing | Reusing leaked username/password pairs from other services |
| Account lockout | Restricting an account after a failure threshold |
| Rate limiting | Restricting request or attempt frequency/budget |
| MFA | Combining independent authentication factor categories |
| Persistent login | A credential that restores authentication across browser sessions |
| Offline cracking | Guessing locally after obtaining a password hash/verifier |
| Password reset poisoning | Influencing a reset link so its token is sent to an attacker-controlled destination |

## 2. Username enumeration signals

Look for differences in:

- Error wording, punctuation, whitespace, and formatting.
- Response body length or status code.
- Redirects, cookies, and subsequent workflow behavior.
- Response time caused by different internal verification work.
- Account lockout messages or rate-limit state.

**Defense:** make failed-authentication responses indistinguishable to the user and reduce measurable timing differences. Keep useful details in protected logs.

## 3. Brute-force protection — common design mistakes

- Relying only on IP address.
- Trusting client-supplied forwarding headers.
- Resetting a target account's failure counter after an unrelated successful login.
- Locking accounts in a way that leaks account existence or enables denial of service.
- Not detecting distributed password spraying or credential stuffing.

**Defense:** layered account-aware throttling, progressive delays, risk-based checks, MFA, monitoring, and trusted proxy configuration. Do not let a successful login to one identity clear failure state for another identity.

## 4. MFA must be one server-side transaction

- Verify password first.
- Create pending MFA state on the server and bind it to the verified account.
- Bind the OTP challenge to that account and transaction.
- Apply expiry, attempt limits, one-time use, and replay prevention.
- Create the authenticated session only after all required factors succeed.

A user ID supplied in a cookie or parameter must not decide whose second factor is being validated.

## 5. Persistent login and password storage

- Base64 is encoding, not encryption.
- Do not construct remember-me cookies from `username + fast_hash(password)`.
- Do not store password hashes in client-visible cookies.
- Use high-entropy random tokens, server-side token records/verifiers, rotation, expiry, and revocation.
- Store passwords with Argon2id, scrypt, or bcrypt using unique salts and appropriate cost settings — never MD5 or SHA-1.
- `HttpOnly` limits direct JavaScript cookie reads; it does not make an XSS flaw harmless.

## 6. Password reset and password change

**Reset flow:** random, single-use, short-lived token; bind to account; invalidate after use; use a canonical configured host; don't trust arbitrary `Host` / `X-Forwarded-Host` headers.

**Password change:** derive account identity from the server-side session; verify current password or step-up MFA; use generic failure behavior; throttle attempts; notify the user; invalidate affected sessions when appropriate.

## 7. Lab memory map

| Practitioner lab | Core lesson |
|---|---|
| Subtly different responses | Even whitespace or punctuation can disclose a valid username. |
| Response timing | Account-dependent processing can reveal username validity through repeatable time differences. |
| Broken brute-force protection, IP block | Incorrect counter-reset logic can make a nominal block ineffective. |
| Username enumeration via account lock | A lockout-specific response can confirm that an account exists. |
| 2FA broken logic | The second-factor step was not securely bound to the intended identity and login flow. |
| Brute-forcing a stay-logged-in cookie | A predictable cookie derived from a fast password hash is guessable. |
| Offline password cracking | A leaked weak password hash can be attacked offline; the lab also chains an XSS flaw to expose the cookie. |
| Password reset poisoning via middleware | An untrusted forwarded-host header influences the absolute reset URL. |
| Password brute-force via password change | Different validation messages disclose whether a current-password guess is correct. |

## 8. Defenses to memorize

| Risk | Strong control |
|---|---|
| Username enumeration | Uniform responses and timing-aware design |
| Online guessing | Layered, account-aware throttling and monitoring |
| Lockout abuse | Risk-based throttling and safe recovery, not permanent lockout alone |
| MFA bypass | Server-side pending-auth state tied to user and transaction |
| Weak remember-me | Random, high-entropy, revocable server-side tokens |
| Offline password cracking | Argon2id/scrypt/bcrypt with unique salts and cost factors |
| Reset-link poisoning | Canonical configured origin; trusted proxy headers only |
| Password-change enumeration | Session-bound identity and generic validation responses |

## 9. 60-second interview answers

**Why is username enumeration a risk?** It gives attackers a validated account list, making targeted password attacks and social engineering easier.

**Why is IP-only throttling weak?** Clients can be distributed across networks, and proxy headers can be spoofed if trusted incorrectly. Controls should include account-aware and behavioral signals.

**What makes MFA secure?** Every factor must be verified for the same user and pending authentication transaction, with expiry, attempt limits, and replay prevention.

**Why is MD5 unsuitable for passwords?** It is designed to be fast, making large-scale offline guessing inexpensive. Use a password hashing algorithm designed to be slow and configurable.

**How does reset poisoning happen?** The app uses an attacker-influenced Host/forwarded-host value to generate a reset URL, potentially sending the victim's token to the wrong domain.

## Final self-check

- [ ] Explain all nine Practitioner labs without relying on walkthrough text.
- [ ] Identify what information each observable difference reveals.
- [ ] Explain how every auth step is bound to a user and transaction.
- [ ] Describe secure password storage and remember-me token design.
- [ ] Explain reset poisoning and the trust boundary around proxy headers.
- [ ] Recommend layered mitigations and how to test the fix.
