# Solution Context & Requirements Brief (SCRB) — Synthesized Categories

**Client Organization:** Pacific Residential Management  
**Interviewee:** Sia Samimi, Operations Manager  
**Sources:** Interview 1 & Interview 2 Summaries  

---

## 1. Organizational & Business Context
* **Company Profile & Governance:** Sole proprietorship with a single owner and a flat, vertical hierarchy: **Owner → Operations Manager → Building Managers → Concierges & Head Office Staff**.
* **Portfolio & Geography:** 8 residential rental-only buildings (no individual unit owners) spread across **Edmonton**, with a maximum distance of **25 km** between any two properties.
* **Staffing & Vendors:**
  * **Operations Manager (1):** Right hand to the owner; sits in the same office adjacent to the owner and building managers; directly oversees ~40 building/concierge staff (with ~42 additional staff handling A/P and A/R).
  * **Building Managers (4):** Each manages 2 buildings, working **9:00 AM – 5:00 PM** with no routine fallback.
  * **Full-Time Concierges:** Work **8:00 AM – 6:00 PM** (extended hours on weekends), conducting building rounds rather than remaining continuously at the front desk.
  * **Custodians (2+):** Maintain and clean common areas.
  * **External Service Providers (~20):** No in-house tradespeople; all repairs (plumbing, electrical, mechanical, hardware) are contracted out to ~20 trusted external companies, each dedicated to a specific trade/problem family.

---

## 2. Problem Statement & Root Causes
* **Core Problem:** A severe **communication and ticket-tracking breakdown** between tenants, concierges, building managers, and service providers—not a delay in vendor dispatch or availability.
* **Current Pain Points:**
  * Information flows piecemeal upward/inward from tenants toward staff with **no outward feedback loop**, leaving tenants unaware of request status, repair timelines, or next steps.
  * Physical pen-and-paper logbooks at front desks and a building manager's personal Excel spreadsheet result in **lost records, duplicate tickets, siloed data**, and **zero disaster recovery** if a notebook is misplaced.
  * Building managers refuse email requests and rarely return tenant calls, causing frustrated ("pissed off") tenants to repeatedly harass concierges for updates and directly contributing to declining revenue.
* **Highest Business Priority:** Eliminating tenant frustration by providing a self-serve status-tracking and update channel so tenants receive timely visibility without having to chase concierges.

---

## 3. Stakeholders & User Personas
* **Tenants:** Authenticate into the system to submit maintenance requests (name, unit number, date, issue description) and track the status of their own tickets from submission to closure.
* **Concierges:** Act as on-site operational coordinators—triaging requests, determining urgency, dispatching vendors for jobs under $500, logging third-party requests on behalf of tenants, checking vendors in/out, granting unit access when tenants are unavailable, verifying work progress, and notifying building managers upon job completion.
* **Building Managers (BMs):** Oversee 2 buildings each, approve and dispatch maintenance requests between **$500 and $34,999**, handle escalated decisions outside concierge training, take direct phone/in-person requests, and follow up with tenants.
* **Service Providers (~20 External Vendors):** Receive dispatched work orders, check in and out with the on-site concierge (even for BM-initiated jobs), and execute repairs within contracted SLAs.
* **Operations Manager (OM):** Approves major expenditures (**$35,000+**) and requires privileged access with a high-level reporting/oversight view, without participating in day-to-day ticket handling.
* **Property Owners (Out of Scope / Not Applicable):** All units are company-managed rentals; no individual property owner approvals exist.

---

## 4. Current Operational Workflows & Business Rules
* **Maintenance Categories:** Routine unit/building repairs fall into four primary trades: **plumbing, electrical, mechanical, and hardware** (e.g., leaks, faulty/overheating outlets, flickering lights).
* **Spend & Approval Thresholds:**
  * **Under $500:** Triaged and dispatched directly by the **Concierge** using the approved vendor list.
  * **$500 to under $35,000:** Escalated to the **Building Manager** for approval and dispatch.
  * **$35,000+:** Escalated to the **Operations Manager** for decision-making.
* **Urgency & After-Hours Escalation:**
  * Concierges are authorized to assess urgency during operating hours and have direct access to BM cellphones for out-of-scope decisions.
  * Contracted **1-800 emergency call service** and after-hours/weekend vendor SLAs handle urgent off-hours issues.
* **Target Service Level Agreement (SLA):** Building managers should respond to all maintenance requests within **24 hours**, contacting the reporting tenant with a clear plan of action.

---

## 5. Functional Requirements (Preliminary)
* **Tenant Self-Service Portal:** Authenticated submission of new maintenance tickets (name, unit, date, nature of issue) and real-time status tracking from start to close.
* **Third-Party / Proxy Ticket Intake:** Ability for building managers and concierges to log tickets on behalf of tenants who report issues via phone or in person.
* **Role-Based Triage, Escalation & Dispatch:** Automated routing and approval workflows aligned with spend thresholds (<$500 Concierge, $500–<$35k BM, $35k+ OM) and trade-specific vendor lists.
* **On-Site Vendor Check-In / Check-Out & Progress Tracking:** Workflow allowing concierges to log vendor arrival, unit access, periodic progress verification, and completion sign-off, automatically alerting the responsible BM.
* **Automated Tenant Notifications & Feedback Loop:** Outbound status updates and timeline notifications sent to tenants as tickets progress, reducing inbound complaint calls.
* **Management Reporting & Analytics:** Privileged reporting dashboard for the Operations Manager (and optional call/billing logs for BMs and concierges).

---

## 6. Non-Functional Requirements, Constraints & Scope Boundaries
* **Security & Data Segregation:**
  * Tenants must only view their own tickets and status updates.
  * Tenants must be strictly restricted from viewing **billing details, vendor specifics, or tickets from other units/buildings**.
  * Centralized, backed-up digital storage to replace unrecoverable physical notebooks and local spreadsheets.
* **Platform & Accessibility:**
  * **Multi-Device Support:** All user portals must work seamlessly on both **desktop/laptop browsers and mobile devices**.
  * **Non-Digital Accessibility:** Direct phone and in-person reporting to staff must remain supported to accommodate accessibility, language, and literacy/writing barriers.
* **Scope Boundaries:**
  * **In Scope:** Maintenance request intake, triage/approval routing, on-site vendor monitoring, status tracking, tenant communication, and management reporting across the 8 Edmonton rental buildings.
  * **Out of Scope:** Planned building-wide capital overhauls; external regulatory compliance frameworks (none required per client).
  * **Nice-to-Have (Secondary):** Logging inbound/outbound maintenance calls and organizing billing records for BMs and concierges.

---

## 7. Success Metrics & Open Assumptions/Clarifications
* **Success Criteria:**
  * **Primary:** Measurable increase in tenant satisfaction via a post-launch survey conducted **1–2 months** after system stabilization.
  * **Secondary:** Measurable reduction in inbound tenant complaint and status-inquiry phone calls.
* **Ambiguities / Items Requiring Clarification Before Finalizing Requirements:**
  1. **Phone Intake Routing:** Elevator signage posts the concierge's direct phone number and hours, whereas earlier notes specify direct phone reporting goes to building managers. Confirm whether both concierges and BMs will handle phone/proxy intake across all 8 buildings.
  2. **Concierge Coverage:** Confirm whether every one of the 8 buildings has a dedicated on-site concierge or if some rely solely on a building manager.
  3. **Portfolio & Headcount Reconciliation:** Confirm exact total unit count (8 buildings vs. earlier 1,200-unit brief reference) and the breakdown between the 40 operations staff and 42 A/P & A/R staff.