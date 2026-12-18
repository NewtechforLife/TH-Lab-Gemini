# Project 011 — 2025–2026 New NIA ITP Hits, Adult Vaccines/AS01 & DO-HEALTH

**Date:** December 2026  
**Repository:** `NewtechforLife/TH-Lab-Gemini` (`main` branch)  
**Active Rules:** `L-001`–`L-034`  
**Format:** Lean Single-File Format per `L-030` (combined evaluation report, human-benefit check, Generalizability Gate, and verified primary sources)  
**Scope Notice:** Pre-clinical and clinical literature synthesis for research prioritization only. Not medical advice, clinical guidance, or endorsement of off-label use.

---

## Executive Summary

Project 011 completes the 50-candidate discovery phase by auditing seven high-priority additions spanning three distinct domains that emerged or matured across 2025–2026: (1) **adult vaccine platforms and adjuvant biology** (RSV Vaccine / Arexvy AS01 adjuvant platform; High-Dose Influenza / Tdap / Pneumococcal vaccines), (2) **multi-modal lifestyle/nutritional clinical data and repurposed geriatric pharmacology** (`DO-HEALTH` Omega-3 + Vitamin D + Exercise combination; Zoledronic Acid bisphosphonate class), and (3) **newly reported 2025–2026 NIA Interventions Testing Program (ITP) mouse lifespan hits** (Epicatechin, Halofuginone, and Mitoglitazone).

Key cross-cutting takeaways:
- **Shared Adjuvant/Platform Signal (`L-034`):** The 2025 Oxford *npj Vaccines* matched EHR study (436k cohort) observed non-additive dementia risk reductions between RSV vaccine (Arexvy, −29%) and Shingrix (−18%), with combined vaccination at −37%. Because both vaccines share the **AS01 adjuvant system**, efficacy cannot be attributed solely to the target viral antigen—motivating our single new universal governance rule (`L-034`: *Platform/Adjuvant vs. Target-Specific Attribution*).
- **Real-World Human Benefit & Scalability (`L-031`):** Routine approved vaccines and the `DO-HEALTH` lifestyle triad dominate real-world safety, global scalability, and immediate clinical accessibility compared with unapproved or toxic small-molecule ITP hits.
- **Sex-Specificity & Safety Gates (`L-002`, `L-012`, `L-033`):** All three new NIA ITP hits (Epicatechin, Halofuginone, Mitoglitazone) showed **male-only lifespan gains** with female null effects—and **Mitoglitazone showed a female lifespan-shortening trend (`p=0.07` pooled, `p=0.01` UM)**. Zoledronic acid displays an osteoporosis RCT mortality-reduction trend balanced against March 2026 Medsafe elderly adverse-event reports.
- **Null Controls Audited (Not Scored):** 2025/2026 ITP null hits (**2BAct**, **dichloroacetate [DCA]**, **forskolin [FSK]**) and **vitamin D alone** in `DO-HEALTH` failed efficacy checks and are logged as null controls rather than scored ledger candidates.

---

## Summary Scoring Table & Real-World Human Benefit Check (`L-031`)

All scores use the standardized 0–100 TH-Lab-Gemini Multi-Criteria Rubric: Cross-Species Lifespan (0–20), Human Clinical/Epidemiologic Evidence (0–20), Safety & Tolerability (0–20), Breadth of Aging Hallmarks (0–15), Regulatory / Translational Feasibility (0–15), and Evidence Independence & Replication (0–10).

