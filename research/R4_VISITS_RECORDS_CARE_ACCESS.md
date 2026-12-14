# R4: Doctor Visits, Records and Care Access

**Research status:** Evidence-informed product reference; not clinical advice.  
**Checked:** 14 December 2026 (India). Service hours, contact routes, eligibility and app features can change; re-check official pages before showing them in-app.  
**Audience:** A student user. No personal health information belongs in this public repository.

## Summary for Claude

Build the Care section as a **patient-controlled organiser and visit-preparation aid**, not a clinical decision system.

1. Generate a concise, editable one-page visit summary from user-entered records. Put the user's top concerns first; show medication name/strength/form and the prescribed schedule exactly as recorded, adherence gaps, side effects with onset/distress, sleep, mood/anxiety trends, important life events, and questions. Show dates and distinguish patient report from clinician-recorded diagnosis.
2. Support a short agenda/question list. Evidence reviews suggest question prompt lists can increase question-asking and information exchange, especially when clinicians endorse them and patients see them just before the visit; effects on recall, anxiety, satisfaction and visit length are inconsistent.
3. Do not reproduce GASS or PRISE questionnaires in the app without permission/licence confirmation. Offer a simple original symptom log instead. These tools are screening/communication aids, not diagnosis or proof that a medicine caused a symptom.
4. Display prescription abbreviations as **unverified source text**, never silently convert them into medication instructions. In particular, OD can be misread; 1-0-1 is commonly morning–afternoon–night notation but must be confirmed against the prescriber's intent. Ask a pharmacist/prescriber when unclear.
5. Present NIMHANS, eSanjeevani, Tele-MANAS, Kerala DMHP and DISHA as different access routes—not interchangeable services. Tele-MANAS is a 24/7 mental-health support/referral service; eSanjeevani is a general telemedicine platform with participating OPDs; DMHP is district public-sector care; DISHA is a Kerala health helpline.
6. Prefer a local encrypted PDF export and encrypted on-device storage as the default. ABHA is optional: linking/sharing depends on participating providers, a compatible registered PHR app and explicit consent. Do not build ABHA integration casually; it has formal ABDM registration, security and interoperability requirements.

**Hard boundary:** Never infer diagnosis, severity, adherence intent, adverse drug reaction, or treatment response; never recommend starting, stopping or changing treatment. The user and clinician decide what the summary means.

---

## A. Making short follow-ups count

### What the evidence says

