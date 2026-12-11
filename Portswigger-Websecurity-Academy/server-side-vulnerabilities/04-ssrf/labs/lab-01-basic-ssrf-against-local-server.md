# Lab Report: Basic SSRF Against the Local Server

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | Server-Side Request Forgery (SSRF) |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | A user-controlled server-side URL reaches a local admin interface |
| Tool used in the lab | Burp Suite (Proxy / Repeater) |

## Objective

Use the product stock-check function to make the application server request its own local administrative interface, then complete the lab's designated objective.

## Vulnerability summary

The stock-check feature accepted a URL in a request parameter and fetched it from the server. The application did not adequately restrict the destination. As a result, the URL could be changed from the expected stock service to a local-only administrative route.

## Lab methodology

1. Attempt to visit the administrative route directly and note that it is not available to the external user.
2. Open a product and use the stock-check feature.
3. Intercept the stock-check request and send it to Burp Repeater.
4. Identify the parameter containing the URL used by the server-side fetch.
5. In the PortSwigger lab, change the destination to the local administrative interface (`http://localhost/admin`).
6. Inspect the returned page and identify the lab's designated administrative action.
7. Submit the required action through the same server-side fetch mechanism and verify the lab's completion state.

## Finding / observation

The server returned content from a local administrative interface even though direct access from the learner's browser was restricted. The application server acted as a proxy into a trusted local service.

## Root cause

The feature allowed user-controlled URL destinations and relied on network locality as a trust boundary. The internal administrative service treated a request originating locally as privileged.

## Impact

An attacker may reach internal or local-only services, access sensitive information, or perform administrative actions with the application's network position and privileges.

## Recommended remediation

- Replace arbitrary URLs with server-side identifiers mapped to known destinations.
- Enforce strict URL and destination allowlists.
- Block loopback and private destinations unless explicitly required.
- Revalidate resolved IP addresses and redirects.
- Apply outbound firewall/egress controls.
- Require authentication and authorization on internal admin interfaces; do not trust requests merely because they originate locally.

## Key learning

A server-side fetch feature can cross a network trust boundary. Localhost is not a safe destination simply because it is not externally routable.

## Reference

[PortSwigger lab: Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)
