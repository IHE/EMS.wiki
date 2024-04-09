The following information is clinically or operationally important to be shared in each step of the EMS interoperability workflow.

# Patient Medical History to EMS

- [ ] To be written

# Patient Lookup

- [ ] To be written

# EMS Patient Care Report to Hospital

- [ ] To be written

# Hospital Encounter Information to EMS

This information comes from the hospital where the patient was treated after EMS care. Information may come from more than one hospital if the patient was transferred between hospitals for the same medical event.

## Identifiers

EMS uses hospital-issued identifiers to link the outcome data to the right EMS patient care report.

* Patient's Medical Record Number
* Encounter Number
  * This information may be difficult to obtain. The hospital name/identifier and date of service may help to identify the record in lieu of Encounter Number.

## Emergency Department

EMS uses information from the emergency department to understand whether EMS missed any significant symptoms and findings that were immediately identified upon arrival at the ED, and whether any procedures or medications were used in the ED that could have been performed earlier to benefit the patient.

* ED Admission Date/Time
* ED Discharge Date/Time
* ED Diagnoses
* ED Procedures:
  * Procedure Performed
  * Date/Time of Procedure
* ED Medications Administered
* ED Disposition

## Hospital (non-ED)

EMS uses post-ED information from the hospital to understand the patient's final diagnoses and course of medical care. Procedure information (including date/time) is particularly important for time-sensitive interventions such as the placement of stents or cardiac catheterization. EMS uses this information to identify how to improve recognition of medical conditions and help patients receive time-sensitive interventions more quickly.

* Hospital Admission Date/Time
* Hospital Discharge Date/Time
* Admitting Diagnoses
* Discharge Diagnoses
* Procedures:
  * Procedure Performed
  * Date/Time of Procedure
* Disposition

## Hospital (overall)

Information in this list may come from any location in the hospital (ED or otherwise). It helps EMS to understand the course of the patient's care within the hospital as well as planned post-hospital care, which helps EMS to adjust its care to ensure that appropriate care is given to future patients.

* Vital Signs
  * Might be too much information. An initial set of vital signs may be useful.
* Length of Stay
* Treatment Plan
* Patient Movement
* Date/Time of Death
* Discharge Instructions
* Prescribed Medications
* Referrals Made to Other Providers
* Risk Scores; for example:
  * Cerebral Performance Category (CPC) score after cardiac arrest
  * Diabetes risk score