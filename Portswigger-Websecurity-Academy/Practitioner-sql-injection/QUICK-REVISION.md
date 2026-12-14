# SQL Injection — Practitioner Quick Revision

Use this page for a 5–10 minute recap. Open [complete notes](notes.md) or an [individual lab report](labs/) when you need the full explanation.

## 1. Core idea

**SQLi = untrusted input changes SQL syntax or logic.** Root cause: data is merged into query instructions rather than bound as data.

**Best defense:** parameterized queries / prepared statements.

## 2. SQLi types at a glance

| Type | Signal | Typical lesson |
|---|---|---|
| In-band / UNION | Injected query result appears in response | Align column count and data types, then retrieve permitted lab data. |
| Boolean blind | Content or marker changes for true vs false | Use a repeatable response difference as a boolean oracle. |
| Conditional error | Error vs no error depends on a condition | Infer a condition through database error behavior. |
| Verbose error-based | Detailed DB error reveals query/data | Errors can leak sensitive implementation details and values. |
| Time-based blind | A controlled condition causes a consistent delay | Timing becomes the inference channel. |
| OAST / out-of-band | DNS/HTTP callback to controlled listener | Use external interaction when normal response has no useful signal. |
| Second-order | Stored input is used unsafely later | Trace data from storage to later query sinks. |

## 3. UNION checklist

1. Find the injection point and context.
2. Determine the number of columns (`ORDER BY` progression or `UNION SELECT NULL,...`).
3. Find text-compatible output columns by placing a marker in each position.
4. Identify the database engine and its syntax.
5. If needed, enumerate table and column metadata.
6. Retrieve only the data needed to validate the authorized lab objective.

**UNION rules:** same number of columns + compatible corresponding data types.

## 4. Database syntax snapshot

| Engine | Version | Concatenation | Metadata / note |
|---|---|---|---|
| MySQL | `@@version` | `CONCAT(a,b)` | `information_schema`; `#` or `-- ` comments |
| Microsoft SQL Server | `@@version` | `a + b` | `information_schema`; `--` comments |
| PostgreSQL | `version()` | `a || b` | `information_schema`; `pg_sleep()` |
| Oracle | `v$version` banner | `a || b` | `all_tables`, `all_tab_columns`; `FROM dual` for simple SELECTs |

Syntax varies by context and driver. Confirm it in the authorized lab rather than copying blindly.

## 5. Schema enumeration

Non-Oracle databases commonly expose:

```sql
SELECT table_name FROM information_schema.tables;
SELECT column_name
FROM information_schema.columns
WHERE table_name = 'users';
```

Oracle catalog equivalents include `all_tables` and `all_tab_columns`.

## 6. Blind SQLi inference

| Method | Ask yourself |
|---|---|
| Boolean | Does a known true condition produce a stable marker and a false condition remove it? |
| Conditional error | Can the same valid query shape produce an error only when a condition is true? |
| Time delay | Is the delay repeatable and condition-dependent rather than random network latency? |
| OAST | Did the controlled listener receive a DNS/HTTP event? Did it contain data, or merely show interaction? |

For time-based tests, keep requests low-volume and compare against baseline timing. For OAST tests, use only the Academy Collaborator endpoint in the designated lab.

## 7. Encoding and context

- A payload must fit the actual SQL context (string, numeric, XML/JSON-derived value, cookie, header, etc.).
- Decoding can occur at multiple layers.
- XML entity encoding may demonstrate a filter/parser mismatch.
- WAF bypass is not a fix. Parameterize queries and normalize/validate parsed values consistently.

## 8. Prevention hierarchy

1. Parameterize all user-controlled values.
2. Use safe ORM/query-builder APIs; review raw SQL.
3. Allowlist dynamic table/column/sort identifiers.
4. Apply least privilege to DB accounts.
5. Return generic errors; log details securely.
6. Test every input source and later/stored query path.
7. Use WAFs and monitoring as defense in depth, not primary controls.

## 9. Fast interview answers

- **What causes SQLi?** Unsafe construction of SQL with untrusted input.
- **What makes UNION work?** Matching output column count and compatible data types.
- **What is blind SQLi?** Query outcome is inferred from indirect behavior.
- **Conditional error vs verbose error?** Error/no-error as a boolean signal vs information disclosed inside the error.
- **What is OAST?** Evidence through a controlled external interaction, usually DNS/HTTP.
- **What is second-order SQLi?** Stored input triggers a vulnerable query later.
- **Best mitigation?** Prepared statements; allowlist identifiers and use least privilege.

## 10. Lab report map

| Lab | Main concept |
|---|---|
| [01](labs/01-union-determine-column-count.md) | UNION column count |
| [02](labs/02-union-find-text-column.md) | Data-type compatibility |
| [03](labs/03-union-retrieve-other-tables.md) | Data from another table |
| [04](labs/04-union-multiple-values-one-column.md) | Concatenation |
| [05](labs/05-query-database-version-mysql-microsoft.md) | DB fingerprinting |
| [06](labs/06-list-database-contents-non-oracle.md) | `information_schema` |
| [07](labs/07-blind-conditional-responses.md) | Boolean oracle |
| [08](labs/08-blind-conditional-errors.md) | Conditional error oracle |
| [09](labs/09-visible-error-based-sqli.md) | Verbose error leakage |
| [10](labs/10-time-delays-information-retrieval.md) | Time-based extraction |
| [11](labs/11-oast-out-of-band-interaction.md) | OAST interaction |
| [12](labs/12-oast-data-exfiltration.md) | OAST data exfiltration |
| [13](labs/13-xml-encoding-filter-bypass.md) | XML entity encoding / WAF filter bypass |

## One-line takeaway

**Understand the query context, identify the observable channel, prove the behavior with controlled comparisons, and fix the root cause with parameterized SQL.**
