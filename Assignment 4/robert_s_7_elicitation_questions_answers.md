# Client Requirements Elicitation: Robert's 7 Allocated Questions & Answers

**Client Organization:** Pacific Residential Management  
**Interviewee:** Sia Samimi, Operations Manager  
**Sources:** Interview 1 & Interview 2 Summaries  

---

### 1. What are the different roles and responsibilities of tenants, property managers, and service providers throughout the maintenance process?
* **Tenants:** Initiate maintenance requests (currently via front-desk booklets, concierges doing rounds, or phone calls to the building manager) and follow up on ticket progress. In the future system, registered tenants will authenticate to log requests (name, unit number, date, nature of issue) and track their own tickets from start to close.
* **Concierges (On-Site Operational Layer):** Act as the primary day-to-day triage and on-site monitoring link. They capture walk-in/round requests, assess urgency, triage/dispatch minor issues under $500, check service providers in and out of the building, provide unit access when tenants are unavailable, verify ongoing work periodically, and notify the Building Manager upon completion.
* **Building Managers (BMs):** Manage 2 buildings each (4 BMs across 8 buildings), working 9:00 AM – 5:00 PM. They receive escalated requests (or direct phone reports), approve mid-tier maintenance work, track known issues in personal Excel spreadsheets, and interface with tenants (with a target goal of returning calls within 24 hours).
* **Service Providers (~20 External Companies):** Execute all physical trade repairs (no full-time internal tradespeople exist). Each trusted vendor handles a specific problem family (plumbing, electrical, mechanical, hardware), responds to dispatches, checks in/out with the concierge on-site, and fulfills after-hours/weekend SLA contracts for urgent issues.

#### a. Who is responsible for approving maintenance work?
Approval authority is tiered by estimated repair cost and urgency:
* **Under $500 / Urgent Triage:** Approved and dispatched at the **Concierge's** discretion using the approved vendor list (concierges have direct access to BM cellphones for decisions outside their training/understanding).
* **$500 to under $35,000:** Escalated to and approved by the **Building Manager**.
* **$35,000+:** Escalated to and approved by the **Operations Manager**.

#### b. Who decides when a maintenance request is considered completed?
* On-site verification is handled by the **Concierge**, who periodically verifies ongoing work and ensures the service provider checks out once the job is finished.
* Even when a Building Manager initiates the work order, the service provider still checks out with the concierge, who then advises the **Building Manager** of job completion.

#### c. Are property owners involved in these decisions?
* **No.** All 8 buildings (and all units within them) are strictly rentals owned under a single sole-proprietorship structure with no individual condo/unit owners, no board of directors, and no external property owner sign-offs required before work begins.

---

### 2. When maintenance requests are delayed, where do these delays usually occur, and what factors contribute to them?
Delays do **not** stem from service provider response times; rather, they occur during **internal intake, handoffs, and outward communication**:
* **Fragmented Intake & Siloed Paper Trails:** Requests flow piecemeal upward from tenants through spoken conversations, front-desk physical booklets, concierges on rounds, or direct phone calls to BMs. Because physical notebooks stay at each building's front desk and BMs refuse email requests, tickets are frequently duplicated, misplaced, or lost with no recovery mechanism.
* **Broken Outward Communication Loop:** Information moves inward toward Building Managers, but there is no outward return path. Building Managers rarely call tenants back with timelines or action plans, leaving tenants unaware of their request status and prompting repeated complaint calls.
* *(Context from team notes on internal communication flow: BMs communicate with receptionists via email; tenants communicate with concierges, receptionists, or BMs via spoken requests, front-desk booklets, or phone calls; BMs track issues in personal Excel spreadsheets; and the Operations Manager communicates with BMs in person since their offices are adjacent.)*

#### a. Does the delay happen when assigning a service provider, scheduling the work, or completing the repair?
* **None of those physical execution stages are the bottleneck.** The Operations Manager explicitly confirmed that the company has no issue acquiring service providers and there is **no delay in service providers responding to calls**. The delay is purely a **communication and tracking breakdown** (who made the request, where it was recorded, how it is followed up, and updating the tenant).

#### b. Are there situations where a request remains unattended?
* **Yes.** Because maintenance requests are written in physical paper booklets at individual building front desks—and concierges leave the desk unattended while conducting building rounds—requests are frequently duplicated across channels or lost entirely in the paper trail. If a physical notebook or sheet goes missing, there is no backup or recovery process, leaving those requests unattended and without follow-through.

#### c. How are urgent maintenance requests handled?
* **During Daytime / Concierge Hours (8:00 AM – 6:00 PM, longer on weekends):** The concierge is authorized to determine urgency on the spot and immediately call an approved vendor (under $500 discretion) or contact the Building Manager directly via cellphone for decisions outside their training.
* **After-Hours & Weekends:** Urgent requests are routed through a contracted **1-800 emergency call service**, backed by pre-existing service-level agreements (SLAs) with trusted vendors to guarantee after-hours and weekend response.

---

