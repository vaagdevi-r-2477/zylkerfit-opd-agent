# Zoho Creator — Appointment Slot Booking Engine

## Why Zoho Creator?

Zoho CRM's native features were evaluated and ruled out for appointment slot booking:

| Option Evaluated | Why Ruled Out |
|---|---|
| CRM Calendar | Blocks dates/times but does not expose doctor availability as bookable slots |
| CRM Services & Appointments | Designed for fixed-duration services, not for booking against a custom Doctors module |
| Zoho Bookings | Books slots against Bookings users only — cannot book against a CRM database object (Doctors module) |

**Zoho Creator** was chosen because it can:
- Maintain a doctor's schedule and available slots as a data object
- Expose only unbooked slots to the booking interface
- Block a slot the moment it is confirmed, making it unavailable for subsequent patients
- Write the resulting appointment back into Zoho CRM via API

---

## Architecture

```
CRM (Staff books appointment)
  └─> Creator App (slot engine)
        ├─ Doctors Schedule form: defines doctor's working hours and slot duration
        ├─ Slot Availability report: shows open slots for selected doctor/date
        └─ Book Appointment form: staff selects slot → Creator blocks it + creates CRM record
```

---

## Creator App Structure

### Forms

**1. Doctor_Schedule**
Defines a doctor's working availability.

| Field | Type | Purpose |
|---|---|---|
| Doctor_Name | Lookup (CRM Doctors) | Links to CRM Doctors module |
| Working_Date | Date | The date this schedule applies to |
| Start_Time | Time | Clinic start time |
| End_Time | Time | Clinic end time |
| Slot_Duration_Minutes | Integer | Duration of each appointment (e.g. 30) |

**2. Appointment_Booking**
Records a booked slot.

| Field | Type | Purpose |
|---|---|---|
| Doctor_Name | Lookup (Doctor_Schedule) | Which doctor |
| Patient_Name | Text / CRM Lookup | Which patient |
| Appointment_Date | Date | Date of appointment |
| Slot_Start_Time | Time | Start time of the slot |
| Slot_End_Time | Time | End time of the slot |
| CRM_Patient_ID | Text | Contact record ID in CRM (for linking) |
| CRM_Appointment_ID | Text | Written back after CRM record created |
| Status | Dropdown | Scheduled / Cancelled / Completed |

---

### Reports

**Available_Slots**
- Displays all generated slots for a selected doctor and date
- Filters out slots that already have an Appointment_Booking record
- Staff sees only open slots

---

### Deluge Functions in Creator

#### Generate Slots for a Doctor (On Doctor_Schedule submit)

```deluge
// Fires on Doctor_Schedule form submission
// Generates individual slot records based on start time, end time, slot duration

scheduleId = input.ID;
scheduleRecord = Doctor_Schedule[ID == scheduleId];

startTime = scheduleRecord.Start_Time;
endTime = scheduleRecord.End_Time;
slotDuration = scheduleRecord.Slot_Duration_Minutes.toLong();
workingDate = scheduleRecord.Working_Date;
doctorId = scheduleRecord.Doctor_Name.ID;

currentSlotStart = startTime;

while(currentSlotStart < endTime)
{
    currentSlotEnd = currentSlotStart.addMinutes(slotDuration);
    if(currentSlotEnd > endTime)
    {
        break;
    }

    slotMap = map();
    slotMap.put("Doctor_Name", doctorId);
    slotMap.put("Slot_Date", workingDate);
    slotMap.put("Slot_Start_Time", currentSlotStart);
    slotMap.put("Slot_End_Time", currentSlotEnd);
    slotMap.put("Status", "Available");

    insert into Available_Slots values slotMap;

    currentSlotStart = currentSlotEnd;
}
```

#### Book a Slot and Create CRM Appointment (On Appointment_Booking submit)

```deluge
// Fires on Appointment_Booking form submission
// Marks the slot as booked and creates the Appointment_slots record in CRM

bookingId = input.ID;
bookingRecord = Appointment_Booking[ID == bookingId];

slotId = bookingRecord.Selected_Slot.ID;
patientCrmId = bookingRecord.CRM_Patient_ID;
doctorCrmId = bookingRecord.Doctor_CRM_ID;
appointmentDate = bookingRecord.Appointment_Date.toString("yyyy-MM-dd");
slotStart = bookingRecord.Slot_Start_Time.toString("hh:mm a");
slotEnd = bookingRecord.Slot_End_Time.toString("hh:mm a");

// Mark slot as booked in Creator
update Available_Slots[ID == slotId] set Status = "Booked";

// Create Appointment_slots record in Zoho CRM
patientLookup = {"id": patientCrmId};
doctorLookup = {"id": doctorCrmId};

apptName = bookingRecord.Patient_Name + " - " + appointmentDate;

crmRecord = map();
crmRecord.put("Name", apptName);
crmRecord.put("Patient", patientLookup);
crmRecord.put("Doctor_name", doctorLookup);
crmRecord.put("Appointment_Date", appointmentDate);
crmRecord.put("Appointment_Time", slotStart);
crmRecord.put("Appointment_End_Time", slotEnd);
crmRecord.put("Appointment_status", "Scheduled");
crmRecord.put("Cost", 900);
crmRecord.put("Source", "Creator Booking");

crmResponse = zoho.crm.createRecord("Appointment_slots", crmRecord);
crmApptId = crmResponse.get("id").toString();

// Write CRM record ID back to Creator booking record
update Appointment_Booking[ID == bookingId] set CRM_Appointment_ID = crmApptId;
```

---

## How Staff Uses the Creator App

1. Staff opens the Creator app (linked from CRM or directly)
2. Selects the assigned doctor and desired date
3. The Available_Slots report shows open time slots for that doctor
4. Staff selects a slot and submits the Appointment_Booking form with patient details
5. The slot is immediately blocked — unavailable for any subsequent booking
6. The CRM Appointment_slots record is created and linked to the patient

---

## Notes

- Slot availability is real-time — once booked, the slot disappears from the available list
- Cancelled appointments should update the slot status back to "Available" (manual step or workflow)
- Further iteration: embed the Creator slot picker as an iframe or CRM widget directly in the patient record for seamless in-CRM booking
