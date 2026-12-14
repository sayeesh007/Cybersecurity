# SQL Injection — Practitioner Study Notes

**Learning path progress:** 51/51 items completed (learner-reported). The 51 figure counts the learning path's checkpoints, not 51 standalone labs. The path outline includes 13 Practitioner-labelled lab exercises; the lab reports are linked from [README.md](README.md).

## 1. SQL injection in one minute

SQL injection (SQLi) occurs when untrusted input is incorporated into a SQL statement in a way that allows the input to change the statement's structure or logic. The underlying defect is a failure to keep **SQL instructions** separate from **data values**.

Conceptually vulnerable query:

```sql
SELECT * FROM products
WHERE category = '<user-controlled value>' AND released = 1;
```

When the application concatenates raw input into this statement, a tester may be able to terminate the intended value, add SQL syntax, or change the condition. The same weakness can occur in filters, search, sort parameters, authentication, cookies, headers, JSON, XML, and other values used to build database queries.

**Most important defense:** parameterized queries / prepared statements. Validation, escaping, and WAF rules are not substitutes for parameterization.

## 2. What an SQL injection can affect

Depending on the vulnerable query, database permissions, and application's behavior, SQLi may allow an attacker to:

- Read records that the application intended to hide.
- Retrieve data from other tables using a UNION query.
- Modify the meaning of authentication or business-logic checks.
- Infer database structure, type, version, or the contents of tables.
- Extract information through boolean responses, errors, timing, or an external channel.
- In some database configurations, modify data or affect database availability.

Do not assume every SQLi flaw allows every impact. Demonstrate only the impact supported by the evidence and the test scope.

## 3. Where to look and how to detect it

Potential input sources include:

- Query parameters, path values, form fields, search and category filters.
- Cookies such as analytics or tracking identifiers.
- HTTP headers consumed by application code.
- JSON or XML properties.
- Hidden fields, sorting and pagination controls, report filters, and API inputs.

### Controlled detection workflow

1. Capture a normal request and keep it as a baseline.
2. Identify values that plausibly reach a database query.
3. Change one input at a time using low-impact probes in the authorized environment.
4. Compare response body, response length, status code, redirect behavior, visible records, error behavior, and response time.
5. Repeat tests to rule out caching, network jitter, application validation, and unrelated failures.
6. Confirm the SQLi type and demonstrate only the minimum evidence needed.
7. Record the vulnerable parameter, context, observed signal, impact, and remediation.

A single error or slow response is not proof. Use controlled comparisons and repeatable observations.

## 4. SQL query context matters

An injection point can occur in different parts of a statement and can be interpreted differently depending on the surrounding syntax.

| Context | Example input location | What changes the test approach |
|---|---|---|
| String inside `WHERE` | `category = 'value'` | A quote may close the string literal. |
| Numeric expression | `product_id = 123` | A string quote may be irrelevant; numeric logic may be evaluated directly. |
| `ORDER BY` / identifier | Sort field or direction | SQL identifiers usually cannot be supplied through ordinary value parameters; applications need strict allowlists. |
| Login query | Username or other credential field | Query logic may alter authentication decisions. |
| Cookie / header | Tracking or preference value | Input may be used in background SQL even if it does not appear in the page. |
| XML / JSON body | Structured request property | Encoding, parsing, and validation order can affect what reaches the query. |
| Second-order flow | Data stored first, used in a later query | The injection may trigger at a different endpoint or later workflow step. |

Always determine the context from the actual request/response behavior rather than assuming all parameters are quoted strings.

## 5. UNION-based SQL injection

A `UNION` query appends the rows returned by an injected `SELECT` to the original query's result set. A successful UNION attack generally needs:

1. The same number of selected columns in both queries.
2. Compatible data types in corresponding columns.
3. An injection context and database syntax that allow the statement to parse.
4. A response path where the resulting data can be observed.

### 5.1 Determine the number of columns

Two common approaches:

