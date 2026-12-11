# Lab Report: 2FA Simple Bypass

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | Authentication — multi-factor authentication |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | A protected route is accessible before the second factor is verified |
| Tool used in the lab | Browser; Burp Suite can be used to inspect the flow |

## Objective

Access the target account in the training lab despite not completing the expected two-factor authentication step.

## Vulnerability summary

The application accepted the first authentication factor but did not consistently enforce completion of the second factor. The flow relied on the browser being redirected to a verification page, rather than verifying the authentication state on every protected endpoint.

## Lab methodology

1. Log in to the learner's own lab account and observe the post-login 2FA flow.
2. Note the account-page route reached after successful verification.
3. Log out and authenticate with the other lab-provided account credentials.
4. When the application prompts for the second factor, do not complete that step.
5. Navigate directly to the protected account route noted earlier.
6. Observe that the protected page is served despite the 2FA step not being completed.

## Finding / observation

A direct request to a protected route was accepted while the login flow was still awaiting the second factor. The browser-side verification step did not represent a reliable server-side authorization boundary.

## Root cause

The application treated successful password verification as sufficient for access to a route that should have required a fully authenticated session. The server did not enforce a distinct “MFA completed” state on the protected endpoint.

## Impact

An attacker who obtains a victim's password may be able to skip the second factor and access the account. MFA then provides little or no protection for affected routes.

## Recommended remediation

- Maintain a server-side pre-authentication state until every required factor succeeds.
- Enforce MFA completion on every protected route and sensitive action.
- Bind the MFA challenge to the user, session, and login attempt.
- Expire challenges, rate-limit attempts, and prevent replay.
- Rotate the session identifier after full authentication.
- Test direct endpoint access, alternate HTTP methods, and API routes—not only the normal browser journey.

## Key learning

MFA is not secure merely because a code-entry page exists. The server must enforce the second factor at the point where protected data or functionality is requested.

## References

- [PortSwigger lab: 2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
