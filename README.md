
# Lost & Found Management System

## 1. Idea and Requirements

### 1.1 Project Description

The **Lost & Found Management System** is a desktop application designed to help organizations such as universities, companies, and institutions manage lost and found items efficiently.

The system allows users to report lost or found items, search for reported items, and submit claims to retrieve items they believe belong to them. It also provides an automated matching feature that compares lost and found reports based on item details, location, and date to suggest possible matches.

### 1.2 Problem Statement

In many organizations, lost and found items are managed manually through security offices or reception desks. This often leads to disorganized records, difficulty finding matching items, delayed communication, and challenges in verifying item ownership.

The proposed system addresses these problems by providing a centralized platform to organize reports, simplify item searching, automate matching, and manage the item recovery process.

### 1.3 Target Users

The system is designed for three main user roles:

- **Students / Employees:** Can submit lost and found reports, search for items, track their reports, and submit claims to retrieve items.
- **Security Staff:** Can register found items, manage item records, review matching suggestions, and record item handovers.
- **Administrators:** Can manage user accounts and roles, review and approve or reject claims, monitor system activities, and view dashboard statistics.

### 1.4 Functional and Non-Functional Requirements

The detailed functional and non-functional requirements of the system are documented in the project's Requirements Specification PDF.

[View Functional Requirements](/requirements/SRS_Functional_and_NonFunctional_Requirements.pdf)

---

## 2. UML Diagrams

This section presents the UML diagrams illustrating the system's structure, behavior, and interactions.

### 2.1 Use Case Diagram

The Use Case Diagram provides an overview of the system's functionality and the interactions between the system and its actors.

![Use Case Diagram](./docs/diagrams/use-case/lost_and_found_use_case%20(1)-Total%20System.drawio.png)

### 2.2 Class Diagram

The Class Diagram represents the system's main classes, their attributes, operations, and relationships.

![Class Diagram](./docs/diagrams/class/Lost-and-Found-Class-Diagram.png)

### 2.3 Activity Diagrams

The following Activity Diagrams illustrate the workflows of the four most important use cases, with one diagram for each use case.

#### 2.3.1 Activity Diagram – Found Report

![Activity Diagram 1](./docs/diagrams/activity/found_report_activity_diagram.drawio.png)

#### 2.3.2 Activity Diagram – Lost Report

![Activity Diagram 2](./docs/diagrams/activity/lost_report_activity_diagram1.drawio.png)

#### 2.3.3 Activity Diagram – Ownership Claim

![Activity Diagram 3](./docs/diagrams/activity/ownership_claim_activity_diagram.drawio.png)

#### 2.3.4 Activity Diagram – Handover

![Activity Diagram 4](./docs/diagrams/activity/handover_activity_digram.png)

### 2.4 Sequence Diagrams

The following Sequence Diagrams illustrate two important interactions between the system's components.

#### 2.4.1 Sequence Diagram - Submit Lost Item Report

![Sequence Diagram 1](./docs/diagrams/sequence/Submit%20Lost%20Item%20Report.jpeg)

#### 2.4.2 Sequence Diagram - Manage User Accounts

![Sequence Diagram 2](./docs/diagrams/sequence/Manage%20User%20Accounts.jpeg)
