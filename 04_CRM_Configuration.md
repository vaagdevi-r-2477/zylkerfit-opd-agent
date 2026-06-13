# CRM Configuration

This document covers the Zoho CRM setup for ZylkerFit Hospitals:
custom modules, linking modules, multi-select lookup fields,
custom buttons, and Deluge functions.

---

## Custom Modules

| Module API Name | Display Name | Purpose |
|---|---|---|
| Contacts | Registered Patients | Patient master records |
| Deals | Consultations | Each consultation session |
| Appointment_slots | Appointment Slots | Scheduled appointments |
| Lab_Tests | Lab Tests | Catalog of available lab tests |
| Patient_X_Lab_Tests | (linking module) | Many-to-many: Patients ↔ Lab Tests |
| Radiology_services | Radiology Services | Catalog of radiology services |
| Patients_X_Radioogy | (linking module) | Many-to-many: Patients ↔ Radiology (note: intentional typo in API name) |
| Invoices | Pharmacy Invoices | Medication orders per patient |
| Doctors | Doctors | Doctor master records |

> Module API names are verified at: CRM Setup → Developer Space → APIs → API Names

---

## Key Fields

### Consultations (Deals)
| Field API Name | Field Type | Purpose |
|---|---|---|
| Contact_Name | Lookup (Contacts) | Links consultation to patient |
| Doctor_name | Lookup (Doctors) | Treating doctor |
| Prescription_Notes | Multi-line Text | Doctor's free-text clinical notes (PRIMARY agent input) |
| BP | Text | Blood pressure reading |
| Weight_in_Kg | Decimal | Patient weight |
| Height_in_cms | Decimal | Patient height |
| Temperature | Decimal | Body temperature |

### Appointment_slots
| Field API Name | Field Type | Purpose |
|---|---|---|
| Patient | Lookup (Contacts) | Links appointment to patient |
| Doctor_name | Lookup (Doctors) | Assigned doctor |
| Appointment_Date | Date | Date of appointment |
| Appointment_Time | Text | Start time (e.g. "10:00 AM") |
| Appointment_status | Picklist | Scheduled / Checked In / Completed / Cancelled |
| Cost | Currency | Appointment fee (default: Rs. 900) |
| Source | Text | How the appointment was created (e.g. "Via Agent", "Creator Booking") |

### Patient_X_Lab_Tests (Linking Module)
| Field API Name | Field Type | Notes |
|---|---|---|
| Associated_Patients | Lookup (Contacts) | Primary patient lookup |
| Related_Lab_Tests | Lookup (Lab_Tests) | Links to catalog record |
| Patient_For_CF_needs_only | Lookup (Contacts) | **Uppercase F** — required for billing automation to fire |
| Lab_test_cost | Currency | Auto-populated by CRM automation from catalog |

### Patients_X_Radioogy (Linking Module)
| Field API Name | Field Type | Notes |
|---|---|---|
| Associated_Patients | Lookup (Contacts) | Primary patient lookup |
| Related_Radiology_Services | Lookup (Radiology_services) | Links to catalog record |
| Patient_for_CF_needs_only | Lookup (Contacts) | **Lowercase f** — required for billing automation |
| Radiology_service_cost | Currency | Auto-populated by CRM automation from catalog |

> IMPORTANT: The field name case differs between the two modules:
> - Lab module: `Patient_For_CF_needs_only` (uppercase F)
> - Radiology module: `Patient_for_CF_needs_only` (lowercase f)

---

## Multi-Select Lookup (MxN) Fields

The relationships between patients and their lab/radiology records are
implemented as **Multi-Select Lookup** fields, which create linking modules
automatically in Zoho CRM.

### Setup Steps (per module)
1. CRM Setup → Modules and Fields → Contacts
2. Add a new field → type: **Multi-Select Lookup**
3. Select the target module (Lab_Tests or Radiology_services)
4. CRM auto-creates the linking module (Patient_X_Lab_Tests / Patients_X_Radioogy)
5. Add a custom Lookup field (`Patient_For_CF_needs_only`) to the linking module
   — this is required because Multi-Select Lookup auto-generated fields are not
   searchable via the CRM search API
6. Add `Patient_For_CF_needs_only` to the **List View** of the linking module
   (required for CRM automation to read it)

---

## CRM Automations (Workflows)

### 1. Sync Lab Cost (Patient_X_Lab_Tests)
- **Trigger:** Record created in Patient_X_Lab_Tests
- **Action:** Deluge function reads Cost from the linked Lab_Tests catalog record
  and writes it to Lab_test_cost on the linking record
- **Purpose:** Ensures billing is always based on current catalog pricing

### 2. Sync Radiology Cost (Patients_X_Radioogy)
- **Trigger:** Record created in Patients_X_Radioogy
- **Action:** Same pattern — copies Cost from Radiology_services to the linking record

