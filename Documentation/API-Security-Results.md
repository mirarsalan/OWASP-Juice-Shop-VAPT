# API Security Assessment Results

## 1. Assessment Overview

**Target:** OWASP Juice Shop

**Target URL:** `http://192.168.1.5:3000`

**Testing Tool:** Burp Suite Community Edition

**Testing Type:** Manual REST API security assessment

## 2. Endpoints Reviewed

| Endpoint | Method | Purpose |
|---|---|---|
| `/rest/products/search?q=` | GET | Product search |
| `/rest/user/whoami` | GET | Current user identity |
| `/rest/basket/{basketId}` | GET | Basket resource access |
| `/rest/admin/application-configuration` | GET | Application configuration |
| `/rest/admin/application-version` | GET | Application version |

## 3. Product Search API Testing

The product-search endpoint was tested using normal, empty, special-character and controlled SQL injection inputs.

### 3.1 Normal Search

A normal product-search request was submitted.

**Observation:** The application returned matching product information.

**Evidence:**
- `Evidence/06-API-Security/002-normal-product-search.png`

### 3.2 Empty Search

An empty search parameter was submitted.

**Observation:** The endpoint returned an empty result.

**Evidence:**
- `Evidence/06-API-Security/001-empty-search.png`

### 3.3 Special Character Input

A URL-encoded single quote was submitted through the search parameter.

**Observation:** The endpoint returned HTTP 200 without an obvious SQL error.

This test alone did not establish SQL injection.

**Evidence:**
- `Evidence/06-API-Security/003-special-character-search.png`

### 3.4 Controlled SQL Injection Test

A controlled input was submitted through the `q` parameter.

**Observation:** The injected request returned product records, whereas a separate nonexistent-product control request returned an empty data array.

This behaviour is documented separately as F-002.

**Evidence:**
- `Evidence/05-SQL-Injection/001-query-manipulation.png`
- `Evidence/05-SQL-Injection/002-control-no-results.png`

## 4. Administrative API Review

Two administrative API endpoints were reviewed using an ordinary authenticated test account.

### 4.1 Application Configuration

Endpoint:

`GET /rest/admin/application-configuration`

**Observation:** The endpoint returned HTTP 200 and application configuration data.

A manual review did not identify obvious credentials or secrets in the inspected response. A complete secrets audit was not performed.

**Evidence:**
- `Evidence/04-Access-Control/007-admin-configuration.png`

### 4.2 Application Version

Endpoint:

`GET /rest/admin/application-version`

**Observation:** The endpoint returned HTTP 200 and disclosed the application version.

Version disclosure was recorded as an informational observation. No further security impact was established.

**Evidence:**
- `Evidence/04-Access-Control/008-admin-application-version.png`

## 5. Other API Observations

The `/rest/user/whoami` endpoint was reviewed using authenticated and unauthenticated requests.

The unauthenticated request returned an empty user object rather than private account information.

Basket API authorization testing is documented separately in F-001 and the Access Control Results document.

## 6. Assessment Limitations

- Testing was restricted to the locally deployed OWASP Juice Shop environment.
- Only selected endpoints were reviewed.
- No production systems were tested.
- No database credential extraction was attempted.
- No complete administrative secrets audit was performed.
- Findings are limited to the observed request and response behaviour.

## 7. Conclusion

The API assessment reviewed selected REST endpoints and identified SQL injection behaviour in the product-search parameter, documented as F-002.

Administrative API responses were also reviewed. No confirmed administrative privilege escalation was established during the tests performed.