### 3. Beyond tenants, property managers, and service providers, what distinct user groups or stakeholders interact with the maintenance process? How do their roles differ?
Three additional stakeholder groups interact directly or indirectly with the maintenance ecosystem:
1. **Concierges (Active On-Site Operational Role):** Unlike Building Managers who oversee two buildings from a central office (9:00 AM – 5:00 PM), concierges work on-site (8:00 AM – 6:00 PM, extended on weekends). They act as the operational bridge—triaging requests, authorizing minor repairs (<$500), managing vendor check-in/check-out and unit access, monitoring small projects, and relaying completion status to BMs.
2. **Operations Manager (Oversight, High-Value Approvals & Reporting Role):** Sits directly above the 4 Building Managers and manages the 40 building/concierge staff. Approves major repairs ($35,000+) and requires a privileged **reporting and analytics view** into the new system, though they will not interact with day-to-day ticket operations.
3. **Custodians & Head Office Administrative Staff (Support / Back-Office Roles):**
   * **Custodians (2+):** Responsible for cleaning common areas (distinct from external trade contractors).
   * **Head Office / Reception / A/P & A/R Staff:** Handle back-office accounting, billing, and receptionist email relays (noted as 42 A/P & A/R personnel in Interview 1, with billing/call tracking noted as secondary reporting data for BMs and concierges).
* *(Note: Individual **property owners** are not a stakeholder group, as all units are company-owned rentals.)*

---

### 4. Which specific types of maintenance tasks tend to cause the most communication breakdowns between tenants, managers, and contractors?
* Rather than one single repair type causing isolated friction, **all standard tenant-reported maintenance categories**—specifically **plumbing, electrical, mechanical, and hardware** issues (e.g., leaks, non-working or overheating electrical outlets, flickering lights)—suffer from communication breakdowns whenever they pass through manual intake and multi-party handoffs.
* **High-Friction Scenarios for Automation:**
  * **Multi-party handoffs:** Jobs initiated by a Building Manager (e.g., $500–$35,000) where the vendor still checks in/out with the on-site concierge, who must then manually notify the BM of completion, who in turn fails to call the tenant back.
  * **In-person / phone-reported tickets:** Requests logged while concierges are on rounds or called into BMs, where tenants have zero visibility into whether their ticket was recorded, dispatched, or completed.

---

### 5. How do property managers communicate with service providers?
* **Direct Phone Dispatch from an Approved Roster:** Building Managers (and concierges for urgent/under-$500 issues) phone trusted external vendors directly from a standing roster of ~20 specialized service providers, selecting the vendor assigned to that specific trade/problem family.
* **In-Person On-Site Check-In/Out (via Concierge):** Once a vendor arrives at a building—even if dispatched by a Building Manager—they check in with the on-site concierge to gain unit access and check out with the concierge upon completion, who then relays the status update back to the Building Manager.
* *(Note: Organizing inbound/outbound maintenance-related calls and billing records for Building Managers and concierges was identified as a secondary "nice-to-have" reporting feature.)*

---

### 6. What tools or methods does your team currently use to communicate, track, and manage maintenance requests?
The current workflow relies entirely on manual, disconnected tools:
* **Physical Pen-and-Paper Booklets:** Kept at each building's front desk to log walk-in and round-collected maintenance tasks.
* **Personal Excel Spreadsheets:** Used individually by Building Managers to track the issues known to them.
* **Phone Calls, Email & In-Person Conversations:** Direct phone lines (including concierge numbers/hours posted in elevators, BM phones, and a contracted 1-800 after-hours emergency line), internal emails between BMs and receptionists, and in-person office conversations between the Operations Manager and Building Managers.

#### a. Do different teams use the same tools?
* **No.** Tools are siloed by role and physical location: concierges rely on building-specific paper booklets at the front desk, Building Managers use individual Excel spreadsheets and phone calls (and actively refuse emails from tenants), receptionists exchange emails with BMs, and the Operations Manager relies on face-to-face communication in the head office.

#### b. Are there situations where employees need to rely on manual processes?
* **Yes—100% of the current process is manual.** There is no centralized software system, database, or automated notification loop; every log entry, vendor call, check-in, and spreadsheet update is performed manually without backup or recovery mechanisms.

#### c. What works well with your current approach that you would like to keep?
* **Direct Human / Phone Reporting for Accessibility (Third-Party Submissions):** While both tenants and concierges hate the pen-and-paper logbook and want it replaced, the company **must retain direct phone/in-person reporting** to staff (concierges/building managers) so staff can log tickets on a tenant's behalf. This preserves accessibility for tenants facing language barriers, writing barriers, or technical limitations.
* **Established Vendor Roster & Concierge Triage Authority:** Keeping the trusted ~20 trade-specific vendor relationships, after-hours SLAs, and concierge authority to triage urgent/minor issues (<$500) and manage on-site vendor check-ins.

---

### 7. Of all the challenges we have discussed, which one would you consider the highest priority for the company, and why?
* **Highest Priority:** **Eliminating tenant frustration ("pissed off tenants") by establishing a transparent, self-serve status and feedback channel** so tenants know what is happening with their maintenance requests without having to constantly harass the concierge for updates.
* **Why It Matters Most:**
  * Management directly links the current lack of tenant updates, missing repair timelines, and unreturned callbacks to **declining company revenues** and high volumes of inbound complaint calls.
  * Because external service providers already respond promptly, solving the **internal-to-tenant communication and tracking gap** (and supporting a 24-hour BM response target) directly resolves the root cause of tenant dissatisfaction and relieves operational strain on front-desk concierges.