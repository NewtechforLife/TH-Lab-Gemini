# Track 9 — AT003: Dual-Axis Benchmarking & v2 Efficacy Upgrades

**Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)  
**Date:** December 23, 2026 | **Governance:** `RULES_TEMPLATE.md` (`c0ba358`)  
**Prior Foundations:** Track 3 (`3d98b34`) · `AT001` (`d532447`) · `AT002` (`284735a`)  
**Tags:** `[B]` Verified biological/clinical fact (primary literature/trial) · `[H]` Unvalidated design hypothesis

---

## 1. Executive Framing & Dual-Axis Methodology

`AT002` (`284735a`) established two paper-stage de novo candidates: **`TH-REV-01`** (transient gated intravitreal OSK LNP-modRNA) and **`TH-REV-02`** (non-genetic dual-node mTORC1 + senolytic/humoral reset). Under the single Track 9 maturity rubric, both scored **T3** (`51` and `54`) because paper designs carry zero wet-lab data. That single axis conflated *lack of clinical evidence* with *mechanistic efficacy ceiling*.

This report introduces the **User-Approved Dual-Axis Framework (Dec 23, 2026)**:

* **Axis 1 — Evidence Maturity (unchanged TH-Lab 100-pt rubric):** `Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100)` (`T1 ≥75`, `T2 55–74`, `T3 <55`). Axis 1 tracks *verified clinical/preclinical maturity* and stays locked at `AT001`/`AT002` baselines unless new primary evidence exists.
* **Axis 2 — Age-Reversal Efficacy & Design Potential (new 100-pt rubric):** `Reversal Effect Size (30) | Durability & Efficacy/Dose (20) | Target Delivery & Penetration (20) | Therapeutic Index & Safety Margin (20) | Delta vs. Best-in-Class & CMC (10) | Total (100)`. All `[H]` designs are bounded conservatively by known physical/biological ceilings `[B]`; zero unvalidated `[H]` score inflation is permitted.

---

## 2. Bucket A — Local / Retinal Partial Reprogramming (1:1 Benchmarking)

### 2.1 Axis 1 — Evidence Maturity (`30/20/20/20/10 = 100`)

| Rank | Candidate | Stage / Class | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **ER-100** (`NCT07290244`) | Ph1 IVT AAV-OSK | 21 | 12 | 12 | 13 | 8 | **66** | T2 |
| 2 | **Turn Bio** (eTurna / ERA) | Preclin mRNA | 15 | 10 | 13 | 11 | 5 | **54** | T3 |
| 3 (tie) | **TH-REV-01 v1** (`AT002`) | Paper-stage LNP | 10 | 8 | 14 | 14 | 5 | **51** | T3 |
| 3 (tie) | **TH-REV-01 v2** (`[H]`) | Paper-stage upgraded | 10 | 8 | 15 | 13 | 5 | **51** | T3 |

*Notes:* `ER-100` Oct 8, 2026 Eyecelerator readout confirmed clean Dose Level 1 (`2×10¹¹ vg`) safety with DSMB approval to escalate to DL2 (`6×10¹¹ vg`) in OAG (`NCT07290244 [B]`). `Turn Bio` sub-components are aligned to `AT001` total `54` (`d532447`). `TH-REV-01 v2` gains `+1` Safety by removing `iCasp9` apoptosis hazard from the core payload and trades `-1` Cost/Scale for peptide-LNP/UTR analytical complexity; with zero wet-lab data, Axis 1 remains **51 (T3)**.

### 2.2 Axis 2 — Age-Reversal Efficacy & Design Potential (`30/20/20/20/10 = 100`)

| Rank | Candidate | Effect Size (30) | Durability & Eff./Dose (20) | Delivery & Pen. (20) | Ther. Index & Safety (20) | Delta vs. BiC & CMC (10) | Total (100) | Δ vs. Leader |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **ER-100** (`NCT07290244`) | 24 | 17 | 13 | 14 | 8 | **76** | 0 |
| 2 | **TH-REV-01 v2** (`[H]`) | 17 | 13 | 11 | 16 | 6 | **63** | -13 |
| 3 | **Turn Bio** (eTurna / ERA) | 16 | 9 | 11 | 15 | 6 | **57** | -19 |
| 4 | **TH-REV-01 v1** (`AT002`) | 17 | 7 | 9 | 14 | 6 | **53** | -23 |

