# SQL Injection — Practitioner

Study notes, quick-revision material, and lab reports for the **PortSwigger Web Security Academy SQL injection learning path**.

> **Progress:** 51/51 learning-path items completed (as reported by the learner).
>
> **Important count clarification:** `51/51` is the learning-path progress count. It represents the path's learning checkpoints (reading material and labs), not 51 separate practical labs. The current path outline embeds **13 Practitioner-labelled labs**. This folder documents those 13 labs and summarizes the broader material covered across the 51 checkpoints.

## Start here

1. [Quick revision](QUICK-REVISION.md) — fast recap before interviews or practical work.
2. [Complete study notes](notes.md) — concepts, testing workflow, database differences, blind SQLi methods, and prevention.
3. [51-item learning-path checklist](LEARNING-PATH-CHECKLIST.md) — map of the curriculum and its section totals.
4. [Practitioner lab reports](labs/) — individual summaries of the 13 Practitioner labs in this learning path.

## Contents

| # | Practitioner lab | Main technique | Report |
|---:|---|---|---|
| 01 | UNION attack — determine number of columns | `UNION SELECT NULL` / `ORDER BY` | [Report](labs/01-union-determine-column-count.md) |
| 02 | UNION attack — find a column containing text | Data-type probing | [Report](labs/02-union-find-text-column.md) |
| 03 | UNION attack — retrieve data from other tables | Cross-table `UNION SELECT` | [Report](labs/03-union-retrieve-other-tables.md) |
| 04 | UNION attack — retrieve multiple values in one column | String concatenation | [Report](labs/04-union-multiple-values-one-column.md) |
| 05 | Query database type/version on MySQL and Microsoft | DB fingerprinting | [Report](labs/05-query-database-version-mysql-microsoft.md) |
| 06 | List database contents on non-Oracle databases | `information_schema` enumeration | [Report](labs/06-list-database-contents-non-oracle.md) |
| 07 | Blind SQLi with conditional responses | Boolean-based inference | [Report](labs/07-blind-conditional-responses.md) |
| 08 | Blind SQLi with conditional errors | Error-based boolean oracle | [Report](labs/08-blind-conditional-errors.md) |
| 09 | Visible error-based SQL injection | Verbose database error leakage | [Report](labs/09-visible-error-based-sqli.md) |
| 10 | Blind SQLi with time delays and information retrieval | Time-based inference | [Report](labs/10-time-delays-information-retrieval.md) |
| 11 | Blind SQLi with out-of-band interaction | OAST / DNS interaction | [Report](labs/11-oast-out-of-band-interaction.md) |
| 12 | Blind SQLi with out-of-band data exfiltration | OAST data transfer | [Report](labs/12-oast-data-exfiltration.md) |
| 13 | SQLi with filter bypass via XML encoding | XML entity encoding / filter mismatch | [Report](labs/13-xml-encoding-filter-bypass.md) |

## What this folder covers

- UNION-based SQL injection: column count, compatible data types, retrieval, concatenation.
- Database fingerprinting and schema enumeration.
- Blind SQL injection using conditional responses, conditional errors, and time delays.
- Out-of-band application security testing (OAST), including verification and controlled data leakage concepts.
- Context differences and XML entity encoding where an application applies an incomplete filter.
- Root causes, impact, secure coding controls, and test reporting.

## Lab report note

The reports summarize the official PortSwigger training scenarios and the technique each one teaches. They do not claim that screenshots, exact request captures, or personal observations have been attached. Add your own sanitized evidence from your completed lab runs where useful. Never commit real credentials, session cookies, private Collaborator payloads, or unrelated target data.

## Ethical use

These techniques are documented for the intentionally vulnerable PortSwigger Academy labs and other systems that you own or are explicitly authorized to assess. Do not use SQL injection, data extraction, time-delay testing, or out-of-band callbacks against third-party systems without written authorization.

## References

- [PortSwigger SQL injection learning path](https://portswigger.net/web-security/learning-paths/sql-injection)
- [PortSwigger SQL injection topic](https://portswigger.net/web-security/sql-injection)
- [PortSwigger SQL injection UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
