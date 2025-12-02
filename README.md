# 6-COMPANIES-FICTIONAL-HOSPITALS-DATABASE
This is a simple database created for 6 different companies various hospitals across Nigeria.




DROP DATABASE IF EXISTS SMAR;
DROP DATABASE IF EXISTS PAMX;
DROP DATABASE IF EXISTS Dauda;
DROP DATABASE IF EXISTS Chiudo;
DROP DATABASE IF EXISTS Kolawole;
DROP DATABASE IF EXISTS Olofu;


CREATE DATABASE IF NOT EXISTS SMAR;
CREATE DATABASE IF NOT EXISTS PAMX;
CREATE DATABASE IF NOT EXISTS Dauda;
CREATE DATABASE IF NOT EXISTS Chiudo;
CREATE DATABASE IF NOT EXISTS Kolawole;
CREATE DATABASE IF NOT EXISTS Olofu;

USE SMAR;


CREATE TABLE Hospitals (
Hospital_ID INT AUTO_INCREMENT PRIMARY KEY,
Hospital_name VARCHAR(100) NOT NULL,
Address VARCHAR(150),
LGA VARCHAR(50),
State VARCHAR(40),
Phone_number VARCHAR(20),
Date_of_incorporation DATE
);

CREATE TABLE Departments (
Department_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_name VARCHAR(50)
);


CREATE TABLE Staffs (
Staff_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_ID INT,
Full_name VARCHAR(150) NOT NULL,
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Role ENUM('Doctor', 'Nurse', 'Pharmacists', 'Laboratory scientist', 'Radiologist', 'Administrator', 'Cleaner', 'Security'),
FOREIGN KEY (Department_ID) REFERENCES Departments (Department_ID)
);

CREATE TABLE Patients (
Patients_ID INT AUTO_INCREMENT PRIMARY KEY,
Full_name VARCHAR(150) NOT NULL,
Date_of_birth DATE,
Gender ENUM('Male', 'Female'),
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Next_of_kin_Full_name VARCHAR(150),
Next_of_kin_Phone_number VARCHAR(20)
);


CREATE TABLE Appointments (
Appointment_id INT AUTO_INCREMENT PRIMARY KEY,
Staff_id INT NOT NULL,
Patient_id INT NOT NULL,
Appointment_date DATETIME,
Status ENUM('Scheduled','Completed', 'Cancelled') DEFAULT 'Scheduled',
FOREIGN KEY (Staff_id) REFERENCES Staffs (Staff_id),
FOREIGN KEY (Patient_id) REFERENCES Patients (Patients_ID)
);

