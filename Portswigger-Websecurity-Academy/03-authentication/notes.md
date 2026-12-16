# Authentication vulnerabilities — Practitioner Study Notes

> Companion notes for the PortSwigger Web Security Academy Authentication vulnerabilities path. Keep these notes as a revision aid; use the linked lab reports and the official Academy material for hands-on detail.

## 1. Authentication fundamentals

### Authentication vs authorization

- **Authentication (AuthN):** establishes the identity of a user, service, or device.
- **Authorization (AuthZ):** determines what an authenticated identity is permitted to do.
- A successful login must not be treated as permission to access every account, object, or administrative function.

### Authentication factors

Authentication factors are commonly grouped as:

1. **Knowledge:** something the user knows, such as a password or PIN.
2. **Possession:** something the user has, such as a hardware security key or authenticator device.
3. **Inherence:** something the user is, such as a biometric characteristic.

Using two passwords is not multi-factor authentication because both are knowledge factors. MFA combines independent factor categories.

### How authentication flaws arise

Common causes include:

- Inconsistent identity checks across login, MFA, password reset, password change, and remember-me features.
- Treating user-controlled parameters, cookies, headers, or hidden form fields as trusted identity state.
- Different error messages, response lengths, redirects, or timings for valid and invalid usernames.
- Weak password policies, weak password storage, and insufficient rate limiting.
- Predictable, reusable, long-lived, or poorly bound tokens.
- Reset links built using untrusted Host or forwarded-host headers.
- Account recovery and supplementary features receiving less security attention than the main login form.

### Impact

Authentication vulnerabilities can cause account takeover, unauthorized access to sensitive data, privilege abuse, identity impersonation, persistence after logout, and compromise of linked accounts. Impact depends on the account's privileges and the application's trust relationships.

## 2. Password-based login vulnerabilities

### Brute-force attacks

A brute-force attack tests candidate credentials against an authentication mechanism. Two common forms are:

- **Username enumeration:** discovering which account identifiers are valid.
- **Password guessing:** testing candidate passwords against a known account.

Credential stuffing is different: it reuses username/password pairs exposed in unrelated breaches. Password spraying tests a small number of common passwords across many accounts. Both can bypass simplistic per-account or per-IP controls.

### Username enumeration signals

A login endpoint may disclose account existence through:

- Different error text or punctuation (including trailing whitespace or subtle formatting differences).
- Different response body lengths or status codes.
- Redirect differences or application behavior.
- Different response times caused by account lookup or password-hash processing.
- Account-lockout messages that only occur for existing usernames.

**Testing principle:** compare repeated baseline and test requests in a controlled lab. A timing difference must be repeatable and not explained by network jitter, caching, load, or unrelated processing.

**Defensive principle:** use a consistent public response for failed authentication and design the internal verification flow to avoid obvious timing differences. Avoid revealing whether the username or password was incorrect.

### Brute-force protection

Useful layered controls include:

- Per-account throttling with progressive delays.
- Source, device, and network risk signals used together rather than relying on one identifier.
- Temporary step-up verification or CAPTCHA where appropriate.
- MFA and breached-password screening.
- Detection for password spraying, credential stuffing, distributed attempts, and unusual login patterns.
- Alerting and audit trails without storing plaintext passwords.

Avoid simplistic lockout-only defenses. Attackers may use lockout to deny service to legitimate users, distribute attempts across sources, or exploit counter-reset logic. A successful login to one account should not reset failed-attempt state for a different account.

### Account lockout and rate limiting

- **Account lockout** blocks or restricts an account after a threshold of failures. It can reveal valid usernames if only existing accounts enter the locked state.
- **Rate limiting** controls request frequency or attempt budgets. It should be robust across relevant dimensions and resistant to spoofable client-supplied headers.
- Do not blindly trust `X-Forwarded-For` or similar headers from arbitrary clients. Only accept forwarded client identity from correctly configured, trusted reverse proxies.
- Prefer risk-adaptive controls and recovery mechanisms over permanent lockouts that attackers can trigger against victims.

### HTTP Basic authentication

