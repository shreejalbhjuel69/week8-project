# Document Title: Functional Requirements Specification
# Document ID: DOC-01-FR
# Version: 1.0
# Project: Hostel Room Allocation & Maintenance Portal (HRAMP)
# Author: Nishant Chaudary
# Stakeholder: Hostel Administration & Students
# Reviewed By: Shreejal Bhjuel
# Approved By: Instructor
# Created On: 2025-04-12
# Last Updated: 2025-04-12
# Status: Approved
# Change Description: Initial draft of functional requirements

| ID | Requirement | Priority | Sprint | Status |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | The system shall allow students, wardens, maintenance staff, and administrators to register, authenticate, and access role-appropriate views (`US-01`). | High | `SP-1` | Implemented |
| **FR-02** | The system shall display hostel rooms by block, floor, and room type along with total capacity, current occupancy, and availability status (`Available`, `Full`, `Under Maintenance`) (`US-02`). | High | `SP-1` | Implemented |
| **FR-03** | The system shall enable eligible students to submit a room allocation request with room preferences and prevent duplicate active requests for the same term (`US-03`). | High | `SP-1` | Implemented |
| **FR-04** | The system shall allow wardens to review pending room allocation requests, verify bed capacity, and approve or reject requests with recorded decisions (`US-04`). | High | `SP-1` | Implemented |
| **FR-05** | The system shall allow students to submit maintenance tickets specifying room number, issue category (e.g., plumbing, electrical, furniture), urgency, and description (`US-05`). | High | `SP-2` | Implemented |
| **FR-06** | The system shall allow wardens to assign a priority level and maintenance technician to submitted maintenance tickets (`US-06`). | High | `SP-2` | Implemented |
| **FR-07** | The system shall allow assigned maintenance staff to update ticket status (`Assigned`, `In Progress`, `Resolved`) and add resolution notes (`US-07`). | Medium | `SP-2` | Implemented |
| **FR-08** | The system shall allow students to view real-time status updates and history for their submitted maintenance tickets (`US-08`). | Medium | `SP-2` | Implemented |
| **FR-09** | The system shall allow students to submit room transfer or swap requests for review (`US-09`). | Low | Backlog (`V-1.1`) | Planned |
| **FR-10** | The system shall generate summary reports showing room occupancy rates and maintenance ticket counts by status and category (`US-10`). | Medium | `SP-2` | Implemented |
| **FR-11** | The system shall allow administrators to add/update room records and manage user roles and account statuses (`US-11`). | Medium | `SP-1` | Implemented |
| **FR-12** | The system shall allow wardens to publish hostel notices and display them to residents on the portal (`US-12`). | Low | `SP-2` | Implemented |
