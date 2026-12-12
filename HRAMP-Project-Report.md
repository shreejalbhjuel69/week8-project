# Hostel Room Allocation & Maintenance Portal (HRAMP)

## 1. Introduction

The Hostel Room Allocation & Maintenance Portal (HRAMP) is a web-based application designed to automate and streamline room assignments, occupancy tracking, and facility maintenance operations within a university hostel. Currently, hostel administration at [University Name] relies on manual paper registers, spreadsheets, and walk-in or verbal complaints to handle bed allocations and repair requests, which often results in duplicate or misplaced records, delayed repairs, and limited status visibility for students. This project aims to design and simulate the development of HRAMP using the Agile Scrum methodology, focusing on iterative delivery, structured version control, and quality assurance.

The scope of this project covers requirements engineering, UML design models, comprehensive test cases, a deployment and maintenance plan, and a complete project management plan executed across two sprints using Trello and GitHub.

## 2. Project Scope and Objectives

### 2.1 Project Scope
* Role-based user registration and authentication (students, hostel wardens, maintenance staff, and administrators)
* Real-time hostel room and bed availability browsing by block, floor, and room type
* Online room allocation request submission, warden review, approval or rejection, and room transfer requests
* Maintenance ticket submission with issue categorization, priority assignment, technician routing, and status tracking
* Automated email and portal notifications for room approval decisions, maintenance updates, and hostel notices
* Administrative report generation for room occupancy and maintenance statistics
* Scheduled database backup and recovery

### 2.2 Project Objectives
1. Gather, analyze, and document traceable functional (`FR-`) and non-functional (`NFR-`) requirements.
2. Design four UML diagrams with version control.
3. Create a product backlog with 10+ user stories and complete Sprint 1 and Sprint 2.
4. Design 15+ test cases covering four testing levels.
5. Demonstrate effective use of Agile tools (Trello and GitHub).

## 3. Team Roles and Responsibilities

| Student Name | Primary Responsibilities |
| :--- | :--- |
| **Nishant Chaudary** | Authored functional requirements, designed UML class and sequence diagrams, defined room allocation and maintenance workflow logic, and reviewed pull requests |
| **Pratyush Dhungana** | Managed the Trello board across sprints, built the Agile-aligned Gantt chart, maintained the Version Control Document, and coordinated sprint ceremonies |
| **Shreejal Bhjuel** | Authored non-functional requirements, designed UML use case and activity diagrams, designed test cases across testing levels, and authored the deployment and maintenance plan |

## 4. Agile Process Used (Scrum Framework)

Our team adopted the Scrum framework to plan, execute, and review the Hostel Room Allocation & Maintenance Portal (HRAMP) across two two-week sprints (`SP-1` and `SP-2`).

| Sprint | Sprint Goal | User Stories | Story Points |
| :--- | :--- | :--- | :--- |
| **Sprint 1 (`SP-1`)** | **Core Foundation:** Role-based authentication, room/bed availability search, room allocation requests, and warden approval/rejection workflow | `US-01`, `US-02`, `US-03`, `US-04`, `US-11` | 24 |
| **Sprint 2 (`SP-2`)** | **Extended Features:** Maintenance ticket submission, priority & staff assignment, live ticket status tracking, occupancy reports, and hostel notices | `US-05`, `US-06`, `US-07`, `US-08`, `US-10`, `US-12` | 23 |

Daily stand-ups, sprint reviews, and sprint retrospectives were simulated and documented for both sprints. All project artifacts were version-controlled on GitHub, with team members (`shreejalbhjuel69`, `pratyush4848`, and `nishant`) working on dedicated branches and submitting pull requests for peer review before merging into `main`.

## 5. Project Management (Trello)

### 5.1 Product Backlog
See `project-management/product-backlog.md` and insert Trello product backlog screenshot.

### 5.2 Sprint Planning
* **Resources:** Nishant Chaudary (`nishant`), Pratyush Dhungana (`pratyush4848`), Shreejal Bhjuel (`shreejalbhjuel69`).
* **Sprint Capacity:** Two-week sprints with conservative point allocation (~24 pts in `SP-1` and ~23 pts in `SP-2`).
* **Leave / Holidays:** None scheduled during simulated sprint dates (update as needed).

### 5.2 Sprint 1 Execution
See `project-management/sprint1-tasks.md` and insert Sprint 1 Trello screenshot.

### 5.3 Sprint 2 Execution
See `project-management/sprint2-tasks.md` and insert Sprint 2 Trello screenshot.

### 5.4 Sprint Ceremonies (Sample)
**Sprint 1 Stand-up — April 17, 2025**  
**Sprint:** `SP-1`  
**Attendees:** Nishant Chaudary, Pratyush Dhungana, Shreejal Bhjuel

### 5.5 Sprint Review & Retrospective
| Sprint | What Went Well | What Didn't | Action Items |
| :--- | :--- | :--- | :--- |
| **SP-1** | Completed core allocation stories (`US-01` to `US-03`) on schedule; clear Trello board tracking | Warden approval logic (`US-04`) took longer to map edge cases; minor branch/PR coordination hiccups | Break complex stories into smaller tasks earlier in `SP-2`; pull latest `main` before creating branches |
| **SP-2** | Smoother task estimation and stand-up updates; clear traceability across IDs | Coordinating ticket status updates and report fields across roles took extra review cycles | Document standardized status codes and report fields before final packaging |

## 6. Gantt Chart (Agile-Aligned)

| Phase | Duration | Key Deliverables |
| :--- | :--- | :--- |
| **Pre-Sprint** | April 08 – April 13, 2025 (6 Days) | Topic approval, requirements gathering, stakeholder analysis, Trello backlog setup, GitHub repo setup |
| **Sprint 1 (`SP-1`)** | April 14 – April 25, 2025 (10 Working Days) | Auth, room availability, allocation requests, warden approval, admin room/role setup, ceremonies |
| **Sprint 2 (`SP-2`)** | April 28 – May 09, 2025 (10 Working Days) | Maintenance requests, priority/staff assignment, status updates/tracking, reports, notices, ceremonies |
| **Post-Sprint** | May 12 – May 16, 2025 (5 Days) | Multi-level testing execution, deployment & maintenance plan, final report packaging |

## 7. Documentation and Design (GitHub)
* **Repository:** `CSE220-hramp-[teamname]`
* **Branches:** `main`, `nishant_chaudary`, `pratyush_dhungana`, `shreejal_bhjuel`
* **Evidence:** Insert screenshots of GitHub commit history and merged Pull Requests.

## 8. Version Control Documentation
See `project-management/version-control-document.md`.

## 9. Requirements Summary
See `requirements/V-1.0/functional-requirements.md` and `requirements/V-1.0/non-functional-requirements.md`.

## 10. UML Diagrams (Summary)
Complete diagrams and `.drawio` / `.png` files are stored in `/design/` on GitHub (`D-UC-01`, `D-UC-02`, `D-CL-01`, `D-SQ-01`, `D-SQ-02`, `D-ACT-01`, `D-ACT-02`).

## 11. Testing
See `testing/V-1.0/test-cases.md` and `testing/V-1.0/test-matrix.md`.

## 12. Deployment & Maintenance Plan (Summary)
Staged release across pre-release verification, staging validation, production cutover, and rollback/monitoring, supported by daily backups (`MNT-01`), weekly log/bug triage (`MNT-02`, `MNT-03`), per-term rollovers (`MNT-04`), and monthly performance reviews (`MNT-05`).

## 13. Reflections
Iterative Scrum sprints, unique ID tracking, and versioned documentation improved clarity, traceability, and team coordination across `SP-1` and `SP-2`.
