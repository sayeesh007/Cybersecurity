# Access Control Vulnerabilities - Study Notes

## Core Concepts

- **Authentication:** Verifying who a user is.
- **Session management:** Identifying which subsequent HTTP requests belong to an authenticated session.
- **Access control (authorization):** Determining whether the user is allowed to perform the requested action.

## Categories of Access Control Flaws

### Vertical Privilege Escalation

A lower-privileged user gains access to functions reserved for higher-privileged users.

Examples include:

- Unprotected administrative functionality exposed through predictable paths or `robots.txt`.
- Privileged URLs leaked in client-side JavaScript.
- Parameter-based access control that trusts client-controllable cookies, hidden fields, or query parameters such as `Admin=true` or `roleid=2`.

### Horizontal Privilege Escalation

A user gains access to resources belonging to another user with the same privilege level.

Examples include changing `?id=wiener` to `?id=carlos` to access another account.

### Insecure Direct Object References

User-supplied input directly references database records or static files without verifying ownership.

Example:

```text
/download-transcript/1.txt
```

Predictable IDs are not required for this flaw. GUIDs or UUIDs remain vulnerable if they are leaked through another application feature.

## Data Leakage in Redirects

A backend may return sensitive data in a `302 Found` response body even when it also redirects the client to a login or denial page.

## Remediation

- Deny access by default unless explicitly granted.
- Enforce access-control checks centrally on the server for every request.
- Use server-side session state rather than client-side role values.
- Do not rely on non-guessable identifiers as an access-control mechanism.
- Validate object ownership for every requested resource.