HTTP Basic authentication sends a Base64-encoded `username:password` value in the Authorization header. Base64 is encoding, not encryption. Basic authentication must be protected by HTTPS, and credentials should not be exposed through logs, URLs, or insecure intermediaries. Use appropriate rate limiting and modern authentication design.

## 3. Multi-factor authentication (MFA)

### Two-factor authentication flow

A secure MFA flow should:

1. Verify the primary credential.
2. Create a server-side pending-authentication state tied to the verified user and current login transaction.
3. Issue or validate the second factor for that same identity and transaction.
4. Enforce expiration, attempt limits, replay prevention, and one-time use.
5. Create the fully authenticated session only after every required factor succeeds.

### Common MFA weaknesses

- A second-factor endpoint can be accessed without a successful first factor.
- A user identifier in a request parameter or cookie can change whose code is verified.
- The server does not bind the second factor to the account and pending login transaction.
- Codes have a small search space but no meaningful attempt limit or throttling.
- Codes are reusable, long-lived, or accepted after a transaction has expired.
- Recovery and fallback flows are weaker than the primary MFA flow.

### Defenses

- Store the pending user identity and authentication state server-side.
- Bind each OTP challenge to one user, one transaction, and a short expiry.
- Limit attempts and invalidate a challenge after success or threshold failure.
- Prevent replay and use secure OTP generation and verification.
- Protect enrollment, reset, recovery, and device-replacement workflows to the same standard as login.
- Prefer phishing-resistant factors such as passkeys or hardware security keys where feasible.

## 4. Other authentication mechanisms

### Persistent login / remember-me cookies

A persistent login cookie is a credential. It must not be treated as harmless convenience metadata.

Weak designs include:

- Encoding a username and a fast, unsalted password hash in a cookie.
- Predictable or low-entropy token values.
- Long-lived tokens without rotation or revocation.
- Tokens not bound to a server-side record or proper device/session context.
- Cookies missing appropriate `Secure`, `HttpOnly`, and `SameSite` attributes.

**Safer design:** generate a cryptographically random, high-entropy token; store only a verifier or hash server-side; rotate on use; support revocation; expire it; and set secure cookie attributes. Do not derive a persistent token directly from a password.

### Password storage and offline cracking

If an attacker obtains a password hash, they can test guesses offline without triggering the application's online rate limits. Fast general-purpose hashes such as MD5 or SHA-1 are unsuitable for password storage.

Use a purpose-built password hashing function such as **Argon2id**, **scrypt**, or **bcrypt** with a unique salt and appropriately configured cost parameters. Keep password hashes out of cookies and client-visible locations. Never submit real user hashes to public lookup sites or commit them to source control.

### Cross-site scripting and session-token exposure

An XSS flaw may allow an attacker to access data exposed to page JavaScript. `HttpOnly` prevents direct JavaScript access to a cookie, but it does not eliminate all consequences of XSS: scripts may still perform actions as the user. Prevent XSS with context-aware output encoding, safe templating, robust sanitization where HTML is intentionally accepted, and defense-in-depth controls such as CSP.

### Password reset workflows

A secure password reset process should:

- Use a high-entropy, cryptographically random, single-use token.
- Bind the token to one account and one purpose.
- Expire tokens quickly and invalidate them after use or a new reset request.
- Avoid revealing whether an account exists.
- Build reset URLs from a canonical configured origin, not untrusted request headers.
- Accept forwarded headers only from trusted proxies with strict configuration.
- Notify the user of a reset and invalidate or review existing sessions as appropriate.
- Avoid sending passwords by email; use a reset link and let the user choose a new password.

### Host-header / forwarded-host poisoning in reset links

If an application uses a client-controlled `Host`, `X-Forwarded-Host`, or similar header to build an absolute password-reset URL, an attacker may influence the destination domain in the email. A victim who follows the poisoned link may disclose the reset token to an attacker-controlled host.

**Defense:** use a canonical origin from trusted configuration, validate hosts against an allowlist, configure reverse proxies to overwrite forwarded headers, and never trust arbitrary client-supplied forwarding headers.

### Password change functionality

