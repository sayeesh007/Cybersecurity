# Cybersecurity Learning & Hands-on Portfolio

A practical cybersecurity learning repository documenting my progress from foundational networking and security concepts to hands-on web application security testing. It contains study notes, quick-revision material, and write-ups from authorized training labs.

> **Purpose:** Build practical, demonstrable cybersecurity skills through structured learning, repeatable labs, clear documentation, and continuous revision.
>
> **Ethical use:** All scanning and security testing documented here is for systems I own, intentionally vulnerable training environments, or targets for which I have explicit authorization. Never test public or third-party systems without permission.

## Learning focus

- Cybersecurity fundamentals and security principles
- Networking fundamentals, protocols, ports, and troubleshooting
- Linux and command-line foundations
- Network discovery and traffic analysis
- HTTP and web application fundamentals
- Web security testing with Burp Suite
- Common web vulnerabilities and their mitigations
- Practical lab documentation and technical reporting
- Exploring how AI can support defensive security workflows

## Repository structure

```text
Cybersecurity/
├── Notes/
│   ├── CiscoIntroToCybersecurity.md
│   ├── CiscoNetworkingBasics.md
│   ├── HttpWiresharkBurpsuit.md
│   ├── nmapNotes.md
│   └── revisionNotes.md
│
└── Portswigger-Websecurity-Academy/
    ├── README.md
    └── server-side-vulnerabilities/
        ├── 01-path-traversal/
        │   ├── notes.md
        │   └── lab-01-file-path-traversal-simple-case.md
        └── 02-access-control/
            ├── notes.md
            ├── lab-01-unprotected-admin-functionality.md
            ├── lab-02-unprotected-admin-functionality-with-unpredictable-url.md
            ├── lab-03-user-role-controlled-by-request-parameter.md
            ├── lab-04-user-role-can-be-modified-in-user-profile.md
            ├── lab-05-user-id-controlled-by-request-parameter.md
            ├── lab-06-user-id-controlled-by-request-parameter-with-unpredictable-user-ids.md
            ├── lab-07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md
            ├── lab-08-user-id-controlled-by-request-parameter-with-password-disclosure.md
            └── lab-09-insecure-direct-object-references.md
```

## Study notes

| Area | Topics covered | Documentation |
|---|---|---|
| Cybersecurity foundations | Security concepts, threats, attacks, protection, and career fundamentals | [Cisco Introduction to Cybersecurity](Notes/CiscoIntroToCybersecurity.md) |
| Networking | Network types, devices, protocols, addressing, communication, and connectivity | [Cisco Networking Basics](Notes/CiscoNetworkingBasics.md) |
| HTTP and web traffic | HTTP requests and responses, methods, status codes, headers, cookies, and sessions | [HTTP, Wireshark & Burp Suite](Notes/HttpWiresharkBurpsuit.md) |
| Network scanning | Nmap fundamentals, scan types, ports, services, host discovery, and usage notes | [Nmap Notes](Notes/nmapNotes.md) |
| Revision | Core networking definitions, comparisons, common ports, and diagnostic commands | [Networking Revision Notes](Notes/revisionNotes.md) |

## Hands-on web security practice

I use [PortSwigger Web Security Academy](https://portswigger.net/web-security) as a structured environment for learning web vulnerabilities. The repository contains topic notes and individual lab reports.

| Topic | Documented work |
|---|---|
| [Path Traversal](Portswigger-Websecurity-Academy/server-side-vulnerabilities/01-path-traversal/) | Topic notes and a simple file path traversal lab report |
| [Access Control](Portswigger-Websecurity-Academy/server-side-vulnerabilities/02-access-control/) | Topic notes and lab reports covering exposed admin functionality, role and user ID manipulation, data leakage, and IDOR |

The lab folders are the source of truth for the exact exercises documented. I add a report after completing and reviewing a lab, including the vulnerability logic and relevant defensive lessons.

## Tools and technologies studied

- **Nmap** - host discovery, port scanning, and service enumeration in authorized lab environments
- **Wireshark** - packet capture and network traffic inspection
- **Burp Suite** - intercepting, inspecting, and testing web application requests
- **Linux / Kali Linux** - command-line and security-testing environment
- **Python** - scripting foundations and potential security workflow automation

Tool familiarity is developed through practice; listing a tool here does not imply professional-level proficiency.

## Learning approach

My learning process is built around a repeatable cycle:

1. **Understand** the underlying networking or security concept.
2. **Practice** it in a controlled lab or local environment.
3. **Observe** the relevant requests, responses, packets, or system behavior.
4. **Document** the objective, methodology, observations, and lessons.
5. **Review** key concepts and revisit gaps.
6. **Improve** the documentation as understanding deepens.

## Lab write-up approach

Where relevant, each practical report aims to capture:

- Lab objective and vulnerability category
- Relevant application behavior and security concept
- High-level testing methodology in the authorized lab
- Evidence or observations that demonstrate the issue
- Root cause and impact
- Mitigation and secure implementation guidance
- Key takeaways

Reports are written as learning records, not as claims of real-world penetration-testing engagements.

## Learning progress

The repository is actively maintained. Current documented areas include:

- Introductory cybersecurity notes
- Networking fundamentals and revision notes
- HTTP fundamentals and notes for Wireshark and Burp Suite
- Nmap fundamentals and practical scanning notes
- PortSwigger Path Traversal topic notes and lab write-up
- PortSwigger Access Control topic notes and multiple lab write-ups

Additional learning and practical work may be completed outside the files currently committed here. This checklist reflects the repository's documented content and is updated as new work is added.

## Learning resources

- [Cisco Skills for All](https://skillsforall.com/) - networking and cybersecurity learning
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - free web security training and labs
- [Nmap Reference Guide](https://nmap.org/book/man.html) - official Nmap documentation
- [Wireshark Documentation](https://www.wireshark.org/docs/) - official documentation
- [Burp Suite Documentation](https://portswigger.net/burp/documentation) - official Burp Suite documentation
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - web application security testing guidance

## About this repository

This is my personal cybersecurity learning journal and technical portfolio. I use it to make my learning process transparent, preserve practical findings, and demonstrate consistent hands-on development.

**Repository:** [github.com/sayeesh007/Cybersecurity](https://github.com/sayeesh007/Cybersecurity)

---

*Learning by doing. Testing ethically. Documenting continuously.*