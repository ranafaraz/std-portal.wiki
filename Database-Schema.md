`degree_applications`
`id (Primary Key)`
`cnic VARCHAR(15) NOT NULL`
`name_english VARCHAR(255) NOT NULL`
`name_urdu VARCHAR(255)`
`father_name_english VARCHAR(255) NOT NULL`
`father_name_urdu VARCHAR(255)`
`degree_type ENUM('Urgent', 'Duplicate') NOT NULL`
`degree_required VARCHAR(255) NOT NULL`
`reason TEXT`
`session VARCHAR(20) NOT NULL`
`roll_no VARCHAR(50) NOT NULL`
`registration VARCHAR(50) NOT NULL`
`exam VARCHAR(100) NOT NULL`
`marks_cgpa VARCHAR(50)`
`division_grade VARCHAR(50)`
`amount_fee DECIMAL(10, 2) NOT NULL`
`challan_no VARCHAR(50) NOT NULL`
`challan_date DATE NOT NULL`
`address TEXT NOT NULL`
`phone VARCHAR(20) NOT NULL`
`status ENUM('Pending', 'Approved', 'Rejected') DEFAULT 'Pending'`
`comments TEXT`
`branch_id INT NOT NULL DEFAULT 1`
`created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`
`updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
`UNIQUE KEY unique_application (cnic, session, degree_type, branch_id)`
`fee_challans`
`id (Primary Key)`
`application_id INT NOT NULL`
`amount DECIMAL(10, 2) NOT NULL`
`status ENUM('Pending', 'Paid') DEFAULT 'Pending'`
`branch_id INT NOT NULL DEFAULT 1`
`created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`
`updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
`FOREIGN KEY (application_id) REFERENCES degree_applications(id)`
`degree_verifications`
`id (Primary Key)`
`application_id INT NOT NULL`
`verified_by INT NOT NULL`
`verification_status ENUM('Pending', 'Verified', 'Rejected') DEFAULT 'Pending'`
`comments TEXT`
`branch_id INT NOT NULL DEFAULT 1`
`created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`
`updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
`FOREIGN KEY (application_id) REFERENCES degree_applications(id)`
`degrees`
`id (Primary Key)`
`application_id INT NOT NULL`
`degree_number VARCHAR(50) NOT NULL`
`qr_code VARCHAR(255) NOT NULL`
`dispatch_status ENUM('Pending', 'Dispatched') DEFAULT 'Pending'`
`tracking_number VARCHAR(100)`
`branch_id INT NOT NULL DEFAULT 1`
`created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`
`updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
`FOREIGN KEY (application_id) REFERENCES degree_applications(id)`
`branches`
`id (Primary Key)`
`name VARCHAR(255) NOT NULL`
`created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`
`updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`

## SQL Code
`-- Create degree_applications table`
`CREATE TABLE degree_applications (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `cnic VARCHAR(15) NOT NULL,`
    `name_english VARCHAR(255) NOT NULL,`
    `name_urdu VARCHAR(255),`
    `father_name_english VARCHAR(255) NOT NULL,`
    `father_name_urdu VARCHAR(255),`
    `degree_type ENUM('Urgent', 'Duplicate') NOT NULL,`
    `degree_required VARCHAR(255) NOT NULL,`
    `reason TEXT,`
    `session VARCHAR(20) NOT NULL,`
    `roll_no VARCHAR(50) NOT NULL,`
    `registration VARCHAR(50) NOT NULL,`
    `exam VARCHAR(100) NOT NULL,`
    `marks_cgpa VARCHAR(50),`
    `division_grade VARCHAR(50),`
    `amount_fee DECIMAL(10, 2) NOT NULL,`
    `challan_no VARCHAR(50) NOT NULL,`
    `challan_date DATE NOT NULL,`
    `address TEXT NOT NULL,`
    `phone VARCHAR(20) NOT NULL,`
    `status ENUM('Pending', 'Approved', 'Rejected') DEFAULT 'Pending',`
    `comments TEXT,`
    `branch_id INT NOT NULL DEFAULT 1,`
    `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,`
    `updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,`
    `UNIQUE KEY unique_application (cnic, session, degree_type, branch_id)`
`);`

`-- Create fee_challans table`
`CREATE TABLE fee_challans (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `application_id INT NOT NULL,`
    `amount DECIMAL(10, 2) NOT NULL,`
    `status ENUM('Pending', 'Paid') DEFAULT 'Pending',`
    `branch_id INT NOT NULL DEFAULT 1,`
    `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,`
    `updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,`
    `FOREIGN KEY (application_id) REFERENCES degree_applications(id)`
`);`

`-- Create degree_verifications table`
`CREATE TABLE degree_verifications (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `application_id INT NOT NULL,`
    `verified_by INT NOT NULL,`
    `verification_status ENUM('Pending', 'Verified', 'Rejected') DEFAULT 'Pending',`
    `comments TEXT,`
    `branch_id INT NOT NULL DEFAULT 1,`
    `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,`
    `updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,`
    `FOREIGN KEY (application_id) REFERENCES degree_applications(id)`
`);`

`-- Create degrees table`
`CREATE TABLE degrees (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `application_id INT NOT NULL,`
    `degree_number VARCHAR(50) NOT NULL,`
    `qr_code VARCHAR(255) NOT NULL,`
    `dispatch_status ENUM('Pending', 'Dispatched') DEFAULT 'Pending',`
    `tracking_number VARCHAR(100),`
    `branch_id INT NOT NULL DEFAULT 1,`
    `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,`
    `updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,`
    `FOREIGN KEY (application_id) REFERENCES degree_applications(id)`
`);`

`-- Create branches table`
`CREATE TABLE branches (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `name VARCHAR(255) NOT NULL,`
    `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,`
    `updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
`);`

## RAW Query
-- Create degree_applications table
CREATE TABLE degree_applications (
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
    comments TEXT,
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY unique_application (cnic, session, degree_type, branch_id)
);

-- Create fee_challans table
CREATE TABLE fee_challans (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    status ENUM('Pending', 'Paid') DEFAULT 'Pending',
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES degree_applications(id)
);

-- Create degree_verifications table
CREATE TABLE degree_verifications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    verified_by INT NOT NULL,
    verification_status ENUM('Pending', 'Verified', 'Rejected') DEFAULT 'Pending',
    comments TEXT,
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES degree_applications(id)
);

-- Create degrees table
CREATE TABLE degrees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    application_id INT NOT NULL,
    degree_number VARCHAR(50) NOT NULL,
    qr_code VARCHAR(255) NOT NULL,
    dispatch_status ENUM('Pending', 'Dispatched') DEFAULT 'Pending',
    tracking_number VARCHAR(100),
    branch_id INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES degree_applications(id)
);

-- Create branches table
CREATE TABLE branches (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
