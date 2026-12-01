# Intelladent: one application, separate clinic records

I built [Intelladent](https://intelladent.com/) around workflows I knew as a dentist: a patient books, visits the clinic, and may need a prescription or a follow-up. Putting those steps in one app made it important to decide who could see or act on each record.

## Separate clinic scope from staff permissions

A staff role answers **what someone can do**. Clinic scope answers **where they can do it**. A receptionist may be allowed to manage appointments in their clinic, but those scheduling permissions should not carry over to another clinic. Within the same clinic, a role can be tailored to scheduling without granting clinical or billing access. Patients have a separate portal for things like requesting a visit and viewing their prescriptions. They do not need staff access.

## Walk through it with fictional clinics

| Scenario | Expected behavior |
| --- | --- |
| A receptionist with scheduling access works on a Cedar Dental appointment. | The scheduling action is available in the clinic where that access was granted. |
| The same receptionist opens a clinical record in Cedar Dental without clinical permissions. | The clinical action is unavailable, even within the right clinic. |
| The same receptionist tries to manage an appointment at Harbor Dental without access there. | The clinic boundary still applies, even though the receptionist can manage appointments at Cedar. |
| A Cedar patient requests an appointment through the portal. | They can use the patient workflow without gaining staff permissions. |

The useful test is to change one variable at a time: keep the clinic fixed and vary the role, then keep the role fixed and vary the clinic. That makes it easier to tell which boundary is doing the work. Configurable roles are more flexible than hard-coding a single staff role, but they also make that distinction more important to test.

This is an illustrative walkthrough with fictional clinics, not a production audit. No patient records are shown.

[Product features and patient portal](https://intelladent.com/en/features) · [Portfolio overview](https://ibrahimhafez1.github.io/#intelladent)
