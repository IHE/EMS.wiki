EMS providers are healthcare providers. EMS agencies that transport and bill for their services are [Covered Entities](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-160/subpart-A/section-160.103#p-160.103(Covered%20entity)) per the [Healthcare Insurance Portability and Accountability Act of 1996 (HIPAA)](https://www.govinfo.gov/content/pkg/PLAW-104publ191/html/PLAW-104publ191.htm). They have [National Provider Identifiers (NPIs)](https://npiregistry.cms.hhs.gov/). Their software vendors are [Business Associates](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-160/subpart-A/section-160.103#p-160.103(Business%20associate:)).

- [ ] Open issue: Describe the regulatory status of EMS agencies that do not transport and do not bill for their services.

# Permitted Exchange Purposes

EMS providers and hospitals are permitted to share [protected healthcare information (PHI)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-160/subpart-A/section-160.103#p-160.103(Protected%20health%20information)) with each other to carry out [treatment, payment, or health care operations](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.506). Examples include:

* **Treatment:** An EMS provider receives patient medical history information to inform the care decisions it makes for its patient. A hospital provider receives a patient care report from an EMS provider to inform the care decisions it makes for the patient delivered to the hospital by EMS.
* **Payment:** An EMS provider receives patient insurance information from another healthcare provider so it can bill for its services.
* **Health Care Operations:** An EMS provider receives information about the outcome of a patient it treated and transported to a hospital so it can conduct quality improvement activities.

EMS providers that bill for their services provide a [notice of privacy practices for protected health information](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.520) to their patients. However, HIPAA does not require patient consent to share PHI for [treatment, payment, or healthcare operations](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.506). HIPAA also permits sharing data without requiring patient consent for [public health, health oversight, research, and other purposes](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.512).

A key barrier in EMS interoperability is that current regulations and existing networks require participants to respond to treatment queries, but responses to health care operations queries are optional. EMS can reliably obtain patient history information during a patient encounter, because the purpose of use is treatment, and other participants must respond if they have data; but EMS is not guaranteed access to hospital outcome data after an encounter, because the purpose of use is health care operations, and other participants are not required to respond, even though the information being requested by EMS exists.

# Information Blocking

The [21st Century Cures Act](https://www.govinfo.gov/content/pkg/PLAW-114publ255/html/PLAW-114publ255.htm) prohibits "information blocking," which is defined as practices that are "likely to interfere with, prevent, or materially discourage access, exchange, or use of electronic health information." Information blocking includes:

* "Practices that restrict authorized access, exchange, or use under applicable State or Federal law of such information for treatment and other permitted purposes under such applicable law, including transitions between certified health information technologies"
* "Implementing health information technology in nonstandard ways that are likely to substantially increase the complexity or burden of accessing, exchanging, or using electronic health information"
* "Implementing health information technology in ways that are likely to restrict the access, exchange, or use of electronic health information with respect to exporting complete information sets or in transitioning between health information technology systems; or lead to fraud, waste, or abuse, or impede innovations and advancements in health information access, exchange, and use, including care delivery enabled by health information technology."

If an EMS provider requests electronic health information about its patient via a health information network, and holders of the information do not provide it, the EMS provider may claim that information blocking has occurred.

Health information technology vendors cannot charge unreasonable or discriminatory fees for implementing health information exchange ([45 CFR 171.302](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-D/part-171/subpart-C/section-171.302)).

# Substance User Disorder Information

Federal regulation [42 CFR Part 2](https://www.ecfr.gov/current/title-42/part-2) restricts the disclosure of patient records _by federally-assisted substance use disorder diagnosis, treatment, or referral programs_ without patient consent. The regulation is "intended to ensure that a patient receiving treatment for a substance use disorder in a part 2 program is not made more vulnerable by reason of the availability of their record than an individual with a substance use disorder who does not seek treatment" ([42 CFR 2.2(b)(2)](https://www.ecfr.gov/current/title-42/part-2#p-2.2(b)(2))). The regulation is primarily intended to restrict disclosures that would expose a patient seeking help for substance use disorder to criminal or civil liability, but it also restricts disclosures for treatment, payment, and health care operations without patient consent.

The regulation includes an exception that allows such programs to disclose records for "medical emergencies" without patient consent if consent cannot be obtained and they notify the patient of the disclosure immediately afterward ([42 CFR 2.51](https://www.ecfr.gov/current/title-42/section-2.51)).

The overall effect of the regulation on EMS interoperability is that,

* A federally-assisted substance use disorder diagnosis, treatment, or referral program may disclose patient records to EMS during a medical emergency for the purpose of EMS treatment without patient consent.
* EMS cannot obtain patient outcomes from a federally-assisted substance use disorder diagnosis, treatment, or referral program to which it transferred a patient unless the program has obtained the patient's consent.
* The regulation does not affect the disclosure of substance use disorder information about a patient by healthcare providers that are not federally-assisted substance use disorder diagnosis, treatment, or referral programs.

# Resources

* [HIPAA Home](https://www.hhs.gov/hipaa), at the U.S. Department of Health & Human Services
* [An Imaginary Barrier: How HIPAA Promotes Bidirectional Patient Data Exchange With Emergency Medical Services](https://www.pwwemslaw.com/sites/default/files/private_files/White%20Paper%20for%20University%20of%20Utah%20%28002%29.pdf), by Page, Wolfberg & Wirth (PWW)
* [NEMSMA Position Statement and White Paper: Process and Outcomes Data
Sharing Between EMS and Receiving Hospitals](https://doi.org/10.1080/10903127.2020.1792017), in _Prehospital Emergency Care_
* [Information Blocking](https://www.healthit.gov/topic/information-blocking), at the Office of the National Coordinator for Health Information Technology (ONC)