- Increase an `ORDER BY` column index until the behavior changes or an error is observed.
- Add `NULL` values to a UNION `SELECT` until the number of expressions matches the original result set.

Illustrative lab pattern:

```sql
' UNION SELECT NULL,NULL--
```

A `NULL` value is useful because it is compatible with many SQL data types. The application may suppress database errors, so observe stable changes in the response rather than relying only on visible error text.

### 5.2 Find a text-compatible column

After finding the column count, place a harmless marker string in one output position at a time, leaving other positions as `NULL`. The marker appearing in the rendered response identifies a useful text-compatible column.

```sql
' UNION SELECT 'marker',NULL--
```

The number of expressions must still match the original query. The exact marker and placement depend on the lab's schema and response rendering.

### 5.3 Retrieve data from another table

Once the number of columns and compatible types are known, an injected query can request selected fields from another table in the training database. For example, a lab may expose a `users` table with `username` and `password` fields.

Do not jump directly to data retrieval. First establish the result shape and data-type compatibility, and then identify the table/column names when they are unknown.

### 5.4 Retrieve multiple values in one output column

If the original query exposes only one suitable text column, multiple database values can sometimes be concatenated into one returned string with a delimiter.

Common syntax differs by database:

| Database | Typical concatenation form |
|---|---|
| Oracle | `value1 || value2` |
| PostgreSQL | `value1 || value2` |
| Microsoft SQL Server | `value1 + value2` |
| MySQL | `CONCAT(value1, value2)` |

Use syntax appropriate to the database engine. Delimiters make adjacent values distinguishable in the response.

## 6. Database fingerprinting

Database fingerprinting identifies the database engine or version. This helps select compatible syntax and understand catalog views, functions, comments, and error behavior.

| Database | Common version expression | Notes |
|---|---|---|
| MySQL | `@@version` | Comment syntax commonly uses `#` or `-- ` (double dash followed by a space). |
| Microsoft SQL Server | `@@version` | String concatenation commonly uses `+`. |
| PostgreSQL | `version()` | Supports PostgreSQL-specific functions such as `pg_sleep()`. |
| Oracle | `banner` from `v$version` | A `SELECT` statement normally requires a `FROM` clause; `dual` is a common one-row table. |

These are illustrative syntax references, not universal payloads. A particular SQLi context may require different quoting, casting, or query structure.

## 7. Database schema enumeration

Schema enumeration means identifying tables and columns. In non-Oracle databases, the commonly used metadata views are in `information_schema`.

```sql
SELECT table_name FROM information_schema.tables;

SELECT column_name
FROM information_schema.columns
WHERE table_name = 'users';
```

Oracle uses catalog views such as `all_tables` and `all_tab_columns`. Metadata visibility depends on the database user and privileges. Table names and identifiers may be case-sensitive or normalized differently depending on the engine.

Practical sequence in the lab:

1. Confirm a working UNION structure.
2. Determine compatible output columns.
3. Query the metadata/catalog view appropriate to the database.
4. Identify the likely credential table and relevant fields.
5. Retrieve only the specific lab data needed to validate the exercise.

## 8. Blind SQL injection

Blind SQLi exists when the application does not directly return the results of the injected query. The tester infers the result through a secondary signal.

| Type | Observable signal | What it tells you |
|---|---|---|
| Boolean / conditional response | A page marker, content difference, status, or row count changes | Whether a tested condition is true or false. |
| Conditional error | The application produces an error only when a condition is true | A database condition can be inferred from error/no-error behavior. |
| Time-based | The response is consistently delayed only when a condition is true | The database evaluated a condition that triggered a delay. |
| Out-of-band (OAST) | A DNS or HTTP interaction reaches a controlled external listener | The query caused an external interaction, even without a visible page change. |

### 8.1 Conditional response technique

The application may display a message such as `Welcome back` when a query returns a row. A controlled true/false condition can change whether the marker appears. By testing length and individual character positions, a lab demonstrates how information can be inferred one condition at a time.