### 2.3 Bottom 2 Lagging Gaps (`TH-REV-01 v1` vs. `ER-100`)

1. **Gap #1 — Durability & Efficacy/Dose (`7` vs. `17`, deficit `-10`):** Bare N1mΨ modRNA (`~24–72 h` protein pulse `[B]`) cannot match single-dose doxycycline-inducible AAV-OSK persistence `[B]`, forcing frequent repeat intravitreal (IVT) injections with cumulative endophthalmitis/inflammation risk.
2. **Gap #2 — Target Delivery & Penetration (`9` vs. `13`, deficit `-4`):** Generic ionizable LNPs are trapped at the inner limiting membrane (ILM) and preferentially transfect RPE/Müller glia rather than RGCs (`PMC9833661 [B]`). `AT002`'s tandem `miR-122/142` UTR (`PMC11758401 [B]`) provides **systemic-leakage containment only** (hepatic/hematopoietic), leaving ocular non-RGC off-target tropism unresolved.

---

## 3. Bucket B — Systemic Restoration / Rejuvenation (1:1 Benchmarking)

### 3.1 Axis 1 — Evidence Maturity (`30/20/20/20/10 = 100`)

| Rank | Candidate | Stage / Class | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **MF-300** (`NCT07921420`) | Ph2b 15-PGDH inhib. | 20 | 14 | 15 | 17 | 8 | **74** | T2 |
| 2 | **AV078 / Interm. Everolimus** | Ph2 (`NCT07680322` / `NCT05835999`) | 15 | 14 | 15 | 17 | 8 | **69** | T2 |
| 3 | **DT2216 / PZ15227** | Ph1 (`NCT04886622`) / Preclin | 17 | 13 | 12 | 16 | 8 | **66** | T2 |
| 4 | **α-Klotho** (`sKL/KL1`) | NHP (`PMID:37400721`) | 20 | 14 | 14 | 11 | 5 | **64** | T2 |
| 5 | **PF4** (`CXCL4`) | Mouse (`PMID:37587343`) | 17 | 12 | 14 | 10 | 5 | **58** | T2 |
| 6 (tie) | **TH-REV-02 v1** (`AT002`) | Paper-stage combo | 9 | 9 | 15 | 15 | 6 | **54** | T3 |
| 6 (tie) | **TH-REV-02 v2** (`[H]`) | Paper-stage upgraded | 9 | 9 | 16 | 14 | 6 | **54** | T3 |

*Notes:* `MF-300` (`NCT07921420`, Epirium Bio, 75/200 mg PO QD 24 wk in SDOC sarcopenia, last update Nov 6, 2026 `[B]`). `AV078` (`NCT07680322`, selective mTORC1 inhibitor, Ph2 TSC refractory epilepsy recruiting) and `EVERLAST` (`NCT05835999`, intermittent everolimus 5 mg/wk vs 0.5 mg/d, **completed Jul 22, 2026** `[B]`). `PF4` sub-components are aligned to `AT001` total `58`. `TH-REV-02 v2` trades `-1` Cost/Scale (Fc-fusion CMC) for `+1` Safety (PK-separated scheduling), keeping Axis 1 locked at **54 (T3)**.

### 3.2 Axis 2 — Age-Reversal Efficacy & Design Potential (`30/20/20/20/10 = 100`)

| Rank | Candidate | Effect Size (30) | Durability & Eff./Dose (20) | Delivery & Pen. (20) | Ther. Index & Safety (20) | Delta vs. BiC & CMC (10) | Total (100) | Δ vs. Leader |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **MF-300** (`NCT07921420`) | 21 | 15 | 17 | 15 | 9 | **77** | 0 |
| 2 | **α-Klotho** (`sKL/KL1`) | 22 | 14 | 12 | 15 | 5 | **68** | -9 |
| 3 | **AV078 / Interm. Everolimus** | 14 | 15 | 17 | 15 | 6 | **67** | -10 |
| 4 | **TH-REV-02 v2** (`[H]`) | 18 | 15 | 14 | 14 | 5 | **66** | -11 |
| 5 | **DT2216 / PZ15227** | 16 | 13 | 13 | 13 | 7 | **62** | -15 |
| 6 (tie) | **PF4** (`CXCL4`) | 17 | 11 | 11 | 14 | 5 | **58** | -19 |
| 6 (tie) | **TH-REV-02 v1** (`AT002`) | 13 | 11 | 14 | 14 | 6 | **58** | -19 |

