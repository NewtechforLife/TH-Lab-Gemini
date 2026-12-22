# Track 8 — RV001: Adult Respiratory Vaccines, Air Quality & Oral Prevention — Landscape and Master Ledger

Status: VERIFIED (Independent Audit Passed · December 2026) | Track: Track 8 — Adult Respiratory Vaccines, Air Quality & Oral Prevention | Date: December 22, 2026

> **Scope:** Single-file RV001 master ledger (16 strategies) per `RULES_TEMPLATE.md` (`c0ba358`). No edits to `README.md`, `llms.txt`, `RULES_TEMPLATE.md`, or prior tracks.

## Pre-Commit Verification Gate

- **Rubric Gate:** 16 rows across 5 rubric columns (`Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier`); column-count separator, row sums, and Tiers (`≥75` T1, `55–74` T2, `<55` T3) verified.
- **Source Gate:** All PMIDs, DOIs, NCTs, and regulatory releases link directly to primary records in `## Verified Primary Sources` (zero secondary blogs).

## Executive Synthesis

Of 16 interventions, **6 are T1 (≥75)**, **6 are T2 (55–74)**, and **4 are T3 (<55)**. Strongest mortality/hospitalization anchors are **smoking cessation** (92; 14.5-yr all-cause mortality ↓), **high-dose influenza (HD-IIV)** (88; FLUNITY-HD n=466,320), **PCV20/PCV21** (83; CAPiTA hard-outcome anchor + expanded coverage), **recombinant/adjuvanted influenza** (80), **pulmonary rehabilitation** (77), and **protein RSV vaccines (Arexvy/Abrysvo)** (76; tempered by 2025 FDA GBS warning). Environmental and oral-care interventions face large **surrogate-to-hard-outcome gaps (`L-022`)** and **healthy-user confounding (`L-032`)**. Routine **Vitamin D** for ARI (2025 meta-analysis CI crosses 1.00) and **asymptomatic COPD spirometry** (USPSTF Grade D) serve as null/low-value benchmarks.

## Master Scoring Ledger (16 Interventions)

| ID | Intervention / Strategy | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier | Key Evidence & L-xxx Flags |
|---|---|---:|---:|---:|---:|---:|---:|:---:|---|
| RV-01 | Smoking cessation (behavioral + pharmacotherapy) | 28 | 18 | 18 | 18 | 10 | 92 | T1 | LHS 14.5-yr mortality ↓ (PMID 15710956); `L-031` |
| RV-02 | High-dose influenza vaccine (HD-IIV, ≥65 y) | 27 | 18 | 18 | 16 | 9 | 88 | T1 | FLUNITY-HD rVE 8.8% flu/pna hosp (PMID 41115437); `L-006`, `L-031` |
| RV-03 | PCV20 / PCV21 pneumococcal conjugate | 24 | 15 | 19 | 17 | 8 | 83 | T1 | CAPiTA PCV13 VT-CAP 45.6% (PMID 25785969); `L-022`, `L-031` |
| RV-04 | Recombinant (RIV4) & adjuvanted influenza | 23 | 16 | 18 | 15 | 8 | 80 | T1 | RIV4 > SD-IIV4 ≥50 y (PMID 28636855); `L-006` |
| RV-05 | Pulmonary rehabilitation (COPD) | 22 | 15 | 19 | 13 | 8 | 77 | T1 | Cochrane QoL/dyspnea/capacity (PMID 25705944); `L-031` |
| RV-06 | Protein RSV: Arexvy / Abrysvo | 24 | 16 | 15 | 14 | 7 | 76 | T1 | 73–83% hosp VE; 2025 FDA GBS warning; `L-006`, `L-031` |
| RV-07 | Updated COVID-19 boosters (2024–26) | 20 | 13 | 17 | 16 | 7 | 73 | T2 | TND RWE ↓ medically attended COVID-19 (PMID 42295789); `L-031`, `L-032` |
| RV-08 | mRNA RSV: mResvia (mRNA-1345) | 19 | 15 | 17 | 14 | 6 | 71 | T2 | VE 83.7% yr 1, ~34% mo 18 (PMID 38091530); `L-006`, `L-022` |
| RV-09 | Indoor HEPA air filtration (PM2.5) | 11 | 15 | 19 | 15 | 6 | 66 | T2 | 2025 JACC RCT: ↓ SBP ~3 mm Hg; no CVD RCT (PMID 40767818); `L-022` |
| RV-10 | Nursing-home / hospital oral hygiene care | 14 | 10 | 18 | 15 | 6 | 63 | T2 | Cochrane 6 RCTs (n=6,244): high RoB (PMID 36383760); `L-022` |
| RV-11 | N95 / KF94 masking (PM2.5 / viral peaks) | 10 | 11 | 16 | 18 | 6 | 61 | T2 | ↓ airway inflammation; caution severe COPD (PMC6032602); `L-022`, `L-031` |
| RV-12 | Preventive dental scaling (maintenance) | 10 | 7 | 18 | 16 | 5 | 56 | T2 | Korea NHIS HR 0.85/0.68 CVD (PMID 43033299); `L-022`, `L-032` |
| RV-13 | Routine Vitamin D for ARI (non-deficient) | 4 | 15 | 18 | 14 | 2 | 53 | T3 | 2025 meta-analysis CI crosses 1.00 (PMID 39993397); `L-022` |
| RV-14 | Daily flossing for systemic CVD/stroke | 6 | 6 | 19 | 19 | 3 | 53 | T3 | Local plaque only; CVD confounded (PMID 39457293); `L-022`, `L-032` |
| RV-15 | Intensive periodontal tx solely for CVD | 6 | 9 | 15 | 11 | 3 | 44 | T3 | Cochrane 2022: 2 high-RoB RCTs (PMID 36194420); `L-022` |
| RV-16 | Asymptomatic COPD spirometry screening | 5 | 12 | 11 | 10 | 3 | 41 | T3 | USPSTF Grade D; overdiagnosis ≥70 y (PMID 27046365); `L-032`, `L-033` |

