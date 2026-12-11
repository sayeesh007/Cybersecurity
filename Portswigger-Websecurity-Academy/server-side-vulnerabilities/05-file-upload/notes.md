# File Upload Vulnerabilities — Apprentice Notes

## 1. What are file upload vulnerabilities?

A file upload vulnerability occurs when an application does not safely validate, store, process, or serve user-supplied files. Uploads are a trust boundary: the server must treat the file, its name, its declared type, and its contents as untrusted.

The severity depends on what the application does with the file. Unsafe upload handling can lead to stored malicious content, data exposure, denial of service, or server-side code execution.

## 2. How upload flaws arise

Common weaknesses include:

- Relying only on a file extension such as `.jpg` or `.png`.
- Trusting the client-supplied multipart `Content-Type` header.
- Failing to inspect the actual file contents or signature.
- Using a blocklist that misses alternate extensions or server-specific behavior.
- Saving uploads in a web-accessible directory where server-side scripts can execute.
- Reusing the original filename or allowing path manipulation.
- Giving the upload process excessive filesystem permissions.

## 3. File-type checks are not interchangeable

| Check | What it tells you | Limitation |
|---|---|---|
| Extension | Name suffix selected by the client | Can be renamed or obfuscated |
| Multipart `Content-Type` | Client-declared media type | Fully user-controllable; not proof of file contents |
| Magic bytes / signature | File format indicators in the content | Can be spoofed or incomplete; not a complete security policy |
| Parser/decoder validation | Whether a trusted parser can process the file safely | Parsers can have vulnerabilities and resource-exhaustion risks |

A secure upload pipeline uses multiple controls rather than relying on one header or filename check.

## 4. Web shells and unsafe execution

A web shell is a server-side script exposed through a web-accessible path that can perform actions on the server. If an application accepts such a script and stores it in a directory where the web server executes it, a file upload can become remote code execution (RCE).

The key failure is not just accepting a file. It is allowing untrusted uploaded content to execute with the privileges of the web application.

## 5. Content-Type validation flaw

A server may inspect the multipart `Content-Type` header and accept files that claim to be images. Because the header is supplied by the client, an attacker can alter it independently of the actual uploaded content. If the server trusts this header and stores the file in an executable location, the validation can be bypassed.

## 6. Defensive upload design

- Use a narrow allowlist of file types required by the business feature.
- Validate extension, actual file signature, and decoded content; do not trust the request header.
- Parse and re-encode images/documents where appropriate, stripping unnecessary active content and metadata.
- Generate a random server-side filename; never use a raw client path.
- Store uploads outside the web root or in isolated object storage.
- Disable script execution in upload directories.
- Serve files through a controlled download handler with safe response headers.
- Apply size limits, rate limits, quotas, and decompression limits.
- Use least-privilege filesystem permissions and malware scanning where appropriate.
- Protect upload endpoints with authentication, authorization, and CSRF defenses.

## Lesson-by-lesson recap

| Learning item | What to remember |
|---|---|
| What are file upload vulnerabilities? | Unsafe handling of user-supplied files can expose data, deliver active content, or enable server-side execution. |
| How do file upload vulnerabilities arise? | Weak validation, unsafe filenames, public storage, executable upload paths, and excessive permissions create risk. |
| Unrestricted upload to deploy a web shell | If an uploaded server-side script is stored in an executable web directory, requesting it can execute code on the server. |
| Remote code execution via web shell upload lab | The lab's avatar upload accepted a script and served it from a location where the server executed it. |
| Exploiting flawed validation | Upload restrictions can fail when they trust user-controlled metadata or incomplete checks. |
| Flawed file type validation | Extension and MIME checks are separate signals; neither alone proves the content is safe. |
| Flawed file type validation — continued (1) | The multipart `Content-Type` value is set by the client and can be modified independently of file bytes. |
| Flawed file type validation — continued (2) | Robust handling combines server-side content inspection with isolated storage and non-execution. |
| Content-Type restriction bypass lab | The lab demonstrates that changing a client-supplied multipart type can bypass a weak filter. |

## 7. Apprentice learning-path inventory (9 items)

1. What are file upload vulnerabilities?
2. How do file upload vulnerabilities arise?
3. Exploiting unrestricted file uploads to deploy a web shell
4. Lab: Remote code execution via web shell upload
5. Exploiting flawed validation of file uploads
6. Flawed file type validation
7. Flawed file type validation — continued
8. Flawed file type validation — continued
9. Lab: Web shell upload via Content-Type restriction bypass

## 8. Completed lab reports

- [Lab 1 — Remote code execution via web shell upload](labs/lab-01-remote-code-execution-via-web-shell-upload.md)
- [Lab 2 — Web shell upload via Content-Type restriction bypass](labs/lab-02-web-shell-upload-via-content-type-restriction-bypass.md)

## 9. Quick self-test

**Q: Why is the `Content-Type` header not sufficient validation?**

A: It is supplied by the client and can be changed. It does not prove that the bytes represent the claimed file type.

**Q: Why can uploading a script be dangerous even if authentication is required?**

A: If the uploaded script is stored in a public, executable location, anyone who can reach it may cause the server to execute it. Authentication on upload does not make unsafe storage safe.

**Q: What is the most important storage rule?**

A: Store untrusted uploads outside executable web paths, or ensure execution is disabled and access is mediated safely.

## Key takeaway

Secure file uploads require validation of the content, safe naming and storage, and prevention of execution. Never trust a filename or client-supplied MIME header as the security boundary.

## References

- [PortSwigger — File upload vulnerabilities](https://portswigger.net/web-security/file-upload)
- [PortSwigger — File upload learning path](https://portswigger.net/web-security/learning-paths/file-upload-vulnerabilities)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
