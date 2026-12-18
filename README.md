# TH-Lab-Gemini

Open, self-improving research repository for computational and literature-based gerotherapeutic candidate discovery. Our long-term goal is to systematically examine all plausible anti-aging / gerotherapeutic candidates, accumulate methodological lessons after every cycle, and arrive at a rigorously defended conclusion on which candidates are most effective—ahead of accredited external wet-lab validation.

> **Scope Notice:** Content in this repository represents pre-clinical literature synthesis and candidate prioritization for research review only. It is not individualized medical advice, clinical guidance, or endorsement of off-label use.

## Evolving Methodology Framework (`methodology/`)

Every upcoming research cycle (`010+`) builds directly on these three living governance documents:

- **[`LESSONS_LEARNED.md`](methodology/LESSONS_LEARNED.md)** — Versioned ledger (`L-001`–`L-033`, `v1.8`) of failure modes, replication reversals, formulation/PK gaps, the lean single-file batching workflow (`L-030`), the core real-world human-benefit principle (`L-031`), and the **Generalizability Gate** (cross-cutting universal rules only; one-off drug quirks remain inside each project's `report.md`).
- **[`CANDIDATE_MASTER_LEDGER.md`](methodology/CANDIDATE_MASTER_LEDGER.md)** — Standardized 0–100 Multi-Criteria Scoring Rubric and live leaderboard (`v1.8`, **43 candidates scored**).
- **[`RESEARCH_WORKFLOW.md`](methodology/RESEARCH_WORKFLOW.md)** — Repeatable 6-step evolving research cycle, hard operational constraints (GitHub-only, no NotebookLM, maturity before lab outreach), and the mandatory 3-item plain-language reporting rule (`연구주제 / 연구목적 / 결론`).

### Adopted Workflow & Guiding Principles (Post-Project 009)
- **Low-Approval Lean Batching Workflow (`L-030`):** Consolidate each project's evaluation report, scoring tables, and verified primary sources into a **single `report.md`** and minimize commit count to reduce approval friction while preserving full auditability.
- **Core Human-Benefit Principle (`L-031` — 실질적 효과 및 인류 기여 가치 평가):** Every study must evaluate genuine real-world human benefit—weighing meaningful effect size vs. safety margin, affordability/accessibility/scalability, and practical clinical impact—rather than academic novelty or marginal biomarker shifts alone.
- **Generalizability Gate (`LESSONS_LEARNED.md` `v1.7`):** Promote only cross-cutting methodological rules applicable across multiple future candidate classes and studies (`L-032` Causal Hierarchy for Non-RCT Human Evidence, `L-033` Primary vs. Secondary Prevention Risk-Flip Gate); keep one-off, compound-specific quirks inside the corresponding project `report.md` (quality over quantity).

## Repository Directory Map
```text
TH-Lab-Gemini/
├── README.md
├── methodology/
│   ├── LESSONS_LEARNED.md           # Living ledger of methodological lessons (L-001–L-033, v1.8, Generalizability Gate)
│   ├── CANDIDATE_MASTER_LEDGER.md   # Master leaderboard, 0-100 rubric (43 scored, v1.8)
│   └── RESEARCH_WORKFLOW.md         # 6-step evolving research cycle & reporting rule
└── research/
    ├── 001-gerotherapeutic-candidates/
    │   ├── report.md                # Baseline candidate comparison & top shortlist
    │   └── sources.md               # Verified primary references (PubMed, PMC, FDA)
    ├── 002-wetlab-protocols-and-partners/
    │   ├── validation-protocols.md  # Preclinical wet-lab protocols, QC & go/no-go gates
    │   └── partner-labs.md          # Verified South Korea & international CROs / institutes
    ├── 003-metabolic-itp-and-glynac/
    │   ├── report.md                # Acarbose, Canagliflozin, 17α-E2, Metformin, GlyNAC
    │   └── sources.md               # Verified primary sources (NIA ITP, bioRxiv, PubMed/PMC)
    ├── 004-nextgen-senolytics/
    │   ├── report.md                # UBX1325, uPAR CAR-T/BiTE, Fisetin, Navitoclax/PROTAC
    │   └── sources.md               # Verified primary sources (ClinicalTrials.gov, PubMed/PMC)
    ├── 005-autophagy-sirtuins-nad/
    │   ├── report.md                # Spermidine, MIB-626, Standard NMN/NR, Resveratrol, SRT2104
    │   └── sources.md               # Verified primary sources (PubMed, PMC, FDA, ClinicalTrials.gov)
    ├── 006-systemic-rejuvenation-telomeres/
    │   ├── report.md                # Klotho, AAV/CMV-TERT, TAC, TA-65, TPE context
    │   └── sources.md               # Verified primary sources (Nature Aging, Mol Ther, Cell, PubMed/PMC)
    ├── 007-partial-reprogramming/
    │   ├── report.md                # ER-100, Systemic AAV-OSK, Turn Bio ERA™ mRNA / TRN-001, Small-Molecule OSK Cocktails
    │   └── sources.md               # Verified primary sources (Nature, Cell, ClinicalTrials.gov, PubMed/PMC)
    ├── 008-itp-hits-and-longevity-nutrients/
    │   └── report.md                # Single-file lean report + verified sources: Astaxanthin, Ergothioneine, Micro-dose Lithium, Meclizine
    ├── 009-repurposed-drugs-and-vaccines/
        └── report.md                # Single-file lean report + verified sources: Shingles Vaccine, Captopril, Glycine, PDE5i, Aspirin, NDGA, GLP-1 re-eval
    └── 010-clinical-pivots-and-mechanistic-gaps/
        └── report.md                # Single-file lean report + verified sources: Elamipretide, Ca-AKG, TRIIM / TRIIM-X, 16α-Hydroxyestradiol
```

## Research Progress
| ID | Topic | Cutoff Date | Status | Key Outputs |
| :---: | :--- | :---: | :--- | :--- |
| **001** | Anti-Aging / Gerotherapeutic Candidate Discovery | December 2026 | Complete (Baseline `v1.0`) | [Report](research/001-gerotherapeutic-candidates/report.md) · [Sources](research/001-gerotherapeutic-candidates/sources.md) |
| **002** | Preclinical Wet-Lab Protocols & Partner Labs | December 2026 | Complete (Held Pending Queue Maturity `L-010`) | [Protocols](research/002-wetlab-protocols-and-partners/validation-protocols.md) · [Partner Labs](research/002-wetlab-protocols-and-partners/partner-labs.md) |
| **003** | Metabolic ITP Candidates & GlyNAC Deep-Dive | December 2026 | Complete (`v1.1` Ledger + `L-012`–`L-014`) | [Report](research/003-metabolic-itp-and-glynac/report.md) · [Sources](research/003-metabolic-itp-and-glynac/sources.md) |
| **004** | Next-Gen Senolytics (UBX1325, uPAR CAR-T, Fisetin, Navitoclax) | December 2026 | Complete (`v1.2` Ledger + `L-015`–`L-017`) | [Report](research/004-nextgen-senolytics/report.md) · [Sources](research/004-nextgen-senolytics/sources.md) |
| **005** | Autophagy, Sirtuins & NAD+ (Spermidine, MIB-626, Standard NMN/NR, Resveratrol, SRT2104) | December 2026 | Complete (`v1.3` Ledger + `L-018`–`L-020`) | [Report](research/005-autophagy-sirtuins-nad/report.md) · [Sources](research/005-autophagy-sirtuins-nad/sources.md) |
| **006** | Systemic Rejuvenation & Telomeres (Klotho, TERT, TAC, TA-65) | December 2026 | Complete (`v1.4` Ledger + `L-021`–`L-023`) | [Report](research/006-systemic-rejuvenation-telomeres/report.md) · [Sources](research/006-systemic-rejuvenation-telomeres/sources.md) |
| **007** | Partial Epigenetic Reprogramming (ER-100, Systemic AAV-OSK, Turn Bio ERA™ mRNA / TRN-001, Small-Molecule OSK Cocktails) | December 2026 | Completed (`v1.5` Ledger + `L-024`–`L-026`) | [Report](research/007-partial-reprogramming/report.md) · [Sources](research/007-partial-reprogramming/sources.md) |
| **008** | Recent ITP Hits & Longevity Nutrients (Astaxanthin, Meclizine, Lithium (micro-dose), Ergothioneine) | December 2026 | Completed (`v1.6` Ledger + `L-027`–`L-031`, Lean Batching) | [Report (incl. Verified Sources)](research/008-itp-hits-and-longevity-nutrients/report.md) |
| **009** | Low-Cost Repurposed Drugs, Vaccines & GLP-1 Re-evaluation (Shingles Vaccine, Captopril, Glycine, PDE5i, Low-dose Aspirin, NDGA, GLP-1 re-eval) | December 2026 | **Completed** (`v1.7` Ledger + Generalizability Gate + `L-032`–`L-033`, Lean Batching) | [Report (incl. Verified Sources)](research/009-repurposed-drugs-and-vaccines/report.md) |
| **010** | Clinical Pivots & Mechanistic Gaps (Elamipretide / SS-31 / Forzinity, Ca-AKG, TRIIM / TRIIM-X, 16α-Hydroxyestradiol) | December 2026 | **Completed** (`v1.8` Ledger + Generalizability Gate: no new universal rules, `L-001`–`L-033`, Lean Batching) | [Report (incl. Verified Sources)](research/010-clinical-pivots-and-mechanistic-gaps/report.md) |

## Recommended Next Phase

With **43 candidates scored across 10 projects** and **`v1.8` methodology established (`L-001`–`L-033`)**, core pharmacologic, vaccine, nutrient, gene/cell, and mitochondrial gaps are now covered. The next queued phase is:

- **43-candidate Cross-Project Synthesis & Shortlist Validation Design (Queued Next):** With core pharmacologic, vaccine, nutrient, gene/cell, and mitochondrial gaps now covered, conduct a full cross-project synthesis across all 43 scored candidates and design shortlist wet-lab / translational validation protocols prior to any external lab outreach (`L-010`).
- **Full Synthesis & Shortlist Review (Subsequent Gate):** Prior to any external wet-lab outreach (`L-010`), synthesize the `v1.8` Top 6 leaderboard (**Rapamycin 79**, **Shingles Vaccine 73**, **Captopril 71**, **Acarbose 70**, **Canagliflozin 69**, **D+Q 69**).

## Research Standards
- **Primary-Source & Falsification First:** Every score traces to PubMed/PMC DOIs, ClinicalTrials.gov records, or regulatory filings—explicitly auditing null trials, pending-trial discounts (`L-017`), post-hoc endpoints (`L-014`), short-lived control baselines (`L-028`), causal hierarchy for non-RCT human evidence (`L-032`), primary vs. secondary prevention risk-flips (`L-033`), and replication reversals (`L-004`).
- **Disease-Anchored & Sex-Disaggregated:** Evaluate candidates against approvable disease indications (`L-001`) and separate male vs. female / early- vs. late-start outcomes (`L-002`, `L-012`).
- **Dose, Target-Tissue & Geriatric/Cancer Safety Rigor:** Screen inverted-U dose ladders (`L-021`), verify chow/delivered-dose PK via LC-MS/MS (`L-005`, `L-027`), require target-tissue engagement over blood/LTL surrogates (`L-018`, `L-022`), enforce human genomic-stability gates (`L-023`), apply AGS Beers Criteria® geriatric safety checks (`L-029`), and penalize PK variability/discontinuations (`L-020`).
- **Real-World Human Benefit & Lean Governance:** Audit genuine human value, affordability/accessibility, and practical impact in every study (`L-031`), keep documentation consolidated and low-overhead (`L-030`), and enforce the Generalizability Gate in `LESSONS_LEARNED.md`.
- **GitHub-Only Institutional Memory:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