### 3. Prescription Email (Consultations/Deals)
- **Trigger:** Prescription_Notes field updated on Consultation record
- **Action:** Sends email to patient using Prescription Email Template
- **Template:** Includes doctor's notes, vitals summary, clinic contact details

---

## Custom Buttons

### Button 1: "Check In Patient" (on Appointment_slots)
- **Location:** Appointment_slots record detail view
- **Fires:** Deluge function to create Consultation record (see Patient Journey doc)

### Button 2: "Process Prescription" (on Consultations/Deals)
- **Location:** Consultations (Deals) record detail view
- **Fires:** Zia Agent — Hospital OPD Agent
- **How to configure:**
  1. CRM Setup → Modules and Fields → Deals → Links and Buttons
  2. New Button → type: Invoke Zia Agent
  3. Select: ZylkerFit Prescription Agent
  4. Pass parameter: Record ID (Consultation ID)

### Button 3: "Generate Bill" (on Contacts / Registered Patients)
- **Location:** Contacts record detail view
- **Fires:** Deluge function to compute total cost

#### Generate Bill Deluge Code

```deluge
// Button function on Contacts module
// Sums up all costs from lab tests, radiology, pharmacy, and appointments
// Maps to: string button.GenerateBill(string contactId)

totalCost = 0.0;
summaryLines = list();

// --- Lab Tests ---
labRecords = zoho.crm.searchRecords("Patient_X_Lab_Tests",
    "(Patient_For_CF_needs_only:equals:" + contactId + ")");
labTotal = 0.0;
if(labRecords != null && labRecords.size() > 0)
{
    for each rec in labRecords
    {
        cost = rec.get("Lab_test_cost");
        if(cost != null) { labTotal = labTotal + cost.toDecimal(); }
    }
}
summaryLines.add("Lab Tests: Rs. " + labTotal.toString());
totalCost = totalCost + labTotal;

// --- Radiology ---
radRecords = zoho.crm.searchRecords("Patients_X_Radioogy",
    "(Patient_for_CF_needs_only:equals:" + contactId + ")");
radTotal = 0.0;
if(radRecords != null && radRecords.size() > 0)
{
    for each rec in radRecords
    {
        cost = rec.get("Radiology_service_cost");
        if(cost != null) { radTotal = radTotal + cost.toDecimal(); }
    }
}
summaryLines.add("Radiology: Rs. " + radTotal.toString());
totalCost = totalCost + radTotal;

// --- Pharmacy ---
pharmRecords = zoho.crm.searchRecords("Invoices",
    "(Contact_Name:equals:" + contactId + ")");
pharmTotal = 0.0;
if(pharmRecords != null && pharmRecords.size() > 0)
{
    for each rec in pharmRecords
    {
        subtotal = rec.get("Sub_Total");
        if(subtotal != null) { pharmTotal = pharmTotal + subtotal.toDecimal(); }
    }
}
summaryLines.add("Pharmacy: Rs. " + pharmTotal.toString());
totalCost = totalCost + pharmTotal;

// --- Appointments ---
apptRecords = zoho.crm.searchRecords("Appointment_slots",
    "(Patient:equals:" + contactId + ")");
apptTotal = 0.0;
if(apptRecords != null && apptRecords.size() > 0)
{
    for each rec in apptRecords
    {
        cost = rec.get("Cost");
        if(cost != null) { apptTotal = apptTotal + cost.toDecimal(); }
    }
}
summaryLines.add("Appointments: Rs. " + apptTotal.toString());
totalCost = totalCost + apptTotal;

// Build summary message
summary = "=== ZylkerFit Bill Summary ===\n";
for each line in summaryLines
{
    summary = summary + line + "\n";
}
summary = summary + "---\nGrand Total: Rs. " + totalCost.toString();

return summary;
```

---

## Patient Portal Configuration

The CRM Portal is configured so that each patient can log in and view:
- Their own Contacts record
- Related Appointment_slots (upcoming and past)
- Related Patient_X_Lab_Tests records
- Related Patients_X_Radioogy records
- Related Pharmacy Invoices

### Portal Setup Steps
1. CRM Setup → Portals → Configure
2. Portal Type: Customer Portal
3. Enable modules: Contacts, Appointment_slots, Patient_X_Lab_Tests,
   Patients_X_Radioogy, Invoices
4. Set field-level permissions: read-only for all patient-facing fields
5. Invite patient via email — they receive a portal login link

---

## Prescription Email Template

The email template (`ZylkerFit_Email_Template.html`) is used by the CRM workflow
to send the prescription to the patient immediately after the doctor saves notes.

**Template variables used:**
- `${Deals.Contact_Name}` — patient name
- `${Deals.Prescription_Notes}` — the full prescription text
- `${Deals.Doctor_name}` — treating doctor
- `${Deals.BP}`, `${Deals.Weight_in_Kg}`, etc. — vitals

The HTML template file is included in the `Reference_Files/` folder.
