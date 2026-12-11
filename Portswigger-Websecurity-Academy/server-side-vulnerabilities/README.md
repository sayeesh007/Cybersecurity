# Server-side vulnerabilities — Apprentice

Revision notes and practical reports for the PortSwigger Web Security Academy Apprentice Server-side vulnerabilities learning path.

## Scope and progress

The PortSwigger learning path lists **52 learning items** across seven topic groups. The learner has reported completing all items. Path Traversal and Access Control are already documented in this repository; this index links to those existing folders and the new material for the remaining topics.

| Topic | Items in learning path | Notes | Apprentice lab reports in this update |
|---|---:|---|---:|
| [Path Traversal](01-path-traversal/) | 3 | Existing | Not duplicated |
| [Access Control](02-access-control/) | 12 | Existing | Not duplicated |
| [Authentication](03-authentication/notes.md) | 10 | New | 2 |
| [SSRF](04-ssrf/notes.md) | 6 | New | 2 |
| [File Upload](05-file-upload/notes.md) | 9 | New | 2 |
| [OS Command Injection](06-os-command-injection/notes.md) | 5 | New | 1 |
| [SQL Injection](07-sql-injection/notes.md) | 7 | New | 2 |
| **Total** | **52** | **Existing + new** | **9 new reports** |

> The 52 count is the learning-path item count (lessons and labs), not a claim that 52 separate practical labs were completed. The nine reports in this update correspond to the nine Apprentice labs in the five newly documented topic groups.

## Start here

1. [Quick revision sheet](QUICK-REVISION.md) — last-minute recap of all seven server-side topics.
2. Open the topic note for a structured explanation, identification cues, root causes, mitigations, and interview-style questions.
3. Open the individual lab report to revise the scenario, testing logic, finding, impact, and defensive lesson.

## New topic folders

```text
server-side-vulnerabilities/
├── 01-path-traversal/              # Existing
├── 02-access-control/              # Existing
├── 03-authentication/
│   ├── notes.md
│   └── labs/
├── 04-ssrf/
│   ├── notes.md
│   └── labs/
├── 05-file-upload/
│   ├── notes.md
│   └── labs/
├── 06-os-command-injection/
│   ├── notes.md
│   └── labs/
└── 07-sql-injection/
    ├── notes.md
    └── labs/
```

## Lab report standard

Reports are based on the corresponding PortSwigger training-lab scenario and are intended for quick learning and revision. They describe the key testing logic without including secrets, session tokens, or personal account details. Add your own screenshots or exact observations from your lab session when useful.

## Official learning path

[PortSwigger — Server-side vulnerabilities (Apprentice)](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)

## Legal and ethical note

Only test systems that you own or have explicit authorization to assess. Run scanning, brute-force, upload, command-injection, SQL-injection, and SSRF tests only inside the designated training environment or another approved scope.
