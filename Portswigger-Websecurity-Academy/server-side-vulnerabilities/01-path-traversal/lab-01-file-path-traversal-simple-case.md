# Lab: File Path Traversal, Simple Case

- **Module:** Path Traversal (Server-Side Vulnerabilities - Apprentice)
- **Vulnerability:** Arbitrary file read via directory traversal
- **Target Endpoint:** `GET /image?filename=`

## Objective

Retrieve the contents of the `/etc/passwd` file from the server.

## Reconnaissance and Analysis

1. Browsed the shop application and inspected HTTP traffic in **Burp Suite Proxy > HTTP history**.
2. Observed that product images are loaded dynamically with a `filename` query parameter:

```http
GET /image?filename=59.jpg HTTP/2
```

3. Sent the image request to Burp Repeater to test whether the filename parameter sanitizes directory traversal sequences.

## Exploitation

Modified the filename parameter to traverse out of the web image directory:

```http
GET /image?filename=../../../etc/passwd HTTP/2
```

The request returned `200 OK` and included the contents of `/etc/passwd`, such as root account information.

## Impact

An unauthenticated attacker can read sensitive system and application files, potentially exposing credentials and assisting further compromise.

## Remediation

- Validate filenames against a strict allowlist of permitted image files.
- Resolve the canonical path and ensure it remains within the intended image directory.
