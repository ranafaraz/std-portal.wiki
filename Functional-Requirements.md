Welcome to the std-portal wiki!
= SPEC-1: Degree Issuance System for The Islamia University of Bahawalpur
:sectnums:
:toc:


== Background

The Islamia University of Bahawalpur aims to enhance its existing application, which manages the university's affairs, by adding a new feature to facilitate the issuance of degrees. The application, developed using Codeigniter 3 and Bootstrap 3, with MySQL as the database, serves as a platform for students, faculty, and administration. This new feature will allow both old and new students to apply for their degrees and track the progress of their applications through a predefined workflow. The development of this feature will be conducted using PHPStorm, with Gitea for source code management, and task management through a Kanban board. The application is hosted on Linux-based servers.

The Degree Issuance System will streamline the process of degree application, verification, approval, and issuance, ensuring a smooth and transparent experience for all stakeholders involved.

== Requirements

The Degree Issuance System for The Islamia University of Bahawalpur has the following requirements, prioritized using the MoSCoW method:

=== Must-Have
- Applicant signup and profile creation on the e-portal.
- Three options for applicants to proceed: University's Regular Student, Affiliated Colleges Student, and Private Student.
- Application process for degrees with or without urgent fee and medal applications.
- Fee challan generation and payment status update.
- Record verification by admin and officer.
- Approval, deferral, and rejection processes with mandatory comments.
- Unique composite key for applications: CNIC, Session, Program.
- Locking of applications post-submission.
- Manual and automated record verification processes.
- Printing of degrees with QR codes for authenticity.
- List of degrees for dispatch and tracking.

=== Should-Have
- Officer’s ability to set up convocation dates and fees.
- Admin's privilege to edit applications with logged changes.
- Review petition process for applicants.
- Application status updates at each workflow step.
- SAAS-based system implementation.

=== Could-Have
- Bulk and individual printing of degrees.
- Watermark and security features on the degree's digital representation.

=== Won’t Have
- Any features not explicitly mentioned in the functional and non-functional requirements.