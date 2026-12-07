# Web Application Vulnerability Assessment and Penetration Testing Report

## OWASP Juice Shop

**Assessment Type:** Web Application VAPT
**Assessment Environment:** Local lab
**Target:** `http://192.168.1.5:3000`
**Testing Tools:** Burp Suite Community Edition, Kali Linux, Docker
**Assessment Approach:** Manual security testing
**Report Status:** Final – based on testing performed

---

# 1. Executive Summary

A manual web application security assessment was performed against a locally deployed OWASP Juice Shop application.

The assessment covered reconnaissance, authentication, session management, access control, API security, and SQL injection testing.

Two security findings were reproduced during testing:

1. Broken Object Level Authorization (BOLA/IDOR) in the basket API.
2. SQL injection in the product-search API.

The assessment also reviewed authentication behaviour, session handling, administrative API responses, and unauthenticated access to a user identity endpoint.

The assessment was limited to the local training environment. No production systems were tested.

## 1.1 Findings Summary

| ID | Finding | Provisional Severity |
|---|---|---|
| F-001 | BOLA/IDOR in Basket API | Medium |
| F-002 | SQL Injection in Product Search | Medium – provisional |

Severity ratings are preliminary because the full impact of both vulnerabilities was not assessed.

---

# 2. Scope

## 2.1 In-Scope Target

- Application: OWASP Juice Shop
- URL: `http://192.168.1.5:3000`
- Environment: Locally deployed Docker container
- Testing: Authorized testing of the local training application

## 2.2 Testing Areas

- Application reconnaissance
- Authentication and registration behaviour
- Session management
- Access control
- REST API security
- SQL injection
- Administrative API review

## 2.3 Out of Scope

- External websites and third-party domains
- Production systems
- Denial-of-service testing
- Destructive testing
- Credential harvesting or extraction
- Testing outside the local lab environment

---

# 3. Methodology

The assessment used a manual testing approach with Burp Suite Community Edition.

The general workflow was:

1. Browse the application and identify accessible routes and API endpoints.
2. Capture HTTP requests and responses through Burp Suite Proxy.
3. Inspect and replay selected requests using Burp Repeater.
4. Test authentication and session behaviour.
5. Compare access between two controlled test accounts.
6. Review selected API endpoints and input handling.
7. Record evidence and document reproducible observations.
8. Prepare findings with impact and remediation recommendations.

---

# 4. Tools Used

| Tool | Purpose |
|---|---|
| Burp Suite Community Edition | HTTP interception, request inspection and replay |
| Kali Linux | Testing environment |
| Docker | Local application deployment |
| OWASP Juice Shop | Vulnerable training application |
| Browser Developer Tools | Browser-side application inspection |

---

# 5. Assessment Results

## 5.1 Reconnaissance

Application routes and API endpoints were identified through application browsing and Burp Suite Site Map.

Observed endpoint categories included:

- `/rest`
- `/api`
- `/rest/user`
- `/rest/products`
- `/rest/basket`
- `/rest/admin`

The product-search endpoint was identified as:

`GET /rest/products/search?q=`

**Result:** Reconnaissance completed.

**Evidence:**
- `Evidence/01-Reconnaissance/E-001-site-map.png`
- `Evidence/01-Reconnaissance/E-002-api-endpoint-discovery.png`

## 5.2 Authentication Testing

Registration and login behaviour was examined using controlled test accounts.

Successful and unsuccessful authentication scenarios were recorded.

**Result:** Authentication behaviour reviewed. No additional authentication vulnerability is claimed in this report based solely on these tests.

**Evidence:** `Evidence/02-Authentication/`

## 5.3 Session Management

The assessment examined token handling, logout behaviour, and unauthenticated access.

Observations included:

- Authentication information was present in request headers and cookies.
- A previously authenticated request appeared to remain usable after logout. This requires further independent validation before being reported as a confirmed vulnerability.
- An unauthenticated request to `/rest/user/whoami` returned an empty user object rather than private account information.

**Result:** Session behaviour reviewed. Logout invalidation requires further validation.

**Evidence:**
- `Evidence/03-Session-Management/001-token-local-storage.png`
- `Evidence/03-Session-Management/004-before-logout.png`
- `Evidence/03-Session-Management/005-after-logout.png`
- `Evidence/03-Session-Management/006-unauthenticated-access.png`

## 5.4 Access Control Testing

Two controlled test accounts were used to examine basket access.

While authenticated as Account A, a request was modified to access Account B's basket using its basket identifier.

The response returned the basket resource associated with Account B.

**Result:** Cross-account basket access reproduced. See F-001.

Administrative endpoints were also reviewed. No administrative privilege escalation was demonstrated.

