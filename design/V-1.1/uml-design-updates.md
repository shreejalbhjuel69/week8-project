# UML Design Updates (V-1.1) — HRAMP

* **Use Case Diagrams (`D-UC-01`, `D-UC-02`):** Separated room allocation/account workflows from maintenance, notices, and occupancy reporting workflows.
* **Class Diagram (`D-CL-01`):** Defined `User`, `Student`, `Warden`, `Room`, `AllocationRequest`, `MaintenanceTicket`, and `Notice` with inheritance and multiplicities.
* **Sequence Diagrams (`D-SQ-01`, `D-SQ-02`):** Modeled room allocation approval/capacity validation and maintenance ticket triage/status updates.
* **Activity Diagrams (`D-ACT-01`, `D-ACT-02`):** Captured decision branches for duplicate allocation requests, bed availability, and repair follow-ups.
