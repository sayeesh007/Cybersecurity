# Server-side vulnerabilities — Quick Revision

A rapid recap of the seven topic groups in the PortSwigger Apprentice learning path. Use the individual topic notes and lab reports for deeper revision.

## One-line definitions

| Vulnerability | Remember it as | Main security failure |
|---|---|---|
| Path Traversal | User input escapes an intended directory | Unsafe filesystem path construction or validation |
| Access Control | A user can access another role's function or another user's data | Missing or incorrect server-side authorization |
| Authentication | The application fails to verify identity or login factors correctly | Weak or inconsistent identity verification |
| SSRF | The server is tricked into making an unintended request | User-controlled server-side network destination |
| File Upload | An uploaded file is stored or handled unsafely | Weak upload validation, storage, or execution controls |
| OS Command Injection | Input changes a command executed by the operating system | Untrusted data reaches a shell command unsafely |
| SQL Injection | Input changes the meaning of a database query | Untrusted data is concatenated into SQL |

## Fast comparisons

### Authentication vs authorization

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?
- A valid login does not automatically grant permission to every endpoint or object.

### Vertical vs horizontal privilege escalation

- **Vertical:** A lower-privileged user performs a higher-privileged action.
- **Horizontal:** One user accesses another user's resources at the same privilege level.

### SSRF vs CSRF

- **SSRF:** The vulnerable server makes a request to a destination chosen or influenced by the user.
- **CSRF:** A victim's browser is induced to send an unwanted request using the victim's authenticated session.

### File type checks

- File extension: a name suffix; easy to manipulate.
- `Content-Type`: a request header supplied by the client; not trustworthy on its own.
- File signature / magic bytes: content-level signal; useful but not a complete safety guarantee.
- Safe handling also requires storage isolation and preventing execution.

### Command injection vs SQL injection

- **Command injection:** Input alters an OS command or shell expression.
- **SQL injection:** Input alters a database query.
- Both are commonly caused by unsafe string concatenation and are best prevented with safe APIs, strict validation, and least privilege.

## Common indicators during an authorized test

| Topic | What to compare or inspect |
|---|---|
| Authentication | Error text, response length, status, redirects, timing, session state, and whether every protected step is enforced |
| SSRF | URL-like parameters, stock/image/webhook/import features, server response differences, and access to internal-only destinations in a lab |
| File upload | Extension, multipart `Content-Type`, content signature, upload response, storage path, and whether the stored file is executable |
| OS command injection | Parameters that are passed to system utilities; output changes or controlled timing differences in a lab |
| SQL injection | Quotes, query errors, true/false response differences, hidden records, and changes to application logic |

## Core mitigations to remember

| Topic | Strong defensive controls |
|---|---|
| Path Traversal | Map identifiers to known files; canonicalize paths; enforce base-directory boundaries; avoid raw user-supplied paths |
| Access Control | Deny by default; enforce authorization server-side on every request; check object ownership; never trust client-side roles or IDs |
| Authentication | Uniform login responses; rate limits and monitoring; strong MFA; server-side verification of every factor; secure session lifecycle |
| SSRF | Strict destination allowlists; robust URL and DNS validation; block private/loopback/link-local ranges; revalidate redirects; restrict egress |
| File Upload | Allowlist file types; inspect content; generate filenames; store outside web root; disable execution; least-privilege storage |
| OS Command Injection | Avoid shell invocation; use safe library APIs and argument arrays; allowlist inputs; run with least privilege |
| SQL Injection | Parameterized queries / prepared statements; safe ORM usage; allowlist dynamic identifiers; least-privilege DB accounts |

## Lab memory prompts

- **Authentication — username enumeration:** A distinguishable response reveals whether a username exists; the lab then demonstrates weak password defenses.
- **Authentication — 2FA simple bypass:** The application fails to enforce the second-factor step on a protected route.
- **SSRF — local server:** A stock-check URL is changed to reach a local administrative interface.
- **SSRF — internal back end:** A server-side fetch is used to discover and access an internal service in the lab network.
- **File upload — unrestricted upload:** A server accepts a server-side script as an avatar and executes it when requested from an executable upload directory.
- **File upload — Content-Type bypass:** The server trusts a client-controlled multipart `Content-Type` instead of validating the actual file safely.
- **OS command injection — simple case:** The stock-check parameter is inserted into an OS command; a harmless identity command demonstrates execution in the lab.
- **SQL injection — hidden data:** A category filter's SQL condition is modified so unpublished records are also returned.
- **SQL injection — login bypass:** A username value changes the login query's logic and causes authentication to succeed incorrectly.

## 30-second interview answers

**What causes most injection vulnerabilities?** Untrusted input is treated as executable syntax instead of data. Use parameterized interfaces or safe APIs rather than string concatenation.

**Why is client-side validation insufficient?** A client can be modified or bypassed. Security checks must be repeated and enforced on the server.

**Why is least privilege important?** It limits the impact when an application component is compromised. A vulnerable web process should not have broad filesystem, database, or network permissions.

**What is defense in depth?** Multiple independent controls reduce the chance that one failed control leads to compromise.

## Revision checklist

- [ ] Explain each vulnerability without relying on memorized payloads.
- [ ] Identify the trust boundary and the unsafe input-to-sink flow.
- [ ] Explain the impact in terms of confidentiality, integrity, and availability.
- [ ] Describe at least two effective mitigations for each topic.
- [ ] Revisit the lab reports and explain why the lab behavior demonstrated the vulnerability.
- [ ] Practice testing only in the PortSwigger lab or another explicitly authorized environment.

## Official reference

[PortSwigger — Apprentice Server-side vulnerabilities](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)
