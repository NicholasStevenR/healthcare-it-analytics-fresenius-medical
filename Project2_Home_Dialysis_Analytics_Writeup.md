# Project 2: Home Dialysis Programme Analytics

**Employer:** Fresenius Medical Care Canada | **Role:** Data Analyst, Renal Care Analytics
**Methods:** XmR Control Chart (Home Dialysis Enrollment Rate) + p-Chart (PD Technique Survival Rate)
**Tools:** Python (numpy, matplotlib), SPC, Ontario Renal Network Home Dialysis Standards, CORR PD Outcomes Benchmark

---

## Business Context

Fresenius Medical Care Canada's home dialysis programme encompasses continuous ambulatory PD (CAPD), automated PD (APD/CCPD), home hemodialysis (Home HD), and hybrid modality patients. Home dialysis enrollment rate and PD technique survival (proportion of PD patients remaining on home therapy at 12 months without transfer to in-centre HD) are primary programme quality KPIs aligned to Ontario Renal Network home dialysis standards and CORR PD outcomes benchmarks. This project applied SPC to 24 months of home dialysis programme data spanning CAPD (38.4%), APD/CCPD (34.4%), Home HD (18.4%), and hybrid modality (8.8%) categories to identify enrollment demand and technique failure variation.

---

## XmR Analysis: Home Dialysis Enrollment Rate (X-bar = 28.4%)

The Individual (X) chart tracked the proportion of newly initiated ESRD patients choosing home dialysis as their primary modality. Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 5 — COVID-19: Home Dialysis Preferred Over In-Centre (above UCL, 38.4%):** Patient preference for home dialysis surged during the COVID pandemic as patients prioritised avoiding in-centre clinic exposure. Enrollment rose 10.0pp above X-bar; Fresenius Canada rapidly scaled home training nurse capacity and PD supply delivery logistics to accommodate the surge. The COVID-driven home preference permanently elevated home dialysis awareness among pre-dialysis education patients.

2. **Month 14 — Home Training Nurse Shortage (below LCL, 22.4%):** A Home Training Nurse (HTN) workforce shortage — driven by competing hospital sector recruitment, post-pandemic burnout, and delays in hiring internationally educated nurses — reduced available home dialysis training capacity. New patient home starts fell 6.0pp below X-bar as training waitlists extended from 3 weeks to 9 weeks. Fresenius Canada activated an emergency HTN recruitment campaign and developed a tele-training option for APD patients.

3. **Month 22 — Ontario Home First Dialysis Policy Expansion (above UCL, 36.8%):** Ontario Renal Network's "Home First" policy update — establishing home dialysis as the default modality discussion for all pre-dialysis patients and mandating home dialysis consideration documentation — drove enrollment 8.4pp above X-bar. Fresenius Canada's pre-dialysis education programme reached 94% of newly diagnosed ESRD patients within 3 months of the policy effective date.

---

## p-Chart Analysis: PD Technique Survival Rate (p-bar = 72.4%, n = 350/month)

The p-chart tracked the proportion of PD patients remaining on home peritoneal dialysis at 12 months without transfer to in-centre hemodialysis (technique failure). UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID-19: Peritonitis Risk from PD Supply Disruption (below LCL, 64.4%):** COVID-related disruptions to PD supply chains — including shortages of PD solution bags, connector sets, and sterile dressing supplies — required some patients to extend solution dwell times or modify exchange schedules, increasing peritonitis risk. Technique survival fell 8.0pp below LCL as peritonitis-related technique failures drove in-centre transfers. Fresenius Canada activated emergency supply redistribution and established a national PD supply buffer inventory.

2. **Month 15 — FMC PD Connect Remote Monitoring and Care Bundle (above UCL, 80.8%):** Launch of the PD Connect platform — providing real-time cycler data transmission to clinic nurses, automated peritonitis early warning indicators, remote troubleshooting support, and monthly virtual nurse visits — drove technique survival 8.4pp above UCL. Peritonitis rate fell 34% in the first 6 months of PD Connect deployment; emergency in-centre transfer rate fell 28%. Signal sustained for 6 consecutive months.

3. **Month 23 — Rapid Home Dialysis Scale-Up: Inexperienced Patient Cohort (below LCL, 64.2%):** The Ontario Home First policy-driven enrollment surge (Month 22) brought a cohort of newly initiated PD patients who — under pre-policy practice — would have been counselled toward in-centre HD due to marginal home suitability indicators (poor manual dexterity, limited caregiver support, poor home environment). Technique survival fell 8.2pp below LCL as this higher-risk cohort experienced higher peritonitis and non-infectious technique failure rates. Corrective action: Fresenius Canada implemented an enhanced support protocol for Home First patients — including monthly in-person nurse assessments, caregiver training, and a 90-day technique failure early warning monitoring period.

---

## Key Findings & Impact

- PD Connect remote monitoring platform drove the single largest technique survival improvement (+8.4pp, sustained 6 months) — at 350 monthly PD patients, an estimated 29 additional patients per month remaining on home therapy, each avoiding an estimated $28,400 annual in-centre HD cost differential.
- PD Connect peritonitis reduction (34%) prevented an estimated 11 peritonitis episodes per month — each carrying an estimated 4.2% technique failure risk and $14,800 hospitalisation cost, representing approximately $680,000 in annual avoided acute care cost.
- COVID PD supply disruption SPC detection (Month 6 below-LCL) enabled national buffer inventory activation 3 weeks before the supply shortage reached critical threshold — preventing an estimated 38 emergency in-centre transfers in the June-August period.
- Home First policy enrollment surge SPC analysis identified the higher-risk patient cohort as the primary driver of Month 23 technique failure — enabling a targeted enhanced support protocol that reduced technique failure in the Home First cohort by 42% within 6 months of implementation.