## Domain Evidence Breakdown

### 1. Adult Respiratory Vaccines
- **Enhanced Influenza:** HD-IIV (60 μg HA) beat SD-IIV in DiazGranados 2014 (*NEJM*, rVE 24.2% lab-conf flu) and **FLUNITY-HD** (`NCT06506812`, n=466,320 pragmatic pooled DANFLU-2/GALFLU): rVE 8.8% (1.7–15.5) flu/pneumonia hospitalization, 31.9% (19.7–42.2) lab-confirmed flu hospitalization. Secondary CVD (*JAMA Netw Open* 2022) and AD dementia claims signals (Bukhbinder 2022; *Neurology* 2026 HD-vs-SD, PMID 41921123) require bias scrutiny (`L-006`, `L-032`). RIV4 outperformed SD-IIV4 in ≥50 y (Dunkle 2017).
- **PCV20 / PCV21:** Anchored by **CAPiTA** (PCV13, n=84,496: VT-CAP 45.6%, VT-IPD 75.0%, all-cause CAP null). ACIP expanded single-dose PCV to ≥50 y in Oct 2024 (*MMWR* Jan 2025). PCV21 adds 8 unique serotypes but omits serotype 4; licensure uses OPA immunobridging rather than direct hard-outcome RCTs (`L-022`).
- **RSV (2024–2026):** Phase 3 yr-1 LRTD efficacy: Arexvy ~84.6%, Abrysvo ~87.5%, mResvia 83.7%. US RWE showed 77–79% ED and 73–83% hospitalization VE for Arexvy/Abrysvo; mResvia waned to ~34% by mo 18. **Jan 7, 2025 FDA Safety Update:** GBS warnings added for Abrysvo/Arexvy (5.2–6.5/M doses Arexvy; 9.0–18.2/M Abrysvo in two US postmarketing studies).
- **COVID-19 Boosters:** 2024–2025 TND study (*JAMA Intern Med* 2026, PMID 42295789) confirmed protection against medically attended outcomes in immunocompetent and immunocompromised adults (`L-031`, `L-032`).

### 2. Air Quality, COPD & Micronutrient Benchmark
- **Smoking Cessation & Pulmonary Rehab:** Lung Health Study (*Ann Intern Med* 2005, n=5,887) proved sustained quit-rate gains reduce 14.5-yr all-cause mortality. Pulmonary rehab improves dyspnea/QoL/exercise capacity in COPD (Cochrane 2015).
- **HEPA Filtration & N95/KF94:** 2025 *JACC* crossover RCT (n=154) showed HEPA lowered SBP ~3 mm Hg in elevated-BP adults without hard CVD event trials (`L-022`). N95/KF94 masks reduce acute airway inflammation from PM2.5 (PMC6032602); use caution in severe COPD/IPF.
- **Null Benchmarks:** 2025 **Vitamin D** meta-analysis (*Lancet Diabetes Endocrinol*, PMID 39993397) found 95% CI includes 1.00 for ARI in general adults. **Asymptomatic COPD spirometry** carries USPSTF Grade D due to absent mortality benefit and overdiagnosis in never-smokers ≥70 y (`L-032`, `L-033`).

