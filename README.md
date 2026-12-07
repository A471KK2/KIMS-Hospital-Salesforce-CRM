# 🏥 KIMS Hospital Salesforce CRM
 
A Salesforce-based Hospital CRM Proof of Concept (PoC) for **KIMS KingsWay Hospital**, a single hospital. It shows how Salesforce can manage patients, doctors, departments, appointments, medical records, prescriptions, lab tests, admissions, discharges and billing using declarative Salesforce capabilities only. No Apex is used.
 
**Status key used in this README**
 
| Mark | Meaning |
|---|---|
| ✅ | Built and tested in the org |
| 🔄 | Built or being built, not yet fully tested |
| 📝 | Planned or proposed, not built |
 
---
 
## 📌 Project Overview
 
The project demonstrates Salesforce Administration concepts on a hospital patient journey:
 
**Patient Registration → Appointment → Medical Record → Prescription / Lab Test → Admission → Discharge → Billing → Payment → Follow-up**
 
It runs in a Salesforce Developer Edition org in a Lightning app called **KingsWay Hospital CRM**.
 
---
 
## 🎯 Project Objectives
 
1. Show how Salesforce can be configured as a centralized CRM for one hospital.
2. Design a structured healthcare data model.
3. Connect hospital entities with the right relationship types.
4. Enforce business rules with declarative features.
5. Automate repetitive work with Salesforce Flow.
6. Apply layered security and role-based access.
7. Load and manage structured hospital data.
8. Provide operational reports and a management dashboard.
---
 
## 🏥 Business Problem
 
In a hospital, patients, doctors, departments, appointments, medical records, lab tests, admissions and bills are closely connected. When they are kept in separate sheets or systems, information is duplicated, data quality is poor, follow-up is missed, and management has little visibility.
 
---
 
## 💡 Proposed Solution
 
Salesforce acts as one platform where hospital information is structured, connected, secured, automated and reported on, using point-and-click configuration.
 
---
 
## 🗃️ Data Model
 
The PoC has **12 custom objects**. Staff are standard Salesforce users.
 
| Object | Purpose | Key relationships | Status |
|---|---|---|---|
| Department | Hospital departments | Parent of Doctor, referenced by Admission | ✅ |
| Doctor | Doctor details, specialization, fee, availability | Lookup to Department and User | ✅ |
| Patient | Central patient record | Parent of all patient activity | ✅ |
| Appointment | Patient visit with a doctor | Lookups to Patient and Doctor | ✅ |
| Medical Record | Diagnosis, allergies, treatment plan | Lookups to Patient, Doctor and Appointment | ✅ |
| Prescription | Medicines and frequency | Lookups to Patient, Doctor and Medical Record | ✅ |
| Lab Test | Test, status, charges, result | Lookups to Patient and Doctor | ✅ |
| Admission | Inpatient stay | Lookups to Patient, Doctor and Department | ✅ |
| Discharge | Discharge event and summary | Lookups to Patient, Admission and Doctor | ✅ |
| Billing | Charges for a visit or stay | Lookups to Patient, Appointment and Admission | ✅ |
| Payment | Payments against a bill | Master-Detail to Billing | ✅ |
| Patient Doctor Assignment | Which doctors treat which patients | Junction: Master-Detail to Patient and Doctor | ✅ |
 
---
 
## 🔗 Object Relationships
 
| Type | Where it is used |
|---|---|
| Lookup | Doctor to Department; Appointment, Medical Record, Prescription, Lab Test, Admission, Discharge and Billing to Patient and Doctor; and the other links shown in the table above |
| Master-Detail | Payment to Billing |
| Many-to-Many (junction object) | Patient Doctor Assignment connects Patient and Doctor |
| Roll-Up Summary | Billing: Paid Amount (sum of Payment amounts) |
 
Clinical objects use **Lookups, not Master-Detail**, to Patient. This lets each object have its own Organization-Wide Default and sharing rules.
 
---
 
## 🛠️ Salesforce Features Implemented
 
### Fields, formulas and data quality
 
