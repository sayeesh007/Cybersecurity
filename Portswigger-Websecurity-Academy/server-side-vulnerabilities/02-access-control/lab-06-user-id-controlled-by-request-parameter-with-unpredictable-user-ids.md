# Lab 06: User ID Controlled by Request Parameter with Unpredictable User IDs

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Horizontal privilege escalation through a leaked GUID
- **Credentials Used:** `wiener:peter`

## Objective

Find `carlos`'s GUID and retrieve his API key.

## Exploitation

1. Logged in and observed that `/my-account?id=<guid>` uses a GUID instead of a username.
2. Browsed the blog posts and opened a post authored by `carlos`.
3. Inspected the author link and found `/blogs?userId=<carlos-guid>`.
4. Substituted `carlos`'s GUID into `/my-account?id=<carlos-guid>`.
5. Retrieved his API key.

## Remediation

Do not rely on UUID unpredictability for access control. Enforce server-side ownership checks before returning account data.
