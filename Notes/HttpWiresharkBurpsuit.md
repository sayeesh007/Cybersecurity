# Cybersecurity Quick Revision Notes: HTTP, Wireshark & Burp Suite

Quick revision material for a 90-day AI + Cybersecurity roadmap, interview preparation, practical understanding, and authorized penetration-testing fundamentals.

## 1. HTTP Fundamentals

### 1.1 What is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for communication between clients and web servers.

A typical request/response cycle:

1. A user opens a website.
2. The browser sends an HTTP request.
3. The server processes the request.
4. The server returns an HTTP response.
5. The browser renders the response.

Key points:

- HTTP operates at the application layer.
- The conventional default port for HTTP is **80**; HTTPS conventionally uses **443**.
- HTTP is stateless by design: each request is independent, although cookies and other mechanisms can maintain application state.
- HTTPS is HTTP protected by TLS, which provides confidentiality and integrity in transit and helps authenticate the server.

### 1.2 HTTP Request Structure

An HTTP request generally contains a request line, headers, a blank line, and an optional body:

```http
GET /login HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: sessionid=12345
```

| Component | Meaning |
| --- | --- |
| `GET` | HTTP method |
| `/login` | Requested resource |
| `HTTP/1.1` | Protocol version |
| `Host` | Target hostname |
| `User-Agent` | Client information |
| `Cookie` | Cookie data sent by the client |

### 1.3 HTTP Methods

| Method | Purpose |
| --- | --- |
| `GET` | Retrieve a representation of a resource |
| `POST` | Submit data, often to create or process a resource |
| `PUT` | Replace a resource |
| `PATCH` | Partially update a resource |
| `DELETE` | Delete a resource |
| `HEAD` | Retrieve response headers without the response body |
| `OPTIONS` | Ask about communication options supported by a resource |

**Interview: What is the difference between GET and POST?**

- `GET` is generally used to retrieve information; parameters are commonly placed in the URL.
- `POST` is generally used to submit data; data is commonly placed in the request body.
- These are conventions, not security guarantees. POST is not automatically secure; HTTPS protects data in transit.

### 1.4 HTTP Status Codes

| Range | Meaning | Examples |
| --- | --- | --- |
| `1xx` | Informational | `100 Continue` |
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Redirection or cache-related response | `301 Moved Permanently`, `302 Found`, `304 Not Modified` |
| `4xx` | Client-side error | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `429 Too Many Requests` |
| `5xx` | Server-side error | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

**401 vs 403:** `401 Unauthorized` indicates that valid authentication credentials are missing or unacceptable. `403 Forbidden` means the server understood the request but refuses access. A server may use these responses differently depending on its design.

### 1.5 Important HTTP Headers

| Header | Purpose |
| --- | --- |
| `Host` | Identifies the target hostname |
| `User-Agent` | Describes the client |
| `Content-Type` | Describes the request or response body media type |
| `Content-Length` | Gives the body size in bytes |
| `Authorization` | Carries authentication credentials or tokens |
| `Cookie` | Sends cookies from the client |
| `Set-Cookie` | Instructs the client to store a cookie |
| `Referer` | Indicates the referring URL |
| `Origin` | Identifies the origin of a request |
| `Accept` | Lists acceptable response media types |
| `Cache-Control` | Provides caching directives |

### 1.6 Cookies and Sessions

- **Cookie:** A small piece of data stored by a browser and sent with matching requests.
- **Session:** An application mechanism for associating multiple requests with state. Session data is often stored on the server, with a session identifier held in a cookie.

Important cookie attributes:

- `HttpOnly` — prevents access through browser JavaScript.
- `Secure` — sends the cookie only over HTTPS.
- `SameSite` — controls when the browser sends the cookie in cross-site contexts.
- `Path` — limits the request paths for which the cookie is sent.
- `Domain` — limits the domains that receive the cookie.

### 1.7 HTTP vs HTTPS

| HTTP | HTTPS |
| --- | --- |
| Application traffic is not protected by TLS | HTTP traffic is protected using TLS |
| Conventionally uses port 80 | Conventionally uses port 443 |
| Does not provide TLS confidentiality or integrity | Protects confidentiality and integrity in transit and authenticates the server |
| No TLS certificate is used | Uses a TLS certificate to help authenticate the server |

### 1.8 Common HTTP-Related Security Vulnerabilities

- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Server-Side Request Forgery (SSRF)
- Broken Access Control
- Directory or path traversal
- HTTP request smuggling
- Insecure session management

**Remember:** HTTP defines communication; many vulnerabilities arise from insecure application implementation or configuration.

## 2. Wireshark: Network Traffic Analysis

### 2.1 What is Wireshark?

Wireshark is an open-source network protocol analyzer used to capture and inspect packets.

Common uses:

- Network troubleshooting
- Packet inspection and protocol analysis
- Investigating DNS, TCP, HTTP, and TLS traffic
- Detecting and investigating suspicious network activity

### 2.2 Basic Workflow

1. Select an authorized network interface.
2. Start a capture.
3. Generate the traffic you want to understand.
4. Stop the capture.
5. Apply display filters.
6. Inspect packet details and relevant protocol fields.
7. Analyze the traffic in context.

### 2.3 The Three Main Panels

| Panel | Function |
| --- | --- |
| Packet List | Shows captured packets |
| Packet Details | Shows decoded protocol layers and fields |
| Packet Bytes | Shows raw hexadecimal data and its ASCII representation |

### 2.4 Common Protocols and Ports

| Protocol | Purpose | Conventional port(s) |
| --- | --- | --- |
| HTTP | Web communication | TCP 80 |
| HTTPS | Web communication protected by TLS | TCP 443; HTTP/3 commonly uses UDP 443 |
| DNS | Domain-name resolution | 53 (UDP or TCP) |
| FTP | File transfer | TCP 20/21 |
| SSH | Secure remote login | TCP 22 |
| Telnet | Unencrypted remote login | TCP 23 |
| SMTP | Email transmission | TCP 25 (among other ports) |
| DHCP | Dynamic IP configuration | UDP 67/68 |
| TCP | Reliable transport | Varies |
| UDP | Connectionless transport | Varies |

Ports are conventional defaults; services can be configured to use different ports.

### 2.5 Display Filters

These are **Wireshark display filters**, applied to captured traffic (not capture filters).

Basic filters:

| Filter | Purpose |
| --- | --- |
| `http` | Show HTTP traffic |
| `dns` | Show DNS traffic |
| `tcp` | Show TCP traffic |
| `udp` | Show UDP traffic |
| `tls` | Show TLS traffic |
| `arp` | Show ARP traffic |
| `icmp` | Show ICMP traffic |

IP address filters:

```text
ip.addr == 192.168.1.10
ip.src == 192.168.1.10
ip.dst == 192.168.1.10
```

Port filters:

```text
tcp.port == 80
tcp.port == 443
udp.port == 53
```

Other useful filters:

```text
tcp.flags.syn == 1
tcp.flags.reset == 1
tcp.analysis.retransmission
http.request.method == "POST"
dns.flags.response == 0
```

Combine filters with `&&` (AND), `||` (OR), and `!` (NOT).

### 2.6 Important Concepts

**TCP three-way handshake**

1. **SYN** — the client requests a connection.
2. **SYN-ACK** — the server acknowledges and responds.
3. **ACK** — the client acknowledges; the connection is established.

**DNS resolution:** DNS resolves domain names to records such as IP addresses (for example, `example.com` to an IP address).

**ARP:** Address Resolution Protocol resolves an IPv4 address to a MAC address on a local network.

**TCP vs UDP**

| TCP | UDP |
| --- | --- |
| Connection-oriented | Connectionless |
| Provides reliable, ordered delivery | Does not guarantee delivery or ordering |
| More protocol overhead | Less protocol overhead |
| Commonly used by HTTP/1.1 and SSH | Commonly used by DNS and real-time media |

### 2.7 Practical Exercises

Use your own traffic or an authorized lab:

- Capture DNS queries while visiting a website and identify the response.
- Identify the TCP three-way handshake.
- Filter traffic by IP address.
- Identify HTTP requests in a controlled environment.
- Inspect TLS handshakes.
- Find TCP retransmissions.

**Security observation:** HTTPS encrypts application data. Wireshark generally cannot show plaintext request contents unless the traffic is decrypted using appropriate, authorized decryption material.

## 3. Burp Suite: Web Application Security Testing

### 3.1 What is Burp Suite?

Burp Suite is a web application security testing platform developed by PortSwigger. It can act as an intercepting proxy between a configured browser and a web server.

Common uses:

- Inspect HTTP requests and responses
- Modify requests in an authorized test environment
- Understand authentication and authorization behavior
- Analyze application behavior and document findings
- Perform security testing within an approved scope

### 3.2 Basic Workflow

1. Open Burp Suite and configure a browser to use its proxy.
2. Browse an authorized target or lab.
3. Inspect intercepted requests and responses.
4. Forward requests as appropriate.
5. Review HTTP history.
6. Send selected requests to Repeater for controlled manual testing.
7. Record observations and evidence.

### 3.3 Important Burp Suite Tools

| Tool | Purpose |
| --- | --- |
| Proxy | Intercepts and records HTTP traffic |
| Repeater | Manually edits and resends an individual request |
| Intruder | Automates customized requests for controlled fuzzing and input testing |
| Decoder | Encodes and decodes formats such as Base64, URL encoding, and hexadecimal |
| Comparer | Compares requests or responses to identify differences |
| Target | Displays the target site structure and discovered resources |
| Scanner | Automates vulnerability scanning; availability depends on the Burp edition |