A systematic review of question prompt lists (QPLs) identified 42 studies (50 interventions). It found evidence that an appropriate QPL—particularly one endorsed by the clinician and provided immediately before the appointment—can increase patient question-asking and may lead clinicians to provide more information. Findings were not consistent for knowledge recall, anxiety, satisfaction or consultation time; some interventions increased visit length. [Kinnersley et al., *Question Prompt Lists in health consultations: a review* (PubMed)](https://pubmed.ncbi.nlm.nih.gov/26104993/).

**Practical interpretation:** Offer a short, prioritised list the patient can edit and hand to the clinician. Do not promise that it will shorten the visit or improve clinical outcomes. Direct evidence specifically for psychiatrist-facing, patient-generated one-page summaries is less established than the broader QPL evidence; treat the template below as a sensible communication design, not a validated clinical instrument.

### What a psychiatrist can scan in one minute

Prioritise changes since the last visit, not a long diary:

- **Medication reality:** current prescribed regimen as written; what was actually taken; missed/late doses and reasons; any self-directed changes (record only, no judgement).
- **Possible side effects:** symptom, when it began, frequency, severity/distress, impact and whether it is improving/worsening. Do not label it medication-caused.
- **Sleep:** usual duration/timing, quality, major change.
- **Mood and anxiety:** simple user-rated trend (e.g. better / same / worse, or 0–10 with a consistent personal definition); include the period covered.
- **Function and context:** study/work attendance, concentration, relationships, major stressors or life events, physical illness/substance use if relevant and the user chooses to share.
- **Top questions and decisions needed:** put the most important one first.

### One-page follow-up summary template

Use a fixed date range (for example, “since last appointment: [date] to [date]”). Auto-fill only from confirmed records; let the user edit and preview before export.

| Section | Patient-facing fields |
|---|---|
| Visit | Date; treating service/team; last visit date; preferred contact; “Prepared by patient” |
| Clinician-recorded information | Diagnosis exactly as written by clinician, source document and date; do not infer or paraphrase as a new diagnosis |
| Current prescriptions | Medicine name, strength, dosage form, prescribed schedule, route, duration/refill date; prescription date and photo reference |
| What I actually took | Missed/late doses (count or dates), reason if known; any accidental extra dose; any change made by a clinician, with date |
| Side effects / physical changes | Symptom; first noticed; frequency; severity/distress (0–10); effect on daily life; trend; “cause not established” |
| Sleep | Typical hours, timing, quality; notable changes |
| Mood / anxiety / focus | Trend over stated period; brief examples; optional consistent 0–10 ratings |
| Life and functioning | Exams/work, family/social events, illness, major stressors; impact on routine |
| My top 3 questions | 1. … 2. … 3. … |
| Clinician plan (complete during/after visit) | Changes or advice exactly as clinician states; follow-up date; tests/referrals; who to contact if concern worsens |

**Design notes:** A trend graph can be optional, but show its time window and missing-data gaps. Do not turn a rating into a diagnosis or claim causation. Keep a separate field for “doctor's instructions” versus “my notes.” Make it easy to correct imported OCR; never treat OCR as a verified prescription.

### Useful question prompts

Select only the relevant few; keep the user's own wording.

1. What is the main goal of the current treatment plan, and what changes should I monitor?
2. Which symptoms or side effects are most important to report promptly?
3. Could any current difficulty be related to a medicine, sleep, another health issue, or life circumstances? What should be checked?
4. What should I do if I miss a dose, run out, or cannot obtain a medicine? Please write down the exact plan.
5. Are there monitoring tests or physical checks due, and when?
6. Is the current schedule intended to continue until the next appointment? What is the review date?
7. Can the next follow-up be by video/telephone, and what would require an in-person visit?
8. Who should I contact between visits for a non-emergency concern?
9. Can you clarify any abbreviation or unclear handwriting on this prescription?
10. Could you write the agreed plan and warning signs in plain language?

---

## B. Side-effect checklists: GASS and PRISE

### GASS — Glasgow Antipsychotic Side-Effect Scale

- GASS is a patient self-rating scale developed to detect side effects associated with second-generation (atypical) antipsychotics. The original validation study reported construct validity and test–retest reliability in a small sample. It is not a universal side-effect checklist for every psychiatric medicine. [Waddell & Taylor, 2008](https://journals.sagepub.com/doi/10.1177/0269881107087976).
- A commonly circulated version has 22 items: questions 1–20 cover the previous week; 21–22 cover the previous three months. A local NHS form includes scoring and staff instructions. [NHS Scotland GASS form](https://www.rightdecisions.scot.nhs.uk/media/2352/glasgow-antipsychotic-side-effect-scale-gass.pdf).
- **Licence:** the fact that an NHS organisation hosts a PDF does not establish an open licence. The journal article is not automatically permission to reproduce the questionnaire. A later validation paper states that supplementary material for non-open-access articles requires permission from the copyright owner. [SAGE rights/permissions notice](https://journals.sagepub.com/doi/10.1177/0269881120916122). Do not copy the full GASS items, scoring table or translated form into an app until the current copyright holder confirms permission and permitted digital use.

### PRISE — Patient-Rated Inventory of Side Effects

- PRISE is a patient-rated inventory used in psychiatric research, including the STAR*D programme. Published descriptions group symptoms across body/function systems and ask whether they are present and how tolerable/distressing they are. Versions and item counts vary; a modified PRISE is not necessarily identical to the original. [STAR*D-related description](https://pmc.ncbi.nlm.nih.gov/articles/PMC3410623/); [PRISE-M example](https://pmc.ncbi.nlm.nih.gov/articles/PMC8685450/).
- A published protocol describes a 0–2 system-level tolerability score (none / tolerable / distressing), but scoring details depend on the version. Do not assume one universal PRISE total or scoring range. [NIH-hosted protocol description](https://cdn.clinicaltrials.gov/large-docs/92/NCT03395392/Prot_001.pdf).
- **Licence:** no clear, current open licence or public permission for embedding the original PRISE form was identified in the sources checked. Treat it as copyrighted/permission-required until the rights holder or original publisher confirms otherwise. Do not use a third-party web reproduction as evidence of permission.

### Product recommendation

For a private personal app, the lowest-risk default is an **original, non-proprietary symptom log**, not a cloned scale:

- symptom in the user's own words; date first noticed; frequency; intensity/distress; daily-life impact; trend; optional notes;
- medicine(s) being taken during that period may be displayed as context, but do not infer causality;
- allow “not sure” and “prefer not to answer”;
- show a reminder: “This log helps you describe experiences to your clinician. It does not diagnose a side effect or tell you to change treatment.”

If the user later wants GASS/PRISE, link to the official/authorised form and obtain written permission for any in-app reproduction, scoring, adaptation or translation. A clinician should decide whether the scale is appropriate for the specific medicine and situation.

---

## C. Indian prescription notation: glossary and safety

The following explains common shorthand seen on prescriptions; it is **not a decoding key**. Handwriting, local practice and context vary. Government and hospital medication-safety guidance recommends avoiding ambiguous abbreviations and writing frequencies in plain language. OD can be confused with other meanings; Indian patient-safety material explicitly lists OD as “once daily” but warns about misinterpretation. [NHM medication-safety presentation](https://nhm.gov.in/New_Updates_2018/Presentation/World_Patient_Safety_Day/Medication%20Safety-%20Dr%20Sangeeta%20Sharma.pdf); [ESIC prescription SOP](https://roap.esic.gov.in/attachments/circularfile/5908ac7c71a73d8fe977f930803341ef.pdf).

| Notation | Common intended meaning | App handling |
|---|---|---|
| **1-0-1** | Commonly one dose in morning, none in afternoon, one at night (the three positions represent morning–afternoon–night) | Preserve exact text and ask the prescriber/pharmacist to confirm the intended times, dose and relation to meals. Do not assume the pattern if the prescription does not define it. |
| **OD** | Often once daily | Flag as abbreviation needing confirmation if timing is not stated. Avoid interpreting from OD alone; OD can have other meanings in clinical notation. |
| **BD / BID** | Commonly twice daily | Confirm actual timing; “twice daily” is not automatically an instruction to take exactly 12 hours apart. |
| **TDS / TID** | Commonly three times daily | Confirm times and whether meals matter. |
| **HS** | At bedtime | Confirm whether it means bedtime or another locally specified time. |
| **SOS / PRN** | If needed / as required | Must have a clear indication, minimum interval, maximum amount/frequency and when to seek help. Never infer these limits. |
| **AC** | Before meals | Confirm how long before and whether it applies to that specific medicine. |
| **PC** | After meals | Confirm whether “after food” is required for that medicine. |
| **Tab** | Tablet | Record dosage form; do not infer whether it can be split/crushed. |
| **Cap** | Capsule | Record dosage form; do not infer whether it can be opened. |
| **× 30 days** | Commonly prescribed for 30 days | Record as written; distinguish treatment duration from quantity dispensed and next review date. Ask if unclear. |

**Important:** A notation such as “1-0-1” describes a schedule only if the prescriber intended the conventional three-part pattern. It does not specify the strength, route, meal instructions or duration. “OD” may also mean right eye in ophthalmic contexts. Never let the app auto-generate dose reminders from uncertain OCR or abbreviations without human confirmation.

Safer data model: store (1) a photo of the original prescription, (2) exact transcription, (3) plain-language schedule confirmed by the user against prescriber/pharmacist instructions, (4) who confirmed it and when. If the photo and transcription disagree, mark “needs clarification”—do not choose one.

---

## D. Follow-up care at a distance in India

### NIMHANS, Bengaluru

- NIMHANS Psychiatry OPD lists walk-in, referral and online appointment routes. Its page states that online appointments are available for first-time patients; it gives OPD screening hours as 8:00–11:30, Monday–Saturday, and lists a screening fee (fees can change). Follow-up patients are asked to attend the follow-up day of their assigned unit. [NIMHANS Psychiatry OPD](https://www.nimhans.ac.in/patient-care/outpatient-services/psychiatry-opd).
- NIMHANS has a Telemedicine Centre contact page listing **080-26995377** and **telemed@nimhans.ac.in**. The page does not establish that every existing psychiatry patient can receive routine remote follow-up. Contact the centre/treating unit to ask whether the case, clinician and follow-up arrangement are eligible. [NIMHANS Telemedicine Centre](https://www.nimhans.ac.in/departments/telemedicine-centre).
- Do not represent a telemedicine contact number as an emergency line or guarantee of appointment availability.

### eSanjeevani

- eSanjeevani is India's national telemedicine platform. It has a patient-to-doctor OPD model and an assisted provider-to-provider model connecting local health facilities with higher-level doctors/specialists. Participating OPDs and services depend on state/facility implementation. [C-DAC platform overview](https://cdac.gov.in/index.aspx?id=product_details&productId=eSanjeevaniNationalTelemedicineService).
- The platform supports online consultations and e-prescriptions; some implementations support follow-up and upload of health records. It is not a dedicated psychiatry service, and the availability of a psychiatrist or a patient's existing treating team is not guaranteed. [C-DAC overview](https://cdac.gov.in/index.aspx?id=product_details&productId=eSanjeevaniNationalTelemedicineService); [eSanjeevani OPD workflow described by NHM](https://nhm.gov.in/New_Updates_2018/Guidelines_on_Operationalization_of_Maternal_Health_Services_during_the_Covid-19_Pandemic.pdf).
- Patient portal: [eSanjeevani OPD](https://esanjeevani.mohfw.gov.in/) (if redirected or unavailable, use the official [C-DAC eSanjeevani page](https://cdac.gov.in/index.aspx?id=product_details&productId=eSanjeevaniNationalTelemedicineService) to locate the current route).

### Tele-MANAS

- Tele-MANAS is a free, 24/7 national tele-mental-health support and referral programme. Call **14416** or **1-800-891-4416** (verify the displayed number on the official service site before publishing). It begins with trained counsellors; cases needing specialist input may be escalated to mental-health professionals. The service supports audio and, where clinically arranged, video consultation; psychiatrists may issue e-prescriptions in appropriate cases. [Official service overview](https://telemanas.mohfw.gov.in/services); [professional help and escalation](https://telemanas.mohfw.gov.in/services/professional-help); [video consultation details](https://telemanas.mohfw.gov.in/services/video-call).
- It can provide support, triage, referral and continuity callbacks with consent. It is **not a guarantee of access to a particular psychiatrist or the user's existing team**, and it should not be described as a replacement for planned specialist follow-up. [Tele-MANAS professional help](https://telemanas.mohfw.gov.in/services/professional-help).
- Government update dated 6 February 2026 reported 53 cells across 36 States/UTs and 20 languages; service details may evolve. [PIB update](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2224522&lang=1&reg=1).

### Kerala public mental-health routes

- **District Mental Health Programme (DMHP):** part of the National Mental Health Programme. Depending on local implementation, district teams provide outpatient assessment/treatment, counselling or psychosocial interventions, follow-up, medicines, outreach and referrals; district-level inpatient provision is also part of the national model. Actual clinic days, staffing and medicine availability vary by district. Ask the nearest government District Hospital, General Hospital, Taluk Hospital or Primary Health Centre/Ayushman Arogya Mandir for the local DMHP clinic schedule and referral route. [DGHS NMHP/DMHP description](https://www.dghs.mohfw.gov.in/national-mental-health-programme.php); [Kerala DHS institution directory (2024–25)](https://dhs.kerala.gov.in/wp-content/uploads/2025/04/List-of-Modern-Medicine-Institutions-2024-25.pdf).
- **IMHANS, Kozhikode:** Kerala's Tele-MANAS mentoring/referral institute. Its page identifies Tele-MANAS as free, 24/7 and reachable nationally at 14416. [IMHANS Tele-MANAS](https://www.imhans.ac.in/services/Tele-MANAS).
- **IMHANS eSanjeevani mental-health clinics:** its published page lists adult tele-mental-health consultation on Wednesday 10:00–12:00 and a Kerala eSanjeevani portal. These slots and clinicians can change; verify on the live portal or with IMHANS before travel or relying on a slot. [IMHANS Tele-Mental Health](https://www.imhans.ac.in/services/Tele-Mental_Health); [Kerala eSanjeevani portal](https://esanjeevaniopd.in/kerala).
- **DISHA:** Kerala's general health helpline, listed by the Directorate of Health Services as **1056** (toll-free) and **0471-2552056**. It can be used to ask for health-service information and the appropriate public referral route; do not label it as a specialist psychiatric clinic or substitute for emergency services. Older official Kerala notices describe 24-hour availability, but confirm current hours when calling because the currently accessible DHS page displays the numbers without a current service-hours statement. [Kerala DHS](https://dhs.kerala.gov.in/).
- Avoid hard-coding old district psychosocial helpline numbers from COVID-era notices. Use current official district/DHS listings or call DISHA to confirm.

**If urgent danger or a medical emergency is present:** do not wait for an app, routine follow-up, eSanjeevani queue or non-urgent helpline callback. Use local emergency services or the nearest emergency department; the app must not attempt to triage or manage an emergency itself.

---

## E. Health records: ABHA versus PDF and phone security

### ABHA / ABDM: useful but optional

- ABHA is an identifier in the Ayushman Bharat Digital Mission ecosystem. It can help link health records across participating facilities/apps, but only where providers and software participate and records are made available. It does not mean every clinic's paper prescription or every private psychiatrist's notes will automatically appear. [Kerala eHealth ABDM explainer](https://www.ehealth.kerala.gov.in/abdm).
- ABDM describes consent-based exchange: an information user must be registered, the consent artefact specifies purpose, duration and record type, and the user can manage/revoke consent. [ABDM Health Information User / PHR App guidelines](https://abdm.gov.in/strapicms/uploads/HIP_HIU_Guidelines_f85df336ec.pdf).
- An app that wants to act as an ABDM PHR app or access the network is not simply adding an ABHA number field. PHR apps have registration/access-key, consent, security, data-management and interoperability requirements. [ABDM PHR App guidelines](https://abdm.gov.in/strapicms/uploads/HIP_HIU_Guidelines_f85df336ec.pdf).
- **Recommendation for a private personal app:** begin with user-controlled PDF export and manual import. Add ABHA linking only if there is a clear practical benefit, a supported official integration path, security review and explicit informed consent. Do not collect an ABHA number merely because it is available.

### PDF export

A one-page PDF plus optional prescription attachments is the most portable low-complexity option for showing a clinician. Include export date, date range, page numbers and a clear “patient-prepared summary; verify against original prescription” label. Let the user preview, redact, choose attachments and save/share deliberately. Avoid automatic cloud upload or emailing.

### Prescription photos on a phone: practical safeguards

1. Store photos in app-private storage, not a public gallery folder; use OS file-protection/encryption and encrypt the app database and backups.
2. Use device screen lock and short auto-lock; support app lock/biometric re-authentication for opening/exporting Care records.
3. Minimise permissions: request camera only when capturing; do not request broad photo-library access if a system photo picker is sufficient.
4. Do not include photos, OCR text, diagnosis, medicine names, names, phone numbers or appointment details in analytics, crash logs, notifications, clipboard history or public GitHub.
5. Keep encryption keys in the platform's secure keystore/keychain; never hard-code keys in source code. Protect backups; understand whether the phone's cloud backup is encrypted and who can access it.
6. Provide export, deletion and retention controls. Explain that deleting an app may not delete separate cloud backups or files already exported/shared.
7. Before sharing, show the exact PDF and recipients; make sharing a user action. Use an expiry/revocation mechanism where the chosen sharing channel supports it.
8. Use synthetic data in development. Do not send identifiable health data to Claude or another external AI service unless the user knowingly chooses that workflow and understands what is transmitted.

ABDM's official materials emphasise consent and privacy-by-design; the app should apply the same principles even if it never integrates with ABHA. [ABDM privacy policy](https://abdm.gov.in/strapicms/uploads/privacypolicy_178041845b.pdf); [PIB explanation of consent-based ABDM exchange](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2017129&lang=1&reg=3).

---

## Implementation checklist

- [ ] Editable one-page summary, preview before export, and clear date range.
- [ ] Separate patient-reported notes from clinician-authored diagnosis/prescription.
- [ ] Record prescribed schedule and actual adherence separately.
- [ ] Symptom log with onset, frequency, distress and impact; no causal inference.
- [ ] Question list with priority ordering; no claims of guaranteed clinical benefit.
- [ ] Prescription OCR always marked unverified until user checks it against the source and/or pharmacist/prescriber.
- [ ] Never auto-decode ambiguous shorthand into dose reminders.
- [ ] Service directory stores source URL, last-checked date, phone number, hours and a “verify before use” flag.
- [ ] PDF export and local encrypted storage first; ABHA integration only after formal feasibility, consent and security review.
- [ ] No personal medical details in this public repository; no diagnosis or medication changes suggested by the app.

## Source-check notes

- Service and contact information checked on **14 December 2026**. Official pages may change after this date; revalidate before release and ideally recheck monthly.
- GASS/PRISE licensing: no clear open licence for embedding either full instrument was established from the sources reviewed. Obtain written permission before reproduction, adaptation, translation or electronic scoring.
- Evidence for QPLs is broader general-health consultation evidence, not proof of effectiveness of this exact template in every psychiatric setting.
