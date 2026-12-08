# Lab 03: User Role Controlled by Request Parameter

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Cookie-based privilege escalation
- **Credentials Used:** `wiener:peter`

## Objective

Escalate privileges to admin using a modifiable cookie and delete `carlos`.

## Exploitation

1. Logged in as `wiener:peter` and intercepted requests in Burp Suite.
2. Observed a cookie named `Admin=false`.
3. Changed the cookie to `Admin=true`.
4. Requested `/admin`.
5. Accessed the admin panel and deleted `carlos`.

## Remediation

Store user roles exclusively in server-side session storage. Never authorize actions based on client-controlled cookies or parameters.
