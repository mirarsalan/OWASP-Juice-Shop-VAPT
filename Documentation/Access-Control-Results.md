# Access Control Assessment Results

## 1. Assessment Overview

**Target:** OWASP Juice Shop
**Target URL:** `http://192.168.1.5:3000`
**Testing tool:** Burp Suite Community Edition
**Testing type:** Manual authorization and access-control testing

Two separate test accounts were used to assess access control.

## 2. Horizontal Access Control Review

The `/rest/user/whoami` endpoint was requested while authenticated as Account A and Account B.

The responses identified the currently authenticated account in each case.

This confirmed that the endpoint returned account-specific identity information. However, this test did not establish whether one account could access another account's private profile resource.

**Result:** Inconclusive for horizontal profile access control.

**Evidence:**
- `Evidence/04-Access-Control/001-account-a-whoami.png`
- `Evidence/04-Access-Control/002-account-b-whoami.png`

## 3. Basket Access Control Test

The basket endpoint was tested using two separate accounts.

Observed account information:

| Account | Basket ID | User ID |
|---|---:|---:|
| Account A | 6 | 26 |
| Account B | 7 | 27 |

While authenticated as Account A, the basket request was modified to access basket ID 7, which belonged to Account B.

The server returned the basket resource associated with Account B.

**Result:** Cross-account basket access was reproduced.

This indicates a potential Broken Object Level Authorization (BOLA) / IDOR vulnerability.

The test demonstrated unauthorized read access to another account's basket resource. Modification of another user's basket was not tested, and the observed basket contained no demonstrated sensitive item data.

**Evidence:**
- `Evidence/04-Access-Control/004-account-a-basket.png`
- `Evidence/04-Access-Control/003-account-b-basket.png`
- `Evidence/04-Access-Control/005-cross-account-basket-test.png`

**Finding:** F-001 – Broken Object Level Authorization in Basket API.

## 4. Administrative API Review

Two administrative endpoints were reviewed using a normal authenticated test account.

### Application configuration

`GET /rest/admin/application-configuration`

The endpoint returned HTTP 200 and application configuration data. No obvious credentials or secrets were identified in the inspected response.

### Application version

`GET /rest/admin/application-version`

The endpoint returned HTTP 200 and disclosed the application version.

No administrative privilege escalation was demonstrated by these observations.

**Evidence:**
- `Evidence/04-Access-Control/007-admin-configuration.png`
- `Evidence/04-Access-Control/008-admin-application-version.png`

## 5. Assessment Limitations

- Testing was conducted only against the locally deployed OWASP Juice Shop instance.
- Basket read access was tested; cross-account basket modification was not tested.
- Horizontal access to other private profile resources was not established.
- Administrative privilege escalation was not demonstrated.
- Findings are limited to the requests and responses captured during testing.

## 6. Conclusion

The assessment reproduced cross-account access to another user's basket through manipulation of the basket identifier. This behaviour is documented as finding F-001.

The `/rest/user/whoami` tests and administrative endpoint reviews did not independently establish additional access-control vulnerabilities.
