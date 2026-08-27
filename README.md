# EV Charging Station Reservation System — Requirements Engineering Deliverables

Electric vehicle drivers require a navigation and reservation portal to locate compatible charging sockets (CCS, CHAdeMO, Type 2), reserve guaranteed time slots, and calculate dynamic power rates.

**Target Stakeholders / Actors:** EV Driver, Station Operator (Payment Gateway as a supporting external actor).

## Contents of this repo

| File | Deliverable |
|---|---|
| `Requirements_Table.docx` | Complete Requirements Table — FR-001 to FR-005, NFR-001 & NFR-002, each with ID, Type, Description, Priority, Acceptance Criteria, and Rationale. |
| `UseCase_Diagram.svg` / `UseCase_Diagram.png` | UML Use-Case Diagram — all actors and primary use cases, including at least one `<<include>>` and one `<<extend>>` relationship. |
| `UseCase_Flow_Specification.docx` | 1-page Use-Case Flow Specification for the core use case **Reserve Charging Slot** (UC-02), with Preconditions, Postconditions, Main Success Scenario, and one Alternate Flow. |

## Diagram summary

- **Actors:** EV Driver (primary), Station Operator (primary), Payment Gateway (external secondary actor).
- **`<<include>>` relationships:**
  - *Reserve Charging Slot* includes *Authenticate User*
  - *Reserve Charging Slot* includes *Match Vehicle Connector Type*
  - *Reserve Charging Slot* includes *Calculate Dynamic Power Rate*
  - *Make Payment* includes *Authenticate User*
- **`<<extend>>` relationship:**
  - *Apply No-Show Penalty* extends *Reserve Charging Slot* (triggered only when the driver fails to plug in within the 10-minute grace period — see NFR-001).
