### Functional Requirements of Degree Issuance System

0) System Roles:
i) Candidate: The one who wants to apply for a degree.
ii) Admin: The one who will process the degree.
iii) Officer: The one who will counter-sign and approve the workflow.
iv) Executive: The ones who will have access to the insights dashboard.
v) Dispatcher: The one who will dispatch the degrees.
vi) Superadmin: The one who will assign the roles to the users.

1) The candidate will sign up and create a profile on an already-developed system called an e-portal.

2) The candidate will have three different options to proceed i.e. a) University's Regular Student b) Affiliated Colleges Student, and c) Private Student.
	i) If a candidate is university's regular student he/she can apply for the convocation or can apply for a degree without or with an urgent degree fee too. 
a) The Candidate can apply for GOLD, SILVER or BRONZE Medals with applicable fee as prescribed by the officer.
b) The Candidate can simply apply for the degree.
c) Afterwards, once the fee challan is paid by the candidate, the request will be forwarded to the admin for verification of records.
	ii) If a candidate is an Affiliated College Student, he/she cannot apply for the convocation but can apply for the degree with or without an urgent fee. 
    iii) After the request is initiated by candidate, the officer of the private college can perform these functions: a) Approve b) Defer c) Reject. Note: In the case of deferral or Rejection, comments from the officer are mandatory and will be displayed to the candidates and other users in the workflow. 
	iii) Private Students can also apply for a degree, with or without an urgent fee. Once the status of the fee challan is updated as paid by the system, the request will be forwarded to the relevant officer as prescribed in the workflow of the system.
	iv) To apply for a degree, three parameters shall create a composite key: a) CNIC of candidate b) Session c) Program.
	v) The above-mentioned three parameters shall be unique collectively. A candidate cannot apply twice if this composite key is found in the record. 
    vi) Each application will be saved in the database along with this composite key. The Primary Key of the record will be used as a Unique Identifier.

3) The officer should have the options:
	i) To set up dates for the convocation.
	ii) To set up a fee for the convocation.
	iii) To set a late fee fine for the convocation.
	iv) To set up a fee for the degree without an urgent fee that is tagged with the date of the result announcement. It means the officer can change the amount of the degree fee on the basis of the date of the result announcement of the candidate.
	v) To set up a fee for the degree with an urgent fee that is tagged with the date of the result announcement. It means the officer can change the amount of the degree fee on the basis of the date of the result announcement of the candidate.
    vi) The user can active or inactive a fee tagged with the result declaration date.
    vii) There can be more than one fee package for the degree application based All of these packages will be displayed on the screen so that candidates can choose wisely.

4) Once the request is submitted by the candidate, its application shall be locked and the user cannot edit it anymore. 
i) In case of any mistake the candidate will initiate a request to the examination controller department to unsubmit their application using a Special Request Form that will be developed under this project. That candidate has to provide the application ID in the request.
ii) The admin will have the privilege to edit the record of the application. The editions made by the admin shall be stored as a log for audit and can also be seen by the candidate. Note: The admin shall give proper justification for the corrections he/she will make.

5) If Candidate's CNIC is found in the academic record of the University:
i) The record will be fetched against the relevant session and program. The admin will have access to just view the record for verification purposes. 
ii) If clearance is pending from the department or there is any other issue, the application will be deferred with objection. The candidate will be asked to address the issues before resubmitting the application. The candidate shall have the privilege to resubmit the application with remarks.
iii) If the candidate thinks, the objection raised is invalid or incorrect, he/she can submit a Review Petition, using the same Special Request Form.
iv) The said review petition will be reviewed by the relevant officer who has been assigned the said task in the system using his User ID or CNIC.
v) Once the record has been verified by the admin, the application will be forwarded to the relevant officer.

