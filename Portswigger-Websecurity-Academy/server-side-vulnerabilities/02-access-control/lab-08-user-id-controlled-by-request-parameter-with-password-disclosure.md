# Lab 08: User ID Controlled by Request Parameter with Password Disclosure

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Horizontal privilege escalation and password disclosure in the DOM
- **Credentials Used:** `wiener:peter`

## Objective

Retrieve the `administrator` password from the account page, then use it to delete `carlos`.

## Exploitation

1. Logged in as `wiener:peter`.
2. Changed the URL parameter to:

```text
/my-account?id=administrator
```

3. Inspected the HTML response and found the password in a password input value:

```html
<input type="password" value="...">
```

4. Logged in as `administrator` using the disclosed password.
5. Accessed `/admin` and deleted `carlos`.

## Remediation

Enforce access control on `/my-account` and never pre-populate password fields or expose credential values in HTML responses.
