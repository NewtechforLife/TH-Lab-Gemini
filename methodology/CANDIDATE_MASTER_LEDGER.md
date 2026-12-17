# Candidate Master Ledger (`TH-Lab-Gemini`)

**Repository:** `TH-Lab-Gemini` · **Version:** `v1.4` · **Last Updated:** December 2026 (post-Project 006)

> Master tracker of **all** gerotherapeutic candidates evaluated to date and the systematic backlog queue for upcoming cycles (`007+`). Unreviewed candidates stay strictly marked `Queued` (never assigned guessed scores).

---

## Standardized Multi-Criteria Scoring Rubric (0–100 Points)

| Criterion | Weight | Scoring Anchors |
| :--- | :---: | :--- |
| **1. Cross-Species Efficacy** | **20** | 0–5: Cellular only · 6–10: Invertebrate/single rodent model · 11–15: Replicated mammalian healthspan or single-sex lifespan · 16–20: Replicated **both-sex** mammalian lifespan (e.g., NIA ITP / late-life intervention) |
| **2. Human Clinical Evidence** | **20** | 0–4: None · 5–9: Observational/biomarker only · 10–14: Phase 1/early RCT (safety or single-arm/mixed endpoints) · 15–20: Replicated Phase 2/3 RCT with hard functional or clinical endpoints |
| **3. Safety & Selectivity Window** | **20** | 0–5: Severe dose-limiting toxicity / teratogenicity / fatal infection signal · 6–11: Notable off-target/metabolic/polypharmacy risk · 12–16: Manageable, reversible AEs in supervised cohorts · 17–20: Wide therapeutic index, strong human long-term safety |
| **4. Aging-Hallmark Breadth & Synergy** | **15** | 0–4: Single narrow downstream target · 5–9: Affects 1–2 hallmarks · 10–15: Multi-hallmark hub (e.g., ERK–AMPK–mTORC1) or clearly orthogonal combination synergy |
| **5. Translational & Regulatory Feasibility** | **15** | 0–4: No feasible disease anchor / extreme delivery barrier · 5–9: Early IND / formulation or cost hurdles · 10–15: Approved Rx repurposing or clear disease-anchored FDA/MFDS path (Lesson `L-001`) |
| **6. Data Independence & Reproducibility** | **10** | 0–3: Single-sponsor only, unreplicated, or major contradiction (Lessons `L-004`, `L-006`) · 4–6: Partial replication or formulation/clock caveats (`L-003`, `L-005`) · 7–10: Independent multi-lab replication with clean negative controls |

---

## 1. Overall Leaderboard (Evaluated Through Project 006 — v1.4)

