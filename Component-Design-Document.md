= Component Design: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides detailed design information for each major component of the Degree Issuance System. Each component's interface, interactions, and responsibilities are described.

== Components

=== 1. Applicant Module

==== Interface
- Registration and login forms.
- Application submission form with AJAX-based submission.
- Fee challan generation and payment status display.
- Application status tracking interface.

==== Responsibilities
- Allow applicants to submit degree applications.
- Generate fee challans and update payment status.
- Lock applications post-submission to prevent editing.
- Provide real-time status updates on application progress.

==== Interactions
- Interacts with the existing user management system for authentication.
- Communicates with the database to store and retrieve application data.
- Sends notifications to applicants at each workflow stage.

=== 2. Admin Module

==== Interface
- Verification dashboard displaying pending applications.
- Application review interface with options to approve, defer, or reject.
- Special Request Form interface for unlocking applications.
- Logs display interface for tracking changes.

==== Responsibilities
- Verify applicant records and update application statuses.
- Handle special requests from applicants.
- Maintain logs of all changes for audit purposes.

==== Interactions
- Retrieves applicant data from the database for verification.
- Updates application status and logs changes.
- Sends notifications to applicants regarding application status changes.

=== 3. Officer Module

==== Interface
- Approval dashboard displaying verified applications.
- Application review interface with options to approve, defer, or reject.
- Convocation setup interface for dates and fees.
- Degree printing interface with QR code generation.

==== Responsibilities
- Approve or defer applications with mandatory comments.
- Manage convocation dates and fees.
- Print degrees with QR codes for authenticity.

==== Interactions
- Retrieves verified applications from the database.
- Updates application status and logs changes.
- Manages degree printing and assigns serial numbers.

=== 4. Executive Dashboard

==== Interface
- Dashboard displaying insights and analytics on the degree issuance process.
- Filters and search functionality for data visualization.

==== Responsibilities
- Provide real-time insights and analytics to higher officials.
- Allow filtering and searching of degree issuance data.

==== Interactions
- Retrieves data from the database for display.
- Allows executives to view overall system performance and application statuses.

=== 5. Dispatcher Module

==== Interface
- Dispatch management dashboard displaying degrees to be dispatched.
- Dispatch details entry form (recipient address, courier company, etc.).
- Status tracking interface for dispatched degrees.

==== Responsibilities
- Manage the dispatching of degrees to the relevant addresses.
- Update dispatch details and track status.
- Log dispatch actions for tracking and auditing.

==== Interactions
- Retrieves approved degrees from the database.
- Updates dispatch details and status in the database.
- Sends notifications to applicants regarding dispatch status.

=== 6. Superadmin Module

==== Interface
- User management interface for assigning roles and managing users.
- Role-based access control setup interface.

==== Responsibilities
- Assign roles to users based on their USER IDs and CNICs.
- Manage user access and permissions.

==== Interactions
- Interacts with the existing user management system for role assignments.
- Updates role and permission data in the database.

== Component Interaction Diagrams

=== Applicant Module Interaction

[plantuml, applicant-module-interaction, png]
----
@startuml
actor Applicant
Applicant -> ExistingSystem : Login/Register
Applicant -> ApplicantModule : SubmitApplication
ApplicantModule -> Database : StoreApplication
Database -> ApplicantModule : ConfirmStorage
ApplicantModule -> Applicant : NotifySubmission
@enduml
----

=== Admin Module Interaction

[plantuml, admin-module-interaction, png]
----
@startuml
actor Admin
Admin -> AdminModule : VerifyApplication
AdminModule -> Database : RetrieveApplicantData
Database -> AdminModule : SendApplicantData
Admin -> AdminModule : UpdateStatus
AdminModule -> Database : StoreStatusUpdate
Database -> AdminModule : ConfirmUpdate
AdminModule -> Applicant : NotifyStatusChange
@enduml
----

=== Officer Module Interaction

[plantuml, officer-module-interaction, png]
----
@startuml
actor Officer
Officer -> OfficerModule : ReviewApplication
OfficerModule -> Database : RetrieveVerifiedApplications
Database -> OfficerModule : SendApplicationData
Officer -> OfficerModule : Approve/DeferApplication
OfficerModule -> Database : StoreStatusUpdate
Database -> OfficerModule : ConfirmUpdate
OfficerModule -> Applicant : NotifyStatusChange
@enduml
----

=== Dispatcher Module Interaction

[plantuml, dispatcher-module-interaction, png]
----
@startuml
actor Dispatcher
Dispatcher -> DispatcherModule : RetrieveApprovedDegrees
DispatcherModule -> Database : GetApprovedDegrees
Database -> DispatcherModule : SendDegreesList
Dispatcher -> DispatcherModule : EnterDispatchDetails
DispatcherModule -> Database : StoreDispatchDetails
Database -> DispatcherModule : ConfirmUpdate
DispatcherModule -> Applicant : NotifyDispatchStatus
@enduml
----

=== Superadmin Module Interaction

[plantuml, superadmin-module-interaction, png]
----
@startuml
actor Superadmin
Superadmin -> SuperadminModule : ManageRoles
SuperadminModule -> Database : UpdateRoles
Database -> SuperadminModule : ConfirmUpdate
SuperadminModule -> Superadmin : NotifySuccess
@enduml
----