- ✅ **Formula fields:** Patient Full Name and Age; Admission Length of Stay; Billing Total Amount, Balance Amount and Payment Status
- ✅ **Field dependency:** Patient State controls City
- ✅ **Validation rules** (examples):
  - Patient: phone must be 10 digits, pincode 6 digits, date of birth not in the future
  - Doctor: consultation fee greater than zero
  - Appointment: date cannot be in the past
  - Lab Test: result required when completed, charges not negative
  - Admission: room and bed required when admitted
  - Discharge: date cannot be before admission date
  - Payment: amount positive and not above the bill's balance
  - Medical Record: diagnosis, allergies and treatment plan required
- ✅ **Duplicate management:** matching rule on Patient phone, first name and last name, with a duplicate rule that blocks duplicates
- ✅ **Field history tracking:** Patient, Appointment, Lab Test, Admission and Billing
### Record types, layouts and user interface
 
- ✅ **Record types:** Patient (Outpatient, Inpatient) and Billing (OPD Bill, IPD Bill), each with its own page layout
- ✅ **Lightning app:** KingsWay Hospital CRM with a tab for each object
- 🔄 **Compact layouts, list views, quick actions and Paths** (Appointment, Admission, Lab Test status)
- 🔄 **Lightning record and home pages**
---
 
## 🔐 Security & Access Control
 
### Roles and profiles
 
Role hierarchy: **Hospital Administrator → Hospital Manager → Doctor, Nurse, Receptionist, Billing Staff, Lab Technician**.
 
Six profiles are cloned from **Standard Platform User** (Salesforce Platform license), and one demo user exists for each role.
 
| Profile | Main object access | Login hours |
|---|---|---|
| Hospital Manager | Read on all hospital objects | 24 hours |
| Doctor | Read Patient; create/edit Appointment, Medical Record, Prescription, Lab Test, Discharge; create Admission | 7 AM – 10 PM |
| Nurse | Read Patient, Medical Record, Prescription; create/edit Admission and Discharge | 24 hours |
| Receptionist | Create/edit Patient, Appointment, Admission | 8 AM – 8 PM |
| Billing Staff | Create/edit Billing and Payment; read Patient and Discharge | 9 AM – 6 PM |
| Lab Technician | Create/edit Lab Test; read Patient | 8 AM – 8 PM |
 
### Organization-Wide Defaults
 
| Object | OWD |
|---|---|
| Patient, Appointment, Medical Record, Prescription, Lab Test, Admission, Discharge, Billing | Private |
| Doctor, Department | Public Read Only |
| Payment, Patient Doctor Assignment | Controlled by Parent |
 
### Sharing
 
- ✅ **Public groups:** Care Team (Doctor, Nurse) and Support Team (Billing Staff, Lab Technician)
- ✅ **Owner-based sharing rules** for Patient, Appointment, Admission, Medical Record, Prescription, Discharge and Billing
- ✅ **Criteria-based sharing rules:** active Admissions to Nurses; open Lab Tests to Lab Technicians
### Permission sets
 
- ✅ Report Access
- ✅ Data Migration Access, which carries the **Bypass_Automation** custom permission
---
 
## ⚙️ Automation
 
| Automation | Type | Status |
|---|---|---|
| Patient_Registration | Screen Flow: registers a patient and checks for an existing patient by phone and last name | ✅ both paths tested |
| Admission_Approval | Approval Process with an Admission Approval Queue and approval and rejection emails | ✅ |
| Existing_Patient_Visit | Screen Flow: books an appointment or requests an admission for a registered patient | 🔄 |
| Appointment_Booked_Notification | Record-Triggered Flow: emails the patient when an appointment is booked | 🔄 |
| Appointment_Reminder_Daily | Schedule-Triggered Flow: reminds patients the day before | 🔄 |
| Bill, admission and discharge flows | Record-Triggered Flows: create the OPD bill, update patient and admission status, create the follow-up Task | 📝 |
| Pending_Bill_Reminder_Weekly | Schedule-Triggered Flow | 📝 |
| Emergency_Alert_Subscriber | Platform Event-Triggered Flow (optional) | 📝 |
| UHID / ABHA / OTP identity check for an existing patient | Screen Flow extension (OTP simulated by email) | 📝 |
 
---
 
## 📥 Data Management
 
- ✅ **Synthetic dataset:** 12 CSV files with realistic sample records and no real patient data, covering 5 departments, 8 doctors, 30 patients, 45 appointments, 26 medical records, 24 prescriptions, 20 lab tests, 12 admissions, 6 discharges, 28 bills, 24 payments and 15 doctor assignments
- ✅ **External IDs:** a Legacy ID field on Patient, Doctor, Department, Appointment, Medical Record, Admission and Billing links the files to each other
- 🔄 **Import:** done with the Data Import Wizard and dataloader.io. Patients are loaded. The remaining files are being reloaded after correcting how the lookup columns are mapped to Legacy ID.
---
 