| Rank | Candidate | Class | Cycle | Cross-Species (20) | Human (20) | Safety (20) | Breadth (15) | Regulatory (15) | Independence (10) | **Total (100)** | Key Status / Flag |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **Rapamycin (sirolimus)** | mTORC1 inhibitor | P001 | 19 | 12 | 12 | 14 | 13 | 9 | **79** | Overall Benchmark — Commercial API PK (`L-005`), male HbA1c (`L-002`) |
| **2** | **Acarbose** *(esp. + Rapamycin)* | α-Glucosidase inhibitor | P003 | 16 | 9 | 13 | 11 | 13 | 8 | **70** | +22% M / +5% F ITP; **+29% M / +22% F w/ Rapa** (`L-013`) |
| **3** | **Canagliflozin** | SGLT2 inhibitor | P003 | 13 | 12 | 11 | 11 | 14 | 8 | **69** | **Late-start female toxicity** (`L-012`); fracture signal |
| **3** | **Dasatinib + Quercetin (D+Q)** | Senolytic cocktail | P001 | 14 | 13 | 11 | 12 | 12 | 7 | **69** | Senolytic Benchmark — 2026 MASH RCT met; `p16` stratification (`L-007`) |
| **5** | **Urolithin A** | Mitophagy inducer | P001 | 11 | 14 | 17 | 10 | 11 | 4 | **67** | Single-sponsor penalty (`L-006`) |
| **6** | **Anti-IL-11 mAb** | Inflammaging biologic | P001 | 17 | 6 | 12 | 14 | 10 | 7 | **66** | Late-life mouse +22.5–25%; pending human aging trial |
| **7** | **Klotho (α-Klotho protein / AAV)** | Systemic rejuvenation | **P006** | 16 | 6 | 13 | 14 | 9 | 7 | **65** | **New (`P006`)** — **NHP memory (`L-021`)**; male AAV +19.7%; female attrition |
| **8** | **UBX1325 (foselutoclax)** | Intravitreal BCL-xL inhibitor | P004 | 10 | 14 | 16 | 7 | 12 | 5 | **64** | Bypasses platelet tox (`L-015`); **missed ASPIRE wk 20/24 window** (`L-014`) |
| **9** | **Spermidine** | Autophagy polyamine | P005 | 12 | 8 | 18 | 10 | 10 | 5 | **63** | High safety; **SmartAge primary null** (~10% dose bump, `L-019`) |
| **10** | **GLP-1 Agonists (semaglutide / tirzepatide)** | Incretin modulator | P001 | 7 | 12 | 13 | 11 | 14 | 5 | **62** | Clock signals confounded by weight loss (`L-003`) |
| **11** | **Metformin** | AMPK / biguanide | P003 | 8 | 10 | 15 | 10 | 12 | 4 | **59** | **Null alone in ITP**; failed human survival replication (`L-013`) |
| **12** | **Canakinumab / Colchicine** | IL-1β / NLRP3 inhibitor | P001 | 8 | 14 | 7 | 9 | 12 | 8 | **58** | Fatal infection / null all-cause mortality (`L-009`) |
| **13** | **MIB-626 (β-NMN)** | Crystalline NAD+ precursor | P005 | 6 | 11 | 16 | 10 | 10 | 3 | **56** | Lipid/BP/weight signal; **no muscle NAD+/function** (`L-018`); single sponsor (`L-006`) |
| **13** | **GlyNAC** *(Glycine + NAC)* | Glutathione precursor | P003 | 8 | 11 | 16 | 9 | 9 | 3 | **56** | n=12/arm single-lab; aging hallmarks **post-hoc** (`L-014`) |
| **13** | **17α-Estradiol** | Non-feminizing steroid | P003 | 13 | 7 | 12 | 9 | 7 | 8 | **56** | Male-only ITP +19% (`L-002`); 2024/25 male pilot |
| **16** | **uPAR CAR-T** *(+ BiTE note)* | Immune senolytic | P004 | 15 | 2 | 10 | 13 | 7 | 8 | **55** | Durable mouse/NHP BiTE; **ALT/AST + uPAR+ T cells** (`L-016`) |
| **17** | **AAV/CMV-TERT** | Telomerase gene therapy | **P006** | 15 | 2 | 9 | 12 | 8 | 8 | **54** | **New (`P006`)** — Strong mouse lifespan; **human cancer-evolution gap** (`L-023`) |
| **18** | **Standard NMN / NR** | NAD+ precursors | P005 | 6 | 8 | 17 | 10 | 9 | 3 | **53** | **NR null in ITP & July 2026 MCI RCT** (`L-018`); Sept 2025 FDA reversal |
| **19** | **Taurine** | Endogenous amino acid | P001 | 11 | 4 | 17 | 8 | 9 | 2 | **51** | **Negative/Cautionary Control** — NIA 2025 *Science* reversal (`L-004`) |
| **20** | **Fisetin** | Senolytic flavonoid | P004 | 6 | 6 | 15 | 9 | 9 | 4 | **49** | **Failed NIA ITP lifespan** (`PMC10828146`) + knee OA null (`L-017`) |
| **20** | **TAC (TERT Activator)** | Small-molecule TERT | **P006** | 11 | 2 | 10 | 13 | 7 | 6 | **49** | **New (`P006`)** — *Cell* 2024 mouse DNAm/cognition; preclinical only |
| **22** | **TA-65 (Cycloastragenol)** | Telomerase supplement | **P006** | 7 | 9 | 15 | 6 | 8 | 3 | **48** | **New (`P006`)** — **Industry bias + zero frailty/CRP gain** (`L-022`) |
| **23** | **Navitoclax (ABT-263)** | Systemic BCL-2/xL inhibitor | P004 | 14 | 6 | 4 | 10 | 5 | 8 | **47** | **Severe thrombocytopenia** (`L-015`); *in vitro* control only unless PROTAC |
| **23** | **Resveratrol** | Polyphenol / SIRT1 | P005 | 7 | 7 | 15 | 8 | 7 | 3 | **47** | **Failed NIA ITP**; ~31 ng/mL Cmax (`L-005`, `L-020`) |
| **25** | **SRT2104** | Synthetic STAC | P005 | 12 | 5 | 12 | 9 | 3 | 4 | **45** | **Discontinued**; non-proportional PK; **HbA1c +0.48%** (`L-020`) |
| **26** | **Small-Molecule OSK Cocktails** | Epigenetic reprogramming | P001 | 4 | 2 | 4 | 13 | 4 | 5 | **32** | Exploratory Only — Identity-loss / teratogenicity gate (`L-008`) |

---

## 2. Remaining Backlog Queue (Upcoming Research Cycles `007+`)

| Target Cycle | Candidate / Class | Primary Aging Hallmark | Priority Rationale | Status |
| :---: | :--- | :--- | :--- | :---: |
| **Project 007** | **ER-100 (OSK gene therapy) & Next-Gen Partial Reprogramming** | Epigenetic alterations | Track Phase 1 human safety milestones following Jan 2026 FDA IND clearance | `Queued` |
| **Project 008** | **Astaxanthin, Meclizine, Lithium (micro-dose), Ergothioneine** | Multi-hallmark / ITP long tail | Systematic screen of secondary ITP & emerging micronutrient candidates | `Queued` |

---

## Revision History
- **v1.4 (Dec 2026):** Completed **Project 006** (Systemic Rejuvenation & Telomeres); scored Klotho (`65`), AAV/CMV-TERT (`54`), TAC (`49`), and TA-65 (`48`).
- **v1.3 (Dec 2026):** Completed **Project 005** (Autophagy, Sirtuins & NAD+); scored Spermidine (`63`), MIB-626 (`56`), Resveratrol (`47`), SRT2104 (`45`), and revised Standard NMN/NR (`53`, −5).
- **v1.2 (Dec 2026):** Completed **Project 004** (Next-Gen Senolytics); scored UBX1325 (`64`), uPAR CAR-T (`55`), Navitoclax (`47`), and revised Fisetin (`49`, −7).
- **v1.1 (Dec 2026):** Completed **Project 003**; updated Acarbose (`70`), Canagliflozin (`69`), Metformin (`59`), 17α-Estradiol (`56`), and scored GlyNAC (`56`).
- **v1.0 (Dec 2026):** Established 6-criterion 0–100 rubric and Project `003–008` backlog queue.
