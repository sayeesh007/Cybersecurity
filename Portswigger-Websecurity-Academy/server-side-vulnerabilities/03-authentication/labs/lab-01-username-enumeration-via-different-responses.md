# Lab Report: Username Enumeration via Different Responses

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | Authentication — password-based login |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | Distinct login responses disclose whether a username exists |
| Tool used in the lab | Burp Suite (Proxy / Intruder) |

## Objective

Identify a valid username from the supplied candidate list, identify its password using the supplied candidate-password list, and access the associated account in the intentionally vulnerable lab.

## Vulnerability summary

The login endpoint returned distinguishable responses for different failure conditions. A nonexistent username produced an “Invalid username” style response, while a valid username with an incorrect password produced an “Incorrect password” style response. This difference exposed account existence.

After identifying a valid username, the lab also demonstrated weak resistance to automated password guessing.

## Lab methodology

1. Submit a deliberately invalid login attempt while capturing the request in Burp Suite.
2. Send the login request to Intruder and position the payload on the username parameter.
3. Use the lab-provided candidate usernames and compare response characteristics, including message content and response length.
4. Confirm the candidate that produces the valid-user error condition.
5. Keep the identified username fixed and place the Intruder payload position on the password parameter.
6. Test the lab-provided candidate passwords and compare response status, redirect behavior, and response content.
7. Verify the successful credential pair by logging in and opening the account page.

> The candidate lists and test target belong to the PortSwigger lab. Do not run credential-guessing workflows against real accounts or systems without explicit authorization.

## Finding / observation

The application disclosed account validity through different failure messages. Automated comparison made the discrepancy easy to identify. The same endpoint allowed repeated password attempts without sufficiently preventing the lab's credential-guessing workflow.

## Root cause

- Login responses differed depending on whether the username existed.
- The authentication endpoint did not sufficiently limit automated guessing in the lab scenario.

## Impact

Username enumeration reduces uncertainty for an attacker and can make password attacks, credential stuffing, and targeted phishing more effective. Weak attempt controls can further increase the likelihood of account compromise.

## Recommended remediation

- Use consistent login errors for unknown usernames and incorrect passwords.
- Make response status, content length, and timing as uniform as practical.
- Apply risk-aware rate limits and monitoring across account and source dimensions.
- Detect password spraying and credential stuffing patterns.
- Add MFA and alerts for suspicious authentication activity.
- Avoid account lockout designs that let attackers deny service to users.

## Key learning

Authentication endpoints can leak useful information even when the visible error message appears harmless. Compare the full response behavior, not just the page text, and treat enumeration resistance and brute-force protection as separate but complementary controls.

## References

- [PortSwigger lab: Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
