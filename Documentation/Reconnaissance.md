# Web Application VAPT – Reconnaissance Report

## 1. Assessment Overview

**Project:** OWASP Juice Shop Web Application VAPT

**Target Application:** OWASP Juice Shop

**Target URL:** http://192.168.1.5:3000

**Assessment Type:** Authorized Local Laboratory Assessment

**Operating System:** Kali Linux

**Testing Environment:** Docker-based local deployment

**Primary Testing Tool:** Burp Suite Community Edition

**Browser:** Burp Suite Built-in Browser

## 2. Assessment Objective

The objective of the reconnaissance phase was to understand the target application's structure, identify accessible functionality, discover application routes and API endpoint categories, and establish an initial attack surface for subsequent security testing.

The assessment was conducted against a locally deployed OWASP Juice Shop instance in a controlled laboratory environment.

## 3. Target Information

The target application was deployed using Docker and accessed through the local laboratory network.

The application was accessed using:

`http://192.168.1.5:3000`

Burp Suite was configured as the interception proxy to capture, inspect and analyze HTTP traffic generated during application browsing.

The application's structure was explored using Burp Suite **Target → Site map**.

## 4. Application Functionality Identified

During application exploration, the following functionality was observed:

- User registration.
- User login and authentication interface.
- User profile functionality.
- Product listing and product search.
- Individual product information.
- Shopping basket functionality.
- Feedback functionality.
- Security question-related functionality.
- Application navigation and static resources.

These components were identified during reconnaissance. Their security controls were evaluated in subsequent assessment phases.

## 5. Discovered Route Categories

The following route categories were observed in Burp Suite Site Map:

| Route Category | Observed Paths | Purpose / Observation |
|---|---|---|
| API | `/api` | API-related application functionality |
| REST API | `/rest` | REST-related application functionality |
| Admin | `/rest/admin` | Administrative functionality |
| User | `/rest/user` | User-related functionality |
| Products | `/rest/products` | Product-related functionality |
| CAPTCHA | `/rest/captcha` | CAPTCHA-related functionality |
| Challenges | `/api/Challenges` | Challenge-related functionality |
| Feedbacks | `/api/Feedbacks` | Feedback functionality |
| Quantities | `/api/Quantities` | Quantity-related functionality |
| Security Questions | `/api/SecurityQuestions` | Security-question functionality |
| WebSockets | `/socket.io` | Real-time communication |
| Redirect | `/redirect` | Redirect-related functionality |
| Assets | `/assets` | Static application resources |
| Media | `/media` | Image and media resources |

**Note:** These are route categories and paths observed in the application map. Individual endpoint methods, authentication requirements and authorization behaviour are documented separately in the endpoint inventory and assessment results.

## 6. HTTP Traffic Observations

Burp Suite HTTP History and Repeater were used to inspect application traffic.

The following observations were made:

- HTTP GET requests were captured.
- Application API requests returned JSON responses.
- HTTP 200 OK responses were observed during normal application requests.
- HTTP 101 Switching Protocols responses were observed for WebSocket connections.
- Static JavaScript and media resources were loaded by the application.
- Product search functionality was observed through the endpoint:

  `/rest/products/search?q=`

A request to the product-search endpoint was successfully replayed using Burp Suite Repeater.

These observations represent application behaviour and do not independently establish security vulnerabilities.

## 7. Technologies and Communication Observed

The following technologies and communication mechanisms were observed:

- HTTP/HTTPS application communication.
- JSON-formatted API responses.
- REST-style application routes.
- WebSocket communication through Socket.IO.
- JavaScript-based frontend resources.
- Docker-based application deployment.

These observations are based on captured traffic and application behaviour. The complete backend technology stack was not independently verified.

## 8. External Domains Excluded from Scope

During reconnaissance, Burp Suite also recorded requests to external domains, including:

- `github.com`
- `api.github.com`
- `collector.github.com`
- `github.githubassets.com`
- `contile.services.mozilla.com`
- `ads-img.mozilla.org`

These external domains were not included in the authorized assessment scope.

Testing was restricted to the locally deployed OWASP Juice Shop application at:

`http://192.168.1.5:3000`

## 9. Tools Used

- Kali Linux
- Docker
- OWASP Juice Shop
- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite HTTP History
- Burp Suite Repeater
- Burp Suite Target Site Map
- Burp Suite Built-in Browser

## 10. Evidence Collected

The following screenshots were collected during reconnaissance:

| Evidence ID | Filename | Description |
|---|---|---|
| E-001 | `E-001-site-map.png` | Initial application site map |
| E-002 | `E-002-api-endpoint-discovery.png` | Expanded API and REST route categories |
| E-003 | `E-003-homepage.png` | OWASP Juice Shop homepage |
| E-004 | `E-004-login-page.png` | Application login interface |
| E-005 | `E-005-registration.png` | User registration interface |
| E-006 | `E-006-product-search.png` | Product-search functionality |
| E-007 | `E-007-user-profile.png` | User profile functionality |

**Evidence Directory:**

`Evidence/01-Reconnaissance/`

## 11. Reconnaissance Conclusion

Initial reconnaissance successfully established access to the OWASP Juice Shop application and identified its major application functionality and route categories.

Burp Suite was configured to capture and inspect HTTP traffic. The application structure was mapped using the Site Map feature, and a product-search API request was analyzed using Repeater.

The reconnaissance phase established an initial understanding of the application's attack surface and identified areas for further security assessment.

Subsequent assessment phases covered authentication, session management, access control, SQL injection and API security. Their observations and findings are documented separately in the project's Documentation, Findings and Reports directories.

**Assessment Status:** Reconnaissance completed.
