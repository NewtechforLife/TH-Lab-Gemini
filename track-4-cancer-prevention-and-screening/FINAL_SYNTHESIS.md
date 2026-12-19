# Track 4 Final Synthesis: Cancer Primary Prevention & Low-Cost Early Screening (`C001`–`C004`)

> **Status: VERIFIED (Independent Audit Passed · December 2026)**  
> **Repository:** `TH-Lab-Gemini` (`track-4-cancer-prevention-and-screening/`)  
> **Scope:** Consolidated synthesis of 4 Track 4 reports (`C001`–`C004`) — **26 unique scored interventions & benchmarks** (Tier 1: **8** · Tier 2: **7** · Tier 3 / Deprioritized / Harm-Reversal: **11**).  
> **Governance Framework:** `L-001`–`L-034` (`methodology/LESSONS_LEARNED.md` v2.0), anchored on `L-006` (Sponsor Bias), `L-022` (Mortality vs. Surrogate Endpoints), `L-031` (Real-World Human Benefit & Impact), `L-032` (Screening & Observational Biases), and `L-033` (Overdiagnosis, False Positives & Harm Reversal).  
> **License & Disclaimer:** Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Preclinical, epidemiological, and clinical literature synthesis for research reference only — not individualized medical advice. No NotebookLM storage and no external lab outreach performed.

---

## 1. Executive Verdict

Across **26 evaluated interventions and benchmarks** spanning modifiable risk factors, vaccines, infectious-disease eradication, screening modalities, commercial liquid biopsies, and repurposed drugs, Track 4 delivers an unambiguous public-health and resource-allocation verdict:

**Low-cost, causally grounded primary prevention and established screening overwhelmingly outperform expensive blood tests and confounded repurposed generics on cancer-specific and all-cause mortality per dollar spent.**

- **Tier 1 Champions (≥ 75/100, n = 8)** rely on zero- or ultra-low-cost levers with durable RCT or multi-decade cohort proof: **Tobacco Cessation (95)**, **Single-Dose HPV Vaccine (93)**, **Universal Hepatitis B Vaccine (92)**, **Targeted *H. pylori* Eradication (84)**, **Annual FIT Colorectal Screening (84)**, **Population *H. pylori* Screen-and-Treat (81)**, **Alcohol Reduction (81)**, and **Targeted Low-Dose Aspirin in Lynch Syndrome (76)**.
- **Zero Commercial Blood Tests Have Proven Mortality Benefit (`L-022`):** Despite GRAIL’s **Galleri** securing FDA approval on December 15, 2026 (`PMA P260005`, \$799 self-pay, adjunct only), **NHS-Galleri** (`NCT05611632`, *N* = 142,250, *NEJM* Oct 2026, `PMID: 42776074`) **missed its primary endpoint** (`IRR 1.03`, 95% CI 0.92–1.14, *P* = 0.63) and misses roughly **2 of 3 cancers** overall (**46/100, Tier 3**). **Guardant Shield** (**52/100, Tier 3**, demoted from 58) costs **\$1,495** (83× FIT’s \$18), detects only **13.2%** of advanced precancerous lesions (`ECLIPSE`, `PMID: 38477985`), carries a **10.4%** false-positive rate, and triggers **net substitution harm** (up to **+13.6%** CRC deaths if 25% of FIT/colonoscopy users switch without offsetting unscreened gains; `MOSAIC`, `PMID: 39467291`). Unapproved **Cancerguard** (**41/100, Tier 3**, \$689 LDT) detects just **15.4%** of Stage I cancers (`ASCEND-2`, `PMID: 42826075`) with no tissue-of-origin call.
- **Most Repurposed Generic Claims Collapse Under Rigorous Confounding Control (`L-032`):** General-population **statins** are null across 27 RCTs (`n ≈ 175,000`, `RR 1.00`, `PMID: 22276132`; **50/100**). **Metformin** failed its landmark double-blind Phase 3 adjuvant breast cancer trial (`MA.32`, `HR 1.01/1.10`, `PMID: 35608580`; **47/100**). **GLP-1RAs** diverge between target-trial emulation (`HR 0.83`, `PMID: 40839273`) and a 50-RCT meta-analysis showing null overall cancer (`MH-OR 1.05`) alongside elevated thyroid cancer (`MH-OR 1.55`, `PMID: 40437949`; **48/100**). Only **targeted statins in chronic hepatitis B (CHB) with dyslipidemia** hold a **Tier 2** placeholder (**67/100**) pending RCT confirmation.
- **Harm Reversal Is Real (`L-033`):** The exact same low-dose aspirin that protects **Lynch syndrome** carriers (`CaPP3`, **76/100**) flips to **net harm** in healthy older adults ≥70 (`ASPREE`/`ASPREE-XT`, **34/100**). Likewise, **celecoxib** prevents colorectal adenomas (surrogate) at the cost of dose-dependent cardiovascular toxicity (`Solomon 2008`, `PMID: 18378608`; **42/100**), and **vitamin E** increased prostate cancer incidence by **17%** (`SELECT`; **28/100**).

