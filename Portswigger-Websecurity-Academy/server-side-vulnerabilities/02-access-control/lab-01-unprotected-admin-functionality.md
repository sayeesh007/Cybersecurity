# Lab 01: Unprotected Admin Functionality

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Broken access control / vertical privilege escalation
- **Target Endpoint:** `/administrator-panel`

## Objective

Access the unprotected admin panel and delete the user `carlos`.

## Exploitation

1. Checked `/robots.txt` and discovered a disallowed path:

```text
User-agent: *
Disallow: /administrator-panel
```

2. Navigated directly to `/administrator-panel`.
3. The application granted access to the admin interface.
4. Deleted `carlos`.

## Remediation

Enforce server-side role verification on all `/administrator-panel` routes rather than relying on obscurity.
