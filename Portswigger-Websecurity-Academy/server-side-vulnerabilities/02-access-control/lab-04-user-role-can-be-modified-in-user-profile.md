# Lab 04: User Role Can Be Modified in User Profile

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Mass assignment / privilege escalation through a JSON parameter
- **Credentials Used:** `wiener:peter`

## Objective

Modify the user's `roleid` through the profile update endpoint, gain admin privileges, and delete `carlos`.

## Exploitation

1. Logged in and updated the account email while capturing `POST /my-account/change-email` in Burp Repeater.
2. Observed that the JSON response returned `"roleid": 1`.
3. Added `"roleid": 2` to the JSON request body:

```json
{
  "email": "wiener@normal-user.net",
  "roleid": 2
}
```

4. Confirmed that the response returned `"roleid": 2`.
5. Accessed `/admin` and deleted `carlos`.

## Remediation

Use explicit allowlists or data transfer objects for editable fields so sensitive attributes such as `roleid` cannot be overwritten by request payloads.
