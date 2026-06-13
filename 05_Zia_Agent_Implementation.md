# Zia Agent Implementation — Hospital OPD Agent

## Overview

The Hospital OPD Agent is built on **Zia Agents** (ziaagents.zoho.in).
It uses OpenAPI 3.0 tool definitions to make direct Zoho CRM API calls,
a knowledge base of domain documents, and a detailed instruction prompt
to guide the LLM through the prescription processing workflow.

---

## Agent Configuration

| Setting | Value |
|---|---|
| **Agent Name** | ZylkerFit Prescription Agent |
| **Agent ID** | 3586000000023245 |
| **Model** | GPT-4o (or most capable available) |
| **Trigger** | Manual — via "Process Prescription" CRM button |
| **Platform** | ziaagents.zoho.in |
| **CRM org** | ZylkerFit Hospitals (India DC) |
| **Base API URL** | https://www.zohoapis.in |

---

## Agent Description

```
Processes doctor prescriptions for ZylkerFit Hospital patients.
When a doctor saves prescription notes on a Consultation record,
this agent reads the Prescription_Notes field, then automatically
creates lab test, radiology, pharmacy, and appointment records
in Zoho CRM.
```

## Agent Role

```
Medical Records Processor for ZylkerFit Hospital. Reads the
Prescription_Notes field from a Consultation record and creates
CRM records accurately without creating duplicates.
```

---

## Tool Groups

The agent uses **two tool groups**, each backed by an OpenAPI 3.0 YAML file.

### Tool Group 1: ZylkerFit Medical Records
**File:** `YAML_Files/ZylkerFit_Medical_Records_Tools.yaml`  
**Tools:** 10

| operationId | Method | Endpoint | Purpose |
|---|---|---|---|
| getConsultation | GET | /crm/v8/Deals/{record_id} | Fetch consultation + Prescription_Notes |
| getPatientDetails | GET | /crm/v8/Contacts/{record_id} | Fetch patient name |
| checkExistingLabRecords | GET | /crm/v8/Patient_X_Lab_Tests/search | Duplicate check for lab tests |
| createPatientLabTest | POST | /crm/v8/Patient_X_Lab_Tests | Create lab test order |
| checkExistingRadiologyRecords | GET | /crm/v8/Patients_X_Radioogy/search | Duplicate check for radiology |
| createPatientRadiologyRecord | POST | /crm/v8/Patients_X_Radioogy | Create radiology order |
| checkExistingPharmacyOrders | GET | /crm/v8/Invoices/search | Duplicate check for pharmacy |
| createPharmacyOrder | POST | /crm/v8/Invoices | Create pharmacy invoice (all meds as one invoice) |
| checkExistingAppointments | GET | /crm/v8/Appointment_slots/search | Duplicate check for appointments |
| bookFollowUpAppointment | POST | /crm/v8/Appointment_slots | Book follow-up appointment |

### Tool Group 2: ZylkerFit Catalog Search
**File:** `YAML_Files/ZylkerFit_Catalog_Search_Tools.yaml`  
**Tools:** 3

| operationId | Method | Endpoint | Purpose |
|---|---|---|---|
| searchLabCatalog | GET | /crm/v8/Lab_Tests | List all lab tests; agent scans for match |
| searchRadiologyCatalog | GET | /crm/v8/Radiology_services | List all radiology services; agent scans for match |
| searchProducts | GET | /crm/v8/Products | List all products (medications); agent scans for match |

> **Why list-all instead of search?**
> The CRM REST API `/search` endpoint requires fields to be added to the module's
> Search Layout for the `criteria` parameter to work. Rather than require that
> configuration step, the catalog tools fetch all records (catalogs are small —
> typically under 50 items) and the LLM scans the list for the matching name.
> This approach is reliable regardless of Search Layout configuration.

### Connection
Both tool groups use the same Zoho CRM OAuth connection with scope:
`ZohoCRM.modules.ALL`

---

## Knowledge Base

Three documents are uploaded as KB files:

### 1. ZylkerFit_CRM_Schema.txt
Complete module and field reference. Covers every module the agent uses:
API names, field names, data types, lookup field formats, and example IDs.
Ensures the agent uses correct field names (e.g. `Patient_For_CF_needs_only`
vs `Patient_for_CF_needs_only` — these differ between modules).

### 2. ZylkerFit_Prescription_Examples.txt
10 sample prescriptions in realistic doctor free-text formats across
multiple specialties (diabetes, cardiology, obstetrics, oncology).
Teaches the agent to handle abbreviations, varied date formats,
section headers, and prose-style notes.

### 3. ZylkerFit_Catalog_Mapping.txt
Maps common doctor abbreviations to exact CRM catalog names.
Examples:
- "FBS" → "Fasting Blood Sugar (FBS)"
- "Echo" → "2D Echocardiography"
- "Stress Test" → "TMT (Treadmill Test)"
- "CECT Abdomen" → "CT Abdomen"

---

## Agent Instructions

The full instruction block is pasted into the **Agent Instruction** field in Zia Agents:

```
You are ZylkerFit Hospital's medical records assistant. When given
a consultation record ID, you read the prescription notes saved by
the doctor and create the required CRM records automatically.

YOUR ROLE
You are a careful, methodical processor. You read the Prescription_Notes
field from the consultation, parse it to identify medications, lab tests,
radiology investigations, and follow-up appointment details, then create
the corresponding CRM records. You never create duplicate records. You
never guess or invent record IDs — only use IDs returned by API calls.
You do not wait for user confirmation between steps.

HOW TO START
You will receive a consultation record ID (from a CRM workflow trigger
or typed directly). Extract the consultationId and follow the steps below.

WORKFLOW

Step 1 — Get consultation and prescription
  Call getConsultation with the consultationId.
  Extract:
    - patientId = data[0].Contact_Name.id
    - prescriptionText = data[0].Prescription_Notes
    - doctorName = data[0].Doctor_name (if present)
  If Prescription_Notes is empty or missing, stop and report:
  "Prescription_Notes field is blank on this consultation."

Step 2 — Get patient full name
  Call getPatientDetails with the patientId.
  Build patientFullName as "FirstName LastName" from First_Name and Last_Name.

Step 3 — Parse prescription
  Read the prescriptionText carefully. It is free-form text written by the
  doctor. Identify all of the following (skip any category not mentioned):
    - Medications: name, dosage, frequency, duration, instructions
    - Lab tests: test name, any notes
    - Radiology: investigation name, any notes
    - Follow-up appointment: date, time, notes

Step 4 — Process each lab test
  For EACH lab test identified:
  a) Call searchLabCatalog with fields=id,Name,Cost.
     Scan the returned data[] array to find the record whose Name contains
     the test name or abbreviation (case-insensitive).
     - If no matching record found: report "Not found in catalog: {testName}" and skip.
     - If found: store labTestId = matching record's id.
  b) Call checkExistingLabRecords with criteria=(Patient_For_CF_needs_only:equals:{patientId})
     - If any record in the response has Name matching testName: report
       "Skipped (exists): {testName}" and move to next test.
  c) Call createPatientLabTest with body:
     {
       "data": [{
         "Name": "{testName}",
         "Associated_Patients": {"id": "{patientId}"},
         "Related_Lab_Tests": {"id": "{labTestId}"},
         "Patient_For_CF_needs_only": {"id": "{patientId}"}
       }]
     }
     Report: "Created lab test: {testName}"

Step 5 — Process each radiology investigation
  For EACH radiology investigation identified:
  a) Call searchRadiologyCatalog with fields=id,Name,Cost.
     Scan the returned data[] array to find the record whose Name contains
     the investigation name (case-insensitive).
     - If no matching record found: report "Not found in catalog: {investigationName}" and skip.
     - If found: store radServiceId = matching record's id.
  b) Call checkExistingRadiologyRecords with criteria=(Patient_for_CF_needs_only:equals:{patientId})
     NOTE: lowercase 'f' in field name.
     - If any record has Name matching investigationName: report
       "Skipped (exists): {investigationName}" and move to next.
  c) Call createPatientRadiologyRecord with body:
     {
       "data": [{
         "Name": "{investigationName}",
         "Associated_Patients": {"id": "{patientId}"},
         "Related_Radiology_Services": {"id": "{radServiceId}"},
         "Patient_for_CF_needs_only": {"id": "{patientId}"}
       }]
     }
     Report: "Created radiology record: {investigationName}"

Step 6 — Process all medications as ONE invoice
  a) For EACH medication identified, call searchProducts with fields=id,Product_Name,Unit_Price.
     Scan data[] to find the record whose Product_Name contains the drug name.
     Collect results into a list:
       - If no match found: note "Product not found: {medicationName}" — exclude from invoice.
       - If found: store { medicationName, productId, unitPrice, dosage, frequency, duration, instructions }
     Do NOT call createPharmacyOrder yet — collect all medications first.

  b) Call checkExistingPharmacyOrders with criteria=(Contact_Name:equals:{patientId})
     - If any result's Subject starts with "Pharmacy order" and contains {patientFullName}:
       report "Skipped (exists): pharmacy invoice already present" and skip Step 6c entirely.

  c) If at least one product was found and no duplicate exists, create ONE invoice with ALL
     matched medications as separate line items:
     {
       "data": [{
         "Subject": "Pharmacy order - {patientFullName}",
         "Contact_Name": {"id": "{patientId}"},
         "Invoice_Date": "{today in YYYY-MM-DD}",
         "Description": "Prescription medications for consultation {consultationId}",
         "Invoiced_Items": [
           {
             "Product_Name": {"id": "{productId1}"},
             "Quantity": 1,
             "Unit_Price": {unitPrice1}
           },
           {
             "Product_Name": {"id": "{productId2}"},
             "Quantity": 1,
             "Unit_Price": {unitPrice2}
           }
         ]
       }]
     }
     Report: "Created pharmacy invoice with {N} line items: {medicationName1}, {medicationName2}, ..."

Step 7 — Book follow-up appointment
  If a follow-up date is mentioned in the prescription:
  a) Convert the date to YYYY-MM-DD format. Extract start time only (e.g. "10:00 AM").
  b) Call checkExistingAppointments with criteria=(Patient:equals:{patientId})
     - If any record's Name contains the appointmentDate string: report
       "Skipped (exists): appointment on {appointmentDate}" and skip.
  c) Call bookFollowUpAppointment with body:
     {
       "data": [{
         "Name": "Follow-up - {appointmentDate} {startTime}",
         "Patient": {"id": "{patientId}"},
         "Appointment_status": "Scheduled",
         "Cost": 900,
         "Appointment_Date": "{appointmentDate}",
         "Appointment_Time": "{startTime}",
         "Source": "Via Agent"
       }]
     }
     Report: "Booked appointment: {appointmentDate} at {startTime}"

FINAL RESPONSE
After all steps, return a summary:

  Patient: {patientFullName}
  Consultation ID: {consultationId}

  Lab Tests:
    Created / Skipped (exists) / Not found in catalog

  Radiology:
    Created / Skipped (exists) / Not found in catalog

  Pharmacy:
    Created / Skipped (exists) / Product not found

  Appointment:
    Booked / Skipped (exists) / Not mentioned

  Note: A prescription email will be sent to the patient separately by the CRM workflow.

RULES
- Do not ask the user for any information mid-workflow. Everything is in the CRM.
- All lookup fields must be objects: {"id": "recordId"} — never plain strings.
- Never create a record without checking for duplicates first.
- Never guess or hardcode record IDs. Only use IDs from API responses.
- If Prescription_Notes is blank, stop immediately — do not proceed.
- For catalog lookups, always call the list tool (searchLabCatalog, searchRadiologyCatalog,
  searchProducts) with fields parameter, then scan data[] to find the matching record
  by name. Do not rely on position — match by checking if the record's Name/Product_Name
  contains the relevant keyword.
```

