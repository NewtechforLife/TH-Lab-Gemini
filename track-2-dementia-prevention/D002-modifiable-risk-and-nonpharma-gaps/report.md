# D002 — Additional Modifiable Dementia Risk Factors & Non-Pharmacological Prevention Gaps

> **Track:** `track-2-dementia-prevention/` (Track 2 of TH-Lab-Gemini)
> **Status:** Deep-Dive Falsification Review & Updated Ledger (as of December 2026)
> **Framework:** Universal rules `L-001`–`L-034` (focus: `L-031`, `L-032`, `L-033`, `L-022`)
> **Disclaimer:** Research synthesis only — not medical advice. Licensed under CC BY 4.0.

---

## 1. Executive Summary

Building on **`D001`**, this review stress-tests **five additional low-cost, modifiable prevention axes** highlighted by the 2024 *Lancet* Commission update and 2025–2026 literature: (1) **Sleep / Obstructive Sleep Apnea (CPAP)**, (2) **Vision Loss / Cataract Surgery**, (3) **Metabolic / Diabetes Control (SGLT2i vs. Metformin; LDL-C genetic validation)**, (4) **Social Isolation & Depression Mitigation**, and (5) **Periodontal Inflammation & Ambient PM2.5 Mitigation**.

### Headline Conclusions (December 2026)
- **One New Tier 1 Entry:** **Cataract Surgery / Vision Restoration (76/100)** joins the Tier 1 shortlist alongside Intensive BP Control (90), Structured Multidomain Lifestyle (79), Shingrix (76), and Hearing Aids (76). It is safe, low-cost at scale (including in LMIC surgical outreach), cuts falls by roughly one-third, and normalizes elevated dementia risk associated with untreated cataracts — though ethical constraints prohibit a blinded RCT (`L-032` observational residual confounding remains).
- **Strong Tier 2 Metabolic Lead (Distinct from Failed `EVOKE`):** In a 2025 matched cohort of ~150k T2D patients, **SGLT2 inhibitors** outperformed metformin on all-cause dementia (**aHR 0.80**, 95% CI 0.76–0.84) — earning **68/100** (Tier 2). Meanwhile, **2025 Mendelian randomization of 1M individuals** strengthened causal support for lifelong **non-HDL-C / LDL-C lowering** (`HMGCR`, `NPC1L1`, `CETP`), reinforcing `D001`'s Statins entry (67/100) without overstating late-life RCT certainty.
- **High Reverse-Causation & Adherence Penalties (`L-032`, `L-031`):**
  - **CPAP for OSA (65/100):** RCTs improve processing speed and sleepiness, but long-term incident-dementia prevention RCTs are absent and real-world adherence (~4.99 hrs/night in trials; often lower outside clinics) is a major implementation bottleneck.
  - **Social Isolation / Depression (65/100):** Meta-analyses link loneliness to +31% dementia risk (HR 1.306), and causal modeling shows social isolation operates independently of loneliness — yet prodromal dementia drives withdrawal years before diagnosis (**severe reverse-causation risk, `L-032`**).
  - **Periodontitis Care (60/100)** & **PM2.5 Mitigation (59/100):** Robust observational signals (+14% minimum dementia risk across 4.5–26.9 μg/m³ PM2.5; HR 1.15–2.85 severe periodontitis) with zero biological harm, but no individual dementia-incidence RCTs and heavy SES/policy confounding.

---

## 2. Falsification-First Domain Reviews & `L-031` Real-World Impact Check

### 2.1 Sleep & Obstructive Sleep Apnea (CPAP / Sleep Hygiene / CBT-I)
- **Evidence:** Observational cohorts link OSA to **+33% higher all-cause dementia** and **+45% higher AD risk**. An RCT meta-analysis (*Cranio* May 2026, PubMed 41157896) confirms CPAP (mean 4.99 hrs/night, 95% CI 4.69–5.30) significantly improves daytime sleepiness, processing speed, visual search, and anxiety — **short-term cognitive domains, not long-term dementia incidence (`L-022`)**.
- **Falsification & Bias (`L-032`, `L-033`):** Healthy-adherer bias strongly inflates CPAP observational comparisons. Poor mask tolerance causes high real-world dropout; hardware and sleep-study costs limit LMIC scalability compared with pills or vaccines.
- **`L-031` Impact Verdict:** High value for symptomatic OSA (sleepiness, BP/cardiovascular risk), moderate-to-low as a standalone scalable dementia prevention program until cheaper home diagnostics and adherence support mature. **Score: 65/100 (Tier 2).**