---

## 2. Master Ranked Ledger (Track 4 Consolidated, 26 Entries)

*Rubric Weights (`RULES_TEMPLATE.md` Section 3): **Mort/Inc (30)** = Mortality / Primary Incidence RCT Strength (`L-022`) · **Bias Res. (20)** = Bias & Falsification Resistance (`L-006`, `L-032`) · **Safety (20)** = Net Safety & Overdiagnosis Profile (`L-033`) · **Cost/Scale (20)** = Cost & Global/LMIC Scalability (`L-031`) · **Impact (10)** = Actionable Human Impact · **Total (100)**.*  
*Tier Cutoffs: **Tier 1** (≥ 75) · **Tier 2** (55–74) · **Tier 3 / Deprioritized / Harm-Reversal** (< 55). Latest post-re-score values from `C002`/`C003`/`C004` supersede preliminary `C001` scores.*

| Rank | Intervention | Mort/Inc (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier | Source Round (Δ vs. C001) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | Tobacco Cessation (Counseling / Cessation Aids) | 29 | 19 | 19 | 18 | 10 | **95** | Tier 1 | `C001` |
| 2 | HPV Vaccine (Single-Dose Schedule) | 27 | 19 | 19 | 19 | 9 | **93** | Tier 1 | `C001` |
| 3 | Hepatitis B (HBV) Vaccine (Universal Infant / Catch-Up) | 27 | 18 | 19 | 19 | 9 | **92** | Tier 1 | `C001` |
| 4 | Targeted *H. pylori* Eradication (1st-Degree Relatives / Post-EGC) | 26 | 18 | 16 | 17 | 7 | **84** | Tier 1 | `C003` (New) |
| 5 | FIT (Fecal Immunochemical Test, Annual, Ages 50–74) | 25 | 16 | 16 | 19 | 8 | **84** | Tier 1 | `C001` / `C002` (0) |
| 6 | Population *H. pylori* Screen-and-Treat (UBT/HPSA + Tailored / Quad) | 24 | 16 | 14 | 18 | 9 | **81** | Tier 1 | `C003` (86 → 81, −5) |
| 7 | Alcohol Reduction / Cessation | 23 | 15 | 18 | 18 | 7 | **81** | Tier 1 | `C001` |
| 8 | Low-Dose Aspirin — Targeted (Lynch Syndrome, `CaPP3` 100 mg) | 23 | 17 | 15 | 18 | 3 | **76** | Tier 1 | `C001` |
| 9 | Hybrid `HPSA + FIT` Co-Testing (Ages 50–69) | 19 | 15 | 16 | 17 | 7 | **74** | Tier 2 | `C003` (New) |
| 10 | LDCT Lung Screening (High-Risk Smokers) | 25 | 16 | 11 | 13 | 9 | **74** | Tier 2 | `C001` |
| 11 | UV Protection / Broad-Spectrum Sunscreen | 20 | 15 | 18 | 15 | 5 | **73** | Tier 2 | `C001` |
| 12 | Organized Upper Endoscopy (Korea KNCSP 2–3 yr, Ages 40–74) | 23 | 13 | 14 | 14 | 8 | **72** | Tier 2 | `C003` (New) |
| 13 | Tamoxifen / Raloxifene / AIs (High-Risk Breast, USPSTF Grade B) | 22 | 16 | 12 | 16 | 5 | **71** | Tier 2 | `C001` |
| 14 | Statins — Targeted CHB / High-Risk HCC Adjunct (Dyslipidemia) | 16 | 11 | 17 | 17 | 6 | **67** | Tier 2 | `C004` (New) |
| 15 | Vitamin D3 (Deficient / Pooled Mortality-Only Signal) | 11 | 12 | 15 | 14 | 3 | **55** | Tier 2 | `C001` |
| 16 | Guardant Shield (CRC cf-bDNA Blood Test) | 12 | 14 | 13 | 8 | 5 | **52** | Tier 3 | `C002` (58 → 52, −6) |
| 17 | Empirical Clarithromycin Triple Therapy (High-AMR >15–20%) | 11 | 14 | 10 | 11 | 4 | **50** | Tier 3 | `C003` (New) |
| 18 | Statins — General Population (CTT 27 RCTs) | 5 | 18 | 16 | 9 | 2 | **50** | Tier 3 | `C004` (New) |
| 19 | GLP-1RAs — Obesity-Associated Cancer Prevention | 12 | 11 | 12 | 7 | 6 | **48** | Tier 3 | `C004` (53 → 48, −5) |
| 20 | Metformin — General / Adjuvant Non-Diabetic (`MA.32`) | 5 | 16 | 13 | 11 | 2 | **47** | Tier 3 | `C004` (New) |
| 21 | Upper GI Series / Radiography (UGIS) | 7 | 12 | 13 | 12 | 3 | **47** | Tier 3 | `C003` (New) |
| 22 | Galleri MCED Blood Test (GRAIL, FDA `P260005`) | 9 | 10 | 13 | 7 | 7 | **46** | Tier 3 | `C002` (48 → 46, −2) |
| 23 | Non-Aspirin NSAIDs / COX-2 Inhibitor (Celecoxib) | 11 | 16 | 4 | 8 | 3 | **42** | Tier 3 | `C004` (New) |
| 24 | Cancerguard MCED (Exact Sciences, Unapproved LDT) | 8 | 8 | 11 | 8 | 6 | **41** | Tier 3 | `C002` (41 → 41, 0) |
| 25 | Low-Dose Aspirin — Healthy Elderly ≥70 (`ASPREE`/`ASPREE-XT`) | 2 | 14 | 2 | 15 | 1 | **34** | Tier 3 | `C001` Benchmark |
| 26 | Selenium / Vitamin E (`SELECT`) | 1 | 15 | 2 | 9 | 1 | **28** | Tier 3 | `C001` Benchmark |

*Note on `C004` `Solomon 2008` (`PMID: 18378608`) dose-response correction: See Section 3 below for exact verified hazard ratios applied in this synthesis (synchronizing with parallel correction on `C004`).*

### Key Primary Evidence Anchors for Tier 1–2 Leaders
- **HPV Single-Dose (`ESCUDDO`, `NCT03180034`, `PMID: 41337735`):** *n* = 20,330 girls aged 12–16; 1 dose noninferior to 2 doses, ≥97% vaccine efficacy across groups; 165 countries adopted (WHO Oct 29, 2026).
- **HBV Vaccine (Taiwan 1984+ cohort, `PMID: 19759364`, `PMID: 9041286`):** Sustained childhood and young-adult HCC incidence/mortality reduction.
- **Targeted *H. pylori* Eradication (`NCT01678027`, `PMID: 31995688`; `NCT02407119`, `PMID: 29562147`):** First-degree relatives `HR 0.45` (confirmed eradication `0.27`); post-endoscopic resection metachronous cancer `HR 0.50` (eradicated `0.32`).
- **Population *H. pylori* Screen-and-Treat (`Linqu`, `PMID: 39079993`; `Shandong`, `PMID: 31511230`; `Matsu`, `PMID: 32792335`):** Linqu (`n = 180,284`, 11.8 y) ITT `HR 0.86` (eradicated `0.81`); Shandong mortality significance emerged after ~8 y (22.3 y f/u); demoted −5 in `C003` for Korea clarithromycin resistance (**17.8% → 33.3%**), Linqu **27%** active treatment failure (`PMID: 40214252`), and pending `HELPER`.
- **Annual FIT (Korea NCSP, `PMID: 39766178`):** *N* = 5,944,540; CRC mortality `OR 0.74` (0.71–0.76) ages 50–74 (~**\$18/test**); null at 75–79, reversed ≥80.
- **Targeted Aspirin in Lynch Syndrome (`CaPP3`, *Lancet Gastroenterol Hepatol* July 9, 2026):** *n* = 1,866; 100 mg daily non-inferior to 600 mg (`ITT HR 0.97`, 0.67–1.42; `IRR 0.94`, 0.65–1.38).
- **LDCT Lung Screening (`NLST`/`NELSON`/`UKLS`, `PMCID: PMC8589726`):** 20%–24% mortality reduction (`RR 0.84`, 0.76–0.92), tempered by **24%–27%** benign surgical resection harm (`PMCID: PMC7716007`).
- **Targeted CHB Statins (Korea NHIS TTE, `PMID: 37880589`, `PMC10601275`):** 2,915 users vs. 8,525 nonusers (total cholesterol ≥200 mg/dL); HCC `HR 0.56` (0.39–0.80), liver-related mortality `HR 0.59` (0.35–0.99), all-cause mortality `HR 0.93` (0.78–1.11, null).

---

## 3. Harm-Reversal & Failed-Hype Benchmarks (`L-022`, `L-032`, `L-033`)

| Benchmark | Score (Tier) | Failure Mode / Primary Harm Mechanism | Verified Primary Evidence |
| :--- | :---: | :--- | :--- |
| **Guardant Shield** (CRC cf-bDNA) | **52** (Tier 3) | **\$1,495** unit cost (83× FIT), **13.2%** APL sensitivity, **10.4%** FPR; **+13.6%** net CRC deaths if 25% of FIT/colonoscopy users substitute without ≥2 unscreened adopters per 3 switches. | `FDA P230009` · `ECLIPSE` `PMID: 38477985` · `MOSAIC` `PMID: 39467291` |
| **Empirical Clarithromycin Triple** | **50** (Tier 3) | First-line *H. pylori* eradication fell **<70%** in Korea as clarithromycin resistance surged **17.8% → 33.3%**; accelerates AMR & salvage retreatments. | Korea 2025 Guideline `PMID: 42316523` · `PMID: 41846442` |
| **UGIS Radiography** (Gastric) | **47** (Tier 3) | Null gastric cancer mortality (**OR 0.98**, 0.95–1.01) plus radiation/false positives; retired as primary screening in Korea’s 2026 revision. | Korea KNCSP `PMID: 28147224` |
| **Galleri MCED** (GRAIL) | **46** (Tier 3) | **NHS-Galleri** missed primary Stage III/IV endpoint (**IRR 1.03**, *P* = 0.63); **\$799/yr** self-pay adjunct-only (`FDA P260005`); misses **~2 of 3 cancers** overall (~9 cancers/1,000 negatives within 1 yr). | `NCT05611632` `PMID: 42776074` · `PMID: 42773209` · `FDA P260005` |
| **Celecoxib** (COX-2 Inhibitor) | **42** (Tier 3) | Reduces sporadic colorectal adenomas (surrogate: 60.7% vs. 43.2%/37.5%), but drives severe dose-dependent **CV toxicity**. Pooled 6-RCT analysis (`n = 7,950`): **pooled HR 1.6 (95% CI 1.1–2.3)**; 400 mg QD **HR 1.1 (0.6–2.0)**; 200 mg BID **HR 1.8 (1.1–3.1)**; 400 mg BID **HR 3.1 (1.5–6.1)**; dose-trend ***P* = 0.0005**. | `APC` `PMID: 16943400` / `PMID: 15713944` · **`Solomon 2008`** `PMID: 18378608` |
| **Cancerguard MCED** (Exact Sciences) | **41** (Tier 3) | Unapproved **\$689** LDT; spectrum bias in case-control design; **15.4%** Stage I sensitivity (**50.9%** overall, **1.5%** FPR in `ASCEND-2`); no tissue-of-origin call triggers whole-body PET-CT workups. | `DETECT-A` `PMID: 32345712` · `ASCEND-2` `PMID: 42826075` |
| **Low-Dose Aspirin ≥70** (`ASPREE`/`XT`) | **34** (Tier 3) | Disability-free survival null (**HR 1.01**); major hemorrhage **3.8% vs. 2.8%**; 10-yr full f/u cancer mortality **HR 1.15 (1.03–1.29)** (no post-RCT legacy effect). | `ASPREE` `PMID: 30221596` · `ASPREE-XT` `PMID: 41609798` |
| **Selenium / Vitamin E** (`SELECT`) | **28** (Tier 3) | Selenium null (diabetes trend); Vitamin E increased **prostate cancer incidence by 17%** — classic chemoprevention reversal. | `SELECT` (`C001` benchmark) |

---

## 4. Korea / East Asia vs. Global Actionable Playbook (`L-031`)

| Region / Context | Prioritize Now (Tier 1 / High-ROI Tier 2) | Phase Out / Hold Back (Tier 3 / Low-ROI) | Budget & Policy Guardrail |
| :--- | :--- | :--- | :--- |
| **South Korea (NHIS / NCSP)** | Tobacco/alcohol control; HPV + HBV vaccination; **DPO-PCR tailored or bismuth quadruple/P-CAB *H. pylori* eradication** for gastritis, 1st-degree relatives & post-EGC; annual **FIT** (ages 50–74); **risk-stratified upper endoscopy** (ages 40–74, 3-yr if low-risk eradicated); **statins in CHB + dyslipidemia**. | **Empirical clarithromycin triple therapy** (<70% eradication); **UGIS radiography** (retired 2026); blanket **Galleri/Shield** population funding; average-risk FIT ≥80 & endoscopy ≥85; off-label metformin/celecoxib. | Covering **20M Korean adults ≥50** annually with Galleri (\$799) would cost **\$16B/yr** with zero mortality proof. Reserve endoscopy capacity by curbing >75% benign biopsy yield. |
| **East Asia (Japan, Taiwan, China)** | Family-based *H. pylori* screen-and-treat (`ChiCTR-TRC-10000979` blueprint) + **HPSA + FIT co-testing** (`NCT01741363` raised FIT uptake **49.6% vs. 35.7%**); universal HBV vaccination; tobacco cessation. | Blind macrolide regimens in high-AMR zones; broad general-population MCED mandates. | Pair test-of-cure confirmation with local AMR surveillance to protect microbiome & resistance ecology. |
| **LMICs & High-Risk Diaspora** | **Single-dose HPV vaccine** (dramatically lowers cold-chain cost); universal infant HBV vaccine; tobacco taxation/cessation; **one-time UBT/HPSA + bismuth quadruple** (ages 30–50) where gastric cancer `ASR ≥17/100k`; annual FIT. | Mass biennial upper endoscopy (infrastructure-limited); LDCT universal rollout; all **\$689–\$1,495** liquid biopsies; off-label GLP-1RAs for cancer prevention. | Liquid biopsies remain non-viable until RCT mortality proof **and** unit price drops below **~\$100–\$300** (`MOSAIC` threshold). |
| **US / High-Income Self-Pay** | Tier 1 fundamentals first (FIT/colonoscopy, HPV, tobacco, alcohol, Lynch aspirin 100 mg); LDCT strictly for eligible heavy smokers. | Replacing FIT/colonoscopy with Shield (substitution harm unless 2 unscreened adopters offset 3 switches); healthy elderly aspirin ≥70; empirical Vitamin E. | If Shield is used at all, restrict strictly to documented **FIT + colonoscopy refusers** with explicit anti-substitution counseling. |

---

## 5. Unified TH-Lab-Gemini 4-Track Master Map

| Track | Capstone File | Scope | Tier 1 (≥ 75) | Top Ranked Anchor(s) | Horizon (`L-031`) |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Track 1: Aging Deceleration** | [`research/FINAL_SYNTHESIS.md`](../research/FINAL_SYNTHESIS.md) | 54/54 candidates (`001–012`) | 6 *(capstone shortlist)* | Rapamycin (79), Shingles Vaccine (73), Captopril (71), Acarbose (70), Canagliflozin (69), D+Q (69) | **Today / Near-Term:** Existing drugs & vaccines with human/ITP evidence to slow aging & lower morbidity. |
| **Track 2: Dementia Prevention** | [`track-2-dementia-prevention/FINAL_SYNTHESIS.md`](../track-2-dementia-prevention/FINAL_SYNTHESIS.md) | 18/18 interventions (`D001–D002`) | 5 | Intensive BP Control (90), Multidomain Lifestyle (79), Shingrix (76), Hearing Aids (76), Cataract Surgery (76) *(vs. anti-amyloid mAbs 46)* | **Works Today:** Highest immediate, low-cost, globally scalable ROI for preventing clinical dementia. |
| **Track 3: True Age Reversal** | [`track-3-true-age-reversal/FINAL_SYNTHESIS.md`](../track-3-true-age-reversal/FINAL_SYNTHESIS.md) | 29 consolidated entries (`R001–R005`) | 0 | MF-300 (74), VIBRANT Pulsed Rapamycin (68), Klotho/PF4 (65), CCL5–CCR5/Maraviroc (64), ER-100 (63), MNV-201 (63) | **Next → Decades Away:** Targeted tissue-repair & reprogramming trials start in 2027; systemic reversal remains decades away. |
| **Track 4: Cancer Prevention & Screening** | [`track-4-cancer-prevention-and-screening/FINAL_SYNTHESIS.md`](./FINAL_SYNTHESIS.md) | 26 consolidated entries (`C001–C004`) | 8 | Tobacco Cessation (95), Single-Dose HPV (93), HBV Vaccine (92), Targeted *H. pylori* (84), Annual FIT (84), Pop. *H. pylori* (81), Alcohol Reduction (81), Lynch Aspirin (76) *(vs. Shield 52, Galleri 46, Cancerguard 41)* | **Works Today:** Proven vaccines, pathogen eradication, behavioral levers & FIT dominate expensive MCED tests & confounded generics. |

*Cross-Track Takeaway:* Across all 4 tracks (**127 consolidated entries**, **19 Tier 1 champions**), the highest real-world human benefit in December 2026 comes overwhelmingly from **low-cost, proven prevention and public-health infrastructure** (Tracks 1, 2, and 4), while high-cost commercial blood tests, anti-amyloid mAbs, and early reprogramming pipelines remain strictly secondary, unproven, or decades from population ROI.

---

## 6. Key 2027+ Watchlist & Re-Evaluation Triggers

1. **`HELPER` Trial (`NCT02112214`, Korea NCC × IARC):** Primary gastric cancer incidence & mortality readout from >12,000 screened KNCSP participants — decisive trigger for re-scoring Population *H. pylori* Screen-and-Treat (**81/100**).
2. **Statins in CHB / Compensated Cirrhosis RCTs:** Prospective randomized trials resolving residual healthy-user/indication confounding behind Korea NHIS TTE (`HR 0.56`, `PMID: 37880589`) — trigger to promote or demote Targeted CHB Statins (**67/100**).
3. **Taiwan `HPSA + FIT` (`NCT01741363`) >10-Year Follow-Up:** Extended mortality readout testing whether improved participation (**49.6% vs. 35.7%**) converts null ~5-yr ITT into significant mortality reduction.
4. **NHS-Galleri (`NCT05611632`) Extended Mortality Follow-Up & CMS Medicare NCD Decisions:** Track whether any cancer-specific mortality signal emerges post-2026, alongside Medicare reimbursement rulings.
5. **Next-Gen Liquid Biopsy Price & APL Sensitivity Gates:** Re-evaluate blood-based CRC/MCED screening **only** if an RCT proves mortality reduction OR unit costs drop below **\$100–\$300** (`MOSAIC`) with advanced precancer sensitivity **>40%**.
6. **GLP-1RA >5-Year Adjudicated Cancer Endpoints:** Separate endometrial/ovarian/kidney/thyroid (`MH-OR 1.55`) signals from weight loss and diagnostic ascertainment bias inside long-term CVOTs and obesity RCTs.

---

## 7. Track 4 Round Archive (`track-4-cancer-prevention-and-screening/`)

- **[`C001` — Landscape & Master Ledger (15 Scored Interventions, `99b4dc6`)](C001-landscape-and-master-ledger/report.md)**
- **[`C002` — MCED Liquid Biopsies & CRC Blood Tests (`a190515`)](C002-mced-liquid-biopsies-and-crc-blood-tests/report.md)**
- **[`C003` — Population *H. pylori* Eradication, AMR & Gastric Endoscopy (`6570628`)](C003-h-pylori-eradication-and-gastric-endoscopy/report.md)**
- **[`C004` — Repurposed Generics vs. Observational Confounding (`c0f6533`)](C004-repurposed-generics-vs-observational-confounding/report.md)**