### 3.4 Proxy: Important Concepts

- **Intercept:** Pauses requests or responses so they can be inspected before continuing.
- **HTTP history:** Lists previously captured requests and responses.

Example request:

```http
GET /profile?id=101 HTTP/1.1
Host: example.com
Cookie: session=...
```

You can inspect URL parameters, methods, cookies, headers, request bodies, and server responses. Use only accounts, applications, and environments you are authorized to test.

### 3.5 Repeater and Access-Control Testing

Repeater lets a tester manually resend a request after making a controlled change. In an authorized lab, for example, a tester can check whether an application correctly enforces access control when a resource identifier is changed.

This can help assess **IDOR (Insecure Direct Object Reference)**, commonly discussed as a form of Broken Access Control. The key question is whether the server verifies that the current user is authorized to access the requested resource; changing an identifier alone does not establish a vulnerability.

### 3.6 Common Vulnerabilities Investigated with Burp Suite

| Vulnerability | What to investigate |
| --- | --- |
| SQL Injection | Whether user input is handled safely in database operations |
| XSS | Whether untrusted input is safely handled and rendered |
| IDOR | Whether users can access resources they are not authorized to access |
| CSRF | Whether authenticated actions are adequately protected against cross-site requests |
| Authentication flaws | Whether login and authentication logic is implemented safely |
| Broken Access Control | Whether users can access unauthorized data or functionality |
| SSRF | Whether server-side requests can reach unintended destinations |
| File upload vulnerabilities | Whether uploaded files are validated and processed safely |
| Path traversal | Whether file access is restricted to intended locations |

### 3.7 Useful Burp Suite Workflow

1. Configure a browser to use the Burp proxy.
2. Browse an authorized target.
3. Explore the application and review HTTP history.
4. Send relevant requests to Repeater.
5. Make controlled changes and observe responses.
6. Document findings and supporting evidence.

**Remember:** Burp Suite focuses on application-layer web traffic; Wireshark is a general network packet analyzer.

## 4. Quick Comparison

| Feature | HTTP | Wireshark | Burp Suite |
| --- | --- | --- | --- |
| Type | Protocol | Packet analyzer | Web security testing platform |
| Main purpose | Web communication | Network traffic analysis | Web application testing |
| Layer | Application | Multiple layers | Primarily application layer |
| Traffic analysis | Defines communication | Captures and decodes packets | Intercepts and inspects web traffic |
| Request modification | Not a tool | Not its primary purpose | Yes |
| Vulnerability testing | No | Supports investigation, not web testing workflow | Yes |

## 5. Interview Questions and Answers

### 1. What is the difference between HTTP and HTTPS?

HTTPS is HTTP protected by TLS. TLS protects confidentiality and integrity in transit and helps authenticate the server; ordinary HTTP does not provide those TLS protections.

### 2. What is the difference between 401 and 403?

`401 Unauthorized` indicates missing or unacceptable authentication credentials. `403 Forbidden` indicates that the server refuses access to the requested resource.

### 3. What is the TCP three-way handshake?

It establishes a TCP connection through SYN, SYN-ACK, and ACK messages.

### 4. What is a Wireshark display filter?

A display filter controls which packets from an existing capture are shown, without changing the capture itself. For example, `dns` shows DNS packets.

### 5. What is the difference between TCP and UDP?

TCP is connection-oriented and provides reliable, ordered delivery. UDP is connectionless and does not guarantee delivery or ordering, with less protocol overhead.

### 6. What is Burp Suite Proxy?

It is the Burp component that can intercept and record traffic between a configured browser and a web application.

### 7. What is Burp Repeater?

Repeater is used to manually edit and resend requests to observe how an authorized application responds.

### 8. What is IDOR?

Insecure Direct Object Reference describes an access-control flaw where an application fails to verify authorization for a referenced object or resource.

### 9. Can Wireshark read HTTPS passwords?

Normally, no. HTTPS encrypts application data. Plaintext may be available only when traffic is legitimately decrypted with appropriate session secrets or other authorized decryption setup.

### 10. What is the difference between a cookie and a session?

A cookie is data stored by the browser and sent with matching requests. A session is an application mechanism for maintaining state across requests, often using a cookie-held session identifier.

## References

- [A Deep Dive into HTTP: From HTTP/1 to HTTP/3 — ByteByteGo](https://blog.bytebytego.com/p/a-deep-dive-into-http-from-http-1)
- [Examine a captured packet using Wireshark — TechTarget](https://www.techtarget.com/searchnetworking/tutorial/Examine-a-captured-packet-using-Wireshark)
- [Intercepting HTTP traffic with Burp Proxy — PortSwigger](https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic)