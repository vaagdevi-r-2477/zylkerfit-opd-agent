# Patient Journey and CRM Flow

This document describes the end-to-end patient journey inside ZylkerFit Hospitals
as implemented in Zoho CRM, from the first point of contact through to post-consultation
record creation by the OPD Agent.

---

## End-to-End Flow Overview

```
Enquiry
  └─> Convert to Registered Patient
        └─> Doctor Assigned + Appointment Booked (via Creator slot engine)
              └─> Patient Arrives → Staff Check-In (custom button)
                    └─> Consultation Record Created Automatically
                          └─> Doctor fills Prescription Notes field
                                └─> Automated Prescription Email fired to patient
                                      └─> Staff clicks "Process Prescription" button
                                            └─> OPD Agent reads notes and creates:
                                                  ├─ Lab Test Orders
                                                  ├─ Radiology Orders
                                                  ├─ Pharmacy Invoice (all meds)
                                                  └─ Follow-up Appointment
```

---

## Step 1 — Enquiry Created

A new patient enquiry enters the system. This could come from:
- Walk-in registration by front desk staff
- Web form submission
- Phone enquiry logged by staff

The enquiry is stored as a **Lead** record in Zoho CRM.

---

## Step 2 — Convert to Registered Patient

Once the patient's interest is confirmed and basic details are verified,
the Lead is converted to a **Registered Patient** (Contacts module).
A patient record is created with:
- Name, contact details
- Date of birth, gender
- Insurance or billing details (if applicable)

---

## Step 3 — Doctor Assigned + Appointment Booked

Hospital staff assigns a doctor to the patient based on their medical need.
An appointment is booked using the **Zoho Creator** appointment slot engine:
- Staff selects the doctor and preferred date
- Creator exposes the doctor's available time slots
- Staff selects a slot; it is blocked immediately for that patient
- The Appointment_slots record is created in CRM linked to the patient and doctor

> See **03_Creator_Appointment_Booking.md** for full details of the slot engine.

---

## Step 4 — Patient Check-In (Custom Button: "Check In Patient")

On the day of the appointment, when the patient arrives at the hospital:
1. Staff opens the patient's Appointment_slots record in CRM
2. Clicks the **Check In Patient** custom button
3. This button fires a Deluge function that:
   - Creates a new **Consultation** record (Deals module) linked to the patient
   - Links the doctor from the appointment to the consultation
   - Sets the consultation stage to "Consultation initiated"
   - Updates the Appointment_slots record status to "Checked In"

### Check-In Button Deluge Code

```deluge
// Button function on Appointment_slots module
// Maps to: string button.CheckInPatient(string appointmentId)

appointmentRecord = zoho.crm.getRecordById("Appointment_slots", appointmentId);

patientMap = appointmentRecord.get("Patient");
patientId = patientMap.get("id");

doctorMap = appointmentRecord.get("Doctor_name");

// Build consultation record
consultationMap = Map();
consultationMap.put("Deal_Name", "Consultation - " + appointmentRecord.get("Name"));
consultationMap.put("Stage", "Consultation initiated");
consultationMap.put("Contact_Name", patientMap);
if(doctorMap != null)
{
    consultationMap.put("Doctor_name", doctorMap);
}
consultationMap.put("Appointment", {"id": appointmentId});

// Create the Consultation (Deals) record
result = zoho.crm.createRecord("Deals", consultationMap);

// Update appointment status
apptUpdate = Map();
apptUpdate.put("Appointment_status", "Checked In");
zoho.crm.updateRecord("Appointment_slots", appointmentId, apptUpdate);

return "Consultation created: " + result.get("id").toString();
```

---

## Step 5 — Doctor Fills Prescription Notes

The consultation record is opened by the medical team:
- **Vitals** (BP, weight, height, temperature) are filled by a nurse or assistant
- The doctor accesses the record and reviews vitals and patient history
- The doctor writes clinical notes directly into the **Prescription_Notes**
  multi-line text field

This is a plain text field designed for free-flowing clinical language.
Doctors may use abbreviations, shorthand, or prose — no rigid format is required.

**Example prescription note:**

```
T2DM follow up. HbA1c above target. Increasing Metformin 500mg to twice daily.
Add Glycomet SR 500mg at night.
Labs: fasting sugar and HbA1c. USG abdomen.
Review in 4 weeks.
```

---

## Step 6 — Automated Prescription Email

Once the Prescription_Notes field is saved:
- A **CRM Workflow** fires automatically
- It sends an email to the patient using the **Prescription Email Template**
- The email includes the doctor's notes, patient vitals, and clinic details

This gives the patient a formal record of their prescription immediately
after the consultation — no manual action required from staff.

---

## Step 7 — "Process Prescription" Button

When the medical team is satisfied with all consultation details:
1. Staff (or doctor) clicks the **Process Prescription** custom button
   on the Consultation record
2. This button triggers the **Hospital OPD Agent** (Zia Agent)
3. The agent receives the Consultation record ID as input

> Note: This is currently a manual button trigger. CRM workflow automation
> with multi-line field criteria is not yet supported by Zia Agents. Once
> supported, this step will happen automatically on save.

---

## Step 8 — OPD Agent Processes Prescription

The Zia Agent reads the `Prescription_Notes` field from the Consultation record
and creates all downstream records in one automated run:

| What agent creates | CRM Module | Linked to patient via |
|---|---|---|
| Lab test orders | Patient_X_Lab_Tests | Associated_Patients lookup |
| Radiology orders | Patients_X_Radioogy | Associated_Patients lookup |
| Pharmacy invoice | Invoices | Contact_Name lookup |
| Follow-up appointment | Appointment_slots | Patient lookup |

> See **05_Zia_Agent_Implementation.md** for full agent configuration.

---

## Step 9 — Records Visible in Patient Master Record

All created records appear as related lists on the **Registered Patient**
(Contacts) record detail page:
- **Related Lab Tests** — shows all ordered lab tests with cost
- **Related Radiology Services** — shows all radiology orders with cost
- **Pharmacy Invoices** — shows all pharmacy orders
- **Related Appointments** — shows current and upcoming appointments

---

## Step 10 — Generate Bill

Staff can click the **Generate Bill** custom button on the patient record.
This Deluge function:
- Sums up costs from lab tests, radiology, pharmacy, and appointments
- Displays or stores the grand total for billing purposes

> See **04_CRM_Configuration.md** for the Generate Bill Deluge code.

---

## Step 11 — Patient Portal Access

The patient can log into the **CRM Portal** to view:
- Their upcoming appointments
- Lab test orders placed on their behalf
- Radiology orders
- Pharmacy invoice details
- Prescription history

This eliminates the need for patients to call the hospital to find out
what tests they need to take or when their next appointment is.

---

## Key Benefits

- **No manual department visits** — patients don't need to go to lab, radiology,
  pharmacy, or reception counter after the doctor consultation
- **No rigid field structure** — the agent reads natural language; no structured
  input forms required from the doctor
- **Single action** — one button click triggers all downstream bookings
- **Duplicate prevention** — the agent checks for existing records before creating
- **Patient transparency** — all records visible via portal in real time