### 2.2 Vision Loss / Cataract Surgery
- **Evidence:** Added as a modifiable risk factor by the 2024 *Lancet* Commission. Vision impairment raises dementia risk (meta-analysis RR **1.47**, 95% CI 1.36–1.60). Meta-analysis of cataract extraction (PMC11623179) showed all-cause dementia HR **0.85** overall (95% CI 0.68–1.06, NS; **HR 0.70, *P* < 0.0001** in *APOE ε4*-adjusted studies), Alzheimer's disease HR **0.58** (95% CI 0.36–0.93, *P* = 0.025), and MCI HR **0.79** (95% CI 0.65–0.97, *P* = 0.023). Crucially, cataract surgery also reduces falls by ~33% in adults >65.
- **Falsification & Bias (`L-032`):** Because withholding cataract surgery is unethical, no blinded dementia RCT exists. Healthier, wealthier patients disproportionately undergo surgery — partially explaining large effect sizes (~30% in prospective US cohorts).
- **`L-031` Impact Verdict:** One-time outpatient procedure, transformative visual/fall-prevention co-benefits, and established high-volume LMIC delivery models make it a top real-world buy. **Score: 76/100 (Tier 1).**

### 2.3 Metabolic / Diabetes Control (SGLT2i vs. Metformin; LDL-C Lowering)
- **SGLT2i vs. Metformin (Separate from Failed `EVOKE` Semaglutide):** In a matched active-comparator study of **74,975 pairs** with T2D (*Diabetes & Metabolism* July 2025, PubMed 40268162), SGLT2i initiation was associated with lower all-cause dementia than metformin (**2.7% vs. 6.9%; aHR 0.80**, 95% CI 0.76–0.84), including AD (**aHR 0.76**), VaD (**aHR 0.87**), and mortality (**aHR 0.92**), with strongest signals at age ≥80.
  - **Bias Audit (`L-032`):** Active-comparator design reduces *some* healthy-user bias, but newer-drug prescribing preference and unmeasured frailty/SES remain risks; randomized dementia-endpoint confirmation is still lacking.
  - **`L-031` Impact Verdict:** High co-benefit (heart failure, CKD, mortality) and declining generic prices. **Score: 68/100 (Tier 2).**