**Evidence:**
- `Evidence/04-Access-Control/001-account-a-whoami.png`
- `Evidence/04-Access-Control/002-account-b-whoami.png`
- `Evidence/04-Access-Control/004-account-a-basket.png`
- `Evidence/04-Access-Control/003-account-b-basket.png`
- `Evidence/04-Access-Control/005-cross-account-basket-test.png`
- `Evidence/04-Access-Control/007-admin-configuration.png`
- `Evidence/04-Access-Control/008-admin-application-version.png`

## 5.5 API Security Testing

The product-search API was tested using normal, empty, and special-character inputs.

Administrative API responses were also inspected.

The SQL injection observation is documented separately as F-002.

**Result:** API review completed.

**Evidence:** `Evidence/06-API-Security/`

## 5.6 SQL Injection Testing

The product-search endpoint was tested using a controlled SQL injection input.

The injected request returned product records. A separate control request using a nonexistent product name returned an empty data array.

The difference in behaviour supports the SQL injection finding documented as F-002.

No database credential extraction or password-hash extraction was attempted.

**Result:** SQL injection reproduced in the local training environment.

**Evidence:**
- `Evidence/06-API-Security/003-special-character-search.png`
- `Evidence/05-SQL-Injection/001-query-manipulation.png`
- `Evidence/05-SQL-Injection/002-control-no-results.png`

---

# 6. Detailed Findings

## F-001 – Broken Object Level Authorization (BOLA/IDOR)

**Affected Endpoint:** `GET /rest/basket/{basketId}`

**Provisional Severity:** Medium

### Description

The basket API did not appear to enforce ownership checks when a basket identifier was changed.

During testing, Account A was authenticated and its basket request was modified to reference Account B's basket identifier.

The application returned the basket resource belonging to Account B.

### Proof of Concept

1. Authenticate as Account A.
2. Identify Account A's basket identifier.
3. Identify Account B's basket identifier using the controlled test environment.
4. Send a basket request as Account A using Account B's basket identifier.
5. Observe that the server returns Account B's basket resource.

### Impact

An authenticated user may be able to access another user's basket resource by manipulating the basket identifier.

The demonstrated impact was unauthorized read access. Cross-account modification was not tested, and no sensitive basket contents were demonstrated.

### Recommendation

- Enforce server-side ownership checks on every basket request.
- Derive the authorized user identity from the authenticated session.
- Reject requests for resources owned by another user.
- Add authorization tests for cross-account resource access.

### Evidence

- `004-account-a-basket.png`
- `003-account-b-basket.png`
- `005-cross-account-basket-test.png`

---

## F-002 – SQL Injection in Product Search

**Affected Endpoint:** `GET /rest/products/search?q=`

**Affected Parameter:** `q`

**Provisional Severity:** Medium – requires further impact assessment

### Description

Testing demonstrated that crafted input supplied through the product-search parameter could alter the endpoint's query behaviour.

The injected request returned product records, whereas a control request containing a nonexistent product name returned an empty data array.

### Proof of Concept

1. Access the product-search endpoint.
2. Submit a normal product-search request.
3. Submit the controlled SQL injection test input.
4. Observe the returned product records.
5. Submit a nonexistent product name as a control.
6. Observe the empty data array in the control response.

### Impact

The observed behaviour indicates that user-controlled input can influence the underlying database query.

Depending on the database query and application privileges, SQL injection can potentially expose or manipulate database information. Those additional impacts were not tested in this assessment.

### Recommendation

- Use parameterized queries and prepared statements.
- Avoid constructing SQL queries through string concatenation.
- Validate and safely handle user-controlled search input.
- Apply least-privilege database permissions.
- Retest the endpoint after remediation.

### Evidence

- `003-special-character-search.png`
- `001-query-manipulation.png`
- `002-control-no-results.png`

---

# 7. Limitations

- The assessment was performed against a local OWASP Juice Shop instance.
- Only selected endpoints and application behaviours were tested.
- The full application attack surface was not exhaustively assessed.
- SQL injection impact beyond the demonstrated query manipulation was not investigated.
- Cross-account basket modification was not tested.
- Logout token invalidation requires further validation.
- No production environment was assessed.

---

# 8. Conclusion

The assessment reproduced two security issues in the local OWASP Juice Shop environment: cross-account basket access through identifier manipulation and SQL injection through the product-search parameter.

The work involved manual HTTP request inspection, authenticated testing with separate accounts, API review, controlled input testing, evidence collection, and vulnerability documentation.

The findings include reproduction steps, observed impact, supporting evidence, and remediation recommendations.

---

# 9. Evidence Handling

All screenshots and supporting evidence are maintained in the project's `Evidence/` directory.

Before sharing this report or its evidence publicly:

- Redact authentication tokens and session cookies.
- Redact test-account email addresses where appropriate.
- Remove any personal or sensitive information.
- Confirm that no active credentials remain in screenshots or raw request files.

**End of Report**
