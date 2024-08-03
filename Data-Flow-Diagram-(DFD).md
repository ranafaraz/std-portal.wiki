= Data Flow Diagram: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides the Data Flow Diagram (DFD) for the Degree Issuance System. The DFD visualizes the flow of data through the system, showing how data is processed by each component.

== Data Flow Diagram

=== Level 0 - Context Diagram

[plantuml, dfd-context, png]
----
@startuml
actor Applicant
actor Admin
actor Officer
actor Dispatcher
actor Executive
actor Superadmin

rectangle System {
  Applicant -> (Degree Issuance System)
  Admin -> (Degree Issuance System)
  Officer -> (Degree Issuance System)
  Dispatcher -> (Degree Issuance System)
  Executive -> (Degree Issuance System)
  Superadmin -> (Degree Issuance System)
}
@enduml
----

=== Level 1 - Detailed DFD

[plantuml, dfd-level1, png]
----
@startuml
actor Applicant
actor Admin
actor Officer
actor Dispatcher
actor Executive
actor Superadmin

rectangle "Degree Issuance System" {
  (1) "Applicant Module" as AM
  (2) "Admin Module" as ADM
  (3) "Officer Module" as OM
  (4) "Executive Dashboard" as ED
  (5) "Dispatcher Module" as DM
  (6) "Superadmin Module" as SM
}

Applicant -> AM : Submit Application
AM -> ADM : Forward Application
ADM -> OM : Forward Verified Application
OM -> DM : Forward Approved Degree
DM -> Applicant : Notify Dispatch
ED -> ED : View Insights
SM -> SM : Manage Roles

@enduml
----

== Process Descriptions

=== 1. Applicant Module
- **Inputs:**
  - Application details from the applicant.
  - Fee challan payment status.
- **Processes:**
  - Validate and store application data.
  - Generate fee challan and update payment status.
  - Lock application post-submission.
- **Outputs:**
  - Confirmation of application submission.
  - Notification of status updates.

=== 2. Admin Module
- **Inputs:**
  - Submitted applications from the applicant module.
  - Special requests for unlocking applications.
- **Processes:**
  - Verify applicant records.
  - Update application status and add comments.
  - Handle special requests and maintain logs.
- **Outputs:**
  - Verified or deferred applications.
  - Notifications to applicants about status changes.

=== 3. Officer Module
- **Inputs:**
  - Verified applications from the admin module.
- **Processes:**
  - Review and approve or defer applications.
  - Manage convocation details and fees.
  - Print degrees with QR codes.
- **Outputs:**
  - Approved or deferred applications.
  - Printed degrees.

=== 4. Executive Dashboard
- **Inputs:**
  - Data on degree issuance process.
- **Processes:**
  - Analyze data and provide insights.
  - Allow filtering and searching of data.
- **Outputs:**
  - Real-time insights and analytics.

=== 5. Dispatcher Module
- **Inputs:**
  - Approved degrees from the officer module.
- **Processes:**
  - Manage dispatching of degrees.
  - Update dispatch details and track status.
- **Outputs:**
  - Dispatched degrees.
  - Notifications to applicants about dispatch status.

=== 6. Superadmin Module
- **Inputs:**
  - User details and role assignments.
- **Processes:**
  - Assign roles and manage users.
- **Outputs:**
  - Updated roles and permissions.
  - Notifications of role assignment.

== Data Stores

- **Database:**
  - Stores all application data, user details, role assignments, and logs.
  - Maintains the integrity and security of the data.

