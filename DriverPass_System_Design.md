Dalton Watson

# DriverPass System Design Document

## UML Diagrams

### UML Use Case Diagram

The use case diagram shows how each type of user interacts with DriverPass. Students can register, choose a package, schedule or change lessons, and use online learning features when included in their package. The secretary can enter student information and manage appointments. The owner can review reports, activity history, student progress, driver notes, and package availability. The IT officer manages accounts and access. Drivers add lesson notes, and DMV updates are received by the system.

### UML Activity Diagrams

The first activity diagram shows how a student schedules a two-hour driving lesson. The system checks that both a driver and one of the company's cars are available before confirming the reservation. If either is unavailable, the student chooses another time. The second activity diagram shows how a student with online-test access completes a practice test. The system scores the submitted answers and saves the score, time, and status to the student's progress.

### UML Sequence Diagram

The sequence diagram expands the lesson-scheduling process. It shows the student submitting a requested time, the website asking the reservation service to check availability, the database returning available resources, and the reservation being saved. The system then records the action in the activity log and displays a confirmation.

### UML Class Diagram

The class diagram identifies the main information groups needed by DriverPass. User and employee/student details support account access. Training packages describe the available options. Reservations connect students, drivers, vehicles, and lesson times. Lesson notes and practice-test attempts store learning progress. Activity logs track changes, and payment records hold references to transactions handled by a payment provider.

## Technical Requirements

Hardware: DriverPass staff need internet-connected computers or mobile devices with a supported web browser. Students need a computer, tablet, or smartphone and an internet connection to register, schedule lessons, and use online course materials. Drivers need a connected device to view assigned lessons and enter notes. The business does not need to maintain its own public-facing servers if the application is hosted by a cloud provider.

Software: The solution requires a responsive web application, a central database, secure account sign-in, role-based permissions, a reporting/export feature, and an online payment service. The application should support current mainstream browsers on desktop and mobile devices. Reports should be downloadable in a format compatible with Microsoft Excel. A supported integration method is needed to receive DMV rules, policy, and sample-question updates and notify appropriate users.

Tools and infrastructure: Developers will need a CASE/UML modeling tool such as Lucidchart, a development environment, source-code version control, and testing tools. The production environment should use cloud hosting, encrypted connections, managed backups, monitoring, and a secure database. A payment provider should handle card transactions so the application does not store card security codes. Shared records can be viewed offline only when previously downloaded; creating or changing reservations and other shared data requires an internet connection.

Implementation details still to be confirmed include the cloud provider, supported browser versions, service availability targets, payment provider, DMV data-sharing method, retention rules, cancellation/refund policies, and exact permission levels for each employee role.
