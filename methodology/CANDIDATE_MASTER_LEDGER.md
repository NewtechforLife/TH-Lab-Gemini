# Candidate Master Ledger (`TH-Lab-Gemini`)

**Repository:** `TH-Lab-Gemini` · **Version:** `v1.0` · **Last Updated:** December 2026

> Master tracker of **all** gerotherapeutic candidates reviewed in Project 001 and the systematic backlog queue for upcoming cycles (`003+`). Unreviewed candidates are strictly marked `Queued` (never assigned guessed scores).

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

*Note: Scores for Project 001 candidates below are **provisional v1.0 literature-baseline scores** subject to revision whenever new trial readouts, falsification papers, or lesson adjustments (`LESSONS_LEARNED.md`) arrive.*

---

## 1. Evaluated Candidates (Project 001 Baseline — Provisional v1.0 Scores)

| Candidate | Class | Cross-Species (20) | Human (20) | Safety (20) | Breadth (15) | Regulatory (15) | Independence (10) | **Total (100)** | Status / Key Flag |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Rapamycin (sirolimus)** | mTORC1 inhibitor | 19 | 12 | 12 | 14 | 13 | 9 | **79** | Shortlisted Benchmark — Check commercial PK (`L-005`) & male HbA1c (`L-002`) |
| **Dasatinib + Quercetin (D+Q)** | Senolytic cocktail | 14 | 13 | 11 | 12 | 12 | 7 | **69** | Shortlisted Senolytic — 2026 MASH RCT met; require `p16` stratification (`L-007`) |
| **Anti-IL-11 mAb** | Inflammaging biologic | 17 | 6 | 12 | 14 | 10 | 7 | **66** | Shortlisted High-Upside — Late-life mouse lifespan +22.5–25%; pending human aging trial |
| **Urolithin A** | Mitophagy inducer | 11 | 14 | 17 | 10 | 11 | 4 | **67** | Shortlisted Mito/Combo — Single-sponsor bias penalty (`L-006`); orthogonal to NAD+ |
| **Canagliflozin** | SGLT2 inhibitor | 14 | 11 | 14 | 11 | 14 | 8 | **72** | Deep-Dive Needed (Project 003) — Male-only ITP survival (`L-002`) |
| **Acarbose** | α-Glucosidase inhibitor | 14 | 8 | 14 | 10 | 13 | 8 | **67** | Deep-Dive Needed (Project 003) — Male-biased ITP; synergy with rapamycin |
| **Metformin** | AMPK / biguanide | 10 | 11 | 15 | 11 | 13 | 6 | **66** | Deep-Dive Needed (Project 003) — TAME fundraising pending (`L-001`) |
| **17α-Estradiol** | Non-feminizing steroid | 13 | 6 | 12 | 9 | 7 | 8 | **55** | Deep-Dive Needed (Project 003) — Male-only ITP (`L-002`) |
| **GLP-1 Agonists (semaglutide / tirzepatide)** | Incretin modulator | 7 | 12 | 13 | 11 | 14 | 5 | **62** | Deep-Dive Needed — Clock signals confounded by weight loss (`L-003`) |
| **Fisetin** | Senolytic flavonoid | 10 | 7 | 15 | 9 | 10 | 5 | **56** | Deep-Dive Needed (Project 004) — Knee OA null; AFFIRM pending |
| **NMN / NR** | NAD+ precursors | 6 | 10 | 17 | 10 | 10 | 5 | **58** | Deep-Dive Needed (Project 004) — NR null in ITP; FDA NMN reversal Sept 2025 |
| **Canakinumab / Colchicine** | IL-1β / NLRP3 inhibitor | 8 | 14 | 7 | 9 | 12 | 8 | **58** | Reference Benchmark — Fatal infection / null all-cause mortality flag (`L-009`) |
| **Small-Molecule OSK Cocktails** | Epigenetic reprogramming | 4 | 2 | 4 | 13 | 4 | 5 | **32** | Exploratory Only — Identity-loss / teratogenicity gate (`L-008`) |
| **Taurine** | Endogenous amino acid | 11 | 4 | 17 | 8 | 9 | 2 | **51** | **Negative/Cautionary Control** — NIA 2025 *Science* longitudinal reversal (`L-004`) |

---

## 2. Systematic Backlog Queue (Upcoming Research Cycles `003+`)

| Target Cycle | Candidate / Class | Primary Aging Hallmark | Priority Rationale | Status |
| :---: | :--- | :--- | :--- | :---: |
| **Project 003** | **Canagliflozin, Acarbose, 17α-Estradiol, Metformin** *(deep-dive + combinations)* | Deregulated nutrient sensing | Highest non-rapamycin ITP mammalian evidence; resolve sex bias & combination synergy | `Queued` |
| **Project 003** | **GlyNAC (Glycine + N-acetylcysteine)** | Mitochondrial dysfunction; oxidative stress | Human RCT biomarker & muscle strength signals; needs falsification & sponsor audit | `Queued` |
| **Project 004** | **Navitoclax (ABT-263), UBX1325 (foselutoclax), Fisetin (updated)** | Cellular senescence | Compare BCL-xL selectivity, ocular/tissue delivery, and thrombocytopenia mitigation | `Queued` |
| **Project 004** | **uPAR-targeted Senolytic CAR-T / Antibody-Drug Conjugates** | Cellular senescence | Next-gen precision clearance modalities bypassing small-molecule toxicity | `Queued` |
| **Project 005** | **Spermidine** | Loss of proteostasis / autophagy | Natural polyamine autophagy inducer; evaluate human cohort vs. RCT evidence | `Queued` |
| **Project 005** | **Resveratrol & STACs (SRT2104, MIB-626)** | Sirtuin / NAD+ signaling | Falsification-first audit of past replication failures vs. next-gen NAD+ boosters | `Queued` |
| **Project 006** | **Klotho (soluble α-Klotho protein / enhancers)** | Systemic rejuvenation / neuro-renal aging | Non-human primate cognition & rodent healthspan; delivery & durability hurdles | `Queued` |
| **Project 006** | **Telomerase / TERT Activators (gene therapy & small molecules)** | Telomere attrition | Weigh rejuvenation potential against cancer/genomic-instability risk | `Queued` |
| **Project 007** | **ER-100 (OSK gene therapy) & Next-Gen Partial Reprogramming** | Epigenetic alterations | Track Phase 1 human safety milestones following Jan 2026 FDA IND clearance | `Queued` |
| **Project 008** | **Astaxanthin, Meclizine, Lithium (micro-dose), Ergothioneine** | Multi-hallmark / ITP long tail | Systematic screen of secondary ITP & emerging micronutrient candidates | `Queued` |

---

## Revision History
- **v1.0 (Dec 2026):** Established 6-criterion 0–100 rubric, migrated provisional Project 001 scores, and created systematic Project `003–008` backlog queue.
