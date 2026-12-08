# Lab 09: Insecure Direct Object References

- **Module:** Access Control (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** IDOR on static chat transcript files

## Objective

Retrieve `carlos`'s password from an exposed live chat transcript and log in as `carlos`.

## Exploitation

1. Opened the live chat feature and sent a test message.
2. Clicked **View transcript** and intercepted the download request in Burp Suite.
3. Observed a sequential transcript filename:

```http
GET /download-transcript/2.txt HTTP/2
```

4. Changed the filename to `1.txt`:

```http
GET /download-transcript/1.txt HTTP/2
```

5. Read `carlos`'s transcript containing his plaintext password.
6. Logged in as `carlos`.

## Remediation

Serve user-specific files through an authenticated controller that verifies session ownership rather than exposing predictable direct file paths.
