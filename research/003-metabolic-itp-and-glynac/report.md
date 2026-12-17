# Project 003: Metabolic ITP Candidates & GlyNAC Deep-Dive

**Repository:** `TH-Lab-Gemini` · **Project:** `003-metabolic-itp-and-glynac` · **Cutoff:** December 2026 · **Status:** Pre-Clinical Literature Synthesis (For Accredited Lab Review)

> **Scope & Safety Notice:** This dossier synthesizes peer-reviewed preclinical, translational, and clinical literature applying active rules `L-001`–`L-011` from `methodology/LESSONS_LEARNED.md`. It is **not** individualized medical advice or clinical dosing guidance.

## Executive Summary

1. **Combination over monotherapy:** **Acarbose + Rapamycin** (+29% male / +22% female median lifespan in NIA ITP) emerges as the strongest metabolic lifespan benchmark in this cluster, outperforming every single agent here.
2. **Severe sex & late-start reversals (`L-002`, `L-004`):** Late-start **canagliflozin** retains ~100% benefit in male mice (+14% median) **but is toxic / shortens lifespan in female mice**; **metformin** failed to extend lifespan alone in UM-HET3 mice and its earlier human survival advantage did not replicate in re-evaluation.
3. **Single-lab & post-hoc caution (`L-006`):** **GlyNAC** showed striking improvements in a 16-week RCT (n=12/arm), yet aging-hallmark endpoints were explicitly added **post-hoc after trial completion**—requiring independent multi-center replication before high-confidence ranking.

---

## 1. Candidate-by-Candidate Falsification-First Review

### 1.1 Canagliflozin (SGLT2 Inhibitor)
- **NIA ITP Lifespan & Sex Divergence (`L-002`):** Extended median lifespan by **+14% in male UM-HET3 mice** (with replicated maximum lifespan gains), while showing **zero benefit in females** at early start (`PMC13661149`). Critically, **late-start canagliflozin** (Miller et al., *GeroScience* 2024) retained ~100% of its benefit in males **but was toxic and shortened female lifespan**.
- **Biological vs. Dose Mechanism:** A July 2026 low-dose (60 ppm) study demonstrated that female mice accumulate *higher* blood and brain drug concentrations than males yet lack male-specific hippocampal cGMP neuroprotective signaling—indicating **intrinsic sex-biological divergence**, not dosing artifact.
- **Human Clinical & Disease Anchor (`L-001`):** FDA-approved for T2D, CKD, and heart failure with robust cardiometabolic/renal RCT protection. **Safety caveat:** CANVAS reported fracture-risk concerns in older adults (`ResearchGate` / bone cohort review) alongside genitourinary infections and volume depletion.
- **Score Revision:** **69/100** (down from provisional 72 due to newly surfaced late-start female toxicity penalty).

### 1.2 Acarbose (± Rapamycin Combination)
- **NIA ITP Lifespan & Synergy:** Replicated **+22% median lifespan in males** and **+5% in females** (early start), retaining ~50% of benefit on late start (`PMC13661149`). Most notably, **Rapamycin + Acarbose** (Strong et al., *Aging Cell* 2022, `PMID: 36179270`) extended median lifespan by **+29% in males and +22% in females**—surpassing either monotherapy.
- **Healthspan & Mechanism:** Both early- and late-life acarbose improved rotarod acceleration/endurance and attenuated age-related cardiac hypertrophy in aging UM-HET3 mice (`PMC9977253`), linked partly to gut-microbiome short-chain fatty acid (SCFA) production.
- **Human Clinical & Safety (`L-001`):** Approved α-glucosidase inhibitor; STOP-NIDDM and subsequent reviews (`PMC12539540`) report reduced CVD progression/T2D conversion in impaired glucose tolerance (IGT), though **healthy-adult RCT data are sparse**. Main limitation: GI tolerability (flatulence, bloating) and potential bone-resorption modulation in T2D.
- **Score Revision:** **70/100** (up from provisional 67 due to replicated late-life functional benefits + +29%/+22% rapamycin combination synergy).

### 1.3 17α-Estradiol (Non-Feminizing Estrogen Isomer)
- **NIA ITP Lifespan & Sex Divergence (`L-002`):** Replicated **+19% median lifespan in male UM-HET3 mice**, retaining ~100% of benefit even when initiated late in life, with **no lifespan benefit in females** (`PMC13661149`).
- **Human Evidence & Disease Anchor (`L-001`):** First male dosing tolerability pilot published in 2024/2025 (`PMC11872862`). However, **no approved FDA/MFDS therapeutic indication** exists, severely constraining translational/regulatory feasibility compared to repurposed diabetes drugs.
- **Score Revision:** **56/100** (slight +1 adjustment for confirmed human pilot tolerability).

### 1.4 Metformin (AMPK / Complex I Modulator)
- **NIA ITP Falsification (`L-004`):** Dietary metformin (1,000 ppm) **did NOT extend lifespan alone** in genetically heterogeneous UM-HET3 mice (`PMC10709984`). It showed additive potential only **when paired with rapamycin** (+14 ppm rapamycin + 1,000 ppm metformin vs. historical rapamycin cohorts).
- **Human Observational & Prediabetes Reversal:** Earlier retrospective analyses claiming T2D patients on metformin outlived healthy controls **failed to replicate** in subsequent cohort re-evaluation (`PMC10709984`). In the US Diabetes Prevention Program (USDPP), lifestyle cut T2D progression by **69%** in adults >60, whereas metformin showed no statistically significant benefit in that older subgroup.
- **Trial & Safety Status (`L-001`):** The TAME trial remains in fundraising as of October 2026; smaller biomarker studies like **ANTHEM (`NCT04264897`)** are testing response heterogeneity in disease-free adults. Safety profile is well established, though long-term **vitamin B12 deficiency** and GI discomfort require monitoring.
- **Score Revision:** **59/100** (down from provisional 66 after falsification pass flagged ITP monotherapy null + failed retrospective survival replication).

### 1.5 GlyNAC (Glycine + N-Acetylcysteine)
- **Human RCT Signal:** In a 16-week placebo-controlled RCT (Kumar et al., Baylor College of Medicine, `PMC9879756`, `NCT01870193`), GlyNAC (n=12) vs. isonitrogenous alanine placebo (n=12) restored muscle/RBC glutathione (GSH), cut lipid peroxidation (TBARS/F2-I −72%), and improved gait speed, grip strength, 6MWT, and insulin resistance.
- **Critical Falsification & Bias Audit (`L-004`, `L-006`):**
  1. **Very small, single-center sample:** Only `n=12` older adults per arm from **one research group**.
  2. **Post-hoc exploratory endpoints:** The authors explicitly disclosed that the aging-hallmark outcomes were **added after trial completion**, elevating multiple-comparison / selective-reporting risk.
  3. **No independent mammalian replication of full GlyNAC:** Only **glycine alone** was tested in NIA ITP (Miller et al., *Aging Cell* 2019, `PMID: 30916479`), yielding modest **+4%–6% lifespan extension** (males +6.2%, females +3.7%).
- **Score Assignment:** **56/100** (strong safety & human pilot signal, offset by severe single-lab/sample-size and post-hoc endpoint penalties).

---

## 2. Head-to-Head Cluster Ranking (Project 003)

| Rank | Candidate | Revised Score (0–100) | Primary Strength | Primary Disqualifier / Caveat |
| :---: | :--- | :---: | :--- | :--- |
| **1** | **Acarbose** *(esp. + Rapamycin)* | **70** | +22% M / +5% F ITP; **+29% M / +22% F w/ Rapamycin**; late-life cardiac/motor benefit | GI tolerability; sparse healthy-adult RCTs |
| **2** | **Canagliflozin** | **69** | +14% M ITP; approved CV/CKD/HF disease anchor | **Late-start female toxicity**; fracture signal |
| **3** | **Metformin** | **59** | Benchmark safety, cheap, potential w/ Rapamycin | **Null alone in ITP**; failed human survival replication; TAME unfunded |
| **4** | **GlyNAC** | **56** | Strong safety & restorative GSH/functional pilot | **n=12/arm single-lab**; aging hallmarks added **post-hoc** |
| **5** | **17α-Estradiol** | **56** | +19% M ITP (late start ~100%); 2024/25 male pilot | **Male-only**; no FDA disease anchor |

---

## 3. Preclinical Wet-Lab Takeaways (No External Outreach Yet — `L-010`)

- **Do not run monotherapy Metformin or Canagliflozin blindly in female cohorts:** Screen **Acarbose ± Rapamycin** as the primary metabolic combination benchmark alongside **Rapamycin alone**.
- **For GlyNAC:** Any wet-lab validation must compare **GlyNAC vs. Glycine alone vs. NAC alone** with **pre-registered primary mitochondrial/GSH endpoints** (eliminating post-hoc bias) and independent LC-MS/MS stability verification (oxidation-prone NAC).
- **For Canagliflozin & 17α-Estradiol:** Mechanistic cellular/tissue assays must test **male vs. female donor cells** side by side (e.g., cGMP/AMPK signaling) to verify sex-specific pharmacology before *in vivo* commitment.
