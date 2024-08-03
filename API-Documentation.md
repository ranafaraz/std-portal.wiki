= API Documentation: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides the API documentation for the Degree Issuance System. It describes the endpoints, request/response formats, and authentication mechanisms for interacting with the system programmatically.

== Authentication

The Degree Issuance System uses token-based authentication. Each API request must include a valid token in the `Authorization` header.


***

Authorization: Bearer {token}

sql
Copy code

== Endpoints

=== 1. Applicant Module

==== POST /api/applicants

- **Description:** Register a new applicant.
- **Request:**
```json
  `{`
    `"name": "John Doe",`
    `"CNIC": "12345-6789012-3",`
    `"session": "2024",`
    `"program": "BS Computer Science",`
    `"password": "password123"`
  `}`
Response:
json
 
`{`
  `"applicant_id": 1,`
  `"name": "John Doe",`
  `"CNIC": "12345-6789012-3",`
  `"session": "2024",`
  `"program": "BS Computer Science"`
`}`
==== POST /api/applicants/login

Description: Log in an applicant.
Request:
json
 
`{`
  `"CNIC": "12345-6789012-3",`
  `"password": "password123"`
`}`
Response:
json
 
`{`
  `"token": "jwt-token-string"`
`}`
==== POST /api/applications

Description: Submit a new degree application.
Request:
json
 
`{`
  `"applicant_id": 1,`
  `"degree_type": "urgent",`
  `"medal_type": "gold",`
  `"fee_challan": "challan123",`
  `"payment_status": "paid"`
`}`
Response:
json
 
`{`
  `"application_id": 1,`
  `"status": "Submitted"`
`}`
=== 2. Admin Module

==== GET /api/applications/pending

Description: Retrieve all pending applications for verification.
Request:
Headers: Authorization: Bearer {token}
Response:
json
 
`[`
  `{`
    `"application_id": 1,`
    `"applicant_id": 1,`
    `"degree_type": "urgent",`
    `"medal_type": "gold",`
    `"fee_challan": "challan123",`
    `"payment_status": "paid",`
    `"status": "Submitted"`
  `}`
`]`
==== POST /api/applications/{id}/verify

Description: Verify an application.
Request:
json
 
`{`
  `"status": "Verified",`
  `"comments": "All documents are verified."`
`}`
Response:
json
 
`{`
  `"application_id": 1,`
  `"status": "Verified"`
`}`
=== 3. Officer Module

==== GET /api/applications/verified

Description: Retrieve all verified applications for approval.
Request:
Headers: Authorization: Bearer {token}
Response:
json
 
`[`
  `{`
    `"application_id": 1,`
    `"applicant_id": 1,`
    `"degree_type": "urgent",`
    `"medal_type": "gold",`
    `"fee_challan": "challan123",`
    `"payment_status": "paid",`
    `"status": "Verified"`
  `}`
`]`
==== POST /api/applications/{id}/approve

Description: Approve an application.
Request:
json
 
`{`
  `"status": "Approved",`
  `"comments": "Application approved."`
`}`
Response:
json
 
`{`
  `"application_id": 1,`
  `"status": "Approved"`
`}`
=== 4. Dispatcher Module

==== GET /api/degrees/approved

Description: Retrieve all approved degrees for dispatch.
Request:
Headers: Authorization: Bearer {token}
Response:
json
 
`[`
  `{`
    `"degree_id": 1,`
    `"application_id": 1,`
    `"serial_number": "SN12345",`
    `"printed_date": "2024-07-08"`
  `}`
`]`
==== POST /api/degrees/{id}/dispatch

Description: Enter dispatch details for a degree.
Request:
json
 
`{`
  `"recipient_address": "123 Main St, Bahawalpur",`
  `"courier_company": "CourierCo",`
  `"dispatch_id": "DISP12345"`
`}`
Response:
json
 
`{`
  `"degree_id": 1,`
  `"status": "Dispatched"`
`}`
=== 5. Superadmin Module

==== POST /api/users/assign-role

Description: Assign a role to a user.
Request:
json

`{`
  `"user_id": 1,`
  `"role": "admin"`
`}`

Response:
json

`{`
  `"user_id": 1,`
  `"role": "admin"`
`}`
== Error Handling

Each API response may include an error message if something goes wrong. The error response format is as follows:

json

`{`
  `"error": "Error message describing what went wrong"`
`}`

== Conclusion

This API documentation provides details on the endpoints, request/response formats, and authentication mechanisms for interacting with the Degree Issuance System programmatically. Use this documentation as a reference for integrating with the system.