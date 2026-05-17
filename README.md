# Laboratory Activity 6  
## Data Portability, Automated Operations, and Advanced System Architecture

**Name:** Carlos Fidel G. Castro  
**Section:** BSIT-3Cx  
**System:** Fee and Fines Collection Tracking System (FCATS)

---

## Submission Links

| Requirement | Link |
|---|---|
| GitHub Repository | https://github.com/myada26/ITSD82-Activity6.git |
| Video Proof | https://drive.google.com/file/d/1qGTExuxlNvWecHSNbgmvZVAiyGPrsoBe/view?usp=sharing |
| Technical Report Document | https://docs.google.com/document/d/1o_NjaLxMdktEd4luqEtA_tXV_0nUMiBtDOsIqD72sMs/edit?usp=sharing |
| Converted PDF Activity | https://drive.google.com/file/d/1Dhjh7XVpQ7mr7e4mmjQE1um3zwP9kem3/view?usp=sharing |

---

## Adviser Consideration Note

> This submission follows the main objectives and required features of **Laboratory Activity 6**. However, I respectfully ask for consideration since the original activity was designed for a different system, while our project is the **Fee and Fines Collection Tracking System (FCATS)**. Some terms and modules were converted to match our actual capstone workflow, but the required features such as import/export, backup, audit logs, rate limiting, and scheduled tasks were still followed. Kindly allow us to use the converted PDF as our basis since it was adjusted only to align with our FCATS project.

---

# Technical Report

## Introduction

This technical report presents the implementation plan and system output for **Laboratory Activity 6** under the **Fee and Fines Collection Tracking System**, also known as **FCATS**. The main purpose of this activity is to improve the system by adding more advanced backend features that are useful for a real production system. These features include bulk import and export, automated backup, audit logging, rate limiting, PDF receipt generation, and dashboard monitoring.

In the earlier version of the system, FCATS already focused on student fee collection, organization-based access, POS payment processing, OR number sequencing, remittance verification, and public checking of student balances. For this activity, the system is extended so it can support larger data, better security, and more reliable system operations.

This activity is important because FCATS is not only a simple payment system. It handles student records, financial transactions, official receipts, and organization reports. Because of this, the system must be able to protect data, record user actions, generate reports, and recover data in case of system errors.

---

## System Overview

FCATS is a web-based fee and fines collection tracking system designed for student organizations. The system helps officers manage student enrollment records, collect fees and fines, generate receipts, verify remittances, and allow students to check their fee status through a public accountability portal.

The system has different user roles such as:

- SSC Admin
- Treasurer
- Auditor
- Chairperson
- Secretary

Each role has its own access and limitations. This is important because financial records must not be open to all users. For example, a college officer should only access the transactions under their assigned organization.

For Laboratory Activity 6, the system focuses on making FCATS more production-ready by adding features that can handle large student data, transaction exports, automated reports, backups, and audit trails.

---

## Data Import and Export Implementation

One of the main features added in this activity is the **Student Enrollment Bulk Import Module**. This allows the system to import student records using Excel or CSV files. Instead of manually encoding many students one by one, the authorized user can upload a file containing student information such as student ID number, name, college, department, program, year level, email, and student type.

The import process uses validation to make sure the uploaded data is correct. For example, the student ID must follow the required format, the year level must be valid, and the program must exist in the system hierarchy. If there are wrong rows, the system will skip them and generate a failure report. This makes the import process safer because valid records can still continue while invalid rows are reported.

The system also includes export features for student enrollment and financial transactions. Officers can export data based on semester, date range, transaction type, and payment method. This is useful for reports, checking collections, and preparing financial summaries.

---

## PDF Receipt Generation

Another important feature of FCATS is the **PDF receipt generation**. Every completed transaction should generate a receipt that includes the student name, student number, OR number, payment amount, payment method, date and time, organization details, and the officer who processed the transaction.

The receipt is generated using **DomPDF** and can support different formats such as thermal receipt format and A4 half-sheet format. This feature makes the transaction more official and easier to store. The receipt can also be saved in the system storage and may be sent through email if the email queue is enabled.

---