## 📊 Reports & Dashboards
 
Report folder: **KIMS KingsWay Hospital Reports**. Dashboard: **KIMS KingsWay Hospital Dashboard**.
 
🔄 **First set, based on the loaded objects:** Patient List, Patients by Status, Patients by City, Doctor Availability, Lab Test Status, Department List.
 
📝 **Second set, after the full import:** Today's Appointments, Appointments by Doctor and Status, Admissions by Status, Billing Collection, Pending Bills, Outstanding Payments.
 
Dashboard components: Total Patients, Patients by Status, Patients by City, Doctor Availability, Lab Test Status, Lab Charges Total.
 
---
 
## 📸 Project Screenshots
 
> **How to add the images:** create a folder named `screenshots` in the root of the repository (next to this README) and upload your image files into it. The file names must match the names below exactly, in lowercase with no spaces. Until the files are added, the images show as broken links.
 
### 🏠 Salesforce Application
 
<p align="center">
  <img src="KingsWay Hospital CRM Lightning app.png" alt="KingsWay Hospital CRM Lightning app" width="800">
  <br>
  <em>Figure 1: KingsWay Hospital CRM Lightning app</em>
</p>
### 🗃️ Data Model
 
<p align="center">
  <img src="Data model in Schema Builder.png" alt="Data model in Schema Builder" width="800">
  <br>
  <em>Figure 2: Objects and relationships</em>
</p>
### 👤 Patient Management
 
<p align="center">
  <img src="Patient record page 1.png" alt="Patient record page Part 1" width="800">
  <br>
  <em>Figure 3.1: Patient record with related lists</em>
</p>

<p align="center">
  <img src="Patient record page 2.png" alt="Patient record page Part 2" width="800">
  <br>
  <em>Figure 3.2: Patient record with related lists</em>
</p>
### 🔐 Security
 
<p align="center">
  <img src="Role hierarchy.png" alt="Role hierarchy" width="800">
  <br>
  <em>Figure 4: Role hierarchy</em>
</p>
### ⚙️ Automation
 
<p align="center">
  <img src="Patient Registration screen flow.png" alt="Patient Registration screen flow" width="800">
  <br>
  <em>Figure 5: Patient_Registration screen flow</em>
</p>
### 📊 Reports
 
<p align="center">
  <img src="Hospital reports.png" alt="Hospital reports" width="800">
  <br>
  <em>Figure 6: Hospital reports</em>
</p>
### 📈 Dashboard
 
<p align="center">
  <img src="Hospital management dashboard.png" alt="Hospital management dashboard" width="800">
  <br>
  <em>Figure 7: KIMS KingsWay Hospital Dashboard</em>
</p>
---
 
## 🧪 Testing
 
Testing uses synthetic data and one demo user per role.
 
- ✅ Validation rules and record types
- ✅ Patient_Registration flow, new and already-registered paths
- ✅ Relationship and roll-up behaviour on Billing and Payment
- 🔄 Permission and sharing tests, logging in as each demo user
- 🔄 Remaining flows, report and dashboard validation
---
 
## ⚠️ Limitations
 
- A Proof of Concept in a Developer Edition org, using synthetic data only
- One hospital only, with no multi-site support
- No Apex. Profile merging, a patient portal and one-click login are outside declarative Salesforce, so they are proposed
- Notification is simulated by email. Real SMS OTP/Notification, ABHA verification, payment gateways and integration with hospital systems are not built
- No healthcare regulatory or privacy compliance is claimed. A production system needs a security, privacy and legal review
---
 
## 📈 Future Enhancements
 
- Patient communication by SMS and WhatsApp
- Experience Cloud patient portal with one-click login
- ABHA and UHID verification through an integration
- Integration with EMR, billing and pharmacy systems
- Advanced appointment management and analytics
- Enhanced mobile experience
---
 
## 📚 Project Documentation
 
Additional documentation can be added as the project develops.
 
```text
docs/
├── project-overview.md
├── data-model.md
├── security-model.md
├── automation.md
├── reports-dashboards.md
└── testing.md
```
 
