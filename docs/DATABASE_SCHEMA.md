# 📊 Database Schema Documentation

## Overview

Complete database schema for the Engineering College ERP System with 60+ tables across 12 major modules. This document outlines all tables, relationships, and key configurations.

---

## 🗂️ Table of Contents

1. [Users & Authentication](#1-users--authentication)
2. [Admission Module](#2-admission-module)
3. [Academics Module](#3-academics-module)
4. [Attendance Module](#4-attendance-module)
5. [Finance Module](#5-finance-module)
6. [HR & Payroll Module](#6-hr--payroll-module)
7. [Inventory Module](#7-inventory-module)
8. [Transport Module](#8-transport-module)
9. [Communication Module](#9-communication-module)
10. [Reports Module](#10-reports-module)

---

## 1. Users & Authentication

### **users**
```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  phone VARCHAR(20),
  avatar_url VARCHAR(255),
  role_id INT NOT NULL,
  is_active BOOLEAN DEFAULT TRUE,
  last_login TIMESTAMP,
  login_attempts INT DEFAULT 0,
  locked_until TIMESTAMP NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  created_by INT,
  updated_by INT,
  FOREIGN KEY (role_id) REFERENCES roles(id),
  FOREIGN KEY (created_by) REFERENCES users(id),
  FOREIGN KEY (updated_by) REFERENCES users(id),
  INDEX idx_username (username),
  INDEX idx_email (email),
  INDEX idx_role_id (role_id)
);
```

### **roles**
```sql
CREATE TABLE roles (
  id INT PRIMARY KEY AUTO_INCREMENT,
  role_name VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_role_name (role_name)
);
```

### **permissions**
```sql
CREATE TABLE permissions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  permission_name VARCHAR(255) UNIQUE NOT NULL,
  module VARCHAR(100),
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_module (module)
);
```

### **role_permissions**
```sql
CREATE TABLE role_permissions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  role_id INT NOT NULL,
  permission_id INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE,
  FOREIGN KEY (permission_id) REFERENCES permissions(id) ON DELETE CASCADE,
  UNIQUE KEY unique_role_permission (role_id, permission_id)
);
```

### **login_logs**
```sql
CREATE TABLE login_logs (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  login_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  logout_time TIMESTAMP NULL,
  ip_address VARCHAR(45),
  user_agent VARCHAR(500),
  login_status ENUM('SUCCESS', 'FAILED') DEFAULT 'SUCCESS',
  failure_reason VARCHAR(255),
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id (user_id),
  INDEX idx_login_time (login_time)
);
```

---

## 2. Admission Module

### **students**
```sql
CREATE TABLE students (
  id INT PRIMARY KEY AUTO_INCREMENT,
  admission_number VARCHAR(50) UNIQUE NOT NULL,
  roll_number VARCHAR(50),
  first_name VARCHAR(100) NOT NULL,
  middle_name VARCHAR(100),
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE NOT NULL,
  gender ENUM('MALE', 'FEMALE', 'OTHER'),
  blood_group VARCHAR(5),
  phone_number VARCHAR(20),
  email VARCHAR(255),
  address TEXT,
  city VARCHAR(100),
  state VARCHAR(100),
  postal_code VARCHAR(10),
  country VARCHAR(100),
  admission_date DATE,
  category VARCHAR(50),
  stream_id INT,
  class_id INT,
  section_id INT,
  is_active BOOLEAN DEFAULT TRUE,
  status ENUM('ACTIVE', 'INACTIVE', 'GRADUATED', 'WITHDRAWN'),
  photo_url VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  created_by INT,
  FOREIGN KEY (stream_id) REFERENCES streams(id),
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (section_id) REFERENCES sections(id),
  FOREIGN KEY (created_by) REFERENCES users(id),
  INDEX idx_admission_number (admission_number),
  INDEX idx_class_id (class_id),
  INDEX idx_status (status)
);
```

### **enquiries**
```sql
CREATE TABLE enquiries (
  id INT PRIMARY KEY AUTO_INCREMENT,
  enquiry_number VARCHAR(50) UNIQUE NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100),
  email VARCHAR(255),
  phone_number VARCHAR(20),
  stream_interested VARCHAR(100),
  message TEXT,
  source ENUM('WEB', 'PHONE', 'WALK_IN', 'REFERRAL'),
  status ENUM('NEW', 'CONTACTED', 'INTERESTED', 'ADMITTED', 'REJECTED', 'CLOSED'),
  follow_up_date DATE,
  next_follow_up_date DATE,
  assigned_to INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (assigned_to) REFERENCES users(id),
  INDEX idx_status (status),
  INDEX idx_created_at (created_at)
);
```

### **applications**
```sql
CREATE TABLE applications (
  id INT PRIMARY KEY AUTO_INCREMENT,
  application_number VARCHAR(50) UNIQUE NOT NULL,
  enquiry_id INT,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100),
  email VARCHAR(255),
  phone_number VARCHAR(20),
  stream_applied VARCHAR(100),
  application_status ENUM('DRAFT', 'SUBMITTED', 'UNDER_REVIEW', 'APPROVED', 'REJECTED', 'CANCELLED'),
  applied_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  approved_date TIMESTAMP NULL,
  admission_number VARCHAR(50),
  rejection_reason TEXT,
  documents_submitted BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (enquiry_id) REFERENCES enquiries(id),
  INDEX idx_application_status (application_status),
  INDEX idx_applied_date (applied_date)
);
```

### **transfer_certificates**
```sql
CREATE TABLE transfer_certificates (
  id INT PRIMARY KEY AUTO_INCREMENT,
  tc_number VARCHAR(50) UNIQUE NOT NULL,
  student_id INT NOT NULL,
  issue_date DATE,
  conduct VARCHAR(100),
  reason_for_tc VARCHAR(255),
  last_class_studied VARCHAR(50),
  medium_of_instruction VARCHAR(50),
  tc_status ENUM('DRAFT', 'ISSUED', 'RECEIVED'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  created_by INT,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (created_by) REFERENCES users(id),
  INDEX idx_student_id (student_id),
  INDEX idx_tc_number (tc_number)
);
```

---

## 3. Academics Module

### **classes**
```sql
CREATE TABLE classes (
  id INT PRIMARY KEY AUTO_INCREMENT,
  class_name VARCHAR(50) NOT NULL,
  class_code VARCHAR(20) UNIQUE NOT NULL,
  stream_id INT,
  semester INT,
  strength INT DEFAULT 0,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (stream_id) REFERENCES streams(id),
  INDEX idx_class_code (class_code),
  UNIQUE KEY unique_class_stream (class_name, stream_id)
);
```

### **sections**
```sql
CREATE TABLE sections (
  id INT PRIMARY KEY AUTO_INCREMENT,
  section_name VARCHAR(10) NOT NULL,
  class_id INT NOT NULL,
  class_teacher_id INT,
  strength INT DEFAULT 0,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (class_teacher_id) REFERENCES faculty(id),
  INDEX idx_class_id (class_id),
  UNIQUE KEY unique_section (class_id, section_name)
);
```

### **subjects**
```sql
CREATE TABLE subjects (
  id INT PRIMARY KEY AUTO_INCREMENT,
  subject_code VARCHAR(20) UNIQUE NOT NULL,
  subject_name VARCHAR(150) NOT NULL,
  stream_id INT,
  semester INT,
  credit_hours INT,
  description TEXT,
  is_practical BOOLEAN DEFAULT FALSE,
  is_theory BOOLEAN DEFAULT TRUE,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (stream_id) REFERENCES streams(id),
  INDEX idx_subject_code (subject_code)
);
```

### **class_subjects**
```sql
CREATE TABLE class_subjects (
  id INT PRIMARY KEY AUTO_INCREMENT,
  class_id INT NOT NULL,
  subject_id INT NOT NULL,
  faculty_id INT,
  semester INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id),
  FOREIGN KEY (faculty_id) REFERENCES faculty(id),
  UNIQUE KEY unique_class_subject (class_id, subject_id)
);
```

### **exams**
```sql
CREATE TABLE exams (
  id INT PRIMARY KEY AUTO_INCREMENT,
  exam_name VARCHAR(100) NOT NULL,
  exam_code VARCHAR(20) UNIQUE NOT NULL,
  exam_type ENUM('MID_TERM', 'END_TERM', 'PRACTICAL', 'VIVA', 'ASSIGNMENT', 'PROJECT'),
  semester INT,
  stream_id INT,
  start_date DATE,
  end_date DATE,
  exam_status ENUM('DRAFT', 'SCHEDULED', 'ONGOING', 'COMPLETED', 'CANCELLED'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (stream_id) REFERENCES streams(id),
  INDEX idx_exam_type (exam_type),
  INDEX idx_start_date (start_date)
);
```

### **marks**
```sql
CREATE TABLE marks (
  id INT PRIMARY KEY AUTO_INCREMENT,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  exam_id INT NOT NULL,
  class_id INT NOT NULL,
  theory_marks DECIMAL(5,2),
  practical_marks DECIMAL(5,2),
  total_marks DECIMAL(5,2),
  grade VARCHAR(2),
  gpa DECIMAL(3,2),
  is_passed BOOLEAN,
  entered_by INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id),
  FOREIGN KEY (exam_id) REFERENCES exams(id),
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (entered_by) REFERENCES users(id),
  INDEX idx_student_id (student_id),
  INDEX idx_exam_id (exam_id),
  UNIQUE KEY unique_marks (student_id, subject_id, exam_id)
);
```

### **timetable**
```sql
CREATE TABLE timetable (
  id INT PRIMARY KEY AUTO_INCREMENT,
  class_id INT NOT NULL,
  section_id INT NOT NULL,
  day_of_week VARCHAR(20),
  start_time TIME,
  end_time TIME,
  subject_id INT NOT NULL,
  faculty_id INT,
  room_number VARCHAR(50),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (section_id) REFERENCES sections(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id),
  FOREIGN KEY (faculty_id) REFERENCES faculty(id),
  INDEX idx_class_section (class_id, section_id)
);
```

---

## 4. Attendance Module

### **attendance**
```sql
CREATE TABLE attendance (
  id INT PRIMARY KEY AUTO_INCREMENT,
  student_id INT NOT NULL,
  class_id INT NOT NULL,
  attendance_date DATE NOT NULL,
  status ENUM('PRESENT', 'ABSENT', 'LEAVE', 'SICK_LEAVE', 'HALF_DAY'),
  marked_by INT,
  rfid_entry_time TIMESTAMP,
  remarks VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (marked_by) REFERENCES users(id),
  INDEX idx_attendance_date (attendance_date),
  INDEX idx_student_id (student_id),
  UNIQUE KEY unique_attendance (student_id, class_id, attendance_date)
);
```

### **leave_applications**
```sql
CREATE TABLE leave_applications (
  id INT PRIMARY KEY AUTO_INCREMENT,
  student_id INT NOT NULL,
  leave_type VARCHAR(50),
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  reason TEXT,
  medical_certificate_url VARCHAR(255),
  application_status ENUM('PENDING', 'APPROVED', 'REJECTED'),
  approved_by INT,
  approval_date TIMESTAMP NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (approved_by) REFERENCES users(id),
  INDEX idx_student_id (student_id),
  INDEX idx_application_status (application_status)
);
```

### **holidays**
```sql
CREATE TABLE holidays (
  id INT PRIMARY KEY AUTO_INCREMENT,
  holiday_name VARCHAR(100),
  holiday_date DATE UNIQUE NOT NULL,
  holiday_type ENUM('NATIONAL', 'RELIGIOUS', 'FESTIVAL', 'SPECIAL'),
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_holiday_date (holiday_date)
);
```

---

## 5. Finance Module

### **fee_structures**
```sql
CREATE TABLE fee_structures (
  id INT PRIMARY KEY AUTO_INCREMENT,
  stream_id INT NOT NULL,
  class_id INT NOT NULL,
  academic_year VARCHAR(10),
  admission_fee DECIMAL(10,2),
  tuition_fee DECIMAL(10,2),
  transport_fee DECIMAL(10,2),
  lab_fee DECIMAL(10,2),
  miscellaneous_fee DECIMAL(10,2),
  total_fee DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (stream_id) REFERENCES streams(id),
  FOREIGN KEY (class_id) REFERENCES classes(id),
  INDEX idx_academic_year (academic_year)
);
```

### **fee_collections**
```sql
CREATE TABLE fee_collections (
  id INT PRIMARY KEY AUTO_INCREMENT,
  collection_number VARCHAR(50) UNIQUE NOT NULL,
  student_id INT NOT NULL,
  collection_date DATE NOT NULL,
  fee_structure_id INT,
  amount_collected DECIMAL(10,2),
  payment_mode ENUM('CASH', 'CHECK', 'ONLINE', 'BANK_TRANSFER'),
  transaction_id VARCHAR(100),
  receipt_number VARCHAR(50),
  created_by INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (fee_structure_id) REFERENCES fee_structures(id),
  FOREIGN KEY (created_by) REFERENCES users(id),
  INDEX idx_student_id (student_id),
  INDEX idx_collection_date (collection_date)
);
```

### **concessions**
```sql
CREATE TABLE concessions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  student_id INT NOT NULL,
  concession_type VARCHAR(100),
  concession_amount DECIMAL(10,2),
  concession_percentage DECIMAL(5,2),
  reason TEXT,
  approved_by INT,
  approval_date TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (approved_by) REFERENCES users(id),
  INDEX idx_student_id (student_id)
);
```

### **bank_transactions**
```sql
CREATE TABLE bank_transactions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  transaction_type ENUM('DEPOSIT', 'WITHDRAWAL', 'TRANSFER'),
  bank_name VARCHAR(100),
  account_number VARCHAR(50),
  amount DECIMAL(10,2),
  transaction_date DATE,
  cheque_number VARCHAR(50),
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_transaction_date (transaction_date),
  INDEX idx_transaction_type (transaction_type)
);
```

---

## 6. HR & Payroll Module

### **faculty**
```sql
CREATE TABLE faculty (
  id INT PRIMARY KEY AUTO_INCREMENT,
  employee_id VARCHAR(50) UNIQUE NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100),
  email VARCHAR(255) UNIQUE,
  phone_number VARCHAR(20),
  department VARCHAR(100),
  designation VARCHAR(100),
  date_of_joining DATE,
  date_of_birth DATE,
  gender ENUM('MALE', 'FEMALE', 'OTHER'),
  qualification VARCHAR(255),
  experience_years INT,
  specialization VARCHAR(255),
  address TEXT,
  photo_url VARCHAR(255),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_employee_id (employee_id),
  INDEX idx_department (department)
);
```

### **employees**
```sql
CREATE TABLE employees (
  id INT PRIMARY KEY AUTO_INCREMENT,
  employee_id VARCHAR(50) UNIQUE NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100),
  email VARCHAR(255) UNIQUE,
  phone_number VARCHAR(20),
  department VARCHAR(100),
  designation VARCHAR(100),
  employment_type ENUM('PERMANENT', 'CONTRACT', 'TEMPORARY'),
  date_of_joining DATE,
  salary_grade VARCHAR(10),
  basic_salary DECIMAL(10,2),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_employee_id (employee_id),
  INDEX idx_department (department)
);
```

### **payroll**
```sql
CREATE TABLE payroll (
  id INT PRIMARY KEY AUTO_INCREMENT,
  employee_id INT NOT NULL,
  payroll_month DATE NOT NULL,
  basic_salary DECIMAL(10,2),
  dearness_allowance DECIMAL(10,2) DEFAULT 0,
  house_rent_allowance DECIMAL(10,2) DEFAULT 0,
  other_allowances DECIMAL(10,2) DEFAULT 0,
  gross_salary DECIMAL(10,2),
  provident_fund DECIMAL(10,2) DEFAULT 0,
  income_tax DECIMAL(10,2) DEFAULT 0,
  other_deductions DECIMAL(10,2) DEFAULT 0,
  total_deductions DECIMAL(10,2),
  net_salary DECIMAL(10,2),
  payment_status ENUM('PENDING', 'PROCESSED', 'PAID'),
  payment_date TIMESTAMP NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (employee_id) REFERENCES employees(id),
  INDEX idx_payroll_month (payroll_month),
  INDEX idx_employee_id (employee_id),
  UNIQUE KEY unique_payroll (employee_id, payroll_month)
);
```

### **employee_leaves**
```sql
CREATE TABLE employee_leaves (
  id INT PRIMARY KEY AUTO_INCREMENT,
  employee_id INT NOT NULL,
  leave_type VARCHAR(50),
  leave_date DATE NOT NULL,
  reason TEXT,
  approved_by INT,
  approval_status ENUM('PENDING', 'APPROVED', 'REJECTED'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (employee_id) REFERENCES employees(id),
  FOREIGN KEY (approved_by) REFERENCES users(id),
  INDEX idx_employee_id (employee_id),
  INDEX idx_leave_date (leave_date)
);
```

---

## 7. Inventory Module

### **item_master**
```sql
CREATE TABLE item_master (
  id INT PRIMARY KEY AUTO_INCREMENT,
  item_code VARCHAR(50) UNIQUE NOT NULL,
  item_name VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  description TEXT,
  unit_of_measure VARCHAR(20),
  reorder_level INT DEFAULT 10,
  minimum_stock INT DEFAULT 5,
  unit_cost DECIMAL(10,2),
  supplier_id INT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (supplier_id) REFERENCES suppliers(id),
  INDEX idx_item_code (item_code),
  INDEX idx_category (category)
);
```

### **stock**
```sql
CREATE TABLE stock (
  id INT PRIMARY KEY AUTO_INCREMENT,
  item_id INT NOT NULL,
  warehouse_location VARCHAR(100),
  quantity_on_hand INT,
  quantity_reserved INT,
  quantity_available INT,
  last_stock_check_date DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (item_id) REFERENCES item_master(id),
  INDEX idx_item_id (item_id),
  UNIQUE KEY unique_item_warehouse (item_id, warehouse_location)
);
```

### **purchase_orders**
```sql
CREATE TABLE purchase_orders (
  id INT PRIMARY KEY AUTO_INCREMENT,
  po_number VARCHAR(50) UNIQUE NOT NULL,
  supplier_id INT NOT NULL,
  po_date DATE,
  expected_delivery_date DATE,
  actual_delivery_date DATE,
  total_amount DECIMAL(10,2),
  po_status ENUM('DRAFT', 'ISSUED', 'RECEIVED', 'INVOICED', 'CANCELLED'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (supplier_id) REFERENCES suppliers(id),
  INDEX idx_po_number (po_number),
  INDEX idx_po_status (po_status)
);
```

### **suppliers**
```sql
CREATE TABLE suppliers (
  id INT PRIMARY KEY AUTO_INCREMENT,
  supplier_name VARCHAR(255) NOT NULL,
  supplier_code VARCHAR(50) UNIQUE NOT NULL,
  contact_person VARCHAR(100),
  phone_number VARCHAR(20),
  email VARCHAR(255),
  address TEXT,
  city VARCHAR(100),
  payment_terms VARCHAR(100),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_supplier_code (supplier_code)
);
```

---

## 8. Transport Module

### **routes**
```sql
CREATE TABLE routes (
  id INT PRIMARY KEY AUTO_INCREMENT,
  route_code VARCHAR(50) UNIQUE NOT NULL,
  route_name VARCHAR(100),
  starting_point VARCHAR(100),
  ending_point VARCHAR(100),
  total_distance DECIMAL(5,2),
  total_stops INT,
  transport_fee DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_route_code (route_code)
);
```

### **vehicles**
```sql
CREATE TABLE vehicles (
  id INT PRIMARY KEY AUTO_INCREMENT,
  registration_number VARCHAR(50) UNIQUE NOT NULL,
  vehicle_type VARCHAR(50),
  make_model VARCHAR(100),
  seating_capacity INT,
  purchase_date DATE,
  insurance_expiry_date DATE,
  fitness_certificate_expiry DATE,
  fuel_type VARCHAR(50),
  current_mileage INT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_registration_number (registration_number)
);
```

### **drivers**
```sql
CREATE TABLE drivers (
  id INT PRIMARY KEY AUTO_INCREMENT,
  employee_id VARCHAR(50) UNIQUE NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  license_number VARCHAR(50) UNIQUE,
  license_expiry_date DATE,
  phone_number VARCHAR(20),
  vehicle_id INT,
  route_id INT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (vehicle_id) REFERENCES vehicles(id),
  FOREIGN KEY (route_id) REFERENCES routes(id),
  INDEX idx_license_number (license_number)
);
```

### **student_transport**
```sql
CREATE TABLE student_transport (
  id INT PRIMARY KEY AUTO_INCREMENT,
  student_id INT NOT NULL,
  route_id INT NOT NULL,
  vehicle_id INT NOT NULL,
  boarding_point VARCHAR(100),
  alighting_point VARCHAR(100),
  monthly_fee DECIMAL(10,2),
  enrollment_status ENUM('ACTIVE', 'INACTIVE', 'SUSPENDED'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (route_id) REFERENCES routes(id),
  FOREIGN KEY (vehicle_id) REFERENCES vehicles(id),
  INDEX idx_student_id (student_id),
  INDEX idx_route_id (route_id)
);
```

---

## 9. Communication Module

### **notifications**
```sql
CREATE TABLE notifications (
  id INT PRIMARY KEY AUTO_INCREMENT,
  notification_type ENUM('SMS', 'EMAIL', 'WHATSAPP', 'PUSH'),
  recipient_id INT,
  recipient_phone VARCHAR(20),
  recipient_email VARCHAR(255),
  subject VARCHAR(255),
  message TEXT,
  sent_at TIMESTAMP,
  delivery_status ENUM('PENDING', 'SENT', 'FAILED', 'DELIVERED'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (recipient_id) REFERENCES users(id),
  INDEX idx_notification_type (notification_type),
  INDEX idx_delivery_status (delivery_status)
);
```

### **announcements**
```sql
CREATE TABLE announcements (
  id INT PRIMARY KEY AUTO_INCREMENT,
  announcement_title VARCHAR(255),
  announcement_content TEXT,
  announcement_type VARCHAR(50),
  visibility ENUM('ALL', 'STUDENTS', 'FACULTY', 'PARENTS', 'STAFF'),
  published_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expiry_date TIMESTAMP,
  created_by INT,
  is_active BOOLEAN DEFAULT TRUE,
  FOREIGN KEY (created_by) REFERENCES users(id),
  INDEX idx_published_date (published_date)
);
```

---

## 10. Reports Module

### **audit_logs**
```sql
CREATE TABLE audit_logs (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  module_name VARCHAR(100),
  action VARCHAR(255),
  table_name VARCHAR(100),
  record_id INT,
  old_values JSON,
  new_values JSON,
  ip_address VARCHAR(45),
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_timestamp (timestamp),
  INDEX idx_user_id (user_id)
);
```

---

## Master Data Tables

### **streams**
```sql
CREATE TABLE streams (
  id INT PRIMARY KEY AUTO_INCREMENT,
  stream_name VARCHAR(100) NOT NULL,
  stream_code VARCHAR(20) UNIQUE NOT NULL,
  description TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_stream_code (stream_code)
);
```

### **sessions**
```sql
CREATE TABLE sessions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  session_name VARCHAR(50),
  session_start_date DATE,
  session_end_date DATE,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY unique_session (session_start_date, session_end_date)
);
```

---

## Indexes and Performance Optimization

### Key Indexes
- User authentication: `idx_username`, `idx_email`, `idx_role_id`
- Student operations: `idx_admission_number`, `idx_class_id`, `idx_status`
- Attendance tracking: `idx_attendance_date`, `idx_student_id`
- Finance: `idx_collection_date`, `idx_student_id`
- Reports: `idx_timestamp`, `idx_user_id`

### Recommendations
1. Use composite indexes for frequently joined queries
2. Regularly analyze table statistics
3. Archive old audit logs monthly
4. Partition large tables (attendance, marks) by year
5. Use READ REPLICAS for reporting queries

---

**Last Updated:** May 11, 2026
