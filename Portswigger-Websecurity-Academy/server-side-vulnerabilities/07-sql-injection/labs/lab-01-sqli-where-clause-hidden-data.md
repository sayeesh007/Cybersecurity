# Lab Report: SQL Injection in WHERE Clause Allowing Retrieval of Hidden Data

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | SQL Injection (SQLi) |
| Difficulty | Apprentice |
| Status | Completed |
| Main concept | A category filter changes the SQL WHERE condition and returns unreleased records |
| Tool used in the lab | Burp Suite (Proxy / Repeater) |

## Objective

Modify the product-category filter so the application returns one or more products that are not normally displayed.

## Vulnerability summary

The category filter is used in a database query conceptually similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1;
```

The vulnerable application incorporates the category value into the SQL statement unsafely. As a result, an input can alter the condition and affect which rows are returned.

## Lab methodology

1. Browse the product categories and observe the normal category-filter request.
2. Intercept the request in Burp Suite and identify the category parameter.
3. Send the request to Repeater so that the parameter can be changed in a controlled way.
4. In the PortSwigger lab, use the boolean-condition test demonstrated in the lab to change the query logic.
5. Send the request and inspect the product list for entries that were previously hidden.
6. Verify that unreleased products are now included and the lab is solved.

The lab's documented example changes the category value to a condition equivalent to `'+OR+1=1--`. Use this only in the intentionally vulnerable training lab.

## Finding / observation

The modified category filter caused the application to return products that were not meant to be shown. This demonstrated that the user-supplied category value was interpreted as part of the SQL query structure.

## Root cause

The application constructed a SQL query using untrusted input rather than binding the category as a parameter. The release condition could therefore be altered by the injected logic.

## Impact

Depending on the query and database permissions, SQL injection can expose hidden records, bypass application filters, modify data, or affect database integrity and availability.

## Recommended remediation

- Replace query-string concatenation with parameterized queries or prepared statements.
- Keep the `released` condition as fixed server-side query logic.
- Restrict database privileges to the minimum required.
- Avoid exposing database errors to users.
- Add regression tests for special characters and unexpected input.

## Key learning

An application filter is not a security boundary when the user controls the SQL expression that implements it. Keep SQL syntax fixed and pass user values as parameters.

## Reference

[PortSwigger lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)
