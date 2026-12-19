# Track 4 — C002: Deep Falsification Audit of MCED Liquid Biopsies & CRC Blood Tests

- **Track:** 4 — Cancer Primary Prevention & Low-Cost Early Screening
- **Project ID:** `C002`
- **Status:** `VERIFIED (Independent Re-Audit Complete · December 2026)`
- **Folder:** `track-4-cancer-prevention-and-screening/C002-mced-liquid-biopsies-and-crc-blood-tests/report.md`
- **Governance:** Universal Rules `L-001–L-034` (`methodology/LESSONS_LEARNED.md` v2.0), with strict enforcement of `L-006` (Sponsor Bias), `L-022` (Mortality vs. Surrogate / Stage-Shift), `L-031` (Real-World Human Benefit, Cost, Scalability), `L-032` (Healthy-Screenee / Lead-Time / Length-Time / Causal Hierarchy), and `L-033` (Overdiagnosis, False-Positive & Substitution Harms)
- **Date:** December 19, 2026

---

## 1. Executive Summary & Direct Answers to the C002 Queue

**Bottom-line falsification finding:** As of December 2026, **zero** multi-cancer early detection (MCED) liquid biopsy or colorectal cancer (CRC) blood screening test has demonstrated **cancer-specific or all-cause mortality reduction** in a randomized controlled trial (RCT). Meanwhile, established low-cost stool screening (**FIT**, ~$18/test) continues to dominate every novel blood-based option on both effectiveness and cost per life-year saved.

