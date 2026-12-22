# Track 8 — `FINAL_SYNTHESIS.md`: Adult Respiratory Vaccines, Air Quality & Oral Prevention

**Status:** VERIFIED (Independent Audit Passed · December 2026) | **Date:** December 22, 2026 | **Governance:** `RULES_TEMPLATE.md` (`c0ba358`)  
**Prior Verified Rounds:** `RV001` ([`a9efc8e`](https://github.com/NewtechforLife/TH-Lab-Gemini/blob/a9efc8e/track-8-respiratory-air-oral-prevention/RV001-landscape-and-master-ledger/report.md), 16 rows) | `RV002` ([`31b2be0`](https://github.com/NewtechforLife/TH-Lab-Gemini/blob/31b2be0/track-8-respiratory-air-oral-prevention/RV002-korea-nip-flu-cea-pcv-and-rsv/report.md), 5 re-scored rows)

> **Scope:** Single-file Track 8 synthesis (`track-8-respiratory-air-oral-prevention/FINAL_SYNTHESIS.md`). No edits to `RV001`, `RV002`, `README.md`, `llms.txt`, or `RULES_TEMPLATE.md`.

## Pre-Commit 2-Line Audit Gate

1. **Rubric Gate:** 16 non-overlapping entries (`RV-01`–`RV-16`) with all 5 explicit rubric columns (`30/20/20/20/10`), exact Markdown separator counts, verified sums, Tiers (`T1 ≥ 75`, `T2 55–74`, `T3 < 55`), and deltas vs. `RV001` (`a9efc8e`).
2. **Source Gate:** All PMIDs, DOIs, NCTs, PMC IDs, and regulatory links come directly from primary sources in `## Verified Primary Sources`. Cross-track citation fix resolved: `RV001` `"Cho et al., BMC Oral Health 2019"` maps to **`PMID:31888597`** (*Kim SJ, Kim K, Choi S, Chang J, Kim SM, Park SM, Cho HJ*, *BMC Pulm Med* 2019 Dec 30;19(1):268; `PMC6937706`; `doi:10.1186/s12890-019-1017-1`).

## Executive Summary & Tier Distribution

Reconciling `RV001` (`a9efc8e`) with `RV002`'s Korea NIP CEA, pneumococcal serotype, and RSV durability/GBS reassessments (`31b2be0`) moves **HD-IIV (`RV-02`) +2 points (88→90, T1)** and **protein RSV (`RV-06`) −1 point (76→75, T1)**; `RV-03` (83), `RV-04` (80), `RV-08` (71), and the other 11 entries stay unchanged.

| Tier | Band | Count | Share | Entries |
| :--- | :---: | ---: | ---: | :--- |
| **T1** | ≥ 75 | 6 | 37.5% | `RV-01` (92), `RV-02` (90), `RV-03` (83), `RV-04` (80), `RV-05` (77), `RV-06` (75) |
| **T2** | 55–74 | 6 | 37.5% | `RV-07` (73), `RV-08` (71), `RV-09` (66), `RV-10` (63), `RV-11` (61), `RV-12` (56) |
| **T3** | < 55 | 4 | 25.0% | `RV-13` (53), `RV-14` (53), `RV-15` (44), `RV-16` (41) |

- **T1 (hard-outcome anchors):** **Smoking cessation** (92; `LHS` 14.5-yr mortality ↓) leads overall; **HD-IIV** (90; `FLUNITY-HD` n=466,320) leads vaccines ahead of **PCV20/PCV21** (83), **RIV4/adjuvanted flu** (80), **COPD pulmonary rehab** (77), and **protein RSV** (75; tempered by FDA GBS warning).
- **T2 (conditional/surrogate-limited):** **COVID-19 boosters** (73), **mResvia** (71; faster waning, 0.3% RWE share), **HEPA filtration** (66), **LTC/hospital oral care** (63), **N95/KF94 masks** (61), and **dental scaling** (56; healthy-user bias).
- **T3 (null/low-value benchmarks):** **Vitamin D** for ARI (53), **flossing** for CVD (53), **intensive periodontal tx** for CVD (44), and **asymptomatic COPD spirometry** (41; USPSTF Grade D).

## Reconciled Master Scoring Ledger (16 Entries)

Weights: `Hard Outcome (30)` | `Bias Res. (20)` | `Safety (20)` | `Cost/Scale (20)` | `Impact (10)`. `RV002` (`31b2be0`) scores govern `RV-02`, `RV-03`, `RV-04`, `RV-06`, `RV-08`; `RV001` (`a9efc8e`) governs all others.

| ID | Intervention / Strategy | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Δ vs. RV001 | Tier | Key Evidence & L-xxx Flags |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | --- |
| RV-01 | Smoking cessation (behavioral + rx) | 28 | 18 | 18 | 18 | 10 | 92 | 0 | T1 | LHS 14.5-yr mortality ↓ (`PMID:15710956`); `L-031` |
| RV-02 | High-dose flu (HD-IIV, ≥65 y) | 28 | 18 | 18 | 17 | 9 | 90 | +2 | T1 | FLUNITY-HD HF 21.3%, CVD 6.6% (`PMID:41212981`); `Gong 2026`; `L-006`, `L-031` |
| RV-03 | PCV20 / PCV21 conjugate | 24 | 15 | 19 | 17 | 8 | 83 | 0 | T1 | CAPiTA (`PMID:25785969`); KSID 2026 equal rec; serotype 4 gap; `L-022`, `L-031` |
| RV-04 | RIV4 & adjuvanted flu | 23 | 16 | 18 | 15 | 8 | 80 | 0 | T1 | RIV4 > SD-IIV4 (`PMID:28636855`); no HD-TIV H2H; `PMC11085998`; `L-006` |
| RV-05 | Pulmonary rehab (COPD) | 22 | 15 | 19 | 13 | 8 | 77 | 0 | T1 | Cochrane QoL/dyspnea (`PMID:25705944`); `L-031` |
| RV-06 | Protein RSV: Arexvy / Abrysvo | 24 | 16 | 14 | 14 | 7 | 75 | -1 | T1 | 3-season VE 62.9% (`PMID:40245915`); FDA GBS ~7–9/M; `L-006`, `L-031` |
| RV-07 | Updated COVID-19 boosters | 20 | 13 | 17 | 16 | 7 | 73 | 0 | T2 | TND RWE (`PMID:42295789`); `L-031`, `L-032` |
| RV-08 | mRNA RSV: mResvia | 19 | 15 | 17 | 14 | 6 | 71 | 0 | T2 | 8.6 mo ≥3 sx 61.1% (`PMC11574772`); 0.3% RWE share; `L-006`, `L-022` |
| RV-09 | Indoor HEPA filtration (PM2.5) | 11 | 15 | 19 | 15 | 6 | 66 | 0 | T2 | JACC 2025: ↓ SBP ~3 mm Hg; no CVD RCT (`PMID:40767818`); `L-022` |
| RV-10 | LTC / hospital oral hygiene | 14 | 10 | 18 | 15 | 6 | 63 | 0 | T2 | Cochrane 6 RCTs (n=6,244), high RoB (`PMID:36383760`); `L-022` |
| RV-11 | N95 / KF94 masking | 10 | 11 | 16 | 18 | 6 | 61 | 0 | T2 | ↓ airway inflammation (`PMC6032602`); severe COPD caution; `L-022`, `L-031` |
| RV-12 | Preventive dental scaling | 10 | 7 | 18 | 16 | 5 | 56 | 0 | T2 | Korea NHIS HR 0.85/0.68 (`PMID:43033299`); `L-022`, `L-032` |
| RV-13 | Routine Vitamin D for ARI | 4 | 15 | 18 | 14 | 2 | 53 | 0 | T3 | 2025 meta-analysis CI crosses 1.00 (`PMID:39993397`); `L-022` |
| RV-14 | Daily flossing for CVD/stroke | 6 | 6 | 19 | 19 | 3 | 53 | 0 | T3 | Local plaque only; CVD confounded (`PMID:39457293`); `L-022`, `L-032` |
| RV-15 | Intensive perio tx for CVD | 6 | 9 | 15 | 11 | 3 | 44 | 0 | T3 | Cochrane 2022: 2 high-RoB RCTs (`PMID:36194420`); `L-022` |
| RV-16 | Asymptomatic COPD spirometry | 5 | 12 | 11 | 10 | 3 | 41 | 0 | T3 | USPSTF Grade D; overdiagnosis ≥70 y (`PMID:27046365`); `L-032`, `L-033` |

## Korea / East Asia & Global Clinical / Policy Synthesis

### 1. NIP `HD-IIV` Cost-Effectiveness & Cardiorespiratory Impact
`FLUNITY-HD` (`NCT06506812`; pooled `DANFLU-2`/`GALFLU`, n=466,320 ≥65 y) showed HD-IIV (60 μg HA) beat SD-IIV (15 μg) on flu/pneumonia hospitalization (rVE **8.8%**, 1.7–15.5; `PMID:41115437`), cardiorespiratory (**6.3%**), lab-confirmed flu (**31.9%**), all-cause (**2.2%**), CVD (**6.6%**; `PMID:41212981`), and heart-failure hospitalization (**21.3%**, 7.6–33.0), with null all-cause mortality (rVE 1.2%, p=0.38). A Dec 2026 *Eur Heart J* HF subgroup analysis (`ehag709`) reported **NNV=179** with HF vs. **801** without. Primary heterogeneity (p=0.055) and Sanofi funding (`L-006`) apply.

In Korea's ≥65 y NIP (~82.5–84.3% coverage; trivalent from 2025–26), `Gong 2026` (*Korean J Clin Pharm*) estimated **KRW 5.42M/QALY** (≥65 y) and **KRW 1.47M/QALY** (≥75 y, 14,760 hosp. averted) for HD-TIV vs. aTIV (up to ~7× aTIV price KRW 30,000), tempered by 3 Sanofi-aventis Korea authors and no H2H RCT (`L-006`). `Nham 2023` (`PMC10653759`) placed HD-QIV vs. SD-QIV at **USD 6,468–7,902/QALY**; `aQIV` (`PMC11085998`) cut disease costs by USD 13.4M while adding USD 21.9M program spend. **Policy:** Prioritize **≥75 y and CVD/HF** cohorts first while awaiting independent tender-price H2H CEA.

### 2. `PCV21` / `PCV20` & Serotype 4 Gap
Korean adult IPD (2019–21; `PMC12511744`, `PMID:38183392`; serotypes 3 and 19A dominant) showed coverage of **PCV13 31.9%**, **PCV15 36.2%**, **PCV20 54.3%**, **PPSV23 58.6%**, and **non-vaccine 41.4%**. MFDS approved `PCV21` (`CAPVAXIVE`, Aug 27, 2025), adding 8 unique serotypes (~85% vs. ~54% US ABCs ≥65 y; `MMWR 2025;74:1–8`) but **omitting serotype 4** (re-emerging in Western US high-risk adults). KSID 2026 (`doi:10.3947/ic.2026.0063`) endorses **PCV21, PCV20, or PCV15→PPSV23 equally** for ≥65 y and high-risk 19–64 y. Because all three rely on OPA immunobridging (`L-022`), updated KDCA adult IPD serotype 4 data are decisive.

### 3. `RSV` GBS Safety vs. 3-Season Durability
`AReSVi-006` 3-season data (`PMID:40245915`) confirm single-dose **Arexvy** efficacy of **62.9%** (97.5% CI 46.7–74.8; 30.6 mo) with no Yr-2 revaccination benefit. **Abrysvo** (`RENOIR`, `PMC11777579`) kept **81.5%** 2-season efficacy (≥3 sx), whereas **mResvia** (`PMC11574772`) waned to 61.1% at 8.6 mo (~34% mo 18) with **0.3%** (3/953) share in `JAMA 2025` RWE (`PMC12398767`: **69%** same-season vs. **48%** prior-season hosp VE; IC 30%, CVD 56%). On **Jan 7, 2025**, FDA added GBS warnings (~**9/M `Abrysvo`**, ~**7/M `Arexvy`** excess cases, 1–42 d); causality is unproven and **benefits continue to outweigh risks** (CDC: single lifetime dose).

### 4. Air Quality, Oral Prevention & Cross-Track Fix
Korean PM2.5 drives **10,814 short-term** (2010–19, *JPMPH* 2024) and **5,241→5,696 long-term** excess deaths in older adults (*Epidemiol Health* 2025). **HEPA** (`RV-09`) and **N95/KF94** (`RV-11`) lack hard CVD RCTs (`L-022`). **NHIS dental scaling** (`RV-12`, `PMID:43033299`) showed CVD HR reductions only without periodontitis—healthy-user bias (`L-032`). **Resolved Citation Fix:** `RV001`'s `"Cho et al., BMC Oral Health 2019"` CAP reference is **`PMID:31888597`** (*Kim SJ et al.*, *BMC Pulm Med* 2019;19(1):268; null periodontitis–CAP association).

## Bias & Evidence Flags (`RULES_TEMPLATE.md`)
- **`L-006` (Sponsor/COI):** Industry sponsorship in `FLUNITY-HD`, RIV4, RSV Phase 3, and `Gong 2026`; independent FDA/CDC surveillance weighted higher.
- **`L-022` (Hard Outcomes vs. Surrogates):** Penalizes OPA bridging (`PCV20/21`), waning LRTI (`mResvia`), SBP/inflammation markers (`HEPA`/`N95`), and dental surrogates.
- **`L-031` (Real-World Benefit):** Centers scoring on hospitalization/mortality reductions, RWE waning (`IC`/`CVD`), and durable smoking cessation.
- **`L-032` (Screening/Healthy-User Bias):** Flags healthy-user/healthy-vaccinee confounding in scaling–CVD, flossing, flu–dementia, and booster cohorts.
- **`L-033` (Overdiagnosis/Harms):** Penalizes asymptomatic COPD spirometry (USPSTF Grade D) in never-smokers ≥70 y.

## Open Post-2026 Watch Items
1. **FDA RSV GBS PMRs:** **1.5M (`Abrysvo`)** and **1.9M ≥50 y (`Arexvy`)** postmarketing safety cohorts.
2. **`mResvia` Yr 2–3 RWE:** Multi-season durability (**`PMC13717415`** = single-season 2025–26 VA baseline).
3. **KDCA 2024–26 Adult IPD Serotype 4:** Guides `PCV21` vs. `PCV20` selection in high-risk adults.
4. **Non-Industry Korea Flu CEA:** H2H HD-TIV vs. aTIV vs. RIV4 using KDCA tender prices and `FLUNITY-HD` HF/CVD rVEs.
5. **Hard-Endpoint Air/Oral RCTs:** East Asian HEPA CVD-event trials and standardized LTC oral-care cluster RCTs.

## Verified Primary Sources
- [PMID:15710956 — Lung Health Study](https://pubmed.ncbi.nlm.nih.gov/15710956/) | [PMID:25119609 — DiazGranados HD-IIV](https://pubmed.ncbi.nlm.nih.gov/25119609/) | [PMID:28636855 — RIV4](https://pubmed.ncbi.nlm.nih.gov/28636855/)
- [PMID:41115437 — FLUNITY-HD Lancet](https://pubmed.ncbi.nlm.nih.gov/41115437/) | [NCT06506812](https://clinicaltrials.gov/study/NCT06506812) | [PMID:41212981 — FLUNITY-HD Circulation CVD](https://pubmed.ncbi.nlm.nih.gov/41212981/)
- [Eur Heart J 2026 — FLUNITY-HD HF (`ehag709`)](https://doi.org/10.1093/eurheartj/ehag709)
- [Gong 2026 — Korea HD-TIV CEA](https://www.ekjcp.org/journal/view.html?doi=10.24304/kjcp.2026.36.1.30) | [PMC10653759 — Nham 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10653759/) | [PMC11085998 — aQIV CEA](https://pmc.ncbi.nlm.nih.gov/articles/PMC11085998/)
- [PMID:25785969 — CAPiTA](https://pubmed.ncbi.nlm.nih.gov/25785969/) | [Song 2026 — KSID PCV](https://www.icjournal.org/DOIx.php?id=10.3947/ic.2026.0063) | [PMC12511744](https://pmc.ncbi.nlm.nih.gov/articles/PMC12511744/) | [PMID:38183392](https://pubmed.ncbi.nlm.nih.gov/38183392/) | [CDC MMWR 2025](https://www.cdc.gov/mmwr/volumes/74/wr/mm7401a1.htm)
- [PMID:40245915 — AReSVi-006 3-Season](https://pubmed.ncbi.nlm.nih.gov/40245915/) | [PMC11777579 — RENOIR 2-Season](https://pmc.ncbi.nlm.nih.gov/articles/PMC11777579/) | [PMC12398767 — JAMA 2025 RSV VE](https://pmc.ncbi.nlm.nih.gov/articles/PMC12398767/)
- [PMC11574772 — mResvia](https://pmc.ncbi.nlm.nih.gov/articles/PMC11574772/) | [PMC13717415 — VA Baseline](https://pmc.ncbi.nlm.nih.gov/articles/PMC13717415/) | [FDA MRESVIA](https://www.fda.gov/vaccines-blood-biologics/vaccines/mresvia) | [FDA GBS 2025](https://www.fda.gov/vaccines-blood-biologics/safety-availability-biologics/fda-requires-guillain-barre-syndrome-gbs-warning-prescribing-information-rsv-vaccines-abrysvo-and)
- [PMID:42295789 — COVID-19 VE](https://pubmed.ncbi.nlm.nih.gov/42295789/) | [PMID:25705944 — COPD Rehab](https://pubmed.ncbi.nlm.nih.gov/25705944/) | [PMID:27046365 — USPSTF COPD](https://pubmed.ncbi.nlm.nih.gov/27046365/)
- [PMID:40767818 — HEPA JACC](https://pubmed.ncbi.nlm.nih.gov/40767818/) | [PMC6032602 — N95 RCT](https://pmc.ncbi.nlm.nih.gov/articles/PMC6032602/) | [epih.e2025028](https://www.e-epih.org/journal/view.php?doi=10.4178/epih.e2025028) | [JPMPH 2024](https://www.jpmph.org/journal/view.php?number=2351)
- [PMID:39993397 — Vit D ARI](https://pubmed.ncbi.nlm.nih.gov/39993397/) | [PMID:36383760 — LTC Oral](https://pubmed.ncbi.nlm.nih.gov/36383760/) | [PMID:36194420 — Perio CVD](https://pubmed.ncbi.nlm.nih.gov/36194420/) | [PMID:39457293](https://pubmed.ncbi.nlm.nih.gov/39457293/) | [PMID:43033299 — NHIS Scaling](https://pubmed.ncbi.nlm.nih.gov/43033299/)
- [PMID:31888597 — Kim SJ et al., *BMC Pulm Med* 2019;19(1):268 (`PMC6937706`)](https://pubmed.ncbi.nlm.nih.gov/31888597/) *(RV001 `"Cho et al., BMC Oral Health 2019"` fix)*

**Boundary/Hash Check:** `RV001=a9efc8e | RV002=31b2be0 | RULES_TEMPLATE.md=c0ba358 | Pending/Topline/Epub: FDA 1.5M Abrysvo & 1.9M Arexvy GBS PMR pending; mResvia Yr 2–3 RWE pending (baseline PMC13717415); KDCA 2024–26 adult IPD serotype 4 pending; Gong 2026 (Mar 2026, Sanofi COI); Song 2026 (Sep 2026, Epub Aug 27, 2026); FLUNITY-HD Circulation CVD (Mar 2026, Epub Nov 10, 2025); Eur Heart J HF (Dec 7, 2026, Vol. 47, Issue 46, pp. 6978–6983, Epub Aug 29, 2026, ehag709); FDA MRESVIA BL 125796/127 (Aug 7, 2026); PMID 43033299 (Epub Nov 2026); PMID 42295789 (Aug 2026).`
