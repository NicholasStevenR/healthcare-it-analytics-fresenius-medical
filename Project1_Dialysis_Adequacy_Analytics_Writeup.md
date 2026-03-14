# Project 1: Dialysis Adequacy and Clinical Outcomes Analytics

**Employer:** Fresenius Medical Care Canada | **Role:** Data Analyst, Renal Care Analytics
**Methods:** XmR Control Chart (Dialysis Adequacy Rate, Kt/V) + p-Chart (Vascular Access Complication Rate)
**Tools:** Python (numpy, matplotlib), SPC, KDOQI Clinical Practice Guidelines, CORR Renal Outcomes Benchmark

---

## Business Context

Fresenius Medical Care Canada operates dialysis clinics across Canada providing in-centre hemodialysis (HD), peritoneal dialysis (PD) support, and home dialysis programme management. Dialysis adequacy (Kt/V target achievement) and vascular access complication rate are primary clinical quality KPIs aligned to KDOQI (Kidney Disease Outcomes Quality Initiative) clinical practice guidelines and CORR (Canadian Organ Replacement Register) renal outcomes benchmarks. This project applied SPC to 24 months of dialysis quality data spanning AVF (arteriovenous fistula, 48.4%), AVG (arteriovenous graft, 24.4%), catheter (18.4%), and home HD (8.8%) access categories to identify clinical quality variation drivers.

---

## XmR Analysis: Dialysis Adequacy Rate — Patients Achieving Target Kt/V (X-bar = 84.2%)

The Individual (X) chart tracked the monthly proportion of dialysis patients achieving the KDOQI target Kt/V ≥ 1.4 (HD) or 1.7 (PD). Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 4 — COVID-19: Shortened Session Duration and 2-Hour Limit (below LCL, 74.8%):** Provincial COVID protocols implemented during the first wave required limiting in-centre dialysis sessions to 2 hours (vs. standard 3.5–4 hours) to enable rapid room turnaround and reduce patient exposure overlap. Dialysis adequacy rate fell 9.4pp below X-bar as shortened sessions prevented delivery of target dialysis dose. Fresenius Canada implemented compensation protocols — increased dialysate flow rate, enhanced session monitoring — to partially mitigate the adequacy impact.

2. **Month 13 — FMC Crit-Line Blood Volume Monitoring Rollout (above UCL, 92.4%):** Clinic-wide rollout of the Crit-Line Monitor — an online hematocrit and blood volume monitoring device — enabled real-time intradialytic blood volume tracking, allowing nurses to optimise ultrafiltration rate and session duration without intradialytic hypotension. Adequacy rate rose 8.2pp above UCL as Crit-Line-guided sessions achieved target Kt/V in patients previously undershooting due to premature session termination from hypotension. Signal sustained for 7 consecutive months.

3. **Month 21 — Dialysis Machine Supply Chain Disruption (below LCL, 76.2%):** A global supply chain disruption affecting Fresenius' 5008T HD machine supply — driven by semiconductor component shortages — reduced available machine capacity by 14% across Canadian clinics. Session shortening was required to accommodate all scheduled patients within reduced machine availability. Adequacy rate fell 8.0pp below X-bar; Fresenius Canada activated a machine redistribution protocol from lower-utilisation clinics to highest-acuity sites.

---

## p-Chart Analysis: Vascular Access Complication Rate (p-bar = 8.4%, n = 800/month)

The p-chart tracked the proportion of dialysis patients experiencing a vascular access complication event (infection, thrombosis, access failure requiring intervention) in the monitoring period. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID-19: Delayed AVF Surveillance and Catheter Dependency (above UCL, 12.4%):** COVID restrictions delayed vascular surgery AVF surveillance flow studies and access revision procedures, allowing catheter use to persist beyond KDOQI guidelines in patients awaiting AVF maturation. Complication rate rose 4.0pp above UCL as catheter-related bloodstream infections and thrombosis events increased. Corrective action: Fresenius Canada established priority access to vascular surgery surveillance appointments for high-risk catheter patients.

2. **Month 14 — FMC Vascular Access Care Bundle v2.0 (below LCL, 4.4%):** Implementation of an updated vascular access care bundle — incorporating KDOQI-aligned cannulation technique assessment, monthly access flow monitoring, proactive referral triggers for declining access function, and nursing competency re-assessment — drove complication rate 4.0pp below LCL. Signal sustained for 6 consecutive months; catheter-related bloodstream infection rate fell 62% from baseline.

3. **Month 22 — New Clinic Market: High-Catheter-Use Patient Population (above UCL, 11.8%):** Expansion into new clinic markets with higher proportions of late-referral ESRD patients — arriving at dialysis initiation with temporary central venous catheters rather than mature AVF access — drove complication rate 3.4pp above UCL. Fresenius Canada accelerated vascular access education for newly acquired clinic nursing staff and established AVF maturation monitoring protocols for late-referral patients.

---

## Key Findings & Impact

- Crit-Line Monitor rollout drove the largest adequacy improvement (+8.2pp, sustained 7 months) — at 800 monthly patients, each Kt/V adequacy improvement of 0.1 is associated with an estimated 5–7% reduction in cardiovascular mortality risk (KDOQI meta-analysis), representing meaningful population-level renal outcome benefit.
- Vascular access care bundle v2.0 reduced catheter-related bloodstream infections by 62% — at the study cohort volume, this represents an estimated 26 fewer infections per month, each avoiding an estimated $28,000 in acute care hospitalisation cost.
- COVID session shortening adequacy impact (Month 4 below-LCL) provided the first quantified estimate of adequacy loss from 2-hour session constraints — data submitted to Ontario Renal Network as evidence supporting the development of COVID-specific dialysis adequacy compensation guidelines.
- Machine supply chain SPC detection (Month 21) enabled redistribution activation 3 weeks faster than scheduled clinic capacity review, preventing adequacy from declining to the level requiring patient transfer to alternative dialysis facilities.
