# Authentication Vulnerabilities — Apprentice Notes

## 1. What is authentication?

Authentication verifies that a user or system is who it claims to be. A username and password are one common method. Multi-factor authentication (MFA) combines two or more different factor categories:

- **Knowledge:** something the user knows, such as a password or PIN.
- **Possession:** something the user has, such as a hardware key or authenticator device.
- **Inherence:** something the user is, such as a biometric characteristic.

Two-step verification is not necessarily MFA if both steps use the same factor category.

## 2. Authentication vs authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Decides what an authenticated identity may do |
| Common example: login | Common example: permission to view an admin page |
| Failure may allow account impersonation | Failure may allow unauthorized actions or data access |

A successful login must not be treated as permission for every route or resource. Each protected operation needs an authorization check as well.

## 3. Password-based attacks

### Brute force

Systematically trying candidate credentials until a valid combination is found. It can target usernames, passwords, or both.

### Credential stuffing

Trying username/password pairs exposed in unrelated breaches. It exploits password reuse rather than guessing a password from scratch.

### Password spraying

Trying a small number of common passwords against many accounts to reduce the chance of triggering per-account lockouts.

### Username enumeration

Learning whether an account exists by observing differences in application behavior. Signals can include:

- Different error messages (for example, “invalid username” versus “incorrect password”).
- Different status codes, redirects, or response lengths.
- Different response timing.
- Account-lockout behavior that differs for existing and nonexistent accounts.

Do not rely on one indicator alone. Compare responses consistently and only with accounts and targets in an approved lab.

## 4. Brute-force protection

Effective controls are layered:

- Rate-limit login attempts by account and source, with care around distributed attempts.
- Use progressive delays or risk-based challenges rather than relying only on permanent account lockouts.
- Detect credential stuffing and suspicious patterns across many accounts.
- Use MFA and notify users about suspicious access.
- Monitor failed and successful authentication events.
- Avoid revealing whether a username exists.

Account lockout alone can create a denial-of-service opportunity against legitimate users. Rate limits should be designed with abuse resistance and user recovery in mind.

## 5. Multi-factor authentication and 2FA bypass

A secure MFA flow must enforce every step on the server. A common design error is to check the password, redirect the browser to a verification page, but leave a protected route accessible using the partially authenticated session.

**Key rule:** A successful password check is not a fully authenticated session when MFA is required.

A sound implementation should:

1. Keep a distinct pre-authentication state until every factor succeeds.
2. Enforce the MFA state on every protected endpoint, not just on the login page.
3. Bind the challenge to the user and the current login attempt.
4. Limit verification attempts and expire challenges.
5. Rotate session identifiers after authentication is complete.
6. Avoid trusting client-side redirects or hidden form fields as proof that MFA passed.

## 6. Session and login design reminders

- Use HTTPS for all authentication and session traffic.
- Store passwords with a modern password-hashing function and unique salts; never store plaintext passwords.
- Use secure, unpredictable session identifiers.
- Set appropriate cookie attributes: `Secure`, `HttpOnly`, and a suitable `SameSite` policy.
- Rotate session IDs after login and privilege changes.
- Expire sessions and provide safe logout and account-recovery flows.
- Keep login and recovery responses generic enough to resist enumeration.

## Lesson-by-lesson recap

| Learning item | What to remember |
|---|---|
| Authentication vulnerabilities | Weaknesses in credential verification, MFA, session state, and account-recovery flows can let an attacker impersonate a user. |
| Authentication vs authorization | Authentication establishes identity; authorization checks the identity's permissions. |
| Brute-force attacks | Automated guessing can target usernames, passwords, or both. |
| Brute-forcing usernames | Candidate usernames may be tested against a login endpoint; response differences can reveal valid accounts. |
| Brute-forcing passwords | Candidate passwords can be tested against a known account when attempt controls are weak. |
| Brute-forcing passwords — continued | Compare response status, redirects, content, and length to identify a possible successful attempt; do not rely on only one signal. |
| Username enumeration | Different messages, status codes, response sizes, timing, or lockout behavior can leak account existence. |
| Username enumeration lab | The lab demonstrates distinguishable invalid-user and incorrect-password responses, followed by weak password-attempt controls. |
| Bypassing two-factor authentication | A second factor can be bypassed when protected routes trust the first factor or a client-side navigation sequence. |
| 2FA simple bypass lab | A protected account route was accessible without completing the required verification step. |

## 7. Apprentice learning-path inventory (10 items)

1. Authentication vulnerabilities
2. Difference between authentication and authorization
3. Brute-force attacks
4. Brute-forcing usernames
5. Brute-forcing passwords
6. Brute-forcing passwords — continued
7. Username enumeration
8. Lab: Username enumeration via different responses
9. Bypassing two-factor authentication
10. Lab: 2FA simple bypass

## 8. Completed lab reports

- [Lab 1 — Username enumeration via different responses](labs/lab-01-username-enumeration-via-different-responses.md)
- [Lab 2 — 2FA simple bypass](labs/lab-02-2fa-simple-bypass.md)

## 9. Quick self-test

**Q: What is the difference between brute force and credential stuffing?**

A: Brute force systematically guesses credentials; credential stuffing reuses username/password pairs obtained from another breach.

**Q: Why should login errors be generic?**

A: Different messages can reveal valid usernames and help an attacker focus password attacks.

**Q: What made the simple 2FA bypass possible?**

A: The application did not enforce the second-factor completion state on a protected route.

**Q: Why is account lockout not sufficient?**

A: It can be bypassed by distributed attempts and can be abused to lock out legitimate users.

## Key takeaway

Authentication must be consistent across the entire application. Verify identity and all required factors server-side, protect the session lifecycle, and make automated credential attacks difficult to scale.

## References

- [PortSwigger — Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [PortSwigger — Authentication learning path](https://portswigger.net/web-security/learning-paths/authentication-vulnerabilities)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