### 3.3 Bottom 2 Lagging Gaps (`TH-REV-02 v1` vs. `MF-300`)

1. **Gap #1 — Reversal Effect Size (`13` vs. `21`, deficit `-8`):** Combining uncalibrated dual-node agents without dose-response anchoring yields uncertain functional delta vs. `MF-300` (muscle regeneration/torque `[B]`) or single low-dose `α-Klotho` (`10 µg/kg` s.c., aged NHP memory gain `[B]`).
2. **Gap #2 — Durability & Efficacy/Dose (`11` vs. `15`, deficit `-4`):** Native soluble α-Klotho and PF4 suffer rapid renal clearance/short plasma half-life, while `AT002` left PROTAC dosing intervals unanchored to human PK/PD decay curves (`PMID:41225624 [B]`).

---

## 4. Primary-Literature v2 Efficacy Upgrades

### 4.1 `TH-REV-01 v2` — Durable, ILM-Penetrating, Retinal-De-Targeted OSK (`53 → 63`, `+10`)

* **RNA Durability Engine (closes Gap #1: `7 → 13`):** Replace bare N1mΨ modRNA with **A7 stability-enhanced base-modified linear mRNA**, which achieved substantially higher protein levels than circular RNA and **sustained expression >2 weeks** in mouse liver while preserving simple manufacturing (`PMID:41203992`, *Nat Biotechnol* Nov 2025 `[B]`); however, this `>2 wk` durability was demonstrated in mouse liver and remains untested in *in vivo* retina/RGCs, preserving ocular durability as an unvalidated `[H]` extrapolation. High-purity IRES-driven **circRNA** (`PMC12389747 [B]`; purity/dsRNA control required, `PMC13108351 [B]`) serves as the backup architecture; **self-amplifying RNA (saRNA)** is *deprioritized* for retina due to dsRNA/MDA5/PKR innate toxicity (`PMC13108351 [B]`), even with N1mΨ-RdRp optimization (`PMC12362096 [B]`). Target cadence shifts to `1–2` pulses with `≥4–6 wk` washout `[H]`.
* **ILM Traversal & RGC Penetration (closes Gap #2: `9 → 11`):** Upgrade generic LNP to **peptide-guided LNPs**, explicitly noting that `PMC9833661` (MH42/MH50 peptide-LNPs, *Sci Adv* 2023 `[B]`) used **subretinal injection** targeting PR/Müller/RPE and did **not** demonstrate human/NHP inner limiting membrane (ILM) penetration via intravitreal (IVT) injection. Reference lipid-composition optimization post-ILM barrier modulation (`PMID:41116066`, *Drug Deliv Transl Res* Jun 2026 `[B]`; enzymatic ILM disruption remains strictly a last-resort comparator due to structural retinal risk `[B]`). Delivery & Penetration is conservatively downgraded from `14` to `11` (`TH-REV-01 v2` Axis 2 Total: `66 → 63`) until IVT ILM traversal is demonstrated in NHPs.
* **Dual-Layer miRNA De-Targeting & OSK Stoichiometry:** Keep `miR-122` (`PMC11758401 [B]`) + `miR-142` solely for systemic escape. For retinal-layer 3′-UTR de-targeting, **do NOT copy `miR-124` or `miR-204` sites** from AAV photoreceptor/RPE cassettes (`PMC4873559 [B]`): `miR-124` is neuron-enriched (low in Müller glia) and `miR-204` is also expressed in adult GCL, so copying those sites risks silencing target RGCs. Instead, treat retinal de-targeting as a **Stage 1 design constraint** requiring **RGC-absent miRNA site selection via single-cell retinal miRNA profiling** `[H]`. Calibrate **OSK stoichiometry & timing** to avoid pluripotency drift and preserve cell identity (`PMC7752134 [B]`, `PMC12839720 [B]`).
* **`iCasp9` Removed from Core Payload (`Ther. Index: 14 → 16`):** Eliminates irreversible post-mitotic RGC apoptosis risk and extra RNA payload burden; safety rests on finite non-integrating RNA decay, washout gating, and 12-month ocular onco surveillance `[H]`.

### 4.2 `TH-REV-02 v2` — PK-Anchored Dual-Node Rejuvenation (`58 → 66`, `+8`)

* **Node A — Selective mTORC1 Pulse Anchor:** Retain intermittent **mTORC1-selective inhibition** (class ref: `AV078` `NCT07680322` / weekly everolimus `NCT05835999 [B]`), balancing autophagy induction against chronic mTORC2 metabolic impairment and immune/repair suppression (`PMC12226543 [B]`, `PMC13522638 [B]`).
* **Node B-2A — Hit-and-Run Platelet-Sparing PROTAC:** Anchor intermittent senescence clearance to the first-in-human `DT2216` PK/PD benchmark: **`0.4 mg/kg` IV BIW** RP2D (a relapsed/refractory solid-tumor dose) achieved rapid, sustained leukocyte BCL-xL degradation with transient, self-resolving Cycle-1 thrombocytopenia (including possible grade 4 events; `PMID:41225624`, Nov 2025 `[B]`), requiring wider platelet-safety spacing for chronic aging use (cf. `L-033` in `AT002/report.md`). For fibrotic airway/COPD aging, retain the `PZ15227` CRBN-recruiting lung-regeneration benchmark (`PMC13078126`, *Aging Cell* Apr 2026 `[B]`). Add a **≥14–21 day drug-free washout** between Node A and Node B to minimize overlapping cytopenia/hepatotoxicity `[H]`.
* **Node B-2B — Long-Acting `sKL/KL1` (Replaces Native Unmodified Protein):** Preserve the NHP-validated **U-shaped low-dose window** (`10 µg/kg` effective vs. `20–30 µg/kg` non-effective in macaques, `PMID:37400721 [B]`) and adopt **long-acting protein engineering (e.g., Fc/albumin fusion or sustained-release depot)** to overcome renal clearance while preserving CNS-axis signaling (`PMC10501899`, `PMC10773073 [B]`). `PF4`/`CXCR3` remains an exploratory secondary readout (`PMID:37587343`, `PMID:37587147 [B]`).

---

## 5. Rubric Self-Critique (`Axis 2: 30/20/20/20/10`)

| Distortion Flag | Mechanism | Impact on Rankings |
| :--- | :--- | :--- |
| **1. Double-counted Safety** | Safety carries `20%` in Axis 1 *and* `20%` in Axis 2 (`Therapeutic Index`). | Rewards conservative low-potency drugs twice; slightly compresses `ER-100` vs. paper designs. |
| **2. CMC Conflated with Delta** | `Delta vs. Best-in-Class & CMC (10)` blends biological differentiation with COGS/manufacturing. | Penalizes high-COGS biologics (`α-Klotho`) despite NHP efficacy breakthrough. |
| **3. Missing PD/Biomarker Bridge** | No dedicated weight for validated cross-species pharmacodynamic biomarkers. | Fails to distinguish drugs with clean target-engagement assays (e.g., `DT2216` BCL-xL PBMC, `ER-100` pERG) from blind empirical shots. |
| **4. `[H]` Paper vs. Clinical Mixing** | `[H]` designs sit in the same Axis 2 ranking as Ph2 assets despite conservative caps. | Requires explicit `[H]` tagging to prevent readers from equating `TH-REV-01 v2 (63)` with `α-Klotho (68)`. |

**Recommendation — `Tweak for AT004+` (keep `30/20/20/20/10` frozen for AT003 backward compatibility):**  
For `AT004+`, reweight Axis 2 to **`Effect Size (30) | Durability & Eff./Dose (20) | Delivery & Penetration (20) | Therapeutic Index (15) | Translational PD Bridge (10) | Delta vs. BiC (5)`**, moving CMC/COGS strictly to Axis 1 (`Cost/Scale`).

---

## 6. Queue for AT004+

1. **In vitro / ex vivo validation protocol for `TH-REV-01 v2`:** Head-to-head A7-linear vs. circRNA OSK expression half-life and single-cell retinal miRNA profiling to identify RGC-absent 3′-UTR de-targeting sites (avoiding `miR-124`/`miR-204`) validated by silencing fold-change in human iPSC-derived RGCs vs. RPE/Müller glia.
2. **Formal FTO & patent landscape:** Check peptide-LNP ocular delivery, A7 mRNA enhancer, and `sKL` Fc-fusion claims vs. Turn Bio/Daewoong, Life Bio `ER-100`, and Epirium `MF-300`.
3. **PK/PD modeling for `TH-REV-02 v2`:** Simulate staggered washout scheduling (`mTORC1` → `DT2216`/`PZ15227` → `sKL-Fc`) to quantify peak platelet nadir and U-shaped Klotho Cmax bounds before any combo IND-enabling tox.

---

## Verified Primary Sources

* **ER-100 (`NCT07290244`):** [ClinicalTrials.gov NCT07290244](https://clinicaltrials.gov/study/NCT07290244) · [Life Biosciences First-in-Human Data Release (Oct 8, 2026)](https://www.lifebiosciences.com/life-biosciences-announces-first-in-human-data-from-ongoing-phase-1-trial-evaluating-er-100-in-optic-neuropathies/)
* **MF-300 (`NCT07921420`):** [ClinicalTrials.gov NCT07921420](https://clinicaltrials.gov/study/NCT07921420)
* **AV078 / Everolimus:** [EVERLAST NCT05835999 (ICF/Trial Info)](https://www.centerwatch.com/clinical-trials/listings/NCT05835999/everolimus-aging-study) · [PMC13705553 (`NCT07680322` citation)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13705553/) · [PMC12226543](https://pmc.ncbi.nlm.nih.gov/articles/PMC12226543/) · [PMC13522638](https://pmc.ncbi.nlm.nih.gov/articles/PMC13522638/)
* **DT2216 / PZ15227 (BCL-xL PROTAC):** [ClinicalTrials.gov NCT04886622](https://clinicaltrials.gov/study/NCT04886622) · [PMID:41225624 (Ph1 DT2216, Nov 2025)](https://pubmed.ncbi.nlm.nih.gov/41225624/) · [PMC13078126 / PMID:41979382 (*Aging Cell*, Apr 2026)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13078126/)
* **α-Klotho & PF4:** [PMID:37400721 / PMC10432271 (*Nat Aging*, Aug 2023)](https://pubmed.ncbi.nlm.nih.gov/37400721/) · [PMID:37587343 / PMC10468395 (*Nature*, Aug 2023)](https://pubmed.ncbi.nlm.nih.gov/37587343/) · [PMID:37587147 (*Nat Commun*, Aug 2023)](https://pubmed.ncbi.nlm.nih.gov/37587147/) · [PMID:37587231 / PMC10501899 (*Nat Aging*, Sep 2023)](https://pubmed.ncbi.nlm.nih.gov/37587231/) · [PMC10773073](https://pmc.ncbi.nlm.nih.gov/articles/PMC10773073/)
* **RNA Durability (A7 modRNA / circRNA / saRNA):** [PMID:41203992 (*Nat Biotechnol*, Nov 2025)](https://pubmed.ncbi.nlm.nih.gov/41203992/) · [PMC12389747 (Jul 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12389747/) · [PMC13108351 (Apr 2026)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13108351/) · [PMC12362096](https://pmc.ncbi.nlm.nih.gov/articles/PMC12362096/)
* **Retinal LNP / ILM / miRNA De-Targeting / OSK:** [PMC9833661 (*Sci Adv*, Jan 2023)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9833661/) · [PMID:41116066 (*Drug Deliv Transl Res*, Jun 2026)](https://pubmed.ncbi.nlm.nih.gov/41116066/) · [PMC11758401 / PMID:39867482 (`miR-122`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11758401/) · [PMC4873559 (`miR-124`/`miR-204`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4873559/) · [PMC7752134 (OSK retina)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7752134/) · [PMC12839720 (Jan 2026)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12839720/)

---

**Boundary/Hash Check Line:** `RULES_TEMPLATE.md=c0ba358` · `Track 3=3d98b34` · `AT001=d532447` (note: `AT002` header referenced pre-audit `a6f4efe`) · `AT002=284735a` · Pending/topline/Epub/preprint: `ER-100` Oct 8, 2026 Eyecelerator conference readout (non-peer-reviewed topline); `MF-300` `NCT07921420` (not yet recruiting); `EVERLAST` `NCT05835999` (completed Jul 2026, full peer-reviewed results pending); `AV078` `NCT07680322` (Ph2 recruiting); `PMID:41203992` (Nov 2025 Epub/early access); all `TH-REV-01/02 v2` upgrades tagged `[H]`.