CREATE TABLE Visits (
    Visit_id INT AUTO_INCREMENT PRIMARY KEY,
    Appointment_id INT,
    Patient_id INT NOT NULL,
    Staff_id INT NOT NULL,
    Visit_date DATETIME NOT NULL,
    Symptoms TEXT,
    FOREIGN KEY (Appointment_id) REFERENCES Appointments(Appointment_id),
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Staff_id) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Diagnoses (
    Diagnosis_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Icd10_code VARCHAR(10),
    Diagnosis_text TEXT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Prescriptions (
    Prescription_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Drug_name VARCHAR(255),
    Dosage VARCHAR(255),
    Duration VARCHAR(100),
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Labs (
    Lab_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Test_name VARCHAR(255) NOT NULL,
    Test_date DATETIME NOT NULL,
    Ordered_by INT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id),
    FOREIGN KEY (Ordered_by) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Lab_results (
    Result_id INT AUTO_INCREMENT PRIMARY KEY,
    Lab_id INT NOT NULL,
    Result_text TEXT,
    Result_date DATETIME NOT NULL,
    Result_status ENUM('Pending','Completed','Inconclusive') DEFAULT 'Pending',
    FOREIGN KEY (Lab_id) REFERENCES Labs(Lab_id)
);


CREATE TABLE Billing (
    Billing_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Payments (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Billing_id INT NOT NULL,
    Amount_paid DECIMAL(10,2) NOT NULL,
    Mode ENUM('Cash','POS','Transfer','NHIS','HMO') NOT NULL,
    FOREIGN KEY (Billing_id) REFERENCES Billing(Billing_id)
);


CREATE TABLE Wards (
    Ward_id INT AUTO_INCREMENT PRIMARY KEY,
    Ward_name VARCHAR(150),
    Bed_capacity INT
);


CREATE TABLE Admissions (
    Admission_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    Ward_id INT NOT NULL,
    Admitted_by INT,
    Admission_date DATETIME NOT NULL,
    Discharge_date DATETIME,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Ward_id) REFERENCES Wards(Ward_id),
    FOREIGN KEY (Admitted_by) REFERENCES Staffs(staff_id)
);


CREATE TABLE NHIS_enrolled (
    NHIS_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    HMO_name VARCHAR(255),
    NHIS_number VARCHAR(100),
    Coverage_type ENUM('Primary','Secondary','Tertiary'),
    Valid_from DATE,
    Valid_to DATE,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID)
);


USE PAMX;


CREATE TABLE Hospitals (
Hospital_ID INT AUTO_INCREMENT PRIMARY KEY,
Hospital_name VARCHAR(100) NOT NULL,
Address VARCHAR(150),
LGA VARCHAR(50),
State VARCHAR(40),
Phone_number VARCHAR(20),
Date_of_incorporation DATE
);

CREATE TABLE Departments (
Department_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_name VARCHAR(50)
);


CREATE TABLE Staffs (
Staff_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_ID INT,
Full_name VARCHAR(150) NOT NULL,
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Role ENUM('Doctor', 'Nurse', 'Pharmacists', 'Laboratory scientist', 'Radiologist', 'Administrator', 'Cleaner', 'Security'),
FOREIGN KEY (Department_ID) REFERENCES Departments (Department_ID)
);

CREATE TABLE Patients (
Patients_ID INT AUTO_INCREMENT PRIMARY KEY,
Full_name VARCHAR(150) NOT NULL,
Date_of_birth DATE,
Gender ENUM('Male', 'Female'),
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Next_of_kin_Full_name VARCHAR(150),
Next_of_kin_Phone_number VARCHAR(20)
);


CREATE TABLE Appointments (
Appointment_id INT AUTO_INCREMENT PRIMARY KEY,
Staff_id INT NOT NULL,
Patient_id INT NOT NULL,
Appointment_date DATETIME,
Status ENUM('Scheduled','Completed', 'Cancelled') DEFAULT 'Scheduled',
FOREIGN KEY (Staff_id) REFERENCES Staffs (Staff_id),
FOREIGN KEY (Patient_id) REFERENCES Patients (Patients_ID)
);

CREATE TABLE Visits (
    Visit_id INT AUTO_INCREMENT PRIMARY KEY,
    Appointment_id INT,
    Patient_id INT NOT NULL,
    Staff_id INT NOT NULL,
    Visit_date DATETIME NOT NULL,
    Symptoms TEXT,
    FOREIGN KEY (Appointment_id) REFERENCES Appointments(Appointment_id),
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Staff_id) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Diagnoses (
    Diagnosis_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Icd10_code VARCHAR(10),
    Diagnosis_text TEXT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Prescriptions (
    Prescription_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Drug_name VARCHAR(255),
    Dosage VARCHAR(255),
    Duration VARCHAR(100),
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Labs (
    Lab_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Test_name VARCHAR(255) NOT NULL,
    Test_date DATETIME NOT NULL,
    Ordered_by INT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id),
    FOREIGN KEY (Ordered_by) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Lab_results (
    Result_id INT AUTO_INCREMENT PRIMARY KEY,
    Lab_id INT NOT NULL,
    Result_text TEXT,
    Result_date DATETIME NOT NULL,
    Result_status ENUM('Pending','Completed','Inconclusive') DEFAULT 'Pending',
    FOREIGN KEY (Lab_id) REFERENCES Labs(Lab_id)
);


CREATE TABLE Billing (
    Billing_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Payments (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Billing_id INT NOT NULL,
    Amount_paid DECIMAL(10,2) NOT NULL,
    Mode ENUM('Cash','POS','Transfer','NHIS','HMO') NOT NULL,
    FOREIGN KEY (Billing_id) REFERENCES Billing(Billing_id)
);


CREATE TABLE Wards (
    Ward_id INT AUTO_INCREMENT PRIMARY KEY,
    Ward_name VARCHAR(150),
    Bed_capacity INT
);


CREATE TABLE Admissions (
    Admission_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    Ward_id INT NOT NULL,
    Admitted_by INT,
    Admission_date DATETIME NOT NULL,
    Discharge_date DATETIME,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Ward_id) REFERENCES Wards(Ward_id),
    FOREIGN KEY (Admitted_by) REFERENCES Staffs(staff_id)
);


CREATE TABLE NHIS_enrolled (
    NHIS_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    HMO_name VARCHAR(255),
    NHIS_number VARCHAR(100),
    Coverage_type ENUM('Primary','Secondary','Tertiary'),
    Valid_from DATE,
    Valid_to DATE,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID)
);


USE Olofu;

CREATE TABLE Hospitals (
Hospital_ID INT AUTO_INCREMENT PRIMARY KEY,
Hospital_name VARCHAR(100) NOT NULL,
Address VARCHAR(150),
LGA VARCHAR(50),
State VARCHAR(40),
Phone_number VARCHAR(20),
Date_of_incorporation DATE
);

CREATE TABLE Departments (
Department_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_name VARCHAR(50)
);


CREATE TABLE Staffs (
Staff_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_ID INT,
Full_name VARCHAR(150) NOT NULL,
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Role ENUM('Doctor', 'Nurse', 'Pharmacists', 'Laboratory scientist', 'Radiologist', 'Administrator', 'Cleaner', 'Security'),
FOREIGN KEY (Department_ID) REFERENCES Departments (Department_ID)
);

CREATE TABLE Patients (
Patients_ID INT AUTO_INCREMENT PRIMARY KEY,
Full_name VARCHAR(150) NOT NULL,
Date_of_birth DATE,
Gender ENUM('Male', 'Female'),
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Next_of_kin_Full_name VARCHAR(150),
Next_of_kin_Phone_number VARCHAR(20)
);


CREATE TABLE Appointments (
Appointment_id INT AUTO_INCREMENT PRIMARY KEY,
Staff_id INT NOT NULL,
Patient_id INT NOT NULL,
Appointment_date DATETIME,
Status ENUM('Scheduled','Completed', 'Cancelled') DEFAULT 'Scheduled',
FOREIGN KEY (Staff_id) REFERENCES Staffs (Staff_id),
FOREIGN KEY (Patient_id) REFERENCES Patients (Patients_ID)
);

CREATE TABLE Visits (
    Visit_id INT AUTO_INCREMENT PRIMARY KEY,
    Appointment_id INT,
    Patient_id INT NOT NULL,
    Staff_id INT NOT NULL,
    Visit_date DATETIME NOT NULL,
    Symptoms TEXT,
    FOREIGN KEY (Appointment_id) REFERENCES Appointments(Appointment_id),
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Staff_id) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Diagnoses (
    Diagnosis_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Icd10_code VARCHAR(10),
    Diagnosis_text TEXT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Prescriptions (
    Prescription_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Drug_name VARCHAR(255),
    Dosage VARCHAR(255),
    Duration VARCHAR(100),
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Labs (
    Lab_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Test_name VARCHAR(255) NOT NULL,
    Test_date DATETIME NOT NULL,
    Ordered_by INT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id),
    FOREIGN KEY (Ordered_by) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Lab_results (
    Result_id INT AUTO_INCREMENT PRIMARY KEY,
    Lab_id INT NOT NULL,
    Result_text TEXT,
    Result_date DATETIME NOT NULL,
    Result_status ENUM('Pending','Completed','Inconclusive') DEFAULT 'Pending',
    FOREIGN KEY (Lab_id) REFERENCES Labs(Lab_id)
);


CREATE TABLE Billing (
    Billing_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Payments (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Billing_id INT NOT NULL,
    Amount_paid DECIMAL(10,2) NOT NULL,
    Mode ENUM('Cash','POS','Transfer','NHIS','HMO') NOT NULL,
    FOREIGN KEY (Billing_id) REFERENCES Billing(Billing_id)
);


CREATE TABLE Wards (
    Ward_id INT AUTO_INCREMENT PRIMARY KEY,
    Ward_name VARCHAR(150),
    Bed_capacity INT
);


CREATE TABLE Admissions (
    Admission_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    Ward_id INT NOT NULL,
    Admitted_by INT,
    Admission_date DATETIME NOT NULL,
    Discharge_date DATETIME,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Ward_id) REFERENCES Wards(Ward_id),
    FOREIGN KEY (Admitted_by) REFERENCES Staffs(staff_id)
);


CREATE TABLE NHIS_enrolled (
    NHIS_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    HMO_name VARCHAR(255),
    NHIS_number VARCHAR(100),
    Coverage_type ENUM('Primary','Secondary','Tertiary'),
    Valid_from DATE,
    Valid_to DATE,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID)
);


USE Kolawole;

CREATE TABLE Hospitals (
Hospital_ID INT AUTO_INCREMENT PRIMARY KEY,
Hospital_name VARCHAR(100) NOT NULL,
Address VARCHAR(150),
LGA VARCHAR(50),
State VARCHAR(40),
Phone_number VARCHAR(20),
Date_of_incorporation DATE
);

CREATE TABLE Departments (
Department_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_name VARCHAR(50)
);


CREATE TABLE Staffs (
Staff_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_ID INT,
Full_name VARCHAR(150) NOT NULL,
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Role ENUM('Doctor', 'Nurse', 'Pharmacists', 'Laboratory scientist', 'Radiologist', 'Administrator', 'Cleaner', 'Security'),
FOREIGN KEY (Department_ID) REFERENCES Departments (Department_ID)
);

CREATE TABLE Patients (
Patients_ID INT AUTO_INCREMENT PRIMARY KEY,
Full_name VARCHAR(150) NOT NULL,
Date_of_birth DATE,
Gender ENUM('Male', 'Female'),
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Next_of_kin_Full_name VARCHAR(150),
Next_of_kin_Phone_number VARCHAR(20)
);


CREATE TABLE Appointments (
Appointment_id INT AUTO_INCREMENT PRIMARY KEY,
Staff_id INT NOT NULL,
Patient_id INT NOT NULL,
Appointment_date DATETIME,
Status ENUM('Scheduled','Completed', 'Cancelled') DEFAULT 'Scheduled',
FOREIGN KEY (Staff_id) REFERENCES Staffs (Staff_id),
FOREIGN KEY (Patient_id) REFERENCES Patients (Patients_ID)
);

CREATE TABLE Visits (
    Visit_id INT AUTO_INCREMENT PRIMARY KEY,
    Appointment_id INT,
    Patient_id INT NOT NULL,
    Staff_id INT NOT NULL,
    Visit_date DATETIME NOT NULL,
    Symptoms TEXT,
    FOREIGN KEY (Appointment_id) REFERENCES Appointments(Appointment_id),
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Staff_id) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Diagnoses (
    Diagnosis_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Icd10_code VARCHAR(10),
    Diagnosis_text TEXT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Prescriptions (
    Prescription_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Drug_name VARCHAR(255),
    Dosage VARCHAR(255),
    Duration VARCHAR(100),
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Labs (
    Lab_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Test_name VARCHAR(255) NOT NULL,
    Test_date DATETIME NOT NULL,
    Ordered_by INT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id),
    FOREIGN KEY (Ordered_by) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Lab_results (
    Result_id INT AUTO_INCREMENT PRIMARY KEY,
    Lab_id INT NOT NULL,
    Result_text TEXT,
    Result_date DATETIME NOT NULL,
    Result_status ENUM('Pending','Completed','Inconclusive') DEFAULT 'Pending',
    FOREIGN KEY (Lab_id) REFERENCES Labs(Lab_id)
);


CREATE TABLE Billing (
    Billing_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Payments (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Billing_id INT NOT NULL,
    Amount_paid DECIMAL(10,2) NOT NULL,
    Mode ENUM('Cash','POS','Transfer','NHIS','HMO') NOT NULL,
    FOREIGN KEY (Billing_id) REFERENCES Billing(Billing_id)
);


CREATE TABLE Wards (
    Ward_id INT AUTO_INCREMENT PRIMARY KEY,
    Ward_name VARCHAR(150),
    Bed_capacity INT
);


CREATE TABLE Admissions (
    Admission_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    Ward_id INT NOT NULL,
    Admitted_by INT,
    Admission_date DATETIME NOT NULL,
    Discharge_date DATETIME,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Ward_id) REFERENCES Wards(Ward_id),
    FOREIGN KEY (Admitted_by) REFERENCES Staffs(staff_id)
);


CREATE TABLE NHIS_enrolled (
    NHIS_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    HMO_name VARCHAR(255),
    NHIS_number VARCHAR(100),
    Coverage_type ENUM('Primary','Secondary','Tertiary'),
    Valid_from DATE,
    Valid_to DATE,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID)
);


USE Dauda;

CREATE TABLE Hospitals (
Hospital_ID INT AUTO_INCREMENT PRIMARY KEY,
Hospital_name VARCHAR(100) NOT NULL,
Address VARCHAR(150),
LGA VARCHAR(50),
State VARCHAR(40),
Phone_number VARCHAR(20),
Date_of_incorporation DATE
);

CREATE TABLE Departments (
Department_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_name VARCHAR(50)
);


CREATE TABLE Staffs (
Staff_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_ID INT,
Full_name VARCHAR(150) NOT NULL,
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Role ENUM('Doctor', 'Nurse', 'Pharmacists', 'Laboratory scientist', 'Radiologist', 'Administrator', 'Cleaner', 'Security'),
FOREIGN KEY (Department_ID) REFERENCES Departments (Department_ID)
);

CREATE TABLE Patients (
Patients_ID INT AUTO_INCREMENT PRIMARY KEY,
Full_name VARCHAR(150) NOT NULL,
Date_of_birth DATE,
Gender ENUM('Male', 'Female'),
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Next_of_kin_Full_name VARCHAR(150),
Next_of_kin_Phone_number VARCHAR(20)
);


CREATE TABLE Appointments (
Appointment_id INT AUTO_INCREMENT PRIMARY KEY,
Staff_id INT NOT NULL,
Patient_id INT NOT NULL,
Appointment_date DATETIME,
Status ENUM('Scheduled','Completed', 'Cancelled') DEFAULT 'Scheduled',
FOREIGN KEY (Staff_id) REFERENCES Staffs (Staff_id),
FOREIGN KEY (Patient_id) REFERENCES Patients (Patients_ID)
);

CREATE TABLE Visits (
    Visit_id INT AUTO_INCREMENT PRIMARY KEY,
    Appointment_id INT,
    Patient_id INT NOT NULL,
    Staff_id INT NOT NULL,
    Visit_date DATETIME NOT NULL,
    Symptoms TEXT,
    FOREIGN KEY (Appointment_id) REFERENCES Appointments(Appointment_id),
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Staff_id) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Diagnoses (
    Diagnosis_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Icd10_code VARCHAR(10),
    Diagnosis_text TEXT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Prescriptions (
    Prescription_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Drug_name VARCHAR(255),
    Dosage VARCHAR(255),
    Duration VARCHAR(100),
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Labs (
    Lab_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Test_name VARCHAR(255) NOT NULL,
    Test_date DATETIME NOT NULL,
    Ordered_by INT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id),
    FOREIGN KEY (Ordered_by) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Lab_results (
    Result_id INT AUTO_INCREMENT PRIMARY KEY,
    Lab_id INT NOT NULL,
    Result_text TEXT,
    Result_date DATETIME NOT NULL,
    Result_status ENUM('Pending','Completed','Inconclusive') DEFAULT 'Pending',
    FOREIGN KEY (Lab_id) REFERENCES Labs(Lab_id)
);


CREATE TABLE Billing (
    Billing_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Payments (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Billing_id INT NOT NULL,
    Amount_paid DECIMAL(10,2) NOT NULL,
    Mode ENUM('Cash','POS','Transfer','NHIS','HMO') NOT NULL,
    FOREIGN KEY (Billing_id) REFERENCES Billing(Billing_id)
);


CREATE TABLE Wards (
    Ward_id INT AUTO_INCREMENT PRIMARY KEY,
    Ward_name VARCHAR(150),
    Bed_capacity INT
);


CREATE TABLE Admissions (
    Admission_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    Ward_id INT NOT NULL,
    Admitted_by INT,
    Admission_date DATETIME NOT NULL,
    Discharge_date DATETIME,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Ward_id) REFERENCES Wards(Ward_id),
    FOREIGN KEY (Admitted_by) REFERENCES Staffs(staff_id)
);


CREATE TABLE NHIS_enrolled (
    NHIS_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    HMO_name VARCHAR(255),
    NHIS_number VARCHAR(100),
    Coverage_type ENUM('Primary','Secondary','Tertiary'),
    Valid_from DATE,
    Valid_to DATE,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID)
);

USE Chiudo;

CREATE TABLE Hospitals (
Hospital_ID INT AUTO_INCREMENT PRIMARY KEY,
Hospital_name VARCHAR(100) NOT NULL,
Address VARCHAR(150),
LGA VARCHAR(50),
State VARCHAR(40),
Phone_number VARCHAR(20),
Date_of_incorporation DATE
);

CREATE TABLE Departments (
Department_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_name VARCHAR(50)
);


CREATE TABLE Staffs (
Staff_ID INT AUTO_INCREMENT PRIMARY KEY,
Department_ID INT,
Full_name VARCHAR(150) NOT NULL,
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Role ENUM('Doctor', 'Nurse', 'Pharmacists', 'Laboratory scientist', 'Radiologist', 'Administrator', 'Cleaner', 'Security'),
FOREIGN KEY (Department_ID) REFERENCES Departments (Department_ID)
);

CREATE TABLE Patients (
Patients_ID INT AUTO_INCREMENT PRIMARY KEY,
Full_name VARCHAR(150) NOT NULL,
Date_of_birth DATE,
Gender ENUM('Male', 'Female'),
Phone_number VARCHAR(20),
Email_addresses VARCHAR(200),
Next_of_kin_Full_name VARCHAR(150),
Next_of_kin_Phone_number VARCHAR(20)
);


CREATE TABLE Appointments (
Appointment_id INT AUTO_INCREMENT PRIMARY KEY,
Staff_id INT NOT NULL,
Patient_id INT NOT NULL,
Appointment_date DATETIME,
Status ENUM('Scheduled','Completed', 'Cancelled') DEFAULT 'Scheduled',
FOREIGN KEY (Staff_id) REFERENCES Staffs (Staff_id),
FOREIGN KEY (Patient_id) REFERENCES Patients (Patients_ID)
);

CREATE TABLE Visits (
    Visit_id INT AUTO_INCREMENT PRIMARY KEY,
    Appointment_id INT,
    Patient_id INT NOT NULL,
    Staff_id INT NOT NULL,
    Visit_date DATETIME NOT NULL,
    Symptoms TEXT,
    FOREIGN KEY (Appointment_id) REFERENCES Appointments(Appointment_id),
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Staff_id) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Diagnoses (
    Diagnosis_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Icd10_code VARCHAR(10),
    Diagnosis_text TEXT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Prescriptions (
    Prescription_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Drug_name VARCHAR(255),
    Dosage VARCHAR(255),
    Duration VARCHAR(100),
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Labs (
    Lab_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Test_name VARCHAR(255) NOT NULL,
    Test_date DATETIME NOT NULL,
    Ordered_by INT,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id),
    FOREIGN KEY (Ordered_by) REFERENCES Staffs(Staff_id)
);


CREATE TABLE Lab_results (
    Result_id INT AUTO_INCREMENT PRIMARY KEY,
    Lab_id INT NOT NULL,
    Result_text TEXT,
    Result_date DATETIME NOT NULL,
    Result_status ENUM('Pending','Completed','Inconclusive') DEFAULT 'Pending',
    FOREIGN KEY (Lab_id) REFERENCES Labs(Lab_id)
);


CREATE TABLE Billing (
    Billing_id INT AUTO_INCREMENT PRIMARY KEY,
    Visit_id INT NOT NULL,
    Total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (Visit_id) REFERENCES Visits(Visit_id)
);


CREATE TABLE Payments (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Billing_id INT NOT NULL,
    Amount_paid DECIMAL(10,2) NOT NULL,
    Mode ENUM('Cash','POS','Transfer','NHIS','HMO') NOT NULL,
    FOREIGN KEY (Billing_id) REFERENCES Billing(Billing_id)
);


CREATE TABLE Wards (
    Ward_id INT AUTO_INCREMENT PRIMARY KEY,
    Ward_name VARCHAR(150),
    Bed_capacity INT
);


CREATE TABLE Admissions (
    Admission_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    Ward_id INT NOT NULL,
    Admitted_by INT,
    Admission_date DATETIME NOT NULL,
    Discharge_date DATETIME,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID),
    FOREIGN KEY (Ward_id) REFERENCES Wards(Ward_id),
    FOREIGN KEY (Admitted_by) REFERENCES Staffs(staff_id)
);


CREATE TABLE NHIS_enrolled (
    NHIS_id INT AUTO_INCREMENT PRIMARY KEY,
    Patient_id INT NOT NULL,
    HMO_name VARCHAR(255),
    NHIS_number VARCHAR(100),
    Coverage_type ENUM('Primary','Secondary','Tertiary'),
    Valid_from DATE,
    Valid_to DATE,
    FOREIGN KEY (Patient_id) REFERENCES Patients(Patients_ID)
);