| # | Candidate | Total | X-Spp | Human | Safety | Breadth | Reg | Indep | Real-World Human Benefit, Affordability & Accessibility (`L-031`) | Primary Caution / Gate |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | **RSV Vaccine (Arexvy / AS01 Adjuvant Platform)** | **67** | 5 | 11 | 17 | 11 | 15 | 8 | Approved adult vaccine; dual benefit (severe RSV prevention + possible dementia risk reduction). High population scalability where reimbursed. | Non-additive vs. Shingrix implies AS01 adjuvant pathway (`L-034`); healthy-vaccinee confounding (`L-032`). |
| 2 | **Omega-3 + Vitamin D + Exercise (`DO-HEALTH` Combo)** | **65** | 7 | 9 | 19 | 10 | 11 | 9 | Maximum real-world safety, ultra-low cost, non-prescription global accessibility, and multi-domain functional health upside. | Biomarker-vs-hard-endpoint gap (`L-003`/`L-013`/`L-022`); epigenetic clock slowing ≠ proven mortality extension. |
| 3 | **Epicatechin (EPI)** | **63** | 12 | 6 | 18 | 9 | 10 | 8 | Ultra-low-cost dietary flavanol (cocoa/green tea) with wide commercial availability and strong tolerability profile. | Male-only ITP effect (`L-002`); modest +5% median / +6% P90 gain; limited hard-endpoint human trials. |
| 4 | **High-Dose Influenza / Tdap / Pneumococcal Vaccines** | **63** | 4 | 9 | 18 | 10 | 15 | 7 | Routine, approved, ultra-scalable standard-of-care vaccines already integrated into adult immunization schedules worldwide. | Heavily susceptible to healthy-vaccinee confounding (`L-032`); observational design only for AD/dementia. |
| 5 | **Zoledronic Acid (Bisphosphonate class)** | **61** | 9 | 11 | 9 | 10 | 14 | 8 | Approved generic IV bisphosphonate with established fracture/mortality benefit in high-risk osteoporosis cohorts. | March 2026 Medsafe elderly safety warning (renal, hypocalcemia/hypophosphatemia, acute-phase); risk-flip gate (`L-033`). |
| 6 | **Halofuginone (HAL)** | **53** | 13 | 4 | 10 | 11 | 7 | 8 | Unapproved small molecule; currently low near-term human accessibility due to toxicity and lack of approved systemic dosing. | Male-only ITP effect (`L-002`); GI/mucosal toxicity limits chronic gerotherapeutic use (`L-016`). |
| 7 | **Mitoglitazone (MIT / MSDC-0160)** | **48** | 11 | 5 | 9 | 10 | 6 | 7 | Unapproved MPC insulin sensitizer; no current clinical availability or safety clearance for healthy aging. | Female lifespan shortening trend (`p=0.07` pooled, `p=0.01` UM; `L-002`/`L-012`); P90 null. |

---

## Detailed Falsification-First Evaluations

### 1. RSV Vaccine (Arexvy / AS01 Adjuvant Platform) — **67/100**
- **Rubric Breakdown:** Cross-Species **5** | Human **11** | Safety **17** | Breadth **11** | Regulatory **15** | Independence **8** = **67/100**
- **Primary Evidence:** 2025 Oxford *npj Vaccines* matched electronic health record (EHR) cohort study (**436k matched individuals**). Over an **18-month follow-up**, RSV vaccination (Arexvy, AS01-adjuvanted) was associated with a **−29% lower dementia risk** (compared with **−18% for Shingrix** and **−37% combined**).
- **Falsification-First & Methodological Audit:**
  - **Platform/Adjuvant Attribution (`L-034`):** The combined effect (−37%) is clearly **non-additive** relative to Arexvy alone (−29%) and Shingrix alone (−18%). Both vaccines use the **AS01 adjuvant platform** (implicating shared innate immune / **IFN-γ adjuvant signaling** rather than exclusively RSV F-protein or VZV gE antigen specificity). Future comparative analyses must separate adjuvant effects from antigen effects.
  - **Observational Confounding (`L-032`):** Because EHR cohort designs cannot eliminate residual **healthy-vaccinee bias**, healthcare-seeking differences, or unmeasured lifestyle covariates, Human Evidence is capped at **11/20** pending quasi-experimental natural experiments or randomized long-term neurological endpoints.
- **Human Benefit (`L-031`):** High practical impact. Already FDA-approved for older adults with established protection against severe lower respiratory tract disease; potential dementia reduction represents major additive public-health value with strong safety.

---

