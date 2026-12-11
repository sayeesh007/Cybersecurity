# Lab Report: Web Shell Upload via Content-Type Restriction Bypass

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | File Upload Vulnerabilities |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | The server trusts a client-controlled multipart Content-Type value |
| Tool used in the lab | Burp Suite (Proxy / Repeater) |

## Objective

Demonstrate that the avatar-upload validation can be bypassed because it relies on the client-supplied multipart `Content-Type` value rather than robustly validating the uploaded content and safe handling.

## Vulnerability summary

The application attempted to restrict uploads to image types, but its decision was based on the multipart `Content-Type` header. This header is controlled by the client. The application accepted a server-side script when the request declared an allowed image MIME type, and the stored file was then processed by the server.

## Lab methodology

1. Log in and upload a normal image as an avatar.
2. Use Burp Proxy history to identify the avatar-upload request and the subsequent request that retrieves the uploaded file.
3. In the PortSwigger lab, attempt to upload a controlled server-side test file and observe the MIME-type restriction.
4. Send the upload request to Repeater and inspect the multipart section for the file's `Content-Type` declaration.
5. Change the client-supplied value to an image MIME type accepted by the lab and resend the request.
6. Verify that the lab accepts the file, then request the stored file through the previously identified retrieval path.
7. Confirm the lab's expected result.

> This report describes the validation flaw, not a reusable payload. Keep testing inside the designated training lab.

## Finding / observation

Changing the multipart `Content-Type` value caused the upload to pass a validation check that should have examined the actual file. The server then handled the uploaded content from its storage location.

## Root cause

The application trusted a user-controlled request header as proof of the file type. It did not independently validate the content and did not safely isolate uploaded content from server-side execution.

## Impact

An attacker may upload content that the application did not intend to accept. If that content is stored in an executable location, the issue may escalate to server-side code execution.

## Recommended remediation

- Do not trust client-supplied MIME types as proof of file contents.
- Validate extension, signature, and decoded format using trusted server-side libraries.
- Re-encode supported image formats and reject unexpected content.
- Store uploads outside executable web directories.
- Disable script execution in upload storage.
- Use generated filenames, least privilege, and controlled file-serving handlers.

## Key learning

A MIME type is metadata, not a guarantee. Client-controlled headers must never be the only check used to decide whether a file is safe.

## Reference

[PortSwigger lab: Web shell upload via Content-Type restriction bypass](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)
