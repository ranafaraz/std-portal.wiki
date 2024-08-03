= Deployment Diagram: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:

== Introduction

This document provides the Deployment Diagram for the Degree Issuance System. The Deployment Diagram illustrates how the system will be deployed across different hardware and network environments.

== Deployment Diagram

[plantuml, deployment, png]
----
@startuml
node "Linux Server" {
  node "Web Server" {
    [CodeIgniter Application]
  }
  node "Database Server" {
    [MySQL Database]
  }
}

node "User Devices" {
  [Browser] --> [CodeIgniter Application] : HTTP Requests
}

node "Admin Devices" {
  [Browser] --> [CodeIgniter Application] : HTTP Requests
}

node "Officer Devices" {
  [Browser] --> [CodeIgniter Application] : HTTP Requests
}

node "Dispatcher Devices" {
  [Browser] --> [CodeIgniter Application] : HTTP Requests
}

node "Superadmin Devices" {
  [Browser] --> [CodeIgniter Application] : HTTP Requests
}

node "Executive Devices" {
  [Browser] --> [CodeIgniter Application] : HTTP Requests
}

node "Gitea Server" {
  [Gitea]
}

[CodeIgniter Application] --> [MySQL Database] : Database Queries
@enduml
----

== Components and Nodes

=== Linux Server
- **Components:**
  - **Web Server:** Hosts the CodeIgniter application.
  - **Database Server:** Hosts the MySQL database.

=== User Devices
- **Components:**
  - **Browser:** Used by applicants to access the application.

=== Admin Devices
- **Components:**
  - **Browser:** Used by admins to access the application.

=== Officer Devices
- **Components:**
  - **Browser:** Used by officers to access the application.

=== Dispatcher Devices
- **Components:**
  - **Browser:** Used by dispatchers to access the application.

=== Superadmin Devices
- **Components:**
  - **Browser:** Used by superadmins to access the application.

=== Executive Devices
- **Components:**
  - **Browser:** Used by executives to access the application.

=== Gitea Server
- **Components:**
  - **Gitea:** Used for source code management.

== Network and Communication

- **HTTP Requests:** Communication between user devices and the CodeIgniter application is conducted via HTTP requests.
- **Database Queries:** The CodeIgniter application communicates with the MySQL database via database queries.

== Security Considerations

- **HTTPS:** Implement HTTPS to encrypt data transmitted between user devices and the web server.
- **Firewalls:** Use firewalls to protect the web and database servers from unauthorized access.
- **Access Control:** Implement role-based access control to ensure that only authorized users can access specific parts of the application.

== Conclusion

This Deployment Diagram provides a clear view of how the Degree Issuance System will be deployed and interact with various hardware and network environments. It includes the necessary security considerations to protect the system and data.