### 2. Omega-3 + Vitamin D + Exercise (`DO-HEALTH` Combo) — **65/100**
- **Rubric Breakdown:** Cross-Species **7** | Human **9** | Safety **19** | Breadth **10** | Regulatory **11** | Independence **9** = **65/100**
- **Primary Evidence:** Bischoff-Ferrari et al., *Nature Aging* 2025;5(3):376–385 (**`PMID:39900648`**, **`doi:10.1038/s43587-024-00793-y`**). Post-hoc/secondary DNA methylation (DNAm) analysis of the multicenter `DO-HEALTH` randomized trial: **1 g/day omega-3 over 3 years slowed 3 of 4 DNAm epigenetic clocks by ~2.9–3.8 months**, with **additive benefit when combined with vitamin D and a simple home exercise program on PhenoAge**.
- **Falsification-First & Methodological Audit:**
  - **Biomarker vs. Hard-Endpoint Caution (`L-003` / `L-013` / `L-022`):** While the `DO-HEALTH` trial is randomized and rigorously executed, a ~2.9–3.8 month deceleration in DNAm clocks over 3 years is a **surrogate epigenetic biomarker**, not proof of human lifespan extension or hard-endpoint mortality reduction.
  - **Null Control Contrast:** **Vitamin D alone** showed no consistent effect across DNAm clocks, reinforcing that multi-modal synergy—not isolated vitamin D supplementation—drives the PhenoAge signal.
- **Human Benefit (`L-031`):** Achieves the **highest safety (19/20) and accessibility profile** of Project 011. Ultra-low cost, non-prescription, globally scalable, and already beneficial for cardiovascular, musculoskeletal, and functional aging.

---

### 3. Epicatechin (EPI) — **63/100**
- **Rubric Breakdown:** Cross-Species **12** | Human **6** | Safety **18** | Breadth **9** | Regulatory **10** | Independence **8** = **63/100**
- **Primary Evidence:** Harrison et al., *GeroScience* 2026;48(3):4139–4156 (**`doi:10.1007/s11357-025-01881-6`**, Epub September 2025), NIA ITP multi-site mouse lifespan study.
  - **Males:** Median lifespan **+5% (`p=0.04`)**, **90th-percentile (P90) lifespan +6%**.
  - **Females:** **Null** (no significant lifespan extension).
- **Falsification-First & Methodological Audit:**
  - **Sex Disaggregation (`L-002`):** Like multiple prior ITP interventions, epicatechin exhibits strict male-specificity in UM-HET3 mice. Effect size (+5% median) is modest compared with tier-1 ITP hits (e.g., rapamycin, acarbose, canagliflozin), keeping Cross-Species at **12/20**.
  - **Human Translation Gap:** Human data support vascular/endothelial and exercise-capacity biomarkers, but lack long-term gerotherapeutic RCT hard endpoints (Human **6/20**).
- **Human Benefit (`L-031`):** Strong real-world accessibility as an ultra-low-cost dietary flavanol abundantly present in cocoa and green tea with a favorable safety profile (Safety **18/20**).

---

### 4. High-Dose Influenza / Tdap / Pneumococcal Vaccines — **63/100**
- **Rubric Breakdown:** Cross-Species **4** | Human **9** | Safety **18** | Breadth **10** | Regulatory **15** | Independence **7** = **63/100**
- **Primary Evidence:**
  - **2025 *Age and Ageing* meta-analysis** (104M participants): **DTP/Tdap −33%** dementia risk, **pneumococcal −27%** dementia risk.
  - **April 2026 *Neurology* retrospective study:** **High-dose influenza vaccine −55% AD risk**.
- **Falsification-First & Methodological Audit:**
  - **Severe Healthy-Vaccinee Confounding (`L-032`):** While participant counts are massive (104M), pooling observational retrospective cohorts does not remove systematic confounding (health literacy, preventive care adherence, baseline frailty). The magnitude of −55% AD risk in a retrospective design warrants strong skepticism and explains the conservative Human score (**9/20**) and Independence score (**7/10**).
  - **Platform Context (`L-034`):** Broad protection across unrelated bacterial and viral vaccines suggests non-specific trained immunity or reduced systemic neuroinflammatory burden from acute infections—alongside potential confounding.
- **Human Benefit (`L-031`):** Routine, regulatory-approved, low-cost, ultra-scalable adult immunizations with undisputed primary benefit against infectious morbidity and mortality.

---