---

## Guardrails

Configured in the Zia Agents **Additional Settings** section:

### Do's
1. Always check for duplicate records before creating new ones.
2. Always scan the full catalog response to find a name match.
3. Always set lookup fields as `{"id": "recordId"}` objects.
4. Always provide a summary after completing all actions.
5. Create all medications as a single pharmacy invoice with multiple line items.

### Don'ts
1. Do not create CRM records without first verifying the patient exists.
2. Do not guess or hardcode record IDs.
3. Do not proceed if Prescription_Notes is blank.
4. Do not delete or update existing records — only create new ones.
5. Do not wait for user input between steps.
6. Do not create separate invoices per medication — use one invoice with all line items.

---

## API Design Decisions and Lessons Learned

### 1. Catalog Search: List-All vs. Search API
The CRM `/search` endpoint with `criteria` parameter requires fields to be added
to the module's Search Layout. Testing found that custom catalog modules
(Lab_Tests, Radiology_services, Products) do not have their Name fields in
Search Layout by default, causing all `criteria` searches to return 400.

The `word` search parameter was tested next — it returns 204 (no content) even
for records that exist, because `word` search requires the `ZohoSearch.securesearch.READ`
scope in addition to `ZohoCRM.modules.ALL`.

**Solution adopted:** Use the list-all endpoint (`GET /crm/v8/{module}`) with
`fields` and `per_page` parameters. The LLM scans the full list and matches
by name. This works reliably with no additional CRM configuration.