- **LDL-C Lowering (Statin / Non-HDL-C Causal Anchor):** Mendelian randomization and meta-analyses of **1 million individuals** (*Alzheimer's & Dementia* Oct 2025, PubMed 41059729) show variants mimicking `HMGCR`, `NPC1L1`, and `CETP` inhibition lower dementia risk via lifelong reduced non-HDL-C. This strengthens mechanistic plausibility for `D001`'s **Statins (67/100)** entry without changing the clinical fact that short-term late-life statin RCTs remain neutral.

### 2.4 Social Isolation, Depression Treatment & Cognitive Reserve
- **Evidence:** Meta-analysis of 21 longitudinal cohorts (*n* = 608,561, *Nature Mental Health* 2024, PMC11722644) found loneliness increases dementia risk by **31%** (HR **1.306**, 95% CI 1.197–1.426; individual-cohort subgroup HR **1.180**). Causal-inference modeling (*J Gerontol B* 2025, Hale et al.) showed **social isolation** accelerates cognitive decline largely independently of subjective loneliness (which mediated only ~6%).
- **Falsification & Bias (`L-032`):** Highest **reverse-causation vulnerability** in Track 2. Preclinical AD and cerebrovascular disease cause apathy, social withdrawal, and late-life depressive symptoms 5–10 years *before* formal diagnosis. Publication heterogeneity is high (*I*² = 87.0%).
- **`L-031` Impact Verdict:** Safe, zero-toxicity, high quality-of-life co-benefit through community centers and peer programs (as leveraged inside `FINGER`/`US POINTER`), though standalone causal effect size on dementia incidence is likely modest. **Score: 65/100 (Tier 2).**

### 2.5 Chronic Periodontal Inflammation & Ambient PM2.5 Mitigation
- **Periodontitis (Oral Health):** 2025 meta-analysis (*J Evid Based Dent Pract*, PubMed 40335202) linked severe periodontitis (not mild) to higher dementia risk (OR **2.85**; cohort HR **1.15**, 95% CI 1.04–1.27; AD OR **6.87**, wide CI), reinforced by 10-year Hisayama Study findings (*J Clin Periodontol* Aug 2026). **Bias:** No dementia RCT; heavy SES and healthcare-utilization confounding (`L-032`). **Score: 60/100 (Tier 2).**
- **Ambient PM2.5 Mitigation:** Burden of Proof meta-analysis across 28 longitudinal cohorts (*Nature Aging* March 2025) found a conservative **minimum +14% dementia risk** across 4.5–26.9 μg/m³ vs. 2.0 μg/m³ (2-star overall; 3-star AD), and a 2026 meta-analysis (PMC12913067) estimated **HR 1.24 per 5 μg/m³ PM2.5** for AD. **Bias/Scale (`L-031`):** Compelling population-level policy target with massive cardiopulmonary co-benefits, but zero individual clean-air dementia RCTs and high structural cost/policy dependency. **Score: 59/100 (Tier 3).**

---

## 3. Updated Combined Track 2 Master Ledger (`D001` + `D002`, 18 Interventions)

*Rubric (0–100):* Hard-Endpt (30) · Safety (20) · Cost/Scale (20) · Mech (10) · Bias Res. (10) · Impl. (10). **Tier 1 ≥ 75 · Tier 2: 60–74 · Tier 3 / Benchmark < 60.**

| Rank | Intervention | Source | Hard-Endpt (30) | Safety (20) | Cost/Scale (20) | Mech (10) | Bias Res. (10) | Impl. (10) | **Total** | Tier |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | **Intensive BP Control** (`CRHCP` / `SPRINT-MIND`) | `D001` | 27 | 17 | 19 | 9 | 9 | 9 | **90** | **Tier 1** |
| 2 | **Structured Multidomain Lifestyle** (`FINGER` / `US POINTER`) | `D001` | 22 | 20 | 14 | 8 | 7 | 8 | **79** | **Tier 1** |
| 3 | **Shingrix** (Recombinant Zoster / AS01) | `D001` | 18 | 18 | 14 | 9 | 8 | 9 | **76** | **Tier 1** |
| 4 | **Hearing Aids** (`ACHIEVE` — High-Risk) | `D001` | 21 | 19 | 14 | 7 | 7 | 8 | **76** | **Tier 1** |
| 5 | **Cataract Surgery / Vision Restoration** | **`D002`** | 17 | 19 | 18 | 8 | 5 | 9 | **76** | **Tier 1** |
| 6 | **Arexvy** (RSV / AS01 Platform) | `D001` | 15 | 18 | 13 | 8 | 6 | 9 | **69** | **Tier 2** |
| 7 | **ARBs vs. ACEi** (Class Selection) | `D001` | 12 | 17 | 19 | 7 | 4 | 9 | **68** | **Tier 2** |
| 8 | **SGLT2i vs. Metformin** (T2D Control) | **`D002`** | 14 | 16 | 16 | 8 | 5 | 9 | **68** | **Tier 2** |
| 9 | **Statins / LDL-C Lowering** (+2025 MR note) | `D001` | 12 | 16 | 19 | 7 | 4 | 9 | **67** | **Tier 2** |
| 10 | **Routine Adult Vaccines** (Flu / Tdap / Pneumo) | `D001` | 11 | 18 | 19 | 6 | 3 | 9 | **66** | **Tier 2** |
| 11 | **OSA Treatment — CPAP** | **`D002`** | 14 | 18 | 13 | 8 | 5 | 7 | **65** | **Tier 2** |
| 12 | **Social Isolation & Depression Mitigation** | **`D002`** | 11 | 20 | 16 | 7 | 3 | 8 | **65** | **Tier 2** |
| 13 | **Micro-dose Lithium** (`LATTICE` 2026) | `D001` | 9 | 14 | 18 | 8 | 6 | 5 | **60** | **Tier 2** |
| 14 | **Periodontal Disease Management** | **`D002`** | 8 | 19 | 15 | 7 | 3 | 8 | **60** | **Tier 2** |
| 15 | **Ambient PM2.5 Mitigation** | **`D002`** | 9 | 20 | 12 | 8 | 5 | 5 | **59** | **Tier 3** |
| 16 | **PDE5 Inhibitors** (Sildenafil / Tadalafil) | `D001` | 8 | 14 | 16 | 7 | 2 | 6 | **53** | **Tier 3** |
| 17 | **GLP-1 / Oral Semaglutide** (`EVOKE`/`EVOKE+`) | `D001` | 5 | 13 | 6 | 8 | 9 | 7 | **48** | **Tier 3** |
| 18 | **Anti-Amyloid mAbs** (Lecanemab / Donanemab) | `D001` | 19 | 7 | 2 | 8 | 6 | 4 | **46** | **Benchmark** |

*Note: **No new universal rule added** in `D002` — existing Track 1 rules (`L-001`–`L-034`, especially `L-032` reverse causation and `L-022` surrogate disconnect) already cover every failure mode encountered.*

---

## 4. Verified Primary Sources

1. **OSA / CPAP RCT Meta-Analysis:** *Effect of continuous positive airway pressure on cognitive impairment associated with obstructive sleep apnea: A systematic review and meta-analysis of randomized controlled trials.* **Cranio** 2026 May;44(3):556–570. [PubMed 41157896](https://pubmed.ncbi.nlm.nih.gov/41157896/)
2. **Vision Impairment & Cataract Surgery Meta-Analysis:** *Association of cataract surgery with risk of dementia: a meta-analysis.* [PMC11623179](https://pmc.ncbi.nlm.nih.gov/articles/PMC11623179/) | [Vision Loss & Lancet Commission Summary (Healio, Dec 2025)](https://www.healio.com/news/ophthalmology/20251126/cataract-surgery-lessens-risk-development-and-burden-of-dementia)
3. **SGLT2i vs. Metformin Matched Cohort:** *Comparative study of SGLT2 inhibitors and metformin: Evaluating first-line therapies for dementia prevention in type 2 diabetes.* **Diabetes & Metabolism** 2025 Jul;51(4):101655. [PubMed 40268162](https://pubmed.ncbi.nlm.nih.gov/40268162/)
4. **LDL-C / Cholesterol-Lowering Drug Targets (MR, 1M individuals):** *Cholesterol-lowering drug targets reduce risk of dementia: Mendelian randomization and meta-analyses of 1 million individuals.* **Alzheimer's & Dementia** 2025 Oct;21(10):e70638. [PubMed 41059729](https://pubmed.ncbi.nlm.nih.gov/41059729/)
5. **Loneliness Meta-Analysis (>600k individuals):** Luchetti M, et al. *A Meta-analysis of Loneliness and Risk of Dementia using Longitudinal Data from >600,000 Individuals.* **Nature Mental Health** 2024;2(11):1350–1361. [PMC11722644](https://pmc.ncbi.nlm.nih.gov/articles/PMC11722644/)
6. **Social Isolation vs. Loneliness Causal Modeling:** Hale JM, Lorenti A, Cunningham SA. *Disentangling social isolation, loneliness, and later-life cognitive function for older adults in the United States.* **J Gerontol B** 2025;gbaf254. [News-Medical Summary](https://www.news-medical.net/news/20251217/Social-isolation-emerges-as-a-key-independent-risk-factor-for-cognitive-decline.aspx)
7. **Periodontitis & Dementia Meta-Analysis / Hisayama Study:** **J Evid Based Dent Pract** 2025 Jun;25(2):102094. [PubMed 40335202](https://pubmed.ncbi.nlm.nih.gov/40335202/) | [Hisayama 10-yr Study (*J Clin Periodontol*, Aug 2026)](https://www.dental-tribune.com/news/poor-periodontal-health-linked-to-higher-dementia-risk-in-ten-year-japanese-study/)
8. **PM2.5 Air Pollution Burden of Proof:** **Nature Aging** 2025 Mar;5(5):897–908. [ResearchGate](https://www.researchgate.net/publication/390068446_A_systematic_review_with_a_Burden_of_Proof_meta-analysis_of_health_effects_of_long-term_ambient_fine_particulate_matter_PM25_exposure_on_dementia) | [2026 Ambient Particulate Matter Meta-Analysis (PMC12913067)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12913067/)
