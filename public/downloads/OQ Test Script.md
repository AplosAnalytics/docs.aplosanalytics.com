# OQ Test Script

# Operational Qualification (OQ) Test Script for Aplos NCA

## 1. Objective and Scope

This test script provides executable, evidence-producing tests for the Aplos NCA functionality that supports 21 CFR 11.10(d) through 11.10(h): access control, audit trails, operational system checks, authority checks, and the generation of accurate and complete copies. It complements the Aplos Validation Tool, which verifies the accuracy of NCA calculations (21 CFR 11.10(a)) and is covered by the Traceability Matrix. Adapt the steps to your tenant configuration and intended use; record screenshots or API responses as evidence for each test.

## 2. Prerequisites

- An Aplos NCA account with at least two users: User A = tenant admin, User B = user.
- The Aplos Validation Tool (or a small standard dataset) available to generate a sample analysis.
- The software version recorded below (from analysis history page).
- API access credentials for both users, held separately.

| Software version tested | Executed by | Date | Approved by |
| --- | --- | --- | --- |
|  |  |  |  |

## 3. Test Script

| Test ID | Steps | Expected result | Requirement | Result (pass / fail) | Tester, date |
| --- | --- | --- | --- | --- | --- |
| OQ-01 Unauthenticated access is rejected | Submit an HTTPS request to the API endpoint without an authentication token. | The request is rejected with an authentication error; no data is returned. | 21 CFR 11.10(d), (h) |  |  |
| OQ-02 Invalid or expired token is rejected | Submit an HTTPS request using an invalid token (e.g., a modified or revoked token). | The request is rejected with an authentication error; no data is returned. | 21 CFR 11.10(d), (h) |  |  |
| OQ-03 Standard user role boundaries | As User B (standard user), upload a dataset, initiate an analysis, and download the results. Then attempt an administrator action (e.g., managing users or enabling sharing). | Upload, analysis, and download succeed. The administrator action is refused or is not available to User B. | 21 CFR 11.10(d), (g) |  |  |
| OQ-04 Administrator role boundaries | As User A (administrator), manage users and view the audit trail. Attempt to modify a calculation for another user (e.g., minimum samples for terminal elimination rate constant). | User management and audit trail viewing succeed. No administrator function can modify a calculation for another user. | 21 CFR 11.10(e), (f), (g) |  |  |
| OQ-05 Audit trail content | As User B, submit an analysis request. As User A, retrieve the audit trail entry for that request. | The entry records the user who submitted the request, the date and time, the request, and the response/action taken. | 21 CFR 11.10(e) |  |  |
| OQ-06 Audit trail immutability | Attempt to edit or delete an audit trail entry through any available API function, as both User A and User B. | No function allows editing or deletion of audit trail entries; entries remain unchanged. | 21 CFR 11.10(e) |  |  |
| OQ-07 Accurate and complete copies | Download a copy of the input dataset, the analysis results, and the validation results. Compare the downloaded copy against the data shown in the system. | The downloaded copies are exact and complete matches of the system records. | 21 CFR 11.10(b) |  |  |
| OQ-08 Enforced operational checks | Submit an analysis request that violates an enforced calculation rule (e.g., missing time column). | The request is rejected with an explanatory message; no PK parameters are calculated from insufficient data. | 21 CFR 11.10(f) |  |  |

## 4. Deviations

Record any deviation observed during execution, its assessment, and its resolution (e.g., a CAPA or an acceptable-use justification) below or in your quality system.

| Deviation | Assessment | Resolution |
| --- | --- | --- |
|  |  |  |
|  |  |  |

### Approval

| Reviewed by | Date | Decision |
| --- | --- | --- |
|  |  |  |

## Revision History

| Version | Date | Author | Description of change |
| --- | --- | --- | --- |
| 1.0 |  | N Teuscher | Initial release |
| 2.0 |  | N Teuscher | Updates to formatting |
|  |  |  |  |
