# Lab Report: Remote Code Execution via Web Shell Upload

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | File Upload Vulnerabilities |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | An unrestricted upload is stored in a location where server-side code executes |
| Tool used in the lab | Browser; Burp Suite (Proxy / Repeater) |

## Objective

Demonstrate that the avatar upload function accepts a server-side script and that the stored file is executed when requested from its upload location.

## Vulnerability summary

The application accepted uploaded files without meaningful validation. It stored the uploaded file in a web-accessible directory, and the web server interpreted server-side script files in that location.

## Lab methodology

1. Log in to the lab account and inspect the avatar-upload feature.
2. Upload a normal image and review the corresponding HTTP requests in Burp Proxy.
3. Identify the URL used to retrieve the stored avatar.
4. In the lab environment, submit a controlled server-side script as the uploaded file.
5. Confirm that the application accepts and stores the file.
6. Request the stored file through the web application and observe that the server processes it rather than serving it as inert data.
7. Complete the lab's designated validation step.

> This report intentionally omits reusable web-shell code. Perform this exercise only in the PortSwigger training instance.

## Finding / observation

The uploaded server-side script was accessible through the public upload path and executed by the server when requested. This demonstrated remote code execution through an unrestricted upload.

## Root cause

- The upload handler did not adequately validate permitted file content or type.
- Uploaded files were placed in a web-accessible location.
- The server was configured to execute script content from that location.

## Impact

Depending on the web process's privileges, an attacker may execute code, read application files, access secrets, modify data, or pivot to other systems. The impact is bounded by the server process's permissions and environment controls.

## Recommended remediation

- Enforce a strict allowlist and validate actual file content.
- Re-encode supported image/document formats where possible.
- Store uploads outside the web root or in isolated object storage.
- Disable script execution in upload directories.
- Generate opaque filenames and prevent path control.
- Run the application and upload handler with least privilege.
- Serve uploads using a controlled handler and safe response headers.

## Key learning

The critical chain is **untrusted upload → unsafe storage → server-side execution**. Fixing only the file extension check is not enough; execution and storage must also be isolated.

## Reference

[PortSwigger lab: Remote code execution via web shell upload](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload)