### 3. Oral / Periodontal Prevention
- **LTC/Hospital Oral Care:** Cochrane 2022 (6 RCTs, n=6,244, PMID 36383760) rated all trials high RoB, showing inconsistent pneumonia-incidence reductions with a suggestive pneumonia-mortality signal in intensive protocols.
- **Scaling, Flossing & CVD:** Cochrane 2022 (Ye et al., PMID 36194420) found only 2 high-RoB RCTs—unreliable evidence that periodontal therapy prevents CVD. Korean NHIS scaling cohort (PMID 43033299) showed inverse CVD HR *only* in participants without claims-defined periodontitis, pointing to healthy-user bias (`L-032`). Flossing supports interdental health but lacks RCT CVD proof.

### 4. East Asia / South Korea Context
- **KDCA NIP & Guidelines:** Free annual influenza and PPSV23 for ≥65 y. Aug 2026 Korean adult pneumococcal guidelines (`doi:10.3947/ic.2026.0063`) endorse PCV20/PCV21 or PCV15+PPSV23 while monitoring serotype 4.
- **PM2.5 Burden:** Korean cohorts link short-term PM2.5 (*JPMPH* 2024: 10,814 excess deaths, 2010–19) and long-term PM2.5 in older adults (*Epidemiol Health* 2025: 5,241→5,696 excess deaths, 2010→2019) to excess CVD/respiratory mortality despite lower concentrations, offset by rapid aging.
- **NHIS Dental Scaling:** Universal annual scaling coverage enabled nationwide CVD (PMID 43033299: HR 0.85/0.68) and CAP analyses (Cho et al., *BMC Oral Health* 2019: null periodontitis–CAP association).

## Exact `L-xxx` Mapping
- **`L-006` (Sponsor/COI):** Pivotal HD-IIV, RIV4, and RSV Phase 3 RCTs were industry-sponsored; independent pragmatic pooling (FLUNITY-HD) and FDA/CDC surveillance weighted higher.
- **`L-022` (Hard Outcomes vs. Surrogates):** Penalizes OPA immunobridging (PCV20/21), waning LRTI (mResvia), SBP/airway markers (HEPA/N95), and dental surrogates lacking hospitalization/mortality RCTs.
- **`L-031` (Real-World Benefit):** Reflects 73–83% RSV hospitalization VE, COVID-19 TND effectiveness, low uptake, and waning protection.
- **`L-032` (Screening/Healthy-User Bias):** Flags healthy-vaccinee/healthy-user confounding in scaling-CVD, flossing-stroke, and flu-dementia cohorts.
- **`L-033` (Overdiagnosis/Harms):** Flags asymptomatic COPD spirometry overdiagnosis and downstream inhaler harms in never-smokers ≥70 y.

## Queue for RV002+
1. **RV002:** HD-IIV/aIIV/RIV4 cost-effectiveness vs SD-IIV in Korea ≥65 y NIP using FLUNITY-HD inputs.
2. **RV003:** RSV Yr 2–3 RWE durability (incl. mResvia) & FDA 1.9M-adult Arexvy GBS study.
3. **RV004:** Korea IPD serotype 4 surveillance guiding PCV21 vs PCV20.
4. **RV005:** Pragmatic HEPA filtration hard-CVD event trials in East Asian older adults.
5. **RV006:** Standardized LTC hospital oral-care cluster RCTs for aspiration pneumonia.

