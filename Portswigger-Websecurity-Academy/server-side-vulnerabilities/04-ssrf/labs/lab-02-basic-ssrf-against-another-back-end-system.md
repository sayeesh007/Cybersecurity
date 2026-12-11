# Lab Report: Basic SSRF Against Another Back-End System

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | Server-Side Request Forgery (SSRF) |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | A server-side fetch can reach an internal host on a private network |
| Tool used in the lab | Burp Suite (Proxy / Intruder / Repeater) |

## Objective

Use the stock-check function to discover an internal administrative service in the PortSwigger lab network and complete the lab's designated administrative action.

## Vulnerability summary

The application server fetched a URL supplied through the stock-check request. Because it could reach internal systems, a manipulated URL caused it to connect to an administrative interface that was not directly accessible from the learner's browser.

## Lab methodology

1. Capture a normal stock-check request and identify the URL parameter used for the server-side fetch.
2. Send the request to Burp Intruder and configure the lab's private-network host range as the target variation.
3. Use the lab environment's expected service port and compare responses to identify the host that returns the administrative interface.
4. Send the successful request to Repeater and inspect the returned admin page.
5. Identify the lab's designated administrative action and invoke it through the stock-check URL parameter.
6. Verify that the lab reports completion.

> The address range and port belong to the intentionally vulnerable PortSwigger lab. Do not enumerate internal networks in a real environment without explicit authorization.

## Finding / observation

The application server could reach an internal host and return its administrative interface through the stock-check feature. The user-controlled destination effectively turned the application into a network pivot.

## Root cause

- The server-side fetch accepted destinations beyond the intended stock service.
- Internal service exposure depended on network location instead of strong authentication and authorization.
- Outbound network access was not sufficiently constrained.

## Impact

SSRF may expose internal dashboards, management APIs, data stores, or other services. A vulnerable application can become a bridge between an external user and a protected internal network.

## Recommended remediation

- Restrict outbound destinations through allowlists and network egress rules.
- Validate parsed hostnames and all resolved IP addresses.
- Block private, loopback, and link-local destinations unless explicitly required.
- Recheck every redirect and DNS resolution.
- Require authentication and authorization on internal services.
- Segment networks so a web application cannot freely reach management interfaces.

## Key learning

SSRF is not limited to the vulnerable server itself. If the application can connect to other back-end systems, user-controlled fetches may expose an entire internal attack surface.

## Reference

[PortSwigger lab: Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)