1. **Galleri (GRAIL) — Post-Dec-2026 FDA Label vs. NHS-Galleri RCT:** On **December 15, 2026**, the U.S. FDA granted Premarket Approval (**PMA P260005**) to Galleri® for adults aged ≥50 *as an adjunct* to—not a replacement for—guideline-recommended screenings, with self-pay pricing cut from $949 to **$799** and no Medicare coverage announced. However, the peer-reviewed 142,250-participant initially blinded pragmatic **NHS-Galleri RCT** (*N Engl J Med* Oct 8, 2026; `PMID: 42776074`) **missed its primary endpoint**: combined Stage III/IV incidence across 12 prespecified cancers showed **IRR 1.03 (95% CI, 0.92–1.14; P = 0.63)** after three annual rounds. Secondary Stage IV incidence showed a borderline reduction (**IRR 0.86; 95% CI, 0.74–1.00**), which remains a *surrogate* endpoint (`L-022`), not mortality proof. Crucially, the FDA label explicitly warns that among ~993 negative tests per 1,000 screened, **~9 people are diagnosed with cancer within 1 year** (roughly 2 of 3 cancers missed across all types).
2. **Cancerguard (Exact Sciences, CancerSEEK lineage):** Launched September 10, 2025 as an unapproved laboratory-developed test (LDT) at **$689** (no FDA approval, no Medicare NCD/LCD). Evidence rests strictly on feasibility testing (**DETECT-A**, `PMID: 32345712`) and case-control validation (**ASCEND-2**, *CEBP* 2026, `doi:10.1158/1055-9965.EPI-26-0541`), with **15.4% Stage I sensitivity** and **98.5% specificity (1.5% false-positive rate)** in a cohort that over-represents lung cancer (24.2% vs. 15.8% SEER) and mixes symptomatic with asymptomatic cases. Because the commercial LDT does **not** report a tissue-of-origin call, positive results require broad whole-body imaging/PET-CT workups (`L-033`).
3. **Guardant Shield (cf-bDNA CRC Blood Test) vs. FIT Cost-Effectiveness per Life-Year Saved:** Shield received FDA approval (July 29, 2024) based on **ECLIPSE** (`PMID: 38477985`), showing **83.1% CRC sensitivity** but only **13.2% sensitivity for advanced precancerous lesions (APLs)** and **89.6% specificity** (10.4% false-positive rate relative to advanced neoplasia). In the validated **MOSAIC** cost-effectiveness model (*Ann Intern Med* 2024; `PMID: 39467291`), at its **$1,495** Medicare/list price (83× FIT's $18), Shield costs **$89,600/QALY (95% UI, $74,800–$102,300)** versus no screening and is **strictly dominated** (more costly and less effective) by both **annual FIT** (CRC death RR 0.25 vs. 0.44 for triennial Shield) and **10-year colonoscopy** (RR 0.19). Worse, shifting existing FIT/colonoscopy users to Shield causes **net CRC mortality harm** unless every 3 substitutions are offset by ≥2 previously unscreened refusers adopting Shield (`L-033`).

**Re-scoring summary vs. `C001`:**
- **Guardant Shield:** **58 → 52/100** (moved **Tier 2 → Tier 3**, Δ = −6) due to $1,495 unit-cost dominance failure, 13.2% APL sensitivity, 10.4% false-positive burden, and net substitution-harm risk.
- **Galleri MCED:** **48 → 46/100** (remains **Tier 3**, Δ = −2) following peer-reviewed *NEJM* 2026 confirmation of primary endpoint failure (`IRR 1.03, p=0.63`) and FDA label miss rate (~2/3 cancers undetected).
- **Cancerguard MCED:** **41/100** (unchanged, **Tier 3**).
- **FIT (Benchmark Comparator):** **84/100** (unchanged, **Tier 1**).

---

## 2. Quantitative Evidence Table (Primary Literature & Regulatory Records)

| Test / Intervention | Study / Record | Design / Population (N) | Key ID (PMID / NCT / PMA) | Date | Primary / Key Effect Size (95% CI) | Sponsor / Bias Flag (`L-006`, `L-032`) |
|---|---|---|---|---|---|---|
| **Galleri® MCED** (GRAIL) | FDA Premarket Approval (`P260005`) | Regulatory approval based on PATHFINDER 2 (>25,400 w/ 1-yr f/u) + NHS-Galleri round 1 (>70,000); ages ≥50 | FDA PMA `P260005` | Dec 15, 2026 | Adjunct only; per 1,000 tested: ~7 positive (~5 cancer, ~2 false positive), ~993 negative (~9 cancers in 1 yr). Price: **$799** self-pay | Sponsor-submitted PMA; **no mortality endpoint** required; no Medicare coverage |
| **Galleri® MCED** (GRAIL) | **NHS-Galleri** (Sasieni et al., *N Engl J Med*) | Initially blinded pragmatic RCT in England, ages 50–77 (`N = 142,250`: 71,122 int. vs. 71,128 ctrl), 3 annual rounds | `PMID: 42776074` / `PMCID: PMC7619610` / `NCT05611632` | Oct 8, 2026 | **Primary (Stage III/IV, 12 cancers):** **IRR 1.03 (0.92–1.14; P = 0.63)** — *NOT MET*. **Secondary (Stage IV):** IRR 0.86 (0.74–1.00). AEs <1%, none serious | Funded by GRAIL; multiple GRAIL co-authors (`L-006`); surrogate stage-shift endpoint (`L-022`) |
| **Galleri® MCED** (GRAIL) | **NHS-Galleri Performance** (Neal et al., *Nat Med*) | Secondary prespecified descriptive performance analysis of intervention arm across rounds 1–3 (`N = 142,250`) | `PMID: 42773209` / `PMCID: PMC13668664` / `NCT05611632` | Oct 2026 | Positive rate: 1.03% / 0.80% / 0.90%; PPV: 58.0% / 50.4% / 45.8%; Specificity: 99.50–99.60%; Episode sensitivity: **26.7–37.2%** (all cancers), **47.6–63.4%** (12 prespecified); CSO accuracy: 91.1–93.6% | GRAIL-funded & co-authored; descriptive only (no hypothesis testing) |
| **Cancerguard™ MCED** (Exact Sciences) | **DETECT-A** (Lennon et al., *Science*) | Single-arm prospective feasibility study in women without cancer history + PET-CT confirmation (~10,000) | `PMID: 32345712` / `PMCID: PMC7509949` | Jul 3, 2020 | Demonstrated feasibility of blood test + PET-CT leading to 9 curative-intent surgeries; not powered for mortality or late-stage reduction | Thrive Earlier Detection (acquired by Exact Sciences); feasibility only |
| **Cancerguard™ MCED** (Exact Sciences) | **ASCEND-2** (Gainullin et al., *CEBP*) | Prospective multi-center **case-control** development & test set (`n = 3,163` test set: 729 cancers, 2,434 non-cancers) | `doi:10.1158/1055-9965.EPI-26-0541` | 2026 (poster 2024) | At **98.5% specificity** (97.9–98.9%; 1.5% FPR): overall sensitivity **50.9% (47.3–54.5%)**; **Stage I: 15.4%**; Stage IV: 85.5%; 6 aggressive cancers: 63.7%. Price: **$689** LDT (Sept 2025) | Exact Sciences-funded; **high spectrum bias** (lung cancer 24.2% vs. 15.8% SEER; mixed symptomatic/screening enrollment); no FDA approval |
| **Guardant Shield™** (cf-bDNA CRC) | **ECLIPSE** (Chung et al., *N Engl J Med*) | Prospective multicenter screening cohort vs. colonoscopy, avg-risk adults (`n = 7,861` evaluable) | `PMID: 38477985` / `NCT04136002` | Mar 14, 2024 | CRC sensitivity: **83.1% (72.2–90.3%)**; Stage I–III: **87.5% (75.3–94.1%)**; **APL sensitivity: 13.2% (11.3–15.3%)**; Specificity (adv. neoplasia): **89.6%**; Negative colonoscopy specificity: **89.9% (89.0–90.7%)** | Funded by Guardant Health (`L-006`); diagnostic accuracy only — no mortality endpoint (`L-022`) |
| **Shield vs. FIT vs. Colonoscopy** | **MOSAIC Model** (Ladabaum et al., *Ann Intern Med*) | Probabilistic decision & cost-effectiveness analysis, avg-risk ages 45–100 (10,000 iterations) | `PMID: 39467291` / `PMCID: PMC12302969` | Dec 2024 (corr. Mar 2026) | CRC death RR vs. none: **Colonoscopy 0.19 (0.17–0.20)**; **FIT 0.25 (0.23–0.27)**; ngMT-sDNA 0.28; **Shield 0.44 (0.42–0.47)**. Shield ($1,495) **$89,600/QALY ($74.8k–$102.3k)** vs. none; **dominated** by FIT ($18) & colonoscopy. Substitution harm unless ≥2 refusers adopt per 3 switchers | Independent (Gorrindo Family Fund); modeled longitudinal adherence |
| **FIT (Annual, Ages 50–74)** | **Korea NCSP** (Lee et al., *Cancers*) | Nationwide nested case-control (`N = 5,944,540` cohort; `n = 29,992` deaths matched 1:3) | `PMID: 39766178` / `PMCID: PMC11674503` | Dec 23, 2024 | Ever-screened vs. never-screened CRC-specific mortality: **OR 0.74 (0.71–0.76)**; men OR 0.73 (0.70–0.77), women OR 0.73 (0.69–0.78). Benefit null/nonsignificant in ages ≥75–79 and reversed in ≥80 | Public funding (National Cancer Center, Korea); observational (healthy-screenee residual risk, `L-032`) |

---

## 3. Screening Bias, Sponsor Bias & Harm Falsification Audit (`L-006`, `L-022`, `L-032`, `L-033`)

- **Sponsor Concentration (`L-006`):** Every pivotal trial for **Galleri** (NHS-Galleri, PATHFINDER 2), **Shield** (ECLIPSE), and **Cancerguard** (ASCEND-2) was funded and co-authored by its sole commercial manufacturer. By contrast, **FIT** mortality and cost-effectiveness data are anchored by independent public programs (e.g., Korea NCSP, independent modeling via MOSAIC).
- **Mortality vs. Surrogate Stage-Shift (`L-022`):** Detection rate ("6.5× more cancers detected" in PATHFINDER 2) and stage shift are **not** mortality endpoints. Even in the largest randomized MCED trial ever conducted (**NHS-Galleri**, `N = 142,250`), Stage III/IV incidence did **not** fall (`IRR 1.03, p=0.63`), and the secondary Stage IV point estimate (`IRR 0.86; 0.74–1.00`) barely touches the null while lacking all-cause or cancer-specific mortality verification.
- **Lead-Time, Length-Time & Spectrum Biases (`L-032`):**
  - **Length-time / shedding bias:** ctDNA-based assays preferentially detect fast-shedding, biologically aggressive tumors *once they already release DNA* — which explains why sensitivity jumps steeply with stage (e.g., Cancerguard 15.4% Stage I vs. 85.5% Stage IV; Galleri misses ~2/3 of all cancers).
  - **Spectrum bias:** Cancerguard's ASCEND-2 test set enriched lung cancer (24.2% vs. 15.8% SEER) and mixed symptomatic/incidental cases, inflating sensitivity relative to true asymptomatic screening.
  - **Healthy-screenee confounding:** Even in FIT observational cohorts (Korea NCSP `OR 0.74`), screening participation correlates with healthier behaviors; however, FIT is additionally backed by historic gFOBT/sigmoidoscopy RCTs and modeled consistency (`PMID: 39467291`).
- **Overdiagnosis, False-Positive & Substitution Harms (`L-033`):**
  - **Galleri:** Very low false-positive rate (0.15% in PATHFINDER 2; 0.40–0.50% in NHS-Galleri), minimizing biopsy cascades — *but* **false-negative reassurance risk** is substantial (~9 cancers diagnosed within 1 year per 1,000 negative tests; FDA warns negative tests do not rule out cancer).
  - **Shield:** **10.4% false-positive rate** (89.6% specificity for advanced neoplasia) drives unnecessary colonoscopies. Worse, the **substitution effect** modeled in *Ann Intern Med* (`PMID: 39467291`) shows net CRC deaths *increase* by up to +13.6% if 25% of current FIT/colonoscopy users switch to triennial Shield without offsetting gains from previously unscreened populations.
  - **Cancerguard:** Lacks tissue-of-origin localization commercially, forcing non-targeted imaging/PET-CT follow-ups for every false positive (`1.5%` FPR in ASCEND-2).

---

## 4. Track 4 Scoring Rubric & Re-Scoring Check vs. `C001`

Rubric Tier Cutoffs: **Tier 1 (`≥75`)** · **Tier 2 (`55–74`)** · **Tier 3 / Early / Harm (`<55`)**

| Intervention | Mort/Inc (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier | C001 Total (Δ) | Core Rationale |
|---|---:|---:|---:|---:|---:|---:|---|---|---|
| **FIT (Annual, Ages 50–74)** *(benchmark)* | 25 | 16 | 16 | 19 | 8 | **84** | **Tier 1** | 84 (0) | Proven mortality signal (`PMID: 39766178`), ~$18/test, dominates Shield & colonoscopy on resource value |
| **Guardant Shield** (CRC cf-bDNA) | 12 | 14 | 13 | 8 | 5 | **52** | **Tier 3** | 58 (−6) | **Demoted Tier 2 → Tier 3:** $1,495 unit cost (83× FIT), 13.2% APL sensitivity, 10.4% FPR, substitution harm risk (`PMID: 39467291`) |
| **Galleri MCED** (GRAIL) | 9 | 10 | 13 | 7 | 7 | **46** | **Tier 3** | 48 (−2) | FDA `P260005` adjunct-only ($799); NHS-Galleri missed primary endpoint (`IRR 1.03, p=0.63`); misses ~2/3 cancers |
| **Cancerguard MCED** (Exact Sciences) | 8 | 8 | 11 | 8 | 6 | **41** | **Tier 3** | 41 (0) | Unapproved LDT ($689); case-control spectrum bias; 15.4% Stage I sensitivity; no tissue-of-origin call |

**Arithmetic Audit Check:**
- FIT: `25 + 16 + 16 + 19 + 8 = 84` (≥75 → Tier 1)
- Guardant Shield: `12 + 14 + 13 + 8 + 5 = 52` (<55 → Tier 3)
- Galleri MCED: `9 + 10 + 13 + 7 + 7 = 46` (<55 → Tier 3)
- Cancerguard MCED: `8 + 8 + 11 + 8 + 6 = 41` (<55 → Tier 3)

---

## 5. Global & Korea / East Asia Real-World Translational Takeaways (`L-031`)

- **Cost & Scalability Cliff:** Annual MCED screening at **$689–$799/year** (Cancerguard/Galleri) or triennial **Shield at $1,495** is **financially prohibitive** for single-payer national programs in South Korea (NHIS/NCSP), Japan, and virtually all LMICs. Covering ~20 million South Korean adults aged ≥50 annually with Galleri at $799 would require **~$16 billion/year** — exceeding South Korea's entire national cancer screening budget by orders of magnitude, with **zero proven mortality reduction**.
- **Korea NCSP Already Captures High-Burden GI Cancers Cheaply:** South Korea's NCSP already provides universal, low-cost **FIT** (ages ≥50; `OR 0.74` CRC mortality reduction, `PMID: 39766178`) plus biennial gastric endoscopy/UGI series, addressing the exact GI cancers where East Asia bears disproportionate mortality.
- **Policy Rule for Blood Tests:** Until a randomized trial proves **cancer-specific mortality reduction** or unit costs drop below **~$100–$300** (`PMID: 39467291` threshold for Shield cost-saving vs. no screening), **liquid biopsies should NOT replace or divert public budgets from FIT, HPV vaccination, HBV vaccination, tobacco cessation, or targeted *H. pylori* eradication**. The only justifiable niche for Shield today is strictly **unscreened adults who repeatedly refuse both FIT and colonoscopy**, paired with explicit counseling against substitution.
- **Age Cutoff Caution:** Per Korea NCSP (`PMID: 39766178`), even proven FIT screening loses statistical significance at ages 75–79 and shows null/reversed association at ages ≥80 — echoing FDA's Galleri labeling caution regarding false positives in adults ≥80 and MGUS patients.

---

## 6. Queue for `C003+` / `FINAL_SYNTHESIS`

1. **`C003` — Population *H. pylori* Eradication & Gastric Endoscopy Economics (`HELPER`, `NCT02112214`):** Antibiotic resistance, microbiome trade-offs, and optimal Korea/Japan/LMIC screening intervals.
2. **`C004` — Repurposed Generics vs. Observational Confounding:** Metformin, statins, non-aspirin NSAIDs, and GLP-1RAs (target-trial emulation vs. RCT null rates).
3. **Track 4 Monitoring Trigger (for future `FINAL_SYNTHESIS`):** Track (a) NHS-Galleri **extended mortality follow-up** post-2026, (b) CMS Medicare NCD decisions on Galleri/MCED, and (c) Shield unit-price reductions below $300 or next-gen blood tests improving APL sensitivity >40%.

---

## Verified Primary Sources

1. **U.S. Food and Drug Administration (FDA).** *Galleri® — Premarket Approval P260005* (Approved December 15, 2026). https://www.fda.gov/medical-devices/recently-approved-devices/galleri-p260005
2. **Sasieni P, Johnson P, Round T, et al.** *Effect of Screening with Multicancer Early-Detection Test on Late-Stage Cancer Diagnosis (NHS-Galleri).* **N Engl J Med.** 2026 Oct 8;395(14):1374–1386. doi:10.1056/NEJMoa2505723. `PMID: 42776074` | `PMCID: PMC7619610` | `NCT05611632`. https://pubmed.ncbi.nlm.nih.gov/42776074/
3. **Neal RD, Dolly S, Johnson P, et al.** *Performance of a multi-cancer early detection test in the randomized controlled NHS-Galleri trial.* **Nat Med.** 2026 Oct;32(10):3770–3780. doi:10.1038/s41591-026-04652-8. `PMID: 42773209` | `PMCID: PMC13668664` | `NCT05611632`. https://pubmed.ncbi.nlm.nih.gov/42773209/
4. **Chung DC, Gray DM 2nd, Singh H, et al.** *A Cell-free DNA Blood-Based Test for Colorectal Cancer Screening (ECLIPSE).* **N Engl J Med.** 2024 Mar 14;390(11):973–983. doi:10.1056/NEJMoa2304714. `PMID: 38477985` | `NCT04136002`. https://pubmed.ncbi.nlm.nih.gov/38477985/
5. **Ladabaum U, Mannalithara A, Schoen RE, Dominitz JA, Lieberman D.** *Projected Impact and Cost-Effectiveness of Novel Molecular Blood-Based or Stool-Based Screening Tests for Colorectal Cancer.* **Ann Intern Med.** 2024 Dec;177(12):1610–1620 (corrected Mar 17, 2026). doi:10.7326/ANNALS-24-00910. `PMID: 39467291` | `PMCID: PMC12302969`. https://pmc.ncbi.nlm.nih.gov/articles/PMC12302969/
6. **Lee HJ, Lee K, Kim BC, Jun JK, Choi KS, Suh M.** *Effectiveness of the Korean National Cancer Screening Program in Reducing Colorectal Cancer Mortality.* **Cancers (Basel).** 2024 Dec 23;16(24):4278. doi:10.3390/cancers16244278. `PMID: 39766178` | `PMCID: PMC11674503`. https://pubmed.ncbi.nlm.nih.gov/39766178/
7. **Lennon AM, Buchanan AH, Kinde I, et al.** *Feasibility of blood testing combined with PET-CT to screen for cancer and guide intervention (DETECT-A).* **Science.** 2020 Jul 3;369(6499):eabb9601. doi:10.1126/science.abb9601. `PMID: 32345712` | `PMCID: PMC7509949`. https://pubmed.ncbi.nlm.nih.gov/32345712/
8. **Gainullin VG, Manesse M, Zhuang F, et al.** *Performance of a multi-biomarker class, multi-cancer early detection (MCED) blood test in a prospectively collected cohort (ASCEND-2).* **Cancer Epidemiol Biomarkers Prev.** 2026 Dec 1;35(12):2011–2020. doi:10.1158/1055-9965.EPI-26-0541. `PMID: 42826075`. https://aacrjournals.org/cebp/article-pdf/doi/10.1158/1055-9965.EPI-26-0541/3835047/epi-26-0541.pdf
9. **Exact Sciences Corporation.** *Exact Sciences Launches Cancerguard™, First-of-Its-Kind Multi-Cancer Early Detection Blood Test* (Official Press Release, September 10, 2025). https://www.exactsciences.com/news-events/press-releases/exact-sciences-launches-cancerguard-first-of-its-kind-multi-cancer-early-detection-blood-test
10. **GRAIL, Inc.** *GRAIL Presents PATHFINDER 2 Results of More Than 35,000 Participants at 2026 ASCO Annual Meeting* (May 31, 2026). https://grail.com/press-releases/grail-presents-pathfinder-2-results-of-more-than-35000-participants-showing-the-galleri-test-substantially-increased-cancer-detection-with-robust-performance-and-favorable-safety-at-2026-a/
