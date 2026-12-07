# Session Management Testing Results

**Project:** OWASP Juice Shop – Web Application VAPT Assessment
**Assessment Type:** Local Authorised Lab Assessment
**Application:** OWASP Juice Shop
**Target:** `http://192.168.1.5:3000`
**Tools:** Burp Suite Community Edition, Kali Linux, Docker
**Assessment Date:** 7 December 2026

---

## 1. Objective

The objective of this phase was to assess selected session-management behaviours in the OWASP Juice Shop application.

The assessment focused on:

- Identifying how authentication credentials are transmitted.
- Checking whether authentication tokens remain usable after logout.
- Testing access to protected user resources without authentication credentials.

## 2. Scope and Test Environment

Testing was performed against a locally deployed OWASP Juice Shop instance.

The following endpoint was examined:

`GET /rest/user/whoami`

Testing was performed using the tester's own lab account (Account A).

No third-party systems or external accounts were tested.

## 3. Test Cases and Results

### S1 — Authentication Token Handling

**Objective:** Identify how the application supplies authentication information in HTTP requests.

**Procedure:**

1. Logged in using the lab test account, Account A.
2. Captured an authenticated request using Burp Suite.
3. Sent the request to Repeater.
4. Inspected the HTTP request headers and cookies.

**Observed Behaviour:**

The captured request contained:

- `Authorization: Bearer` header.
- `X-User-Email` header.
- `token` value inside the Cookie header.

The actual authentication token and cookie values have been excluded from this report for security reasons.

**Result:** Observation recorded.

The presence of these authentication values identifies the mechanism used in the captured request. Their presence alone does not establish a security vulnerability.

**Evidence:**

- `001-token-local-storage.png`

### S2 — Authentication Token Reuse After Logout

**Objective:** Determine whether an authentication token remains usable after the user logs out.

**Procedure:**

1. Logged in as Account A.
2. Captured an authenticated `GET /rest/user/whoami` request.
3. Sent the request through Burp Repeater and confirmed that Account A's user information was returned.
4. Logged out of Account A in the application.
5. Replayed the original request using the previously captured authentication material.
6. Compared the responses before and after logout.

**Observed Behaviour:**

- Before logout, the request returned Account A's user information.
- After logout, replaying the original request returned Account A's user information again.
- The previously captured authentication token therefore appeared to remain usable after logout.

**Result:** Potential session invalidation weakness — requires final validation.

**Potential Impact:**

If a previously issued authentication token remains valid after logout, an individual who obtains that token may continue accessing resources associated with the account until the token expires or is otherwise invalidated.

**Recommended Remediation:**

- Implement an appropriate token revocation or session invalidation mechanism.
- Ensure protected endpoints reject revoked tokens.
- Apply suitable token lifetime and session management controls.

**Validation Note:**

Before reporting this as a confirmed vulnerability, verify that logout completed successfully, the original token was reused without modification, and the behaviour can be reproduced.

**Evidence:**

- `004-before-logout.png`
- `005-after-logout.png`

### S3 — Unauthenticated Access to Current User Endpoint

**Objective:** Determine whether the current-user endpoint exposes Account A's private information without authentication.

**Procedure:**

1. Captured the authenticated `GET /rest/user/whoami` request.
2. Removed the complete `Authorization` header.
3. Removed the `X-User-Email` header.
4. Removed the authentication `token` cookie.
5. Removed the `If-None-Match` header to avoid cache-validation behaviour.
6. Sent the modified request using Burp Repeater.

**Observed Behaviour:**

The server returned:

`HTTP/1.1 200 OK`

The response body contained:

```json
{
  "user": {}
}
```

No private user information belonging to Account A was exposed.

**Result:** PASS — No unauthenticated disclosure of Account A's user information was observed in this test.

**Evidence:**

- `006-unauthenticated-access.png`

---

## 4. Test Results Summary

| Test ID | Test Case | Result |
|---|---|---|
| S1 | Authentication token handling | Observation recorded |
| S2 | Token reuse after logout | Potential finding — validation required |
| S3 | Unauthenticated access to current-user endpoint | Pass |

## 5. Security Observations

The assessment identified the authentication material used in the captured requests, including a bearer token, an `X-User-Email` header and a token cookie.

The post-logout replay returned Account A's user information. This behaviour may indicate a session invalidation weakness and requires further validation.

The unauthenticated request returned an empty user object. No private user information was exposed in this test.

## 6. Recommendations

1. Ensure logout properly invalidates or revokes the relevant authentication session or token.
2. Validate authentication and session state on protected endpoints.
3. Implement appropriate token expiration and revocation controls.
4. Never expose authentication tokens, passwords or session cookies in public reports or repositories.

## 7. Limitations

- Testing was performed against a local OWASP Juice Shop lab environment.
- Results are limited to the endpoint and test cases described in this document.
- The potential session invalidation issue requires final validation before a confirmed vulnerability classification or severity can be assigned.
- This phase does not represent a complete assessment of every session-management mechanism in the application.

## 8. Conclusion

Session-management testing covered authentication token handling, token reuse after logout and unauthenticated access to the current-user endpoint.

The unauthenticated request returned an empty user object, with no private user information observed.

The post-logout replay returned Account A's user information and requires further validation as a potential session invalidation weakness.

The findings and observations in this document are limited to the tests performed and evidence collected.
