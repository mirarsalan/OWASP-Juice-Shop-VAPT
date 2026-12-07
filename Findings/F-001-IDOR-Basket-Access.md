# F-001 — Insecure Direct Object Reference (IDOR) in Basket API

## Severity
Medium — provisional; based on demonstrated cross-account basket access. Final severity depends on the assessed business impact.

## Vulnerability Category
Broken Access Control / Insecure Direct Object Reference (IDOR) / OWASP API1: Broken Object Level Authorization.

## Affected Endpoint

`GET /rest/basket/{basketId}`

## Description

The basket API allows an authenticated user to retrieve another user's basket by changing the basket identifier in the HTTP request.

The application did not appear to enforce ownership validation when retrieving the requested basket resource.

## Steps to Reproduce

1. Authenticate as Account A.
2. Capture the request to `GET /rest/basket/6`.
3. Verify that the response identifies basket ID 6 and UserId 26.
4. Keep Account A's authentication credentials unchanged.
5. Change the requested resource identifier from 6 to 7.
6. Send `GET /rest/basket/7`.
7. Observe that the server returns basket ID 7 and UserId 27.

## Expected Behaviour

The application should verify that the authenticated user owns the requested basket and deny access to baskets belonging to other users.

## Actual Behaviour

The server returned Account B's basket information to Account A.

The response contained:
- Basket ID: 7
- UserId: 27

## Security Impact

An authenticated user may be able to access another user's basket information by modifying the basket identifier.

Depending on the application's other basket operations, similar authorization weaknesses could potentially permit unauthorised basket modification.

Modification impact has not yet been tested.

## Evidence

- `Evidence/04-Access-Control/004-account-a-basket.png`
- `Evidence/04-Access-Control/003-account-b-basket.png`
- `Evidence/04-Access-Control/005-cross-account-basket-test.png`

## Recommendation

Implement server-side object-level authorization checks on every basket operation.

The application should verify that the authenticated user owns the requested basket before returning or modifying its contents.

Do not rely on unpredictable identifiers or client-side restrictions as authorization controls.

## Retest Status

Not retested.

## Finding Status

Reproducible cross-account basket data access observed in the local lab. Modification impact not yet assessed.
