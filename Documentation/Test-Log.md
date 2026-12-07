# Web Application VAPT – Test Log

## 1. Assessment Information

| Item | Details |
|---|---|
| Target | OWASP Juice Shop |
| Target URL | http://192.168.1.5:3000 |
| Environment | Local Docker deployment |
| Testing platform | Kali Linux |
| Testing tool | Burp Suite Community Edition |
| Assessment type | Manual Web Application Security Testing |

## 2. Test Execution Log

| Test ID | Assessment Area | Test Description | Actual Observation | Status | Evidence |
|---|---|---|---|---|---|
| T-001 | Reconnaissance | Identify application routes and API categories | Application functionality and route categories identified through Burp Site Map | Completed | Evidence/01-Reconnaissance/ |
| T-002 | Authentication | Test login and registration scenarios | Valid and invalid login and registration scenarios examined | Completed | Evidence/02-Authentication/ |
| T-003 | Session Management | Inspect token storage, cookies and logout behaviour | Token and cookie handling inspected; logout invalidation requires further validation | Completed – Inconclusive for logout invalidation | Evidence/03-Session-Management/ |
| T-004 | Access Control | Test access to another user's basket | Account A successfully accessed Account B's basket by changing the basket identifier | Finding identified | Evidence/04-Access-Control/ |
| T-005 | SQL Injection | Test product-search parameter | Crafted input returned product records; nonexistent-product control returned an empty array | Finding identified | Evidence/05-SQL-Injection/ |
| T-006 | API Security | Review selected REST API endpoints | Product search, user identity, basket and administrative API responses reviewed | Completed | Evidence/06-API-Security/ and Evidence/04-Access-Control/ |

## 3. Detailed Observations

### T-001 – Reconnaissance

- Application routes and functionality were explored.
- Burp Suite Site Map was used to identify route categories.
- Product search and other API functionality were identified.

### T-002 – Authentication

The following scenarios were examined:

- Valid login
- Invalid password
- Invalid email
- Valid registration
- Invalid email format
- Password mismatch
- Duplicate email registration

No additional authentication vulnerability is claimed based solely on these tests.

### T-003 – Session Management

- Browser token storage was inspected.
- Cookie attributes were reviewed.
- Authenticated HTTP requests were inspected.
- Requests before and after logout were compared.
- Unauthenticated access to the user identity endpoint was examined.

A previously authenticated request appeared to remain usable after logout. This observation requires further validation before being classified as a confirmed vulnerability.

### T-004 – Access Control

Two controlled accounts were used.

Account A accessed Account B's basket by changing the basket identifier in the request.

This behaviour is documented as F-001.

### T-005 – SQL Injection

The product-search endpoint was tested using controlled input.

The injected request returned product records, while a separate nonexistent-product control request returned an empty data array.

This behaviour is documented as F-002.

### T-006 – API Security

Selected API endpoints were reviewed for their response behaviour, authentication context and input handling.

Administrative API responses were also inspected. No administrative privilege escalation was demonstrated.

## 4. Assessment Limitations

- Testing was limited to the local OWASP Juice Shop environment.
- Cross-account basket modification was not tested.
- SQL injection impact beyond the demonstrated query manipulation was not assessed.
- Logout token invalidation requires further validation.
- No production systems were tested.

## 5. Conclusion

The assessment covered six testing areas and produced two documented security findings: F-001 and F-002.

All observations are limited to the behaviour demonstrated during the assessment.
