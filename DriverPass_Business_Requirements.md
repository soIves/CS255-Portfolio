# CS 255 Business Requirements Document

## System Components and Design

### Purpose

- DriverPass is the client. The purpose is to design a web-based system that supports online driver education, practice tests, driving-lesson reservations, and business administration.
- The system will help students prepare for DMV driving examinations by combining online learning and practice tests with optional on-the-road instruction.

### System Background

- DriverPass identified a gap in driver-test preparation: many applicants fail after relying mainly on previous tests. The company plans to offer three training packages combining driving time, an in-person DMV rules lesson, and (for Package Three) online course materials and practice tests.
- The system will support customers/students, the owner, the secretary, drivers/trainers, and the IT officer. Customers can register, select a package, view progress, and schedule, cancel, or change lessons. The secretary can enter customer information and manage appointments for people who call or visit.
- Reservations must connect a student with a specific date and time, a two-hour lesson, a driver, and one of the company's 10 cars. The system also needs account/role administration, activity tracking, reports, and DMV updates.

### Objectives and Goals

- Provide customer access from computers and mobile devices through a cloud-hosted website.
- Support Package One (six driving hours), Package Two (eight driving hours plus an in-person rules lesson), and Package Three (12 driving hours, an in-person rules lesson, and online course/practice-test access). Each driving session is two hours.
- Allow students and authorized staff to create, view, modify, and cancel reservations while preventing conflicting use of a driver or car.
- Record who created, changed, or canceled each reservation and make activity reports printable.
- Display student test progress, including tests completed and in progress, and display driver notes and lesson times.
- Allow management to download reports and data for use in tools such as Microsoft Excel.
- Receive DMV rules, policy, and sample-question updates and notify appropriate users when updates arrive.

## Requirements

### Nonfunctional Requirements

#### Performance Requirements

- The system shall be available through a web browser on computers and mobile devices and be hosted in a cloud environment, as requested by DriverPass.
- Common tasks such as login, viewing a schedule, and opening student records should load promptly under normal business use. The interview does not specify numerical response-time or uptime targets; these should be agreed on during detailed design.
- Users may view downloaded reports offline, but changes to shared records must be made online to avoid conflicting or duplicate data.
- DMV content updates and system maintenance should be handled without unnecessary disruption. The transcript does not state an update frequency or maintenance window.

#### Platform Constraints

- The required platform is a web-based application accessible from computers or mobile devices with internet access; no specific operating system or browser versions are identified.
- The solution should be cloud-hosted and include managed backup and security services so DriverPass does not have to manage those technical responsibilities.
- A central database is needed for accounts, customer details, packages, reservations, drivers, vehicles, test progress, notes, and activity history. This is a design requirement inferred from the requested shared records and reporting.
- Reports and selected information must be downloadable in a format that can be opened or used in Microsoft Excel.

#### Accuracy and Precision

- Each account should have a unique identifier and assigned role so customer, secretary, owner, driver, and IT-officer permissions can be distinguished. The interview specifies different employee rights but not a complete role-permission matrix.
- Reservation records must accurately associate the student, lesson date and time, assigned driver, and assigned car. Driving lessons are two hours long.
- Registration records must capture first name, last name, address, phone number, state, payment-card number, expiration date, security code, and pickup location. Drop-off location must be the same as pickup location.
- Activity history must identify who made a reservation, canceled it, or most recently modified it. Missing or conflicting reservation information should be flagged for staff review; detailed validation rules need confirmation.
- The transcript does not specify whether usernames or other text fields are case-sensitive. That behavior should be defined consistently before implementation.

#### Adaptability

- The IT officer needs full access to user accounts so accounts can be reset or blocked when an employee leaves or a user needs account assistance.
- Authorized staff should be able to add, update, or deactivate users and maintain employee access without changing application code.
- The owner wants to disable a package so new customers cannot register for it. Adding or removing package types/modules is outside the initial release and would require developer or systems-analyst involvement.
- The cloud-hosted application should be maintained to remain compatible with supported browsers and mobile devices as platforms are updated. Specific supported versions are not stated.

#### Security

