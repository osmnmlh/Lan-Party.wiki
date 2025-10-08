# Non-Functional Requirements

## Purpose
This page defines all **non-functional requirements (NFRs)** of the LAN Party Management System.  
They describe quality attributes, constraints, and measurable standards the system must meet.  
If any NFR gives rise to user (UR) or system (SR) requirements, they are referenced below.

---

## NFR-01 – Performance and Availability
**Description:**  
The system must load main tournament pages and schedules in less than **3 seconds** under standard network conditions.  
The system shall maintain **99.5% uptime** during tournament hours.  

**Related System Requirements:**  
- SR-03.1 (Automatic schedule generation)  
- SR-03.2 (Manual adjustments by organizer)

---

## NFR-02 – Security
**Description:**  
All communications must use HTTPS (TLS 1.2 or higher).  
Users must authenticate securely with username/password or authorized tokens.  
Sensitive data (team details, user credentials) must be stored encrypted in the database.  

**Related System Requirements:**  
- SR-01.2 (Storing tournament settings)  
- SR-02.3 (Notification system)

---

## NFR-03 – Usability
**Description:**  
First-time users should be able to complete team registration in less than **5 minutes** after reading the help section.  
The interface shall follow consistent UI design and use clear English labels.  

**Related User Requirements:**  
- UR-04 (Team leader registers a new team)  
- UR-05 (Team leader invites players)

---

## NFR-04 – Reliability and Recovery
**Description:**  
The system must back up the database every 12 hours.  
In case of failure, it must recover tournament data from the latest backup without loss of information.

**Related System Requirements:**  
- SR-01.2 (Database storage)  
- SR-03.1 (Match scheduling)

---

## NFR-05 – Legal and Data Privacy
**Description:**  
The system must comply with GDPR data protection regulations.  
Users must be able to request deletion of their data after the event.  

**Related User Requirements:**  
- UR-07 (Player joins a team)  
- UR-12 (Spectator views matches)

---

## Notes
- Non-functional requirements define *how* the system must operate, not *what* it must do.  
- Some NFRs may lead to new functional requirements (for example, security may lead to login SRs).  
- All NFRs should be measurable, testable, and verifiable.
