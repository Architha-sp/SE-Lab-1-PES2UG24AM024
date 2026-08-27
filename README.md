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

## How to submit

1. **Create the GitHub repository** (in your own account):
   - On GitHub, click **New repository**, name it something like `ev-charging-reservation-requirements`, keep it **Public** (unless the course asks for private + instructor added as collaborator), and initialize with a README (you can overwrite it with the one here).
2. **Add these files to the repo**, either via the GitHub web UI (**Add file → Upload files**) or from the command line:
   ```bash
   git clone https://github.com/<your-username>/ev-charging-reservation-requirements.git
   cd ev-charging-reservation-requirements
   # copy Requirements_Table.docx, UseCase_Diagram.svg, UseCase_Diagram.png,
   # UseCase_Flow_Specification.docx, and this README.md into the folder
   git add .
   git commit -m "Add requirements table, use-case diagram, and use-case flow specification"
   git push origin main
   ```
3. **Double-check rendering on GitHub:** open each file in the repo — GitHub previews `.svg` and `.png` inline, and lets you download the `.docx` files directly (GitHub doesn't render `.docx` inline, so just confirm the file uploaded correctly, e.g. by checking the file size isn't 0 KB).
4. **Submit the repository link** (e.g. `https://github.com/<your-username>/ev-charging-reservation-requirements`) through whatever portal your course uses (LMS assignment link, form, etc.). Make sure the repo is accessible to your instructor/TA — if private, add them as a collaborator under **Settings → Collaborators**.
