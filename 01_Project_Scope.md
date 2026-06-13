# Hospital OPD Agent — Project Scope

**Project Name:** Hospital OPD Agent  
**Industry:** Healthcare  
**Platform:** Zoho CRM + Zia Agents + Zoho Creator  
**CRM Account:** ZylkerFit Hospitals  

---

## Purpose

The Hospital OPD Agent reads a doctor's free-text prescription notes and automatically creates lab test orders, radiology orders, pharmacy invoices, and follow-up appointments in Zoho CRM — so patients don't need to visit each department manually after their consultation.

---

## The Larger Picture

Hospitals are operationally fragmented — a single consultation triggers manual follow-ups across pharmacy, lab, radiology, and scheduling, with patients carrying context between departments and staff re-entering the same data repeatedly. This implementation uses the doctor's prescription as a single source of truth: the agent reads clinical notes in natural language and automatically creates all downstream records in one shot, shifting post-consultation care from reactive and patient-driven to proactive and system-driven. At scale, this pattern — LLM reads clinical language, structured records are created automatically — can extend to discharge summaries, referral letters, and treatment protocols, making every clinical document a trigger for coordinated action across the hospital.

---

## Type of AI

This is not conversational AI. It is a **tool-calling agent** — a form of **agentic AI with tool use**, also classified as a **task automation agent** or **action agent**.

The agent receives a single input (a consultation ID), autonomously calls 10+ API tools in a defined sequence, makes decisions (duplicate checks, name matching, date parsing), and completes the full workflow without asking the user anything mid-run. The key differentiator from RPA (Robotic Process Automation) is that this agent handles unstructured natural language input (free-text prescription notes) and applies reasoning to extract structured actions — it is not a rigid rule-based script.

---

After a patient consultation, the patient is typically required to visit multiple
hospital departments manually — pharmacy, laboratory, radiology, and reception —
to collect medicines, book diagnostic tests, scans, and follow-up appointments.

This becomes particularly burdensome in:
- **Chronic disease management** (diabetes, hypertension, cardiac conditions)
  where periodic tests and medication refills are routine
- **Oncology** where multi-cycle treatment plans involve repeated lab work,
  imaging, and follow-up reviews at fixed intervals
- **Obstetrics** where each trimester involves a specific and predictable set of
  tests, supplements, and scans

In each of these cases, patients run between departments, repeatedly providing
the same context. Missed follow-ups lead to gaps in health monitoring. The
friction is significant and avoidable.

---

## Key Insight

The doctor's prescription (or clinical notes) already contains all the
information needed to trigger the downstream actions:
- Which medications to dispense
- Which lab tests to order
- Which scans/radiology investigations to book
- When the next review appointment should be

If this prescription can be read programmatically, the hospital system can
pre-book all of these on the patient's behalf — eliminating the need for the
patient to visit each department individually.

---

## Solution: Hospital OPD Agent

The Hospital OPD Agent is a **Zia Agent** deployed inside Zoho CRM that:

1. Reads the doctor's free-text prescription notes from the Consultation record
2. Parses clinical language to identify specific action items:
   - Medications prescribed
   - Lab tests ordered
   - Radiology investigations ordered
   - Follow-up appointment date and time
3. Creates corresponding CRM records automatically:
   - Pharmacy invoice (linked to patient)
   - Lab test orders (linked to patient)
   - Radiology orders (linked to patient)
   - Follow-up appointment slot (linked to patient and doctor)
4. All records appear in the patient's master record for review by hospital staff
5. A **Generate Bill** button computes the total cost for all orders
6. All records are visible to the patient via their **CRM portal login**

---

## What This Replaces

Without the OPD Agent, hospital staff would need to:
- Create multiple structured CRM fields to capture each next action separately
- Write and maintain several workflow rules and automation functions
- Manually enter lab orders, radiology orders, and pharmacy items per consultation

The OPD Agent reads the doctor's natural language notes **contextually** and
derives actions for each patient individually — no rigid field structure required.

---

## Technology Stack

| Component | Technology Used |
|---|---|
| Patient and clinical data management | Zoho CRM (custom modules) |
| Prescription parsing and record creation | Zia Agents (OpenAPI tools + LLM) |
| Appointment slot booking engine | Zoho Creator (custom app) |
| Patient portal | Zoho CRM Portal |
| Automated prescription email | CRM Workflow + Email Template |

---

## Known Limitations and Future Scope

### 1. Agent Trigger — Manual Button (Current)
The agent is triggered by a custom CRM button called **Process Prescription**
on the Consultation record. This is because Zoho CRM workflows currently do not
support multi-line text fields as trigger criteria. Once Zia Agents automation
supports multi-line field updates as triggers, the button can be replaced with
a fully automatic workflow trigger.

### 2. Vision / Image Reading (Future)
The original intent was for the agent to read a prescription PDF or an image
of a handwritten prescription uploaded to the patient record. Testing revealed
that Zia Agents does not currently support vision (image interpretation) — the
response was binary/garbled when an image attachment was passed. Once vision
capabilities are available in Zia Agents, the prescription source can be
extended to include: image uploads, PDF attachments, and voice-to-text notes.

### 3. Appointment Slot Engine — Zoho Creator (Current)
Zoho CRM's native calendar and Services/Appointments module does not expose
doctor-wise availability or support slot booking against a CRM custom module
(Doctors). Zoho Bookings was evaluated but ruled out because Bookings books
slots against Bookings users, not against CRM database objects. The appointment
slot booking engine is therefore built in **Zoho Creator**, which exposes a
doctor's available slots and blocks them upon booking. Blocked slots are
unavailable to subsequent patients. Further UX improvements (front-end slot
picker embedded in CRM) are planned for future iterations.