### 8.2 Conditional error technique

Some applications suppress query results but return a custom error when the SQL statement causes an error. With a valid query structure, a conditional expression can trigger a database error for one condition and avoid it for another.

This is different from visible error-based SQLi: the key signal is the presence or absence of an error caused by a condition, rather than a verbose error message directly disclosing data.

### 8.3 Visible error-based SQLi

A verbose database error can disclose query fragments, database details, or values included in the error. Type-conversion and XML/database parser errors can sometimes expose data. Detailed SQL errors should never be returned to public users.

### 8.4 Time-based technique

When neither query results nor errors are observable, a conditional delay can provide a boolean signal. Examples of database delay primitives include `pg_sleep()` (PostgreSQL), `SLEEP()` (MySQL), `WAITFOR DELAY` (SQL Server), and Oracle-specific mechanisms.

Time-based testing is noisy. Compare multiple baseline and test samples, keep delays controlled, and avoid high-volume requests. Network latency, server load, asynchronous work, and connection pooling can distort results.

### 8.5 Out-of-band (OAST) technique

An OAST test causes the database or application to interact with a domain controlled by the tester, usually through DNS or HTTP. This is useful when the normal HTTP response has no observable signal or the database query runs asynchronously.

- **Interaction-only test:** confirm that the application causes a DNS/HTTP callback.
- **Data exfiltration demonstration:** in a dedicated lab, demonstrate that a value can influence the callback's subdomain or request metadata.
- Use only the Academy-provided Collaborator endpoint and the designated lab environment. Some Academy OAST labs require Burp Suite Professional / Collaborator.

A callback confirms an interaction, not necessarily a successful data extraction. Preserve evidence such as timestamp, interaction type, and sanitized request details.

## 9. SQL injection in different contexts and encoding

The same SQLi idea may need different handling based on whether input appears in a string, numeric expression, XML element, or another structured context. Parsing and decoding can happen in multiple layers.

In the XML-encoding lab, the stock-check request contains XML, and an input filter blocks an obvious SQLi pattern. XML entity encoding changes how the payload is represented in the request. If the filter and the XML parser interpret the request at different stages, an encoding mismatch can allow the SQL syntax to reach the vulnerable query.

**Important:** encoding is not a security fix. The server must parse input consistently, validate the parsed value, and use parameterized SQL. A WAF is only an additional layer.

## 10. Second-order SQL injection

Second-order SQLi occurs when an application stores attacker-controlled input safely or apparently harmlessly, then later uses that stored value unsafely in a separate SQL query. The input and the vulnerable query may be separated by time, feature, or workflow.

Testing needs to follow the data lifecycle: submit/store the value, identify where it is later retrieved or reused, and then observe the later query behavior. Parameterize every query at every stage, including jobs, admin tools, exports, and background tasks.

## 11. Prevention and secure implementation

### Primary controls

1. **Parameterized queries / prepared statements:** keep SQL structure fixed and bind user values separately.
2. **Safe query builders and ORMs:** use parameter-binding APIs; review raw SQL and dynamic query features carefully.
3. **Allowlist dynamic identifiers:** table names, column names, and sort directions usually cannot be bound as normal values. Map user choices to a finite set of server-defined identifiers.
4. **Least privilege:** application DB accounts should have only the permissions required for their function. Separate read and write identities where practical.
5. **Safe error handling:** return generic errors to clients; keep detailed diagnostics in access-controlled server logs.
6. **Consistent parsing and validation:** decode structured inputs once through a well-defined parser, validate the resulting value, then bind it as data.
7. **Regression testing:** include SQLi tests for all input sources and all query paths, including delayed/second-order use.

### Example: parameterized query

Python DB-API style (placeholder syntax varies by driver):

```python
cursor.execute(
    "SELECT id, name FROM products WHERE category = ?",
    (category,)
)
```

Node.js example (driver syntax varies):