5) If Candidate's CNIC is not found in the academic record of the University:
i) The application shall highlight that the record is not found and will be forwarded to the relevant admin for manual verification. The candidate will have to upload the result card manually.
ii) Once the record is manually verified by the admin, the application will be forwarded to the relevant officer with proper notes written by the admin.
iii) But if the record cannot be manually verified or there is an objection by the admin, the application will be deferred with objection and the candidate will be asked to resolve it before resubmitting the application.
iv) The candidate shall have the privilege to resubmit the application with remarks.
iii) If the candidate thinks, the objection raised is invalid or incorrect, he/she can submit a Review Petition, using the same Special Request Form.
iv) The said review petition will be reviewed by the relevant officer who has been assigned the said task in the system using his User ID or CNIC.
v) Once the record has been verified by the admin, the application will be forwarded to the relevant officer.

6) Once the application is forwarded to the officer by the admin: 
i) The application will be locked for the admin too. Only the Officer can edit it with remarks. Change logs shall be maintained.
ii) Once the application is approved by the officer, the degree will be submitted to a separate portal from where the officer can print the degrees.
iii) If there is any objection, the application will be deferred to the relevant admin.

7) Printing of the degrees:
i) A list of serial numbers of degrees will be entered by the officer into the system.
ii) Each degree printed will be tagged with a serial number in the system.
iii) The degrees can be printed according to the prescribed format selected by the officer.
iv) The officer can print the degrees in bulk and individually too.

8) QR Code on Degrees:
i) A QR Code containing the URL will be printed on the degree.
ii) This URL will redirect the user to a webpage presenting an image or a pdf of the relevant degree based on the serial number tagged into the system.
iii) This feature will be used to authenticate the validity of the degree.
iv) Disable JavaScript and Right-Click on this page to avoid any possible tempering. 
v) Must use prescribed watermark on the image or pdf generated by the system upon hitting the URL.
vi) The URL must be encrypted so that irrelevant person may not manipulate them.

9) List of Degrees:
i) The officer can download the selected lists of degrees along with a cover letter. The cover letter will contain serial numbers of the degrees and respective names of students with CNICs, sessions and programs.
ii) The relevant officer will counter-sign the list to be sent to the Controller Examination, then the Worthy Vice Chancellor and then the Honorable Chancellor, for final signatures.
iii) The system will show the status of applications for the relevant degrees as Sent to the relevant authorities i.e. Controller Examination, then the Worthy Vice Chancellor and then the Honorable Chancellor. The status of the application will be updated by the relevant officer.
iv) Once the degrees with covering letters are received back from the chancellor's office, the officer will update the data in the system as Received from the Chancellor.
v) The Relevant list of degrees will be sent to the dispatch office for dispatching of degrees.

10) Dispatching of Degrees:
i) If the applicant is a university's regular student and has applied for Convocation, his degrees will be sent to the PRO office.
ii) If the applicant is a student of an affiliated college, the degrees will be sent to the relevant college.
iii) If the applicant is a private student, the degree will be sent to the prescribed address.
iv) The record of the dispatcher along with the date of dispatching, recipient address, mode of dispatching, courier company, and dispatching ID, shall be maintained in the system.
v) The status of the application will be updated as Dispatched.
vi) If the degree is not delivered, the degree will be received back by the dispatch department and the dispatcher will update the status. 

11) Some other functional requirements of the system:
i) The system shall maintain write, edit or deletion logs.
ii) The system shall update the status of the application at every step of the workflow.
iii) The system shall allow the super admin to assign users to the roles based on their USER IDs and CNICs.
iv) It will be a SAAS-based system, therefore, a branch_id must be there in each relation.

12) Non-Functional Requirements:
i) The system shall use AJAX-based forms for submission of data.
ii) The system shall be transactional handling to maintain the integrity of the data.
iii) The system shall be secured and robust.
iv) Use URL encoding where necessary.
v) Use string escaping where necessary to avoid SQL Injection.
vi) Use CSRF form tokening to avoid SQL Injections.