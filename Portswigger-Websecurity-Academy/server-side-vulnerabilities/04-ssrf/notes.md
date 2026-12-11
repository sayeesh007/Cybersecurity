# Server-Side Request Forgery (SSRF) — Apprentice Notes

## 1. What is SSRF?

Server-Side Request Forgery (SSRF) occurs when an application makes a server-side request to a destination that is fully or partly controlled by user input. The request originates from the application server, so it may reach systems or services that the external user cannot contact directly.

Common features that can create SSRF attack surface include:

- Product stock checks or URL preview tools
- Image importers and document converters
- Webhook validators and callback testers
- PDF generators and link unfurling
- Integrations that fetch remote resources

## 2. Why SSRF matters

The application server may have network access and trust relationships that an ordinary user does not. SSRF can therefore expose:

- Local administrative interfaces reachable through loopback.
- Internal services on private network ranges.
- Sensitive data returned by back-end APIs.
- Cloud or orchestration metadata endpoints, depending on the environment.
- Functionality that trusts requests from the application server.

Potential impact depends on reachable services, authentication boundaries, response visibility, and the permissions of the server-side component.

## 3. Common SSRF patterns

### SSRF against the local server

The application is induced to request a service on its own host, often through a loopback address or `localhost`. A local-only admin interface may trust requests from the local machine and expose privileged functions.

### SSRF against other back-end systems

The application server is induced to request a different internal host, often on a private address range. Those services may not be directly reachable from the Internet.

### Direct vs blind SSRF

- **Direct SSRF:** The application returns some or all of the fetched response to the user.
- **Blind SSRF:** The server makes the request, but the response is not returned. Detection may rely on an out-of-band interaction or an observable side effect.

The Apprentice path focuses on basic direct SSRF examples.

## 4. Identification approach in a lab

1. Map features that cause the server to fetch URLs or remote resources.
2. Capture the request and identify URL-like parameters or headers.
3. Establish a normal baseline response.
4. In the PortSwigger lab only, alter the fetch destination to a loopback or internal lab destination.
5. Compare status, response body, timing, and side effects.
6. Determine whether the server can reach the destination and whether the returned data is exposed.
7. Record the exact trust boundary and the business function that made the request.

Do not scan internal networks or probe metadata services outside a deliberately provided lab or written authorization.

## 5. Apprentice lab concepts

### Basic SSRF against the local server

The product stock-check feature accepts a server-side fetch URL. Changing the destination to the local administrative interface causes the application server to retrieve a page that the learner cannot access directly. The lab demonstrates implicit trust in requests originating from the local host.

### Basic SSRF against another back-end system

The stock-check feature can reach services on an internal lab network. The exercise demonstrates how a user-controlled URL can turn the application server into a network pivot to locate an internal administrative interface.

## 6. Defensive controls

- Avoid arbitrary URL fetching when a fixed set of known destinations is sufficient.
- Use strict destination allowlists based on parsed, canonical hostnames—not substring checks.
- Restrict allowed schemes, ports, and hostnames.
- Resolve DNS safely and validate the resolved IP addresses; account for DNS rebinding and multiple A/AAAA records.
- Block loopback, private, link-local, multicast, and other non-public address ranges unless a business need requires them.
- Revalidate every redirect destination or disable redirects for sensitive fetches.
- Apply outbound network controls and egress proxies so application services cannot freely reach internal networks.
- Keep metadata services and administrative interfaces isolated and authenticated.
- Set timeouts, response-size limits, and safe response handling.
- Do not return raw internal responses to end users.

A simple string blacklist is not a reliable SSRF defense because URLs have multiple valid representations and parsing inconsistencies.

## Lesson-by-lesson recap

| Learning item | What to remember |
|---|---|
| What is SSRF? | A user influences a request made by the server to an unintended destination. |
| SSRF against the server | The application is induced to reach a local service, often through a loopback destination. |
| SSRF against the server — continued | Local services may trust requests from the host or bypass controls implemented elsewhere in the application stack. |
| Basic SSRF against the local server lab | A stock-check URL is changed to fetch a local administrative page. |
| SSRF against other back-end systems | The application server may reach private-network services that are not directly reachable by an external user. |
| Basic SSRF against another back-end system lab | A controlled internal host/port range is tested in the lab to find an internal admin service through the stock-check feature. |

## 7. Apprentice learning-path inventory (6 items)

1. What is SSRF?
2. SSRF attacks against the server
3. SSRF attacks against the server — continued
4. Lab: Basic SSRF against the local server
5. SSRF attacks against other back-end systems
6. Lab: Basic SSRF against another back-end system

## 8. Completed lab reports

- [Lab 1 — Basic SSRF against the local server](labs/lab-01-basic-ssrf-against-local-server.md)
- [Lab 2 — Basic SSRF against another back-end system](labs/lab-02-basic-ssrf-against-another-back-end-system.md)

## 9. Quick self-test

**Q: Why can SSRF reach resources unavailable to a user?**

A: The request originates from the application server, which may have network routes and trust relationships unavailable to the user's device.

**Q: What is the difference between direct and blind SSRF?**

A: Direct SSRF exposes the fetched response; blind SSRF does not return it directly.

**Q: Why are URL allowlists better than simple blacklists?**

A: A strict allowlist defines the destinations the feature is allowed to contact, while blacklists are vulnerable to alternate representations and parser differences.

## Key takeaway

SSRF is a server-side trust-boundary problem. Review every feature that fetches a URL, validate the final network destination, and restrict outbound connectivity.

## References

- [PortSwigger — Server-side request forgery](https://portswigger.net/web-security/ssrf)
- [PortSwigger — SSRF learning path](https://portswigger.net/web-security/learning-paths/ssrf-attacks)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