Password-change endpoints should derive the account identity from the authenticated server-side session, not a hidden `username` field. Re-authenticate using the current password or step-up MFA for sensitive changes. Ensure validation and response logic do not reveal whether a guessed current password was correct. Apply rate limits, logging, notification, and session invalidation policies.

## 5. Preventing attacks on authentication mechanisms

### Credentials and user behavior

- Require long, unique passwords and support password managers.
- Screen new passwords against known-compromised password lists.
- Never store or log plaintext passwords.
- Use secure password reset rather than emailing passwords.
- Educate users without relying on user awareness as the main security control.

### Avoid username enumeration

- Use a consistent response body and status for failed login, reset, and account-recovery requests.
- Avoid account-specific differences in response timing, length, redirects, and lockout behavior.
- Keep detailed diagnostics in protected server logs, not public responses.

### Verification logic

- Treat each authentication step as a state machine with explicit, server-side transitions.
- Bind credentials, MFA challenges, reset tokens, and sessions to the correct identity and transaction.
- Reject skipped, repeated, expired, out-of-order, or cross-account steps.
- Test every supplementary feature: remember-me, password change, password reset, recovery codes, device enrollment, and logout.

### Session and cookie hardening

- Use unpredictable session IDs and rotate them after authentication and privilege changes.
- Invalidate server-side sessions on logout, password reset, and relevant security events.
- Set `Secure`, `HttpOnly`, and appropriate `SameSite` attributes.
- Use short, risk-appropriate lifetimes and refresh-token rotation/reuse detection where applicable.
- Protect against CSRF on state-changing account operations.

## 6. Practical authentication testing workflow

1. Map all identity entry points: login, MFA, remember-me, reset, change-password, account recovery, and third-party login.
2. Capture baseline requests for valid and invalid test accounts in the authorized environment.
3. Compare status codes, response length, message content, redirects, cookies, and timing.
4. Inspect whether each workflow step is bound to the same user and server-side transaction.
5. Review token format, entropy, expiry, reuse, rotation, and revocation behavior.
6. Evaluate lockout and throttling logic without causing denial of service.
7. Document evidence, impact, root cause, and actionable remediation.
8. Re-test after fixes and record regression coverage.

## 7. Fast concept comparison

| Concept | Key distinction |
|---|---|
| Authentication vs authorization | Identity verification vs permission checking |
| Username enumeration vs password brute force | Finding valid account IDs vs guessing their secrets |
| Password spraying vs credential stuffing | Few common passwords across many accounts vs reusing breached pairs |
| Account lockout vs rate limiting | Account restriction after failures vs controlling attempt frequency/budget |
| 2FA vs MFA | Two factors vs two or more factors; factors must be from different categories |
| OTP vs recovery code | Short-lived generated code vs backup credential intended for recovery |
| Session cookie vs remember-me token | Current session identifier vs persistent re-authentication credential |
| Online guessing vs offline cracking | Requests to the application vs local guesses against an obtained verifier/hash |
| Password reset poisoning vs reset-token guessing | Attacker influences reset link destination vs guesses or predicts token value |

## 8. Interview questions

1. What is the difference between authentication and authorization?
2. How can an application leak valid usernames without showing different error messages?
3. Why can response timing reveal whether a username exists?
4. Why is IP-only rate limiting insufficient?
5. How can account lockout itself become a username-enumeration or denial-of-service issue?
6. What does it mean to bind an MFA challenge to a login transaction?
7. Why is Base64 not encryption?
8. Why should remember-me tokens be random and revocable?
9. Why are MD5 and SHA-1 unsuitable for password storage?
10. What is password reset poisoning and why are forwarded-host headers sensitive?
11. Why should a password-change endpoint ignore a client-supplied username when determining the account?
12. What security checks should also apply to password reset, recovery, and device enrollment?

## Key takeaway

Authentication is a complete lifecycle, not just a login form. Every step that creates, verifies, restores, or changes identity must use consistent server-side state, strong secrets, abuse-resistant controls, and secure recovery logic.

## References

- [PortSwigger — Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [PortSwigger — Authentication vulnerabilities learning path](https://portswigger.net/web-security/learning-paths/authentication-vulnerabilities)
- [PortSwigger — Authentication labs](https://portswigger.net/web-security/all-labs#authentication)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