```javascript
const [rows] = await connection.execute(
  'SELECT id, name FROM products WHERE category = ?',
  [category]
);
```

The key property is that the SQL statement is fixed and the value is passed separately. Do not manually quote or concatenate the value into the SQL string.

### Controls that are not sufficient on their own

- Blacklist-based filtering of quotes, keywords, or comments.
- Client-side validation.
- Escaping strings manually throughout the codebase.
- Hiding database error messages without fixing unsafe query construction.
- A WAF or scanner without secure query handling.
- Relying on unpredictable table names or obscure URL paths.

## 12. Practitioner testing workflow / decision guide

| What you observe | Next reasoning step |
|---|---|
| Query result includes injected content | Assess UNION-based or in-band retrieval in the lab. |
| Response has true/false content differences | Build a boolean oracle and validate repeatability. |
| Error occurs only for one condition | Determine whether the error can serve as a conditional oracle. |
| Error message reveals SQL or database data | Record the disclosure and avoid unnecessary extraction. |
| Response time changes predictably | Repeat controlled timing comparisons and check for noise. |
| No visible signal, but external DNS/HTTP callback occurs | Confirm OAST and distinguish interaction from data leakage. |
| A filter blocks recognizable syntax | Analyze encoding/parsing layers; do not assume a filter is a security boundary. |
| Input is stored and later used | Trace the later query for second-order SQLi. |

A good report explains **source → unsafe query sink → observable evidence → impact → root cause → remediation**.

## 13. Common pitfalls

- Guessing database syntax before identifying the likely engine.
- Miscounting `UNION` columns or using incompatible data types.
- Assuming a missing error means the request was safe.
- Mistaking transient latency for a time-based signal.
- Treating an OAST callback as proof of data exfiltration without checking what was actually sent.
- Testing only URL parameters and overlooking cookies, headers, XML, JSON, or stored values.
- Treating WAF bypass as remediation rather than evidence of a fragile defensive layer.
- Reporting maximum theoretical impact without demonstrating it.

## 14. Interview questions

**Q1. What are the requirements for a UNION-based SQL injection?**

The injected and original queries must return the same number of columns, and corresponding columns must have compatible data types.

**Q2. Why use NULL when finding the number of columns?**

`NULL` is compatible with many data types and can reduce type mismatch errors while testing the result-set width.

**Q3. What is the difference between in-band and blind SQLi?**

In-band SQLi exposes query results or errors in the normal response. Blind SQLi requires inference from another signal such as content, errors, timing, or external interactions.

**Q4. What is the difference between conditional error-based and verbose error-based SQLi?**

Conditional error-based SQLi uses error/no-error behavior as a boolean signal. Verbose error-based SQLi exposes useful information inside detailed error messages.

**Q5. Why does DB fingerprinting matter?**

Database engines use different functions, concatenation operators, catalog views, comment rules, and error behavior.

**Q6. What is second-order SQL injection?**

Untrusted data is stored first and triggers SQL injection later when another code path uses that stored value in an unsafe query.

**Q7. What is OAST?**

Out-of-band application security testing observes a controlled external interaction, such as DNS or HTTP, that occurs as a result of processing a test input.

**Q8. What is the best primary mitigation?**

Use parameterized queries / prepared statements and allowlist any dynamic SQL identifiers.

**Q9. Can an ORM prevent SQLi?**

An ORM can help when its parameterized APIs are used correctly, but raw SQL, unsafe query fragments, and dynamic identifiers can still introduce SQLi.

**Q10. Why is a WAF not enough?**

A WAF may add detection and blocking, but filters can be bypassed or misconfigured. The application must use safe query construction.

## 15. References

- [PortSwigger — SQL injection learning path](https://portswigger.net/web-security/learning-paths/sql-injection)
- [PortSwigger — SQL injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger — UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger — Blind SQL injection](https://portswigger.net/web-security/sql-injection/blind)
- [PortSwigger — SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
