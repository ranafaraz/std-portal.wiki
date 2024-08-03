== Method

=== System Architecture

The Degree Issuance System will be integrated into the existing application architecture, leveraging the existing Codeigniter 3 and Bootstrap 3 framework, with MySQL as the database. The system will be designed to support SaaS-based multi-tenancy with the inclusion of `branch_id` in all relevant tables.

[plantuml, architecture, png]
----
@startuml
!define RECTANGLE class
RECTANGLE ExistingSystem {
  + e-Portal
  + User Management
  + Database (MySQL)
}

RECTANGLE DegreeIssuanceSystem {
  + Applicant Module
  + Admin Module
  + Officer Module
  + Executive Dashboard
  + Dispatcher Module
  + Superadmin Module
}

ExistingSystem <--> DegreeIssuanceSystem
@enduml
----

=== Database Schema

The database schema will be extended to accommodate the new Degree Issuance System. Below are the primary tables and their relationships, including the `branch_id` for multi-tenancy support:

[plantuml, database-schema, png]
----
@startuml
entity Applicant {
  * applicant_id : INT [PK]
  * branch_id : INT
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
  * branch_id : INT
  * name : VARCHAR
  * user_id : INT
}

entity Officer {
  * officer_id : INT [PK]
  * branch_id : INT
  * name : VARCHAR
  * user_id : INT
}

entity Executive {
  * executive_id : INT [PK]
  * branch_id : INT
  * name : VARCHAR
  * user_id : INT
}

entity Dispatcher {
  * dispatcher_id : INT [PK]
  * branch_id : INT
  * name : VARCHAR
  * user_id : INT
}

entity Superadmin {
  * superadmin_id : INT [PK]
  * branch_id : INT
  * name : VARCHAR
  * user_id : INT
}

entity DegreeApplication {
  * application_id : INT [PK]
  * branch_id : INT
  * applicant_id : INT [FK]
  * status : ENUM('Pending', 'Processing', 'Completed')
  * created_at : DATETIME
  * updated_at : DATETIME
}

Applicant ||--o{ DegreeApplication : "submits"
Admin ||--o{ DegreeApplication : "verifies"
Officer ||--o{ DegreeApplication : "approves"
Dispatcher ||--o{ DegreeApplication : "dispatches"
@enduml
----

=== Algorithms and Workflows

1. **Application Submission by Applicant:**
   - The applicant selects the type (University's Regular Student, Affiliated Colleges Student, Private Student).
   - Fills the application form with necessary details.
   - Generates and pays the fee challan.
   - Application is locked post-submission.

2. **Verification by Admin:**
   - Admin verifies the application against the university records.
   - Updates application status to 'Verified' or 'Deferred' with comments.

3. **Approval by Officer:**
   - Officer reviews the verified application.
   - Can approve, defer, or reject with mandatory comments.
   - Approved applications move to the printing queue.

4. **Printing of Degrees:**
   - Officer assigns serial numbers to the degrees.
   - Degrees are printed with QR codes.

5. **Dispatching of Degrees:**
   - Degrees are dispatched to the relevant addresses (PRO office, affiliated college, prescribed address).
   - Dispatch details are logged.

6. **Tracking and Notifications:**
   - Applicants and officials can track the progress of applications.
   - Notifications are sent at each stage (submission, verification, approval, dispatch).

7. **Degree Verification (Future Implementation):**
   - Entity requests degree verification.
   - System follows a specific workflow to verify the degree.
   - Verification status is updated and logged.

=== Component Interaction Diagram

The component interaction for the degree issuance process is illustrated below:

[plantuml, component-interaction, png]
----
@startuml
actor Applicant
actor Admin
actor Officer
actor Dispatcher
actor Superadmin
actor Executive

Applicant -> ExistingSystem : SignUp/Login
Applicant -> DegreeIssuanceSystem : SubmitApplication
DegreeIssuanceSystem -> Admin : NotifyVerification
Admin -> DegreeIssuanceSystem : UpdateStatus(Verified/Deferred)
DegreeIssuanceSystem -> Officer : NotifyApproval
Officer -> DegreeIssuanceSystem : UpdateStatus(Approved/Deferred/Rejected)
DegreeIssuanceSystem -> Dispatcher : NotifyDispatch
Dispatcher -> DegreeIssuanceSystem : UpdateStatus(Dispatched)
Dispatcher -> Applicant : NotifyDispatchStatus
Superadmin -> DegreeIssuanceSystem : ManageRoles
Superadmin -> DegreeIssuanceSystem : ManageSubscriptions
Executive -> DegreeIssuanceSystem : ViewInsights
@enduml
----

