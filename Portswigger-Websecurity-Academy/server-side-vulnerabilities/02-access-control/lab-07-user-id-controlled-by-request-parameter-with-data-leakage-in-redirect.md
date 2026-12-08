# Lab 07: User ID Controlled by Request Parameter with Data Leakage in Redirect

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Authorization bypass / sensitive data exposure in a `302` response
- **Credentials Used:** `wiener:peter`

## Objective

Obtain `carlos`'s API key from the response body of a redirect.

## Exploitation

1. Logged in as `wiener:peter` and sent `GET /my-account?id=carlos` in Burp Repeater.
2. Observed `HTTP/2 302 Found` redirecting to `/login`.
3. The redirect response body still contained the full HTML of `carlos`'s account page.
4. Extracted the API key from the raw response body.

## Remediation

Terminate request execution immediately after issuing a redirect for an unauthorized request. Do not continue rendering or return protected data after the authorization failure.
