## RAW Query to Create Database Schema

-- Create ep_dis_degree_applications table
CREATE TABLE ep_dis_degree_applications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cnic VARCHAR(15) NOT NULL,
    name_english VARCHAR(255) NOT NULL,
    name_urdu VARCHAR(255),
    father_name_english VARCHAR(255) NOT NULL,
    father_name_urdu VARCHAR(255),
    degree_type ENUM('Urgent', 'Duplicate') NOT NULL,
    degree_required VARCHAR(255) NOT NULL,
    reason TEXT,
    session VARCHAR(20) NOT NULL,
    program VARCHAR(100) NOT NULL, -- Added program field
    roll_no VARCHAR(50) NOT NULL,
    registration VARCHAR(50) NOT NULL,
    exam VARCHAR(100) NOT NULL,
    marks_cgpa VARCHAR(50),
    division_grade VARCHAR(50),
    amount_fee DECIMAL(10, 2) NOT NULL,
    challan_no VARCHAR(50) NOT NULL,
    challan_date DATE NOT NULL,
    address TEXT NOT NULL,
    phone VARCHAR(20) NOT NULL,
    status ENUM('Pending', 'Approved', 'Rejected') DEFAULT 'Pending',
    medal_type ENUM('Gold', 'Silver', 'Bronze'), -- Added medal_type field
    convocation_application BOOLEAN DEFAULT FALSE, -- Added convocation_application field
    urgent_degree_fee BOOLEAN DEFAULT FALSE, -- Added urgent_degree_fee field
    record_not_found BOOLEAN DEFAULT FALSE, -- Added record_not_found flag
    comments TEXT,
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY unique_application (cnic, session, program, degree_type, branch_id)
);

-- Create ep_dis_fee_challans table
CREATE TABLE ep_dis_fee_challans (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    status ENUM('Pending', 'Paid') DEFAULT 'Pending',
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES ep_dis_degree_applications(id)
);

-- Create ep_dis_degree_verifications table
CREATE TABLE ep_dis_degree_verifications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    verified_by INT NOT NULL,
    verification_stage ENUM('Admin', 'Officer') NOT NULL, -- Added verification_stage field
    verification_status ENUM('Pending', 'Verified', 'Rejected') DEFAULT 'Pending',
    comments TEXT,
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES ep_dis_degree_applications(id)
);

-- Create ep_dis_degrees table
CREATE TABLE ep_dis_degrees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    degree_number VARCHAR(50) NOT NULL,
    qr_code VARCHAR(255) NOT NULL,
    dispatch_status ENUM('Pending', 'Dispatched') DEFAULT 'Pending',
    tracking_number VARCHAR(100),
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES ep_dis_degree_applications(id)
);

-- Create ep_dis_branches table
CREATE TABLE ep_dis_branches (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Create ep_dis_special_requests table
CREATE TABLE ep_dis_special_requests (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    request_type ENUM('Unsubmit', 'Review Petition') NOT NULL,
    status ENUM('Pending', 'Approved', 'Rejected') DEFAULT 'Pending',
    comments TEXT,
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES ep_dis_degree_applications(id)
);

-- Create ep_dis_degree_dispatch table
CREATE TABLE ep_dis_degree_dispatch (
    id INT AUTO_INCREMENT PRIMARY KEY,
    degree_id INT NOT NULL,
    dispatch_date DATE NOT NULL,
    recipient_address TEXT NOT NULL,
    mode_of_dispatch VARCHAR(50) NOT NULL,
    courier_company VARCHAR(100),
    dispatching_id VARCHAR(100),
    status ENUM('Pending', 'Dispatched', 'Returned') DEFAULT 'Pending',
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (degree_id) REFERENCES ep_dis_degrees(id)
);

-- Degree Fee
CREATE TABLE ep_dis_fees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    branch_id INT NOT NULL,
    student_type ENUM('universityRegular', 'affiliatedCollege', 'privateStudent') NOT NULL,
    application_type ENUM('convocation', 'goldMedal', 'silverMedal', 'bronzeMedal', 'generalFee', 'urgentFee', 'duplicateFee') NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    applicable_from DATE NOT NULL,
    applicable_upto DATE,
    is_active TINYINT(1) DEFAULT 1,
    created_by INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_by INT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Document Types
CREATE TABLE ep_dis_document_types (
    id INT PRIMARY KEY AUTO_INCREMENT,
    branch_id INT DEFAULT 1,
    document_type_name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_branch_document_types FOREIGN KEY (branch_id) REFERENCES ep_disbranch(id) ON DELETE RESTRICT
);

-- Document Requirements
CREATE TABLE ep_dis_document_requirements (
    id INT PRIMARY KEY AUTO_INCREMENT,
    branch_id INT DEFAULT 1,
    student_type VARCHAR(255) NOT NULL,
    application_type VARCHAR(255) NOT NULL,
    document_type_id INT NOT NULL,
    is_mandatory BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_document_type FOREIGN KEY (document_type_id) REFERENCES ep_dis_document_types(id) ON DELETE RESTRICT,
    CONSTRAINT fk_branch_document_requirements FOREIGN KEY (branch_id) REFERENCES ep_dis_branch(id) ON DELETE RESTRICT
);

-- Table 3: Uploaded Documents
CREATE TABLE ep_dis_uploaded_documents (
    id INT PRIMARY KEY AUTO_INCREMENT,
    branch_id INT DEFAULT 1,
    student_type VARCHAR(255) NOT NULL,
    application_type VARCHAR(255) NOT NULL,
    document_type_id INT NOT NULL,
    document_path VARCHAR(1024) NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_document_type_upload FOREIGN KEY (document_type_id) REFERENCES ep_dis_document_types(id) ON DELETE RESTRICT,
    CONSTRAINT fk_branch_uploaded_documents FOREIGN KEY (branch_id) REFERENCES ep_dis_branche(id) ON DELETE RESTRICT
);

