# Lab 05: User ID Controlled by Request Parameter

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Horizontal privilege escalation
- **Credentials Used:** `wiener:peter`

## Objective

Obtain the API key for the user `carlos`.

## Exploitation

1. Logged in and navigated to `/my-account?id=wiener`.
2. Changed the `id` parameter to `carlos`:

```text
/my-account?id=carlos
```

3. Loaded `carlos`'s account page and submitted his API key.

## Remediation

On the server, verify that the requested object identifier matches the currently authenticated user's session identifier before returning account details.