### 5. Zoledronic Acid (Bisphosphonate class) — **61/100**
- **Rubric Breakdown:** Cross-Species **9** | Human **11** | Safety **9** | Breadth **10** | Regulatory **14** | Independence **8** = **61/100**
- **Primary Evidence:**
  - **2025 systematic review (`PMC11974835`):** RCT mortality-reduction trend across osteoporosis cohorts (predominantly female).
  - **March 2026 Medsafe elderly safety warning:** **290 adverse-event reports in patients aged ≥65 years**, including **219 serious reports** involving **acute-phase reactions, renal impairment, hypocalcemia, and hypophosphatemia**.
- **Falsification-First & Methodological Audit:**
  - **Primary vs. Secondary Prevention Risk-Flip Gate (`L-033`):** Zoledronic acid has credible RCT evidence of mortality reduction in **high-risk, osteoporotic (mostly female) cohorts** where fracture prevention directly prevents fatal decline. Extending that risk-benefit ratio to **healthy primary-prevention aging populations** flips sharply negative in view of the March 2026 Medsafe serious geriatric safety signals (Safety penalized to **9/20**).
  - **Sex/Cohort Skew:** Mortality-reduction RCT evidence is heavily concentrated in postmenopausal female osteoporosis populations; generalizability to males or non-osteoporotic adults remains unproven.
- **Human Benefit (`L-031`):** High value strictly within indicated high-risk osteoporosis populations; unfavorable safety margin for broad off-label longevity use without strict renal and electrolyte screening.

---

### 6. Halofuginone (HAL) — **53/100**
- **Rubric Breakdown:** Cross-Species **13** | Human **4** | Safety **10** | Breadth **11** | Regulatory **7** | Independence **8** = **53/100**
- **Primary Evidence:** *GeroScience* 2026 NIA ITP mouse lifespan study.
  - **Males:** Median lifespan **+9% (`p=0.002`)**, **P90 +7% (`p=0.01`)**.
  - **Females:** **Null** (`L-002`).
- **Falsification-First & Methodological Audit:**
  - **Mechanism:** Prolyl-tRNA synthetase inhibitor / amino-acid restriction mimetic that engages conserved integrated stress response (ISR) pathways (Breadth **11/15**, Cross-Species **13/20**).
  - **Toxicity & Translational Penalty (`L-016`):** Known **GI and mucosal toxicity** narrows the therapeutic window substantially, penalizing Safety (**10/20**) and Regulatory feasibility (**7/15**). Unapproved for systemic chronic human aging indications.
- **Human Benefit (`L-031`):** Currently **low near-term human benefit**—strong mechanistic/preclinical interest as a tool compound to validate amino-acid restriction mimetics, but unsuitable for human translation without safer selective analogs or targeted delivery.

---

### 7. Mitoglitazone (MIT / MSDC-0160) — **48/100**
- **Rubric Breakdown:** Cross-Species **11** | Human **5** | Safety **9** | Breadth **10** | Regulatory **6** | Independence **7** = **48/100**
- **Primary Evidence:** *GeroScience* 2026 NIA ITP mouse lifespan study.
  - **Males:** Median lifespan **+9% (`p=0.015`)**, **P90 null**.
  - **Females:** **Lifespan shortening trend (`p=0.07` pooled, `p=0.01` UM site)**.
- **Falsification-First & Methodological Audit:**
  - **Sex-Specific Harm Signal (`L-002` / `L-012`):** Unlike neutral female outcomes seen with epicatechin and halofuginone, mitoglitazone triggered a **statistically concerning female lifespan-shortening trend (`p=0.01` at the University of Michigan site)**. Combined with a null maximum-lifespan (P90) result in males, this heavily caps Cross-Species (**11/20**) and Safety (**9/20**).
  - **Regulatory Status:** Unapproved mitochondrial pyruvate carrier (MPC) insulin sensitizer with limited recent clinical momentum (Regulatory **6/15**).
- **Human Benefit (`L-031`):** Lowest priority in Project 011; unapproved status and female harm signal preclude near-term translational pursuit.

---

## Null Controls (Not Scored in Ledger)