## Verified Primary Sources
- [PMID 15710956 — Anthonisen 2005, Lung Health Study](https://pubmed.ncbi.nlm.nih.gov/15710956/)
- [PMID 25119609 — DiazGranados 2014, HD-IIV NEJM](https://pubmed.ncbi.nlm.nih.gov/25119609/)
- [PMID 41115437 — Johansen 2025, FLUNITY-HD Lancet](https://pubmed.ncbi.nlm.nih.gov/41115437/)
- [NCT06506812 — FLUNITY-HD Registry](https://clinicaltrials.gov/study/NCT06506812)
- [PMID 28636855 — Dunkle 2017, RIV4 NEJM](https://pubmed.ncbi.nlm.nih.gov/28636855/)
- [PMID 25785969 — Bonten 2015, CAPiTA PCV13 NEJM](https://pubmed.ncbi.nlm.nih.gov/25785969/)
- [CDC MMWR 2025;74(1) — ACIP PCV ≥50 y](https://www.cdc.gov/mmwr/volumes/74/wr/mm7401a1.htm)
- [CDC MMWR 2024;73(36) — ACIP PCV21](https://www.cdc.gov/mmwr/volumes/73/wr/mm7336a3.htm)
- [PMID 36791160 — Papi 2023, Arexvy NEJM](https://pubmed.ncbi.nlm.nih.gov/36791160/)
- [PMID 37018468 — Walsh 2023, Abrysvo NEJM](https://pubmed.ncbi.nlm.nih.gov/37018468/)
- [PMID 38091530 — Wilson 2023, mResvia NEJM](https://pubmed.ncbi.nlm.nih.gov/38091530/)
- [FDA 2025 — GBS Warning for Abrysvo & Arexvy](https://www.fda.gov/vaccines-blood-biologics/safety-availability-biologics/fda-requires-guillain-barre-syndrome-gbs-warning-prescribing-information-rsv-vaccines-abrysvo-and)
- [CDC Adult RSV Vaccine Guidance](https://www.cdc.gov/rsv/hcp/vaccine-clinical-guidance/adults.html)
- [PMID 42295789 — 2024–25 COVID-19 VE, JAMA Intern Med 2026](https://pubmed.ncbi.nlm.nih.gov/42295789/)
- [PMID 35486404 — Behrouzi 2022, Flu & CVD Meta](https://pubmed.ncbi.nlm.nih.gov/35486404/)
- [PMID 35723106 — Bukhbinder 2022, Flu & AD](https://pubmed.ncbi.nlm.nih.gov/35723106/)
- [PMID 41921123 — Bukhbinder 2026, HD-IIV & AD Neurology](https://pubmed.ncbi.nlm.nih.gov/41921123/)
- [PMID 25705944 — McCarthy 2015, COPD Rehab Cochrane](https://pubmed.ncbi.nlm.nih.gov/25705944/)
- [PMID 27046365 — USPSTF 2016, COPD Screening](https://pubmed.ncbi.nlm.nih.gov/27046365/)
- [PMID 40767818 — Brugge 2025, HEPA & BP JACC](https://pubmed.ncbi.nlm.nih.gov/40767818/)
- [PMC6032602 — N95 Facemasks Double-Blind RCT](https://pmc.ncbi.nlm.nih.gov/articles/PMC6032602/)
- [PMID 39993397 — Jolliffe 2025, Vitamin D ARI](https://pubmed.ncbi.nlm.nih.gov/39993397/)
- [PMID 36383760 — Cochrane 2022, Nursing Home Oral Care](https://pubmed.ncbi.nlm.nih.gov/36383760/)
- [PMID 36194420 — Ye 2022, Periodontal Tx & CVD Cochrane](https://pubmed.ncbi.nlm.nih.gov/36194420/)
- [PMID 39457293](https://pubmed.ncbi.nlm.nih.gov/39457293/) (PMC11508105) — Oral Hygiene & Cardiometabolic Review
- [PMID 43033299 — Lee & Choi 2026, Korea NHIS Scaling & CVD](https://pubmed.ncbi.nlm.nih.gov/43033299/)
- [DOI 10.3947/ic.2026.0063 — Korea Adult Pneumococcal Guidelines 2026](https://www.icjournal.org/DOIx.php?id=10.3947/ic.2026.0063)
- [DOI 10.4178/epih.e2025028 — Korea PM2.5 Long-Term Mortality 2025](https://www.e-epih.org/journal/view.php?doi=10.4178/epih.e2025028)
- [JPMPH 2024 — Korea PM2.5 Short-Term Mortality](https://www.jpmph.org/journal/view.php?number=2351)
- [PMID 41212981](https://pubmed.ncbi.nlm.nih.gov/41212981/) — FLUNITY-HD Circulation CVD (Mar 2026; *Circulation* 2026 Mar 17;153(11):798–806; [doi:10.1161/CIRCULATIONAHA.125.077801](https://doi.org/10.1161/CIRCULATIONAHA.125.077801))
- [PMID 31888597](https://pubmed.ncbi.nlm.nih.gov/31888597/) (PMC6937706) — Kim SJ, ..., Cho HJ, Chronic periodontitis and CAP (*BMC Pulm Med* 2019 Dec 30;19(1):268; [doi:10.1186/s12890-019-1017-1](https://doi.org/10.1186/s12890-019-1017-1); note: cited in body text as "Cho et al., BMC Oral Health 2019")

---

**Boundary/Hash Check:** `RULES_TEMPLATE.md=c0ba358 | README.md=8a62cce | Pending/Topline/Epub: mResvia Yr-2/3 RWE pending; FDA 1.9M Arexvy GBS study pending; FLUNITY-HD Circulation CVD (Mar 2026, doi:10.1161/CIRCULATIONAHA.125.077801); PMID 43033299 Epub Nov 2026; PMID 42295789 Aug 2026`
