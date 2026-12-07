# Endpoint Inventory

## 1. Target Information

**Application:** OWASP Juice Shop

**Base URL:** `http://192.168.1.5:3000`

**Discovery Tool:** Burp Suite Community Edition

The following inventory records endpoints and route categories observed during application reconnaissance and subsequent testing.

## 2. Endpoints Examined

| Endpoint | Method | Purpose | Authentication Context | Assessment Result |
|---|---|---|---|---|
| `/rest/user/login` | POST | User authentication | Credentials submitted | Authentication scenarios tested |
| `/rest/user/whoami` | GET | Current user identity | Authenticated and unauthenticated requests examined | Unauthenticated response returned an empty user object |
| `/rest/products/search?q=` | GET | Product search | Tested using application requests | SQL injection finding F-002 |
| `/rest/basket/{basketId}` | GET | Retrieve basket resource | Authenticated test account | Cross-account access observed – F-001 |
| `/rest/admin/application-configuration` | GET | Application configuration | Normal authenticated test account | HTTP 200; response reviewed |
| `/rest/admin/application-version` | GET | Application version | Normal authenticated test account | HTTP 200; version disclosed |

## 3. Additional Observed Route Categories

The following paths or route categories were observed in Burp Suite Site Map.

| Observed Path | Category | Purpose / Observation |
|---|---|---|
| `/api` | API | API-related functionality |
| `/rest` | REST API | REST-related functionality |
| `/rest/user` | User | User-related functionality |
| `/rest/products` | Products | Product-related functionality |
| `/rest/admin` | Administrative | Administrative functionality |
| `/rest/captcha` | CAPTCHA | CAPTCHA-related functionality |
| `/api/Challenges` | Challenges | Challenge-related functionality |
| `/api/Feedbacks` | Feedback | Feedback functionality |
| `/api/Quantities` | Quantities | Quantity-related functionality |
| `/api/SecurityQuestions` | Security Questions | Security-question functionality |
| `/socket.io` | WebSockets | Real-time communication |
| `/redirect` | Redirect | Redirect-related functionality |
| `/assets` | Static Resources | Application assets |
| `/media` | Media | Images and other media resources |

## 4. Inventory Notes

- Route categories were identified using Burp Suite Site Map.
- Not every discovered route was individually security-tested.
- The HTTP methods and authentication requirements of additional route categories were not comprehensively established.
- External domains were excluded from the assessment scope.
- Findings are documented separately in the `Findings/` directory.

## 5. Conclusion

The inventory establishes the observed application attack surface and identifies the endpoints selected for further manual testing.

It should not be interpreted as a complete inventory of every endpoint available in OWASP Juice Shop.
