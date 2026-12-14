# SQL Injection Learning Path — 51 Checkpoints

The PortSwigger SQL injection learning path displays **0 of 51** as its progress denominator. The following is a structured recap of the 51 checkpoints grouped by the section totals shown in the learning path. It is not a list of 51 separate labs.

> Learner-reported status: **51/51 completed**.

| # | Learning section | Checkpoints | Main skill to retain |
|---:|---|---:|---|
| 1 | What is SQL injection? | 1 | Understand unsafe data/query composition and impact. |
| 2 | How to detect SQLi | 2 | Test controlled changes and recognize different query contexts. |
| 3 | Retrieving hidden data | 3 | Understand how changing a WHERE condition alters returned rows. |
| 4 | Subverting application logic | 2 | Recognize how SQLi can change application/authentication decisions. |
| 5 | SQLi UNION attacks | 2 | Understand how UNION appends result sets and its requirements. |
| 6 | Determining number of columns | 4 | Use ORDER BY / NULL probes and understand DB-specific syntax. |
| 7 | Finding useful data types | 2 | Identify text-compatible output positions. |
| 8 | Retrieving interesting data | 2 | Retrieve fields from another table after aligning the result shape. |
| 9 | Multiple values in one column | 2 | Use DB-specific concatenation and delimiters. |
| 10 | Examining the database | 5 | Fingerprint the engine and enumerate tables/columns. |
| 11 | Blind SQL injection | 2 | Understand indirect inference and why results may not be visible. |
| 12 | Conditional responses | 4 | Build a true/false response oracle and infer values. |
| 13 | Error-based SQL injection | 7 | Use conditional errors and understand verbose error disclosure. |
| 14 | Time delays | 3 | Use carefully controlled timing as an inference channel. |
| 15 | Out-of-band / OAST | 5 | Trigger and observe controlled external interactions. |
| 16 | SQLi in different contexts | 2 | Adapt to input context and structured formats such as XML. |
| 17 | Second-order SQLi | 1 | Trace stored input to later unsafe query use. |
| 18 | Preventing SQLi | 2 | Apply parameterization and layered defensive controls. |
| | **Total** | **51** | |

## The 51 learning checkpoints

The checkboxes below follow the learning-path content outline. Lesson items and labs both count toward the 51-item progress total.

### Foundations and UNION techniques

- [x] 01. What is SQL injection (SQLi)?
- [x] 02. How to detect SQL injection vulnerabilities
- [x] 03. SQL injection in different parts of the query
- [x] 04. Retrieving hidden data
- [x] 05. Retrieving hidden data — continued
- [x] 06. Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
- [x] 07. Subverting application logic
- [x] 08. Lab: SQL injection vulnerability allowing login bypass
- [x] 09. SQL injection UNION attacks
- [x] 10. SQL injection UNION attacks — continued
- [x] 11. Determining the number of columns required
- [x] 12. Determining the number of columns required — continued
- [x] 13. Lab: UNION attack, determining the number of columns returned by the query
- [x] 14. Database-specific syntax
- [x] 15. Finding columns with a useful data type
- [x] 16. Lab: UNION attack, finding a column containing text
- [x] 17. Using a UNION attack to retrieve interesting data
- [x] 18. Lab: UNION attack, retrieving data from other tables
- [x] 19. Retrieving multiple values within a single column
- [x] 20. Lab: UNION attack, retrieving multiple values in a single column

### Database examination and blind SQL injection

- [x] 21. Examining the database in SQL injection attacks
- [x] 22. Querying the database type and version
- [x] 23. Lab: Querying the database type and version on MySQL and Microsoft
- [x] 24. Listing the contents of the database
- [x] 25. Lab: Listing the database contents on non-Oracle databases
- [x] 26. Blind SQL injection
- [x] 27. What is blind SQL injection?
- [x] 28. Exploiting blind SQL injection by triggering conditional responses
- [x] 29. Conditional responses — continued
- [x] 30. Conditional responses — continued
- [x] 31. Lab: Blind SQL injection with conditional responses
- [x] 32. Error-based SQL injection
- [x] 33. Exploiting blind SQL injection by triggering conditional errors
- [x] 34. Conditional errors — continued
- [x] 35. Lab: Blind SQL injection with conditional errors
- [x] 36. Extracting sensitive data via verbose SQL error messages
- [x] 37. Verbose SQL error messages — continued
- [x] 38. Lab: Visible error-based SQL injection
- [x] 39. Exploiting blind SQL injection by triggering time delays
- [x] 40. Time delays — continued
- [x] 41. Lab: Blind SQL injection with time delays and information retrieval
- [x] 42. Exploiting blind SQL injection using out-of-band (OAST) techniques
- [x] 43. OAST techniques — continued
- [x] 44. Lab: Blind SQL injection with out-of-band interaction
- [x] 45. OAST techniques — continued
- [x] 46. Lab: Blind SQL injection with out-of-band data exfiltration

### Contexts, second-order SQLi, and prevention

- [x] 47. SQL injection in different contexts
- [x] 48. Lab: SQL injection with filter bypass via XML encoding
- [x] 49. Second-order SQL injection
- [x] 50. How to prevent SQL injection
- [x] 51. How to prevent SQL injection — continued

## Practitioner labs embedded in the path

The learning-path outline embeds the following 13 Practitioner-labelled lab exercises:

- [x] 01 — [UNION attack, determine number of columns](labs/01-union-determine-column-count.md)
- [x] 02 — [UNION attack, find a column containing text](labs/02-union-find-text-column.md)
- [x] 03 — [UNION attack, retrieve data from other tables](labs/03-union-retrieve-other-tables.md)
- [x] 04 — [UNION attack, retrieve multiple values in one column](labs/04-union-multiple-values-one-column.md)
- [x] 05 — [Query database type/version on MySQL and Microsoft](labs/05-query-database-version-mysql-microsoft.md)
- [x] 06 — [List database contents on non-Oracle databases](labs/06-list-database-contents-non-oracle.md)
- [x] 07 — [Blind SQLi with conditional responses](labs/07-blind-conditional-responses.md)
- [x] 08 — [Blind SQLi with conditional errors](labs/08-blind-conditional-errors.md)
- [x] 09 — [Visible error-based SQL injection](labs/09-visible-error-based-sqli.md)
- [x] 10 — [Blind SQLi with time delays and information retrieval](labs/10-time-delays-information-retrieval.md)
- [x] 11 — [Blind SQLi with out-of-band interaction](labs/11-oast-out-of-band-interaction.md)
- [x] 12 — [Blind SQLi with out-of-band data exfiltration](labs/12-oast-data-exfiltration.md)
- [x] 13 — [SQLi with filter bypass via XML encoding](labs/13-xml-encoding-filter-bypass.md)

The path also presents learning material tagged Apprentice within the overall Practitioner-labelled path. This folder summarizes the full curriculum while giving separate reports to the 13 Practitioner labs listed in the path outline. Other SQL injection labs outside this learning-path outline are not counted in this set.

## Official source

[PortSwigger — SQL injection learning path](https://portswigger.net/web-security/learning-paths/sql-injection)
