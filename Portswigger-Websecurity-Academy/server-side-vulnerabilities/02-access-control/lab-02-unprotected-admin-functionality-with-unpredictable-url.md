# Lab 02: Unprotected Admin Functionality with Unpredictable URL

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Security through obscurity / client-side disclosure
- **Target Endpoint:** `/admin-<random-id>`

## Objective

Locate the hidden admin panel URL in client-side source code and delete `carlos`.

## Exploitation

1. Inspected the homepage HTML source and inline script tags.
2. Found JavaScript that conditionally rendered an admin link:

```javascript
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-XXXXXX');
}
```

3. Navigated directly to `/admin-XXXXXX`.
4. Deleted `carlos`.

## Remediation

Do not expose privileged URLs to unauthenticated users, and enforce server-side session role validation on every admin endpoint.
