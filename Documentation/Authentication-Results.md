# Authentication Testing Results

## 1. Assessment Overview

**Target:** OWASP Juice Shop
**Target URL:** `http://192.168.1.5:3000`
**Testing Tool:** Burp Suite Community Edition and Web Browser
**Testing Type:** Manual Authentication Testing

Authentication testing was performed using controlled test accounts in the local OWASP Juice Shop environment.

## 2. Test Cases

| Test ID | Test Scenario | Evidence |
|---|---|---|
| AUTH-01 | Valid login | `001-valid-login.png` |
| AUTH-02 | Invalid password | `002-invalid-password.png` |
| AUTH-03 | Invalid email | `003-invalid-email.png` |
| AUTH-04 | Valid registration | `004-valid-registration.png` |
| AUTH-05 | Invalid email format | `005-invalid-email-format.png` |
| AUTH-06 | Password mismatch | `006-password-mismatch.png` |
| AUTH-07 | Duplicate email registration | `007-duplicate-email.png` |

## 3. Testing Observations

### 3.1 Login Testing

Valid login and unsuccessful login scenarios were tested.

The assessment included an invalid password and an invalid email scenario to observe the application's authentication responses.

### 3.2 Registration Testing

Registration behaviour was examined using valid and invalid input scenarios.

The tests included:
- Valid registration
- Invalid email format
- Password mismatch
- Duplicate email registration

### 3.3 Evidence

All authentication screenshots are stored in:

`Evidence/02-Authentication/`

## 4. Assessment Result

The selected authentication and registration scenarios were tested and documented.

No additional authentication vulnerability is claimed solely on the basis of these test cases.

The assessment was limited to the observed application responses and did not constitute a comprehensive authentication security audit.

## 5. Limitations

- Testing was performed against a local OWASP Juice Shop instance.
- Password reset and account recovery security were not assessed.
- Multi-factor authentication was not assessed.
- Brute-force resistance and rate limiting were not comprehensively tested.
- No account takeover scenario was established.

## 6. Conclusion

Basic login and registration behaviour was reviewed using valid and invalid test scenarios. Supporting screenshots were collected and organized for traceability.
