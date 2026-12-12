# Test Cases Specification (V-1.0) — HRAMP

| Test Case ID | Linked Ticket / Req | Testing Level | Type | Scenario / Input | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-T-101-01** | `T-101` (`FR-01`) | Unit | Positive | Valid student credentials submitted on login | User authenticated and redirected to student dashboard | Pass |
| **TC-T-101-02** | `T-101` (`FR-01`) | System | Negative | Blank password or invalid email format submitted | Login rejected with clear validation error; access denied | Pass |
| **TC-T-103-01** | `T-103` (`FR-03`) | Integration | Positive | Eligible student submits first allocation request for an open room | Request saved as `Pending` and linked to student and room records | Pass |
| **TC-T-103-02** | `T-103` (`FR-03`) | Unit | Negative | Student with an active/pending request submits a second request for same term | Duplicate request blocked with warning message | Pass |
| **TC-T-104-01** | `T-104` (`FR-04`) | Integration | Positive | Warden approves pending request when room has a free bed | Request marked `Approved`, `occupiedBeds` increments by 1 | Pass |
| **TC-T-104-02** | `T-104` (`FR-04`) | System | Negative | Warden attempts to approve request for a full room (`occupiedBeds == capacity`) | Approval blocked with bed-capacity alert; occupancy unchanged | Pass (after fix) |
| **TC-T-201-01** | `T-201` (`FR-05`) | Unit | Positive | Student submits maintenance ticket with valid room ID, category, and description | Ticket created with unique ID and initial status | Pass |
| **TC-T-201-02** | `T-201` (`FR-05`) | System | Negative | Student submits maintenance ticket with empty description | Submission blocked; required-field prompt displayed | Pass |
| **TC-T-203-01** | `T-203` (`FR-07`) | Integration | Positive | Assigned staff updates ticket from `Assigned` to `In Progress` and then `Resolved` | Ticket status and resolution notes update across staff and student views | Pass |
| **TC-T-205-01** | `T-205` (`FR-10`) | UAT | Positive | Warden opens occupancy & maintenance summary report | Report displays accurate room counts and ticket breakdowns by status | Pass |
