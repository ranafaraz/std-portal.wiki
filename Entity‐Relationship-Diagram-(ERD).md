= Entity-Relationship Diagram: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides the Entity-Relationship Diagram (ERD) for the Degree Issuance System. The ERD illustrates the database schema, showing entities, relationships, and key constraints.

== Entity-Relationship Diagram

[plantuml, erd, png]
----
@startuml
entity Applicant {
  * applicant_id : INT [PK]
  * name : VARCHAR
  * CNIC : VARCHAR
  * session : VARCHAR
  * program : VARCHAR
  * fee_status : ENUM('Paid', 'Unpaid')
  * application_status : ENUM('Submitted', 'Verified', 'Approved', 'Deferred', 'Rejected')
  * created_at : DATETIME
  * updated_at : DATETIME
}

entity Admin {
  * admin_id : INT [PK]
  * name : VARCHAR
  * user_id : INT
}

entity Officer {
  * officer_id : INT [PK]
  * name : VARCHAR
  * user_id : INT
}

entity Executive {
  * executive_id : INT [PK]
  * name : VARCHAR
  * user_id : INT
}

entity Dispatcher {
  * dispatcher_id : INT [PK]
  * name : VARCHAR
  * user_id : INT
}

entity Superadmin {
  * superadmin_id : INT [PK]
  * name : VARCHAR
  * user_id : INT
}

entity DegreeApplication {
  * application_id : INT [PK]
  * applicant_id : INT [FK]
  * status : ENUM('Pending', 'Processing', 'Completed')
  * created_at : DATETIME
  * updated_at : DATETIME
}

entity Degree {
  * degree_id : INT [PK]
  * application_id : INT [FK]
  * serial_number : VARCHAR
  * printed_date : DATETIME
}

Applicant ||--o{ DegreeApplication : "submits"
Admin ||--o{ DegreeApplication : "verifies"
Officer ||--o{ DegreeApplication : "approves"
Dispatcher ||--o{ Degree : "dispatches"
DegreeApplication ||--o{ Degree : "is associated with"
@enduml
----

== Entity Descriptions

=== Applicant
- **Attributes:**
  - `applicant_id`: Primary key.
  - `name`: Name of the applicant.
  - `CNIC`: Unique identifier for the applicant.
  - `session`: Academic session.
  - `program`: Academic program.
  - `fee_status`: Payment status for the application fee.
  - `application_status`: Status of the application.
  - `created_at`: Timestamp of when the application was created.
  - `updated_at`: Timestamp of the last update.

=== Admin
- **Attributes:**
  - `admin_id`: Primary key.
  - `name`: Name of the admin.
  - `user_id`: User ID linked to the admin.

=== Officer
- **Attributes:**
  - `officer_id`: Primary key.
  - `name`: Name of the officer.
  - `user_id`: User ID linked to the officer.

=== Executive
- **Attributes:**
  - `executive_id`: Primary key.
  - `name`: Name of the executive.
  - `user_id`: User ID linked to the executive.

=== Dispatcher
- **Attributes:**
  - `dispatcher_id`: Primary key.
  - `name`: Name of the dispatcher.
  - `user_id`: User ID linked to the dispatcher.

=== Superadmin
- **Attributes:**
  - `superadmin_id`: Primary key.
  - `name`: Name of the superadmin.
  - `user_id`: User ID linked to the superadmin.

=== DegreeApplication
- **Attributes:**
  - `application_id`: Primary key.
  - `applicant_id`: Foreign key linking to the applicant.
  - `status`: Status of the application.
  - `created_at`: Timestamp of when the application was created.
  - `updated_at`: Timestamp of the last update.

=== Degree
- **Attributes:**
  - `degree_id`: Primary key.
  - `application_id`: Foreign key linking to the degree application.
  - `serial_number`: Unique serial number assigned to the degree.
  - `printed_date`: Date when the degree was printed.

== Relationships

1. **Applicant submits DegreeApplication:**
   - One applicant can submit multiple degree applications.
   - Each application is linked to a specific applicant.

2. **Admin verifies DegreeApplication:**
   - Admins verify applications and update their status.

3. **Officer approves DegreeApplication:**
   - Officers review and approve applications.
   - Approved applications are linked to printed degrees.

4. **Dispatcher dispatches Degree:**
   - Dispatchers handle the dispatching of printed degrees.
   - Each degree is associated with a specific application.

