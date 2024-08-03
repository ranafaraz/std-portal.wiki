= Sequence Diagrams: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides Sequence Diagrams for key workflows in the Degree Issuance System. Sequence Diagrams illustrate the interactions between different system components over time for specific use cases.

== Sequence Diagrams

=== 1. Application Submission by Applicant

[plantuml, sequence-submission, png]
----
@startuml
actor Applicant
participant "Applicant Module" as AM
participant "Database" as DB
participant "Notification System" as NS

Applicant -> AM : Submit Application
AM -> DB : Store Application
DB --> AM : Confirm Storage
AM -> NS : Send Submission Confirmation
NS --> Applicant : Notify Submission
@enduml
----

=== 2. Verification by Admin

[plantuml, sequence-verification, png]
----
@startuml
actor Admin
participant "Admin Module" as ADM
participant "Database" as DB
participant "Notification System" as NS

Admin -> ADM : Verify Application
ADM -> DB : Retrieve Applicant Data
DB --> ADM : Send Applicant Data
Admin -> ADM : Update Status
ADM -> DB : Store Status Update
DB --> ADM : Confirm Update
ADM -> NS : Send Status Update Notification
NS --> Applicant : Notify Status Change
@enduml
----

=== 3. Approval by Officer

[plantuml, sequence-approval, png]
----
@startuml
actor Officer
participant "Officer Module" as OM
participant "Database" as DB
participant "Notification System" as NS

Officer -> OM : Review Application
OM -> DB : Retrieve Verified Applications
DB --> OM : Send Application Data
Officer -> OM : Approve/Defer Application
OM -> DB : Store Status Update
DB --> OM : Confirm Update
OM -> NS : Send Status Update Notification
NS --> Applicant : Notify Status Change
@enduml
----

=== 4. Printing of Degrees

[plantuml, sequence-printing, png]
----
@startuml
actor Officer
participant "Officer Module" as OM
participant "Database" as DB
participant "Printing System" as PS

Officer -> OM : Print Degree
OM -> DB : Retrieve Approved Application
DB --> OM : Send Application Data
OM -> PS : Print Degree with QR Code
PS --> OM : Confirm Printing
OM -> DB : Update Degree Status
DB --> OM : Confirm Update
OM -> Applicant : Notify Degree Ready
@enduml
----

=== 5. Dispatching of Degrees

[plantuml, sequence-dispatch, png]
----
@startuml
actor Dispatcher
participant "Dispatcher Module" as DM
participant "Database" as DB
participant "Notification System" as NS

Dispatcher -> DM : Retrieve Approved Degrees
DM -> DB : Get Approved Degrees
DB --> DM : Send Degrees List
Dispatcher -> DM : Enter Dispatch Details
DM -> DB : Store Dispatch Details
DB --> DM : Confirm Update
DM -> NS : Send Dispatch Notification
NS --> Applicant : Notify Dispatch Status
@enduml
----

=== 6. Role Assignment by Superadmin

[plantuml, sequence-role-assignment, png]
----
@startuml
actor Superadmin
participant "Superadmin Module" as SM
participant "Database" as DB

Superadmin -> SM : Manage Roles
SM -> DB : Update Roles
DB --> SM : Confirm Update
SM --> Superadmin : Notify Success
@enduml
----