## Automated Backup and Maintenance

The system also includes an automated backup plan. This is important because FCATS handles financial and student records. If there is a server error, database issue, or accidental data loss, the backup can help restore the system.

The backup is planned to run daily at **2:00 AM**. The system should also keep several daily, weekly, and monthly backups based on the retention policy. A manual backup button may also be available in the SSC Admin dashboard so that authorized users can run a backup when needed.

Aside from backups, the system also includes scheduled maintenance tasks. These tasks include daily report generation, session cleanup, notification pruning, audit log archival, and reminders for fine collection windows. These scheduled tasks reduce manual work and help keep the system organized.

---

## Audit Logging and Compliance

Audit logging is one of the most important parts of the system because FCATS involves financial transactions. The audit log records important actions made by users, such as creating transactions, voiding transactions, updating fee profiles, importing students, verifying remittances, and generating exports.

The audit log helps the system become more transparent and accountable. If there is an issue with a transaction or report, the admin or auditor can check who performed the action, when it happened, and what data changed.

Sensitive fields such as passwords must not be included in the audit logs. The system should also protect audit records from being edited or deleted. This is important because audit logs serve as official system history.

---

## API Rate Limiting and Security

The FCATS public accountability portal allows students to check their balances. Since this part may be accessed by many users, the system needs rate limiting to prevent abuse or too many requests from the same user or IP address.

The public endpoint should have a lower request limit, while authenticated officers and admin users may have higher limits. For example, the public portal may allow limited requests per minute, while admin operations can have a higher limit. If the limit is reached, the system should return a **429 Too Many Requests** response with a message explaining that too many requests were made.

This helps protect the system from spam, duplicate transaction attempts, and unnecessary server load.

---

## Dashboard Enhancements

The dashboard is improved by adding monitoring widgets. The SSC Admin dashboard may show import/export status, last backup time, backup health, critical audit events, system storage, queue status, and failed jobs.

For Chairperson and Auditor dashboards, the system may show daily collection totals, export buttons, recent audit events, and outstanding fine summaries. These widgets help users understand the current status of the organization without checking many pages manually.

---

## Testing and Validation

The system should be tested by checking if the import, export, backup, audit log, rate limiting, and PDF receipt features are working properly. The import feature should be tested using valid and invalid files. The export feature should be tested with different filters. The backup feature should be tested using manual backup and scheduled backup.

Audit logs should also be tested by performing actions such as creating transactions, updating fee profiles, and verifying remittances. The rate limiting feature should be tested by sending many requests to the public checking endpoint until the system returns a **429 response**. Testing is needed to make sure that the system works correctly and can handle real use cases.

---

## Conclusion

Laboratory Activity 6 helped extend FCATS into a more complete and reliable system. The added features support data portability, backup automation, audit compliance, API protection, receipt generation, and dashboard monitoring.

Although the original activity was based on another system, the converted version keeps the same technical goals while making it more appropriate for FCATS. Through this activity, the system becomes more ready for real deployment because it considers not only basic features, but also security, reliability, reporting, and accountability.

---

## Main Features Covered

| Feature | Purpose |
|---|---|
| Bulk Import | Allows large student enrollment data to be uploaded using Excel or CSV |
| Export Reports | Generates student enrollment and financial transaction reports |
| PDF Receipts | Creates official receipt copies for completed transactions |
| Automated Backup | Protects system data through scheduled and manual backups |
| Audit Logs | Records important financial and administrative actions |
| Rate Limiting | Prevents abuse on public and system endpoints |
| Dashboard Monitoring | Shows system status, reports, backup health, and audit activities |

---

## Expected Output Screenshots

The submission may include screenshots or video proof showing the following:

1. GitHub repository with complete source code  
2. Student enrollment import page  
3. Import progress or queue processing  
4. Import failure report  
5. Financial transaction export  
6. Generated PDF receipt  
7. Backup configuration or manual backup trigger  
8. Audit log dashboard  
9. Rate limiting response  
10. Dashboard monitoring widgets  

---

## Final Note

This activity was converted to fit the actual FCATS capstone project while still following the required technical objectives of Laboratory Activity 6.