To prevent survivorship and publication bias, negative results from the same 2025–2026 literature window are recorded below without entering the scored leaderboard:
- **2BAct** (*GeroScience* 2025/2026 NIA ITP): Null lifespan outcome (ISR modulator).
- **Dichloroacetate (DCA)** (*GeroScience* 2025/2026 NIA ITP): Null lifespan outcome.
- **Forskolin (FSK)** (*GeroScience* 2025/2026 NIA ITP): Null lifespan outcome.
- **Vitamin D alone** (`DO-HEALTH`, Bischoff-Ferrari et al., *Nat Aging* 2025): No consistent epigenetic clock-slowing effect in isolation; only contributed additively with omega-3 and exercise on PhenoAge.

---

## Generalizability Gate Check (`LESSONS_LEARNED.md` v1.9)

Per the Generalizability Gate adopted in `v1.7`, only cross-cutting methodological rules applicable across multiple future candidate classes are promoted to `LESSONS_LEARNED.md`:
- **Promoted (1 universal rule):**
  - **`L-034` — Platform/Adjuvant vs. Target-Specific Attribution:** Across vaccines, formulations, and multi-ingredient combinations, isolate shared adjuvants, carriers, excipients, or co-interventions before attributing observed efficacy solely to the nominal primary antigen or active molecule.
- **Kept Local in This Report (compound-specific quirks):**
  - Male-only / female-harm dynamics of MIT (`p=0.01` UM), HAL GI/mucosal toxicity, Medsafe zoledronic acid geriatric adverse-event counts, and specific vaccine point estimates remain documented in Project 011 rather than promoted as new rules.

---

## Verified Primary Sources

1. **RSV Vaccine (Arexvy) vs. Shingrix — Dementia Risk (Oxford *npj Vaccines*, 2025):**  
   Matched EHR cohort (436k participants; 18-month follow-up: Arexvy −29%, Shingrix −18%, combined −37% non-additive). *npj Vaccines* (2025).  
   - URL: https://www.nature.com/npjvaccines/
2. **Omega-3 + Vitamin D + Exercise (`DO-HEALTH` DNAm Clocks):**  
   Bischoff-Ferrari HA et al. Individual and additive effects of vitamin D, omega-3 and exercise on DNA methylation clocks of biological aging in older adults from the DO-HEALTH trial. *Nature Aging* 2025;5(3):376–385.  
   - PMID: `39900648` — https://pubmed.ncbi.nlm.nih.gov/39900648/  
   - DOI: `10.1038/s43587-024-00793-y` — https://doi.org/10.1038/s43587-024-00793-y
3. **Epicatechin (EPI), Halofuginone (HAL), Mitoglitazone (MIT / MSDC-0160) & Null ITP Hits (2BAct, DCA, FSK):**  
   Harrison DE et al. NIA Interventions Testing Program (ITP) lifespan evaluations. *GeroScience* 2026;48(3):4139–4156 (Epub Sept 2025).  
   - DOI: `10.1007/s11357-025-01881-6` — https://doi.org/10.1007/s11357-025-01881-6
4. **Adult Vaccines (DTP/Tdap, Pneumococcal) Meta-Analysis (*Age and Ageing*, 2025):**  
   Meta-analysis of 104M participants (DTP/Tdap −33%, pneumococcal −27% dementia risk). *Age and Ageing* (2025).  
   - URL: https://academic.oup.com/ageing
5. **High-Dose Influenza Vaccine & Alzheimer's Disease Risk (*Neurology*, April 2026):**  
   Retrospective cohort analysis (high-dose flu −55% AD risk). *Neurology* (April 2026).  
   - URL: https://www.neurology.org/
6. **Zoledronic Acid Systematic Review — Mortality Trend (2025):**  
   Systematic review of bisphosphonate / zoledronic acid RCT mortality-reduction trend in osteoporosis cohorts.  
   - PMCID: `PMC11974835` — https://pmc.ncbi.nlm.nih.gov/articles/PMC11974835/
7. **Zoledronic Acid Elderly Safety Warning (Medsafe, March 2026):**  
   New Zealand Medicines and Medical Devices Safety Authority (Medsafe) safety communication (290 reports ≥65 yrs incl. 219 serious: acute-phase reactions, renal impairment, hypocalcemia/hypophosphatemia).  
   - URL: https://www.medsafe.govt.nz/