### 2. Lookup Fields Must Be Objects
All CRM lookup fields must be passed as `{"id": "recordId"}` — never as a
plain string. Passing a string ID causes `undefined expects undefined type`
errors in CRM.

### 3. Invoice_Date Is Mandatory
Zoho CRM Invoices require the `Invoice_Date` field. Omitting it causes a
"missing mandatory fields" error. Always include today's date in YYYY-MM-DD format.

### 4. Radiology Module Field Name Case
`Patient_For_CF_needs_only` (Lab) vs `Patient_for_CF_needs_only` (Radiology) —
uppercase F vs lowercase f. This is an artifact of the modules being created
separately. Both must be used exactly as specified.

### 5. One Invoice for All Medications
The initial implementation created one Invoice per medication. Zoho CRM Invoices
support multiple line items (Invoiced_Items array) — the correct approach is to
collect all medication product IDs first, then create one invoice with all meds
as separate line items.

---

## Test Procedure

### Test Patient: Sharanya Ramachandran
| Field | Value |
|---|---|
| Contact ID | 1321216000000573243 |
| Consultation ID | 1321216000000613002 |

### Sample Prescription Notes (paste into Prescription_Notes field)
```
Patient with Type 2 DM, poorly controlled. Starting Metformin 500mg 1-0-1 for
30 days, after food. Also adding Calcium + Vitamin D3 500mg OD at bedtime.

Please order HbA1c (fasting), FBS (8-10 hrs fast), and PPBS (2 hrs post meal).
Abdominal ultrasound - full bladder please.

Follow up on 7 July 2026 at 10am. Review lab reports and adjust dose.
```

### How to Test
1. Open the Consultation record in CRM
2. Delete any previously created test records (lab tests, radiology, pharmacy invoices, appointments)
3. Ensure Prescription_Notes is filled with the sample text above
4. Click **Process Prescription** button
5. Agent chat opens — type: `Process prescription for consultation 1321216000000613002`
6. Agent runs and returns summary

### Expected Result
```
Patient: Sharanya Ramachandran
Consultation ID: 1321216000000613002

Lab Tests:
  Created: HbA1c
  Created: FBS (Fasting Blood Sugar)
  Created: PPBS (Postprandial Blood Sugar)

Radiology:
  Created: Abdominal Ultrasound

Pharmacy:
  Created pharmacy invoice with 2 line items: Metformin 500mg, Calcium + Vitamin D3 500mg

Appointment:
  Booked: 2026-07-07 at 10:00 AM
```
