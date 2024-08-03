= Class Diagrams: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides Class Diagrams for the Degree Issuance System. Class Diagrams detail the object-oriented design of the system, including classes, methods, and relationships.

== Class Diagrams

=== 1. Applicant Class

[plantuml, class-applicant, png]
----
@startuml
class Applicant {
  - int applicant_id
  - String name
  - String CNIC
  - String session
  - String program
  - String fee_status
  - String application_status
  - DateTime created_at
  - DateTime updated_at
  + submitApplication()
  + trackApplicationStatus()
  + generateFeeChallan()
}

Applicant --> DegreeApplication : submits
@enduml
----

=== 2. Admin Class

[plantuml, class-admin, png]
----
@startuml
class Admin {
  - int admin_id
  - String name
  - int user_id
  + verifyApplication()
  + updateApplicationStatus()
  + handleSpecialRequest()
  + viewChangeLogs()
}

Admin --> DegreeApplication : verifies
@enduml
----

=== 3. Officer Class

[plantuml, class-officer, png]
----
@startuml
class Officer {
  - int officer_id
  - String name
  - int user_id
  + reviewApplication()
  + approveApplication()
  + deferApplication()
  + printDegree()
  + manageConvocationDetails()
}

Officer --> DegreeApplication : approves
Officer --> Degree : prints
@enduml
----

=== 4. Executive Class

[plantuml, class-executive, png]
----
@startuml
class Executive {
  - int executive_id
  - String name
  - int user_id
  + viewInsights()
  + analyzeData()
}

@enduml
----

=== 5. Dispatcher Class

[plantuml, class-dispatcher, png]
----
@startuml
class Dispatcher {
  - int dispatcher_id
  - String name
  - int user_id
  + retrieveApprovedDegrees()
  + enterDispatchDetails()
  + updateDispatchStatus()
  + trackDispatch()
}

Dispatcher --> Degree : dispatches
@enduml
----

=== 6. Superadmin Class

[plantuml, class-superadmin, png]
----
@startuml
class Superadmin {
  - int superadmin_id
  - String name
  - int user_id
  + assignRoles()
  + manageUsers()
}

@enduml
----

=== 7. DegreeApplication Class

[plantuml, class-degree-application, png]
----
@startuml
class DegreeApplication {
  - int application_id
  - int applicant_id
  - String status
  - DateTime created_at
  - DateTime updated_at
  + getStatus()
  + setStatus()
}

@enduml
----

=== 8. Degree Class

[plantuml, class-degree, png]
----
@startuml
class Degree {
  - int degree_id
  - int application_id
  - String serial_number
  - DateTime printed_date
  + getSerialNumber()
  + setSerialNumber()
  + getPrintedDate()
  + setPrintedDate()
}

Degree --> DegreeApplication : is associated with
@enduml
----

== Class Descriptions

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
- **Methods:**
  - `submitApplication()`: Submit a degree application.
  - `trackApplicationStatus()`: Track the status of the application.
  - `generateFeeChallan()`: Generate a fee challan.

=== Admin
- **Attributes:**
  - `admin_id`: Primary key.
  - `name`: Name of the admin.
  - `user_id`: User ID linked to the admin.
- **Methods:**
  - `verifyApplication()`: Verify a degree application.
  - `updateApplicationStatus()`: Update the status of an application.
  - `handleSpecialRequest()`: Handle special requests from applicants.
  - `viewChangeLogs()`: View logs of changes made.

=== Officer
- **Attributes:**
  - `officer_id`: Primary key.
  - `name`: Name of the officer.
  - `user_id`: User ID linked to the officer.
- **Methods:**
  - `reviewApplication()`: Review a verified application.
  - `approveApplication()`: Approve a degree application.
  - `deferApplication()`: Defer a degree application with comments.
  - `printDegree()`: Print a degree with a QR code.
  - `manageConvocationDetails()`: Manage convocation dates and fees.

=== Executive
- **Attributes:**
  - `executive_id`: Primary key.
  - `name`: Name of the executive.
  - `user_id`: User ID linked to the executive.
- **Methods:**
  - `viewInsights()`: View insights and analytics.
  - `analyzeData()`: Analyze data related to degree issuance.

=== Dispatcher
- **Attributes:**
  - `dispatcher_id`: Primary key.
  - `name`: Name of the dispatcher.
  - `user_id`: User ID linked to the dispatcher.
- **Methods:**
  - `retrieveApprovedDegrees()`: Retrieve a list of approved degrees.
  - `enterDispatchDetails()`: Enter dispatch details for degrees.
  - `updateDispatchStatus()`: Update the dispatch status.
  - `trackDispatch()`: Track the dispatch of degrees.

=== Superadmin
- **Attributes:**
  - `superadmin_id`: Primary key.
  - `name`: Name of the superadmin.
  - `user_id`: User ID linked to the superadmin.
- **Methods:**
  - `assignRoles()`: Assign roles to users.
  - `manageUsers()`: Manage users and their permissions.

=== DegreeApplication
- **Attributes:**
  - `application_id`: Primary key.
  - `applicant_id`: Foreign key linking to the applicant.
  - `status`: Status of the application.
  - `created_at`: Timestamp of when the application was created.
  - `updated_at`: Timestamp of the last update.
- **Methods:**
  - `getStatus()`: Get the status of the application.
  - `setStatus()`: Set the status of the application.

=== Degree
- **Attributes:**
  - `degree_id`: Primary key.
  - `application_id`: Foreign key linking to the degree application.
  - `serial_number`: Unique serial number assigned to the degree.
  - `printed_date`: Date when the degree was printed.
- **Methods:**
  - `getSerialNumber()`: Get the serial number of the degree.
  - `setSerialNumber()`: Set the serial number of the degree.
  - `getPrintedDate()`: Get the printed date of the degree.
  - `setPrintedDate()`: Set the printed date of the degree.
