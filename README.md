# OWASP Juice Shop – Web Application VAPT

A hands-on Web Application Vulnerability Assessment and Penetration Testing (VAPT) project conducted against a locally deployed OWASP Juice Shop environment.

The project demonstrates practical experience with HTTP request analysis, authentication testing, session management, access control testing, SQL injection assessment, and REST API security review.

## Project Overview

| Detail | Description |
|---|---|
| Project | OWASP Juice Shop Web Application VAPT |
| Assessment type | Manual Web Application Security Testing |
| Target | OWASP Juice Shop |
| Environment | Local Docker deployment |
| Operating system | Kali Linux |
| Interception and testing | Burp Suite Community Edition |
| Testing approach | Manual HTTP request inspection and replay |

## Objectives

- Understand the application's attack surface through reconnaissance.
- Identify and review application routes and REST API endpoints.
- Assess authentication and session management behaviour.
- Test authorization boundaries using two controlled accounts.
- Assess product-search input handling for SQL injection.
- Review selected REST API endpoints.
- Document reproducible security observations with supporting evidence.
- Provide remediation recommendations for identified vulnerabilities.

## Tools and Technologies

- **Burp Suite Community Edition:** HTTP interception, request inspection and Repeater testing.
- **Kali Linux:** Security testing environment.
- **Docker:** Local application deployment.
- **OWASP Juice Shop:** Intentionally vulnerable web application.
- **HTTP and REST APIs:** Manual request and response analysis.

## Assessment Coverage

| Phase | Assessment Area | Status |
|---|---|---|
| 01 | Reconnaissance | Completed |
| 02 | Authentication Testing | Completed |
| 03 | Session Management | Completed |
| 04 | Access Control Testing | Completed |
| 05 | SQL Injection Testing | Completed |
| 06 | API Security Review | Completed |

## Key Findings

### F-001 – Broken Object Level Authorization (BOLA/IDOR)

**Affected endpoint:** `GET /rest/basket/{basketId}`

Cross-account basket access was reproduced by modifying the basket identifier while authenticated as a separate test account.

The application returned the basket resource associated with the other account.

**Observed impact:** Unauthorized read access to another user's basket resource.

**Limitation:** Cross-account basket modification was not tested.

### F-002 – SQL Injection in Product Search

**Affected endpoint:** `GET /rest/products/search?q=`

Controlled input testing demonstrated that a crafted search parameter altered query behaviour and returned product records. A separate nonexistent-product control request returned an empty result.

**Observed impact:** SQL query manipulation through the product-search parameter.

**Limitation:** Database credential extraction and broader database impact were not assessed.

## Repository Structure

```text
OWASP-Juice-Shop-VAPT/
├── README.md
├── Documentation/
│   ├── Scope.md
│   ├── Methodology.md
│   ├── Reconnaissance.md
│   ├── Endpoint-Inventory.md
│   ├── Test-Log.md
│   ├── Access-Control-Results.md
│   ├── API-Security-Results.md
│   └── Session-Management-Results.md
├── Evidence/
│   ├── 01-Reconnaissance/
│   ├── 02-Authentication/
│   ├── 03-Session-Management/
│   ├── 04-Access-Control/
│   ├── 05-SQL-Injection/
│   └── 06-API-Security/
├── Findings/
│   ├── F-001-IDOR-Basket-Access.md
│   └── F-002-SQL-Injection-Product-Search.md
└── Reports/
    └── Final-VAPT-Report.md
```

## Documentation

- [Assessment Scope](Documentation/Scope.md)
- [Assessment Methodology](Documentation/Methodology.md)
- [Reconnaissance Results](Documentation/Reconnaissance.md)
- [Endpoint Inventory](Documentation/Endpoint-Inventory.md)
- [Authentication Results](Documentation/Authentication-Results.md)
- [Session Management Results](Documentation/Session-Management-Results.md)
- [Access Control Results](Documentation/Access-Control-Results.md)
- [API Security Results](Documentation/API-Security-Results.md)
- [Test Log](Documentation/Test-Log.md)
- [Final VAPT Report](Reports/Final-VAPT-Report.md)

## Findings

- [F-001 – BOLA/IDOR in Basket API](Findings/F-001-IDOR-Basket-Access.md)
- [F-002 – SQL Injection in Product Search](Findings/F-002-SQL-Injection-Product-Search.md)

## Evidence

Screenshots of relevant requests, responses and testing observations are organized by assessment phase under the `Evidence/` directory.

Evidence is intended to support reproducibility and traceability between testing activities, findings and the final report.

## Assessment Limitations

- Testing was conducted only against a locally deployed OWASP Juice Shop instance.
- The assessment covered selected functionality and endpoints, not every possible application vulnerability.
- SQL injection impact beyond the observed query manipulation was not assessed.
- Cross-account basket modification was not tested.
- Logout token invalidation requires further validation.
- No production systems were tested.

## Disclaimer

This project was conducted for educational and portfolio purposes against an intentionally vulnerable application deployed in a controlled local environment.

No unauthorized systems were targeted.

## Author

Independent Cybersecurity / Web Application Security Project

**Focus areas:** Web Application Penetration Testing | API Security | Burp Suite | OWASP Top 10
