![alt](url)# Use Cases (LAN Party Management System)

## 1. Purpose
This page identifies the **actors**, **use cases**, and **behavioral flows** that describe how users interact with the LAN Party Management System.  
All use cases are derived from the **User Requirements (UR)** and **System Requirements (SR)** previously defined.

---

## 2. Actors
| Actor | Description |
|--------|-------------|
| **Admin** | Oversees the system, manages users and data. |
| **Organizer** | Creates tournaments, defines rules, approves teams. |
| **Referee** | Validates match results and resolves disputes. |
| **Team Leader** | Registers team and invites players. |
| **Player** | Joins team and participates in matches. |
| **Spectator** | Views live matches and results. |
| **Payment Gateway (external)** | Handles external payments. |

---

## 3. Use Case List
| ID | Use Case Name | Primary Actor | Linked UR |
|----|----------------|----------------|------------|
| **UC-01** | Create Tournament | Organizer | UR-01 |
| **UC-02** | Approve Team Registration | Organizer | UR-02 |
| **UC-03** | Manage Match Schedules | Organizer | UR-03 |
| **UC-04** | Register Team | Team Leader | UR-04 |
| **UC-05** | Invite Players | Team Leader | UR-05 |
| **UC-06** | Join Team | Player | UR-07 |
| **UC-07** | Record Match Result | Referee | UR-10 |
| **UC-08** | View Live Results | Spectator | UR-12 |
| **UC-09** | View Tournament Brackets | Spectator | UR-13 |

---

## 4. Common Actions
| Common Action | Type | Description |
|----------------|-------|-------------|
| **Authenticate User** | include | Required before accessing most use cases. |
| **Validate Inputs** | include | Applied to all form submissions (registration, match results). |
| **Send Notification** | include | Triggered when team approvals or results are updated. |
| **Process Payment** | include | Used only by external participants. |
| **Handle Error / Retry** | extend | Used when server or connection fails. |

---

## 5. Use Case Descriptions

### UC-01 – Create Tournament
**Primary Actor:** Organizer  
**Preconditions:** Organizer is logged in.  
**Trigger:** Organizer selects "New Tournament".  
**Main Flow:**
1. Organizer enters tournament name, rules, and game type.  
2. System validates inputs.  
3. System saves configuration (SR-01.2).  
4. Confirmation summary is displayed (SR-01.3).  
**Alternatives:**  
- **A1:** Missing information → System prompts to complete fields.  
- **A2:** Database error → Retry or cancel.

---

### UC-02 – Approve Team Registration
**Primary Actor:** Organizer  
**Preconditions:** Teams submitted registration requests.  
**Main Flow:**
1. Organizer opens “Pending Teams” page.  
2. System displays all pending requests.  
3. Organizer approves or rejects a team (SR-02.2).  
4. System sends notification to team leader (SR-02.3).  
**Alternative:** Network error → request status “pending confirmation”.

---

### UC-07 – Record Match Result
**Primary Actor:** Referee  
**Main Flow:**
1. Referee opens assigned match.  
2. Inputs result and uploads proof if needed.  
3. System validates and stores the result.  
4. System updates the live ranking (linked to UR-10).  
**Alternative:**  
- **A1:** Dispute raised → Notifies Organizer for resolution.  
- **A2:** Connection lost → Save locally, auto-sync later.

---

### UC-08 – View Live Results
**Primary Actor:** Spectator  
**Main Flow:**
1. Spectator opens “Live Results” page.  
2. System retrieves current match data.  
3. Scores update every few seconds.  
**Alternative:**  
- **A1:** Data unavailable → System shows “results delayed”.  
- **A2:** Tournament finished → Redirect to “Final Standings”.

---

## 6. Use Case Diagram
Below is the UML Use Case Diagram exported from **Visual Paradigm**:


<img width="675" height="637" alt="use-cases_v1" src="https://github.com/user-attachments/assets/cf509cfc-a324-445d-8b2b-be45ce59690f" />
png)

**Actors:** Admin, Organizer, Referee, Team Leader, Player, Spectator, Payment Gateway  
**Includes:** Authenticate User, Validate Inputs, Send Notification, Process Payment  
**Extends:** Handle Error / Retry  

---

## 7. Traceability Matrix
| User Requirement | Related Use Case(s) |
|------------------|---------------------|
| UR-01 | UC-01 |
| UR-02 | UC-02 |
| UR-03 | UC-03 |
| UR-04 | UC-04 |
| UR-05 | UC-05 |
| UR-07 | UC-06 |
| UR-10 | UC-07 |
| UR-12 | UC-08 |
| UR-13 | UC-09 |

---

### Notes
- The diagram must be drawn in **Visual Paradigm** (Desktop or Online).  
- Export it as PNG (`use-cases_v1.png`) and upload it to the Wiki.  
- Make sure the actor names and UC IDs match exactly with those in this page.
