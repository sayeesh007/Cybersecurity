# SQL Injection (SQLi) — Apprentice Notes

## 1. What is SQL injection?

SQL injection occurs when user input is incorporated into a database query in a way that allows the input to change the intended SQL syntax or logic. It commonly happens when an application builds query strings through unsafe concatenation.

A vulnerable pattern conceptually looks like:

```sql
SELECT * FROM products WHERE category = '<user_input>' AND released = 1;
```

If the input is treated as SQL syntax rather than a value, the intended filter can be altered.

## 2. Where to look

SQL injection may occur in any input that influences a database query, including:

- Query-string parameters and form fields.
- Login and search forms.
- Cookies and HTTP headers.
- JSON or XML fields consumed by the back end.
- Sorting, filtering, pagination, and report parameters.

Do not assume that a value is safe because it is hidden from the page or not directly typed into a visible form.

## 3. How to detect SQL injection

In an authorized test environment, compare a normal request with carefully controlled variations:

- **Quote behavior:** Does a quote or special character produce a different response or database error?
- **Boolean behavior:** Do logically true and false conditions cause consistent differences in the returned content?
- **Response behavior:** Do status, length, redirects, or visible records change unexpectedly?
- **Timing behavior:** Does a deliberately controlled condition cause a repeatable delay? Use caution and minimal requests.
- **Out-of-band behavior:** In advanced scenarios, can the database trigger a controlled external interaction? This is beyond the scope of the two Apprentice labs documented here.

A single unexpected response is not proof. Repeat the comparison in a controlled lab and rule out caching, validation, and ordinary application behavior.

## 4. Retrieving hidden data

A product catalogue may intentionally show only records marked as released. If user input changes the `WHERE` condition, the query can return records that should remain hidden.

The Apprentice lab demonstrates an input that changes the category filter's logic so the result includes unreleased products. The important lesson is that application-side filtering must not be built by concatenating untrusted input into SQL.

## 5. Subverting application logic / login bypass

A login function may compare a submitted username and password using a SQL query. If the username field is incorporated unsafely, an input may alter the query's logic or comment out the remaining condition. The lab demonstrates authentication bypass caused by a modified query structure.

This does not mean SQL injection is limited to login forms. Any unsafe query context can be affected, and the exact behavior depends on the database engine and query structure.

## 6. Prevention — most important interview topic

- Use **parameterized queries / prepared statements** so data is bound separately from SQL syntax.
- Use safe ORM query APIs correctly; an ORM does not automatically make every raw query safe.
- Avoid constructing SQL by concatenating untrusted input.
- Use allowlists for dynamic identifiers such as column names or sort directions, which generally cannot be bound as ordinary values.
- Give the database account only the permissions the application requires.
- Return generic errors to users and keep detailed diagnostics in protected logs.
- Validate input for business rules, but do not treat validation or escaping as a replacement for parameterization.
- Keep database drivers and frameworks updated.

## Lesson-by-lesson recap

| Learning item | What to remember |
|---|---|
| What is SQL injection? | User input changes the intended SQL statement because the application does not separate data from query syntax. |
| How to detect SQL injection | Compare baseline requests with controlled quote, boolean, error, and timing variations in an authorized environment. |
| Retrieving hidden data | Changing a filter condition can reveal records the application intended to exclude. |
| Retrieving hidden data — continued | A true condition can broaden the result set; inspect whether hidden or unreleased rows appear. |
| WHERE-clause hidden-data lab | The category input altered the query condition and caused unreleased product records to appear. |
| Subverting application logic | SQL injection can change the meaning of authentication or business-logic queries, not just retrieve records. |
| Login-bypass lab | A crafted username changed the login query structure and bypassed the intended password check. |

## 7. Apprentice learning-path inventory (7 items)

1. What is SQL injection (SQLi)?
2. How to detect SQL injection vulnerabilities
3. Retrieving hidden data
4. Retrieving hidden data — continued
5. Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
6. Subverting application logic
7. Lab: SQL injection vulnerability allowing login bypass

## 8. Completed lab reports

- [Lab 1 — SQL injection in WHERE clause allowing retrieval of hidden data](labs/lab-01-sqli-where-clause-hidden-data.md)
- [Lab 2 — SQL injection vulnerability allowing login bypass](labs/lab-02-sqli-login-bypass.md)

## 9. Quick self-test

**Q: What is the most reliable primary defense against SQL injection?**

A: Parameterized queries / prepared statements, with dynamic identifiers restricted through allowlists.

**Q: What did the hidden-data lab demonstrate?**

A: A category parameter changed the `WHERE` clause so records that were intended to remain hidden were returned.

**Q: What did the login-bypass lab demonstrate?**

A: A username input changed the logic of the SQL query used to authenticate a user.

**Q: Does input validation alone prevent SQL injection?**

A: No. Validation supports business rules, but query parameters must still be separated from SQL syntax.

## Key takeaway

SQL injection is a code/data separation failure. Parameterize values, safely handle dynamic query structure, and minimize database privileges.

## References

- [PortSwigger — SQL injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger — SQL injection learning path](https://portswigger.net/web-security/learning-paths/sql-injection)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
