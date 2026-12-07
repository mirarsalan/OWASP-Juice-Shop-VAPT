# F-002 – SQL Injection in Product Search

**Affected endpoint:** `GET /rest/products/search`

**Affected parameter:** `q`

**Vulnerability:** SQL Injection (SQLi)

**Severity:** Medium – provisional, pending further impact assessment

## Description

Manual testing of the product-search endpoint demonstrated that SQL query manipulation is possible through the `q` parameter.

A crafted input caused the endpoint to return product records, while a control request containing a nonexistent product name returned an empty data array.

## Evidence

- `Evidence/06-API-Security/003-special-character-search.png` – Initial special-character input test
- `Evidence/05-SQL-Injection/001-query-manipulation.png` – Crafted query returned product records
- `Evidence/05-SQL-Injection/002-control-no-results.png` – Control query returned an empty data array

## Observed impact

The tested input altered the behaviour of the product-search query and returned records beyond the expected control-test result.

The assessment did not attempt to extract user credentials, password hashes, or other database contents. The full extent of possible database exposure was not assessed.

## Recommendation

- Use parameterized SQL queries or prepared statements.
- Never concatenate user-controlled input directly into SQL statements.
- Apply server-side input validation.
- Ensure database accounts operate with the minimum required privileges.
- Retest the endpoint after remediation.

## Assessment status

Reproduced in the local OWASP Juice Shop test environment. Further impact assessment was intentionally not performed.
