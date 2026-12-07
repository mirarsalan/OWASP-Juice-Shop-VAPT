# Assessment Methodology

## 1. Overview

This document describes the methodology followed during the Web Application Vulnerability Assessment and Penetration Testing (VAPT) of OWASP Juice Shop.

The assessment followed a structured, manual testing approach using Burp Suite Community Edition and a locally deployed OWASP Juice Shop environment.

## 2. Assessment Environment

| Component | Details |
|---|---|
| Target application | OWASP Juice Shop |
| Target URL | http://192.168.1.5:3000 |
| Operating system | Kali Linux |
| Deployment | Docker |
| Interception proxy | Burp Suite Community Edition |
| Browser | Web browser configured to use Burp Proxy |

## 3. Testing Phases

### Phase 1 – Reconnaissance

- Browse the application and identify its major functionality.
- Discover accessible application routes and API endpoints.
- Review the Burp Suite Site Map.
- Identify relevant authentication, user, product, basket and administrative endpoints.
- Maintain an endpoint inventory.

### Phase 2 – Authentication Testing

- Test valid and invalid login scenarios.
- Review registration behaviour.
- Test basic input validation for registration fields.
- Observe application responses to unsuccessful authentication attempts.

### Phase 3 – Session Management Testing

- Inspect authentication token storage in the browser.
- Review cookies and their security attributes.
- Inspect authenticated HTTP requests.
- Test application behaviour before and after logout.
- Review access to selected endpoints without authentication.

### Phase 4 – Access Control Testing

- Create and use two controlled test accounts.
- Compare account-specific API responses.
- Review basket identifiers and associated user ownership.
- Test whether one authenticated account can access another account's basket resource.
- Review selected administrative API endpoints.

### Phase 5 – SQL Injection Testing

- Identify input parameters used by the product-search API.
- Establish normal and control responses.
- Submit controlled SQL injection test input in the local training environment.
- Compare injected and control responses.
- Record reproducible behaviour and supporting screenshots.

### Phase 6 – API Security Review

- Review selected REST API endpoints.
- Inspect HTTP methods, status codes and response bodies.
- Test normal, empty and special-character search inputs.
- Review selected administrative API responses.
- Document observations and limitations.

## 4. Testing Approach

Burp Suite Proxy was used to intercept and inspect application HTTP traffic.

Burp Repeater was used to manually modify and resend selected requests to evaluate server-side behaviour.

Testing was performed using controlled accounts and requests against the local training application.

Screenshots were captured to preserve evidence of important requests, responses and application behaviour.

## 5. Evidence Collection

Evidence was organized by assessment phase under the `Evidence/` directory.

Each relevant screenshot was assigned a descriptive filename to support traceability between:

- Testing phase
- Request and response
- Finding
- Final assessment report

Authentication tokens, session cookies and other sensitive values must be redacted before evidence is shared publicly.

## 6. Finding Documentation

Each confirmed finding was documented with:

- Finding identifier
- Vulnerability title
- Affected endpoint or parameter
- Description
- Reproduction steps
- Observed impact
- Severity assessment
- Remediation recommendations
- Supporting evidence

Severity ratings are provisional where the full impact was not assessed.

## 7. Assessment Limitations

- Testing was restricted to the locally deployed OWASP Juice Shop environment.
- Only selected application functionality and endpoints were assessed.
- No production systems were tested.
- No denial-of-service testing was performed.
- SQL injection impact beyond the observed query manipulation was not assessed.
- Cross-account basket modification was not tested.
- Session invalidation after logout requires further validation.

## 8. Conclusion

The methodology provided a structured approach to manual web application testing, covering reconnaissance, authentication, session management, access control, SQL injection and API security.

The assessment results and identified vulnerabilities are documented separately in the project's `Findings/` and `Reports/` directories.
