### Interview 2 Summary: Questions & Answers

#### 1. Stakeholders, Roles & System Access
*   **Core User Groups:** Tenants, building managers (BMs), service providers, and **concierges** (who act as a fourth active stakeholder group by monitoring work on-site).
*   **Operations Manager:** Needs privileged access and a reporting view into the system, but will not interact with day-to-day maintenance operations.
*   **Property Owners:** Not applicable—all units are rentals with no individual property owner approvals required.
*   **Data Segregation & Security:**
    *   Tenants must authenticate to log requests (name, unit number, date, nature of issue) and track their own tickets from start to close.
    *   Tenants must **not** see billing details, service provider specifics, or maintenance requests belonging to other tenants/buildings.
    *   The system must be secure overall, though no strict external regulatory/privacy constraints were identified.

---

#### 2. Current Workflow, Reporting & Monitoring
*   **Common Issues:** Maintenance issues fall into four categories: **plumbing, electrical, mechanical, and hardware** (e.g., leaks, non-working or overheating outlets, flickering lights). Everything else is structural/building-level.
*   **Legacy Processes & Accessibility:**
    *   The current pen-and-paper logbook is universally disliked by both concierges and tenants and does not need to be retained.
    *   **Must-Keep Requirement:** Direct phone/in-person reporting to the building manager must remain available to support accessibility, language barriers, and writing barriers (requiring **third-party ticket submission** capability by staff).
    *   *Open Question / Discrepancy:* Bianca’s (concierge) direct line and hours are posted in the elevator alongside an emergency line, whereas earlier notes indicated phone reporting goes to the building manager. Clarify whether phone/third-party intake will be handled by concierges, building managers, or both across all buildings.
*   **Service Providers & Urgency:**
    *   The company relies on ~20 trusted service providers, each tied to a specific trade/problem family.
    *   Concierges are authorized to determine urgency. After-hours and weekend SLAs are already in place for urgent issues, and concierges have direct access to BM cellphones for decisions outside their training.
    *   **No Vendor Delay:** Service providers respond promptly; the bottleneck is internal/tenant communication, not vendor dispatch.
*   **On-Site Monitoring:**
    *   Concierges monitor smaller projects: checking vendors in, granting unit access when tenants are unavailable, verifying work periodically, and ensuring vendors check out upon completion.
    *   Even when a building manager initiates a job, the vendor still checks in/out with the concierge, who then notifies the BM of completion.

---

#### 3. Core Pain Points, Platform & Success Criteria
*   **Highest Priority:** **Eliminating tenant frustration ("pissed off tenants")** by giving them a self-serve feedback and status-update channel so they no longer have to constantly harass the concierge for updates.
*   **Root Problem:** Purely a **communication and tracking gap** (who requested what, where it is recorded, and how it is followed up)—not vendor acquisition.
*   **Nice-to-Have Reporting:** Organizing inbound/outbound maintenance calls and billing records for BMs and concierges would be helpful, though secondary to core ticket tracking and status updates.
*   **Platform & Device Requirements:** Must support **both desktop/laptop browsers and mobile devices** across all user portals.
*   **Success Metrics:**
    *   **Primary:** Improved customer satisfaction, measured via a post-launch tenant survey 1–2 months after system stabilization.
    *   **Secondary:** A measurable reduction in inbound complaint calls.

---

### Follow-Up Questions to Clarify from Interview 2
1. **Phone & Third-Party Intake Routing:** Since elevator signage lists the concierge's phone number while direct reporting to the building manager must remain available, should both concierges and building managers be able to log tickets on behalf of tenants?
2. **Concierge Coverage Across Buildings:** Does every building have a dedicated concierge like Bianca with posted hours, or do some buildings rely solely on the building manager for daytime intake and vendor check-ins?