- Users must sign in to access account-specific information and actions. Customers should be able to reset a forgotten password automatically.
- Access must be role-based. The IT officer requires full account-administration access, while other employees should receive only the permissions needed for their jobs.
- The system must protect customer contact information and payment-card data. The interview expects the cloud provider/system team to handle security and backups but does not prescribe an encryption standard or payment processor.
- Recommended design controls include encrypted connections, secure password storage, restricted access to payment information, routine backups, and monitoring repeated failed sign-ins. Exact lockout thresholds and recovery procedures are not specified and should be confirmed with DriverPass.
- An authorized administrator must be able to block an account when access should be revoked.

### Functional Requirements

- The system shall allow a customer account to be created and store the customer's first name, last name, address, phone number, and state.
- The system shall record the payment-card information requested during registration using a secure payment-handling approach.
- The system shall record the customer's pickup location and use that same location as the drop-off location.
- The system shall allow a customer to select one of the available training packages and shall prevent registration for a package that has been disabled.
- The system shall display package details, including driving hours, in-person instruction, and online course access where applicable.
- The system shall allow a customer to schedule a two-hour driving lesson by selecting a requested day and time.
- The system shall allow customers to cancel or modify their reservations online.
- The system shall allow the secretary to create, modify, and cancel reservations for customers who call or visit the office.
- The system shall associate each reservation with the appropriate student, driver, vehicle, date, and time.
- The system shall track the availability and assignment of the company's 10 cars and their drivers to help prevent scheduling conflicts.
- The system shall display student online-test progress, including tests completed and tests in progress.
- The system shall display driver comments/notes and the times associated with lessons.
- The system shall record the user responsible for creating, canceling, or last modifying a reservation.
- The system shall generate printable activity reports and allow the owner to download reports and selected information for use in Excel.
- The system shall provide the owner access to business data from any supported computer or mobile device when connected to the internet.
- The system shall allow the IT officer to reset accounts and block access for users who should no longer have access.
- The system shall provide automatic password-reset functionality for customers who forget their passwords.
- The system shall receive DMV updates to rules, policies, or sample questions and notify appropriate users when updates are available.
- The system shall allow authorized staff to disable a training package from customer registration.
- The system shall allow authorized users to view previously downloaded records offline; edits to shared records shall require an online connection.

### User Interface

- Customer/student interface: browser-based pages for account access, package selection, registration, lesson scheduling, reservation changes/cancellations, online course materials, practice tests, test-progress status, and lesson information.
- Secretary interface: customer registration and data-entry forms, appointment calendar, and tools to schedule, modify, or cancel appointments for customers who call or visit.
- Owner/management interface: business records, reservation and activity reports, printable reports, downloadable information for Excel, package availability controls, student progress, and driver notes.
- IT officer interface: account administration, role and permission management, password resets, and the ability to block accounts.
- Driver/trainer interface: assigned lesson information and a way to enter comments or notes associated with a student's lesson. The transcript calls for driver notes but does not fully define this screen or permissions.
- The interface should work on computers and mobile devices and present clear forms, schedules, status indicators, and confirmations. The owner supplied sketches showing online-test progress and driver notes as important screen elements.

### Assumptions

- Users will have a supported web browser and internet connection when creating or modifying shared records.
- DriverPass will provide accurate information about employees, drivers, vehicles, packages, lesson availability, and DMV content sources.
- The 10 cars each have an associated driver, as described in the interview; staff will be able to maintain those assignments.
- A cloud provider or implementation team will be responsible for hosting, backups, and core infrastructure security.
- A payment service meeting applicable payment-card requirements will be selected during implementation; the interview does not identify a provider.
- The DMV will provide a usable method for sharing updates. The interview requests a connection and notifications but does not define a specific DMV interface or API.

### Limitations

- The interview does not specify a project budget, staffing capacity, service-level target, detailed hardware requirements, supported browser versions, or exact security settings.
- The initial release supports the three stated packages and the ability to disable a package. Adding/removing package modules is not a self-service feature in this release.
- Shared records cannot be modified offline. Offline access is limited to previously downloaded information, which may become outdated.
- The system depends on internet access, cloud-hosting availability, and a working connection or update feed from the DMV.
- The DMV integration may be limited by the data formats and access methods the DMV makes available.
- Detailed rules for payment processing, refunds, cancellation deadlines, scheduling conflicts, and account lockouts must be confirmed before development.

### Gantt Chart

The original project document includes the Gantt chart section and supporting schedule material.
