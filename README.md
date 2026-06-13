# ZylkerFit Hospital OPD Agent — README

## What Is This?

The Hospital OPD Agent reads a doctor's free-text prescription notes and automatically creates lab test orders, radiology orders, pharmacy invoices, and follow-up appointments in Zoho CRM — so patients don't need to visit each department manually after their consultation.

Hospitals are operationally fragmented — a single consultation triggers manual follow-ups across pharmacy, lab, radiology, and scheduling, with patients carrying context between departments and staff re-entering the same data repeatedly. This implementation uses the doctor's prescription as a single source of truth: the agent reads clinical notes in natural language and automatically creates all downstream records in one shot, shifting post-consultation care from reactive and patient-driven to proactive and system-driven.

This is a **tool-calling agent** (agentic AI with tool use) — not conversational AI. It receives a consultation ID, autonomously calls 10+ CRM API tools, and completes the full workflow without any human input mid-run.

---

## How to Add a New Patient and Run the Full Flow

### Step 1 — Create the Patient Record
1. Go to **Zoho CRM → Registered Patients (Contacts)**
2. Click **New** → fill in:
   - First Name, Last Name
   - Email, Phone
   - Date of Birth, Gender
3. Save the record
4. Note the **Contact ID** from the URL (you'll need it for testing)

---

### Step 2 — Book an Appointment
1. Open the patient's Contact record
2. Use the **Zoho Creator** appointment booking app to select a doctor and available slot
3. The Creator app blocks the slot and creates an **Appointment_slots** record in CRM
   linked to the patient and doctor
4. The appointment appears in the **Related Appointments** list on the patient record

> If booking directly in CRM for testing: go to **Appointment Slots** module →
> New → fill in Patient (lookup), Doctor, Appointment_Date, Appointment_Time,
> Appointment_status = "Scheduled", Cost = 900

---

### Step 3 — Check In the Patient (on appointment day)
1. Open the **Appointment_slots** record for the patient's appointment
2. Click the **Check In Patient** custom button
3. This automatically creates a **Consultation** record (Deals module) linked to:
   - The patient
   - The doctor
4. The Appointment status changes to "Checked In"

> For testing: you can also create a Consultation record manually in the Deals module
> and link it to the patient via Contact_Name lookup

---

### Step 4 — Fill in Vitals and Prescription Notes
1. Open the **Consultation** record (Deals module)
2. The medical team fills in vitals: BP, Weight, Height, Temperature
3. The **doctor** fills in the **Prescription_Notes** field — free-flowing plain text,
   no special format required

**Example:**
```
T2DM patient. Starting Metformin 500mg twice daily after food, 30 days.
Labs: HbA1c, FBS. Abdominal Ultrasound.
Follow up on 7 July 2026 at 10am.
```

4. Save the record
5. A **prescription email** is automatically sent to the patient with the notes

---

### Step 5 — Process the Prescription (trigger the OPD Agent)
1. On the Consultation record, click the **Process Prescription** button
2. The Zia Agent chat panel opens
3. Type: `Process prescription for consultation {consultationId}`
   - Replace `{consultationId}` with the actual Deals record ID
   - Example: `Process prescription for consultation 1321216000000613002`
4. The agent runs automatically and:
   - Reads `Prescription_Notes` from CRM
   - Parses medications, lab tests, radiology investigations, follow-up date
   - Creates all records in CRM
   - Returns a summary of what was created

---

### Step 6 — Review Created Records
Open the patient's **Registered Patient (Contact)** record.
The following related lists will now be populated:

| Related List | What's there |
|---|---|
| **Related Lab Tests** | One record per lab test ordered, with cost |
| **Related Radiology Services** | One record per scan/investigation ordered, with cost |
| **Pharmacy Invoices** | One invoice with all medications as line items |
| **Related Appointments** | The follow-up appointment, status: Scheduled |

---

### Step 7 — Generate the Bill
1. On the patient's Contact record, click the **Generate Bill** button
2. A summary popup shows the total cost broken down by:
   - Lab Tests
   - Radiology
   - Pharmacy
   - Appointments
   - **Grand Total**

---

### Step 8 — Patient Portal Access
The patient can log into the **CRM Portal** to view all their records:
- Upcoming appointments
- Lab test orders
- Radiology orders
- Pharmacy invoice details

Invite the patient to the portal: open their Contact record → **Send Portal Invite**.

---

## What the Agent Does and Doesn't Do

| The agent DOES | The agent DOES NOT |
|---|---|
| Read Prescription_Notes field | Read PDF or image attachments (vision not yet supported) |
| Create lab test orders | Modify or delete existing records |
| Create radiology orders | Send emails (handled by CRM workflow separately) |
| Create ONE pharmacy invoice for all meds | Create duplicate records (checks first) |
| Book follow-up appointment | Assign a doctor to the appointment (staff does this) |
| Return a full summary | Ask follow-up questions mid-workflow |

---

## If Something Goes Wrong

| Symptom | Likely Cause | Fix |
|---|---|---|
| "Prescription_Notes field is blank" | Field is empty or not saved | Fill in and save the field before triggering the agent |
| "Not found in catalog: {testName}" | Test/service name not in CRM catalog | Add the record to Lab_Tests or Radiology_services module |
| "Product not found: {medication}" | Medication not in Products module | Add the product to Products module with Unit_Price |
| Record created but no cost | Automation didn't fire | Check CRM workflow for Patient_X_Lab_Tests / Patients_X_Radioogy |
| Duplicate records created | Ran agent twice without deleting previous records | Delete the old records and re-run |

---

## Files in This Package

```
README.md                              ← This file
01_Project_Scope.md                    ← Problem, solution, tech stack, limitations
02_Patient_Journey_and_CRM_Flow.md     ← Detailed flow with Deluge code
03_Creator_Appointment_Booking.md      ← Creator slot engine setup and Deluge
04_CRM_Configuration.md               ← Modules, fields, buttons, portal, Generate Bill
05_Zia_Agent_Implementation.md        ← Full agent config, tools, KB, instructions

YAML_Files/
  ZylkerFit_Medical_Records_Tools.yaml ← 10 CRM operation tools
  ZylkerFit_Catalog_Search_Tools.yaml  ← 3 catalog list tools

KB_Files/
  ZylkerFit_CRM_Schema.txt             ← Module/field reference for the agent
  ZylkerFit_Prescription_Examples.txt  ← 10 sample prescriptions
  ZylkerFit_Catalog_Mapping.txt        ← Abbreviation → catalog name mapping

Reference_Files/
  ZylkerFit_Agent_Setup.txt            ← Step-by-step Zia Agents setup guide
  ZylkerFit_Email_Template.html        ← Prescription email HTML template
  ZylkerFit_Zia_Agent_Skills.txt       ← Legacy Deluge skills (reference only)
```
