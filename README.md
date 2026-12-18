# TH-Lab-Gemini

Open, self-improving research repository for computational and literature-based gerotherapeutic candidate discovery. Our long-term goal is to systematically examine all plausible anti-aging / gerotherapeutic candidates, accumulate methodological lessons after every cycle, and arrive at a rigorously defended conclusion on which candidates are most effective—ahead of accredited external wet-lab validation.

> **Scope Notice:** Content in this repository represents pre-clinical literature synthesis and candidate prioritization for research review only. It is not individualized medical advice, clinical guidance, or endorsement of off-label use.

## Evolving Methodology Framework (`methodology/`)

Every upcoming research cycle (`009+`) builds directly on these three living governance documents:

- **[`LESSONS_LEARNED.md`](methodology/LESSONS_LEARNED.md)** — Versioned ledger (`L-001`–`L-031`, `v1.6`) of failure modes, replication reversals, formulation/PK gaps, the lean single-file batching workflow (`L-030`), and the core real-world human-benefit principle (`L-031`).
- **[`CANDIDATE_MASTER_LEDGER.md`](methodology/CANDIDATE_MASTER_LEDGER.md)** — Standardized 0–100 Multi-Criteria Scoring Rubric and live leaderboard (`v1.6`, **33 candidates scored**).
- **[`RESEARCH_WORKFLOW.md`](methodology/RESEARCH_WORKFLOW.md)** — Repeatable 6-step evolving research cycle, hard operational constraints (GitHub-only, no NotebookLM, maturity before lab outreach), and the mandatory 3-item plain-language reporting rule (`연구주제 / 연구목적 / 결론`).

### Adopted Workflow & Guiding Principles (Post-Project 008)

- **Low-Approval Lean Batching Workflow (`L-030`):** Consolidate each project's evaluation report, scoring tables, and verified primary sources into a **single `report.md`** and minimize commit count to reduce approval friction while preserving full auditability.
- **Core Human-Benefit Principle (`L-031` — 실질적 효과 및 인류 기여 가치 평가):** Every study must evaluate genuine real-world human benefit—weighing meaningful effect size vs. safety margin, affordability/accessibility/scalability, and practical clinical impact—rather than academic novelty or marginal biomarker shifts alone.

## Repository Directory Map

```
TH-Lab-Gemini/
├── README.md
├── methodology/
│   ├── LESSONS_LEARNED.md           # Living ledger of methodological lessons (L-001–L-031, v1.6)
│   ├── CANDIDATE_MASTER_LEDGER.md   # Master leaderboard, 0-100 rubric (33 scored, v1.6)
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
    └── 008-itp-hits-and-longevity-nutrients/
        └── report.md                # Single-file lean report + verified sources: Astaxanthin, Ergothioneine, Micro-dose Lithium, Meclizine
```

## Research Progress

| ID | Topic | Cutoff Date | Status | Key Outputs |
| --- | --- | --- | --- | --- |
| `001` | Anti-Aging / Gerotherapeutic Candidate Discovery | December 2026 | Complete (Baseline `v1.0`) | [Report](research/001-gerotherapeutic-candidates/report.md) · [Sources](research/001-gerotherapeutic-candidates/sources.md) |
| `002` | Preclinical Wet-Lab Protocols & Partner Labs | December 2026 | Complete (Held Pending Queue Maturity `L-010`) | [Protocols](research/002-wetlab-protocols-and-partners/validation-protocols.md) · [Partner Labs](research/002-wetlab-protocols-and-partners/partner-labs.md) |
| `003` | Metabolic ITP Candidates & GlyNAC Deep-Dive | December 2026 | Complete (`v1.1` Ledger + `L-012`–`L-014`) | [Report](research/003-metabolic-itp-and-glynac/report.md) · [Sources](research/003-metabolic-itp-and-glynac/sources.md) |
| `004` | Next-Gen Senolytics (UBX1325, uPAR CAR-T, Fisetin, Navitoclax) | December 2026 | Complete (`v1.2` Ledger + `L-015`–`L-017`) | [Report](research/004-nextgen-senolytics/report.md) · [Sources](research/004-nextgen-senolytics/sources.md) |
| `005` | Autophagy, Sirtuins & NAD+ (Spermidine, MIB-626, Standard NMN/NR, Resveratrol, SRT2104) | December 2026 | Complete (`v1.3` Ledger + `L-018`–`L-020`) | [Report](research/005-autophagy-sirtuins-nad/report.md) · [Sources](research/005-autophagy-sirtuins-nad/sources.md) |
| `006` | Systemic Rejuvenation & Telomeres (Klotho, TERT, TAC, TA-65) | December 2026 | Complete (`v1.4` Ledger + `L-021`–`L-023`) | [Report](research/006-systemic-rejuvenation-telomeres/report.md) · [Sources](research/006-systemic-rejuvenation-telomeres/sources.md) |
| `007` | Partial Epigenetic Reprogramming (ER-100, Systemic AAV-OSK, Turn Bio ERA™ mRNA / TRN-001, Small-Molecule OSK Cocktails) | December 2026 | Completed (Dec 2026) | [Report](research/007-partial-reprogramming/report.md) · [Sources](research/007-partial-reprogramming/sources.md) |
| `008` | Recent ITP Hits & Longevity Nutrients (Astaxanthin, Meclizine, Lithium (micro-dose), Ergothioneine) | December 2026 | Completed (`v1.6` Ledger + `L-027`–`L-031`, Lean Batching) | [Report (incl. Verified Sources)](research/008-itp-hits-and-longevity-nutrients/report.md) |

## Recommended Next Phase

With **33 candidates scored across 8 projects** and `v1.6` methodology established (`L-001`–`L-031`), two high-value next steps are recommended:

1. **Full Synthesis & Shortlist Review (Recommended First):** Conduct a cross-portfolio synthesis of the top-ranked candidates (`Rapamycin 79`, `Acarbose 70`, `Canagliflozin 69`, `D+Q 69`, `Astaxanthin 68`, `Urolithin A 67`, `Anti-IL-11 66`, `Klotho 65`), ranking synergy combinations, cost/accessibility (`L-031`), and wet-lab readiness (`L-010`) before authorizing any external lab outreach.
2. **Project 009 (Optional Targeted Expansion):** If additional coverage is desired prior to wet-lab validation, evaluate high-interest remaining modalities using the lean single-file workflow (`L-030`) and `L-031` human-benefit gate (e.g., combination/polypharmacy protocols, emerging ITP cohorts, or mitochondrial/proteostasis agents).

## Research Standards

1. **Primary-Source & Falsification First:** Every score traces to PubMed/PMC DOIs, ClinicalTrials.gov records, or regulatory filings—explicitly auditing null trials, pending-trial discounts (`L-017`), post-hoc endpoints (`L-014`), short-lived control baselines (`L-028`), and replication reversals (`L-004`).
2. **Disease-Anchored & Sex-Disaggregated:** Evaluate candidates against approvable disease indications (`L-001`) and separate male vs. female / early- vs. late-start outcomes (`L-002`, `L-012`).
3. **Dose, Target-Tissue & Geriatric/Cancer Safety Rigor:** Screen inverted-U dose ladders (`L-021`), verify chow/delivered-dose PK via LC-MS/MS (`L-005`, `L-027`), require target-tissue engagement over blood/LTL surrogates (`L-018`, `L-022`), enforce human genomic-stability gates (`L-023`), apply AGS Beers Criteria® geriatric safety checks (`L-029`), and penalize PK variability/discontinuations (`L-020`).
4. **Real-World Human Benefit & Lean Governance:** Audit genuine human value, affordability/accessibility, and practical impact in every study (`L-031`), while keeping documentation consolidated and low-overhead (`L-030`).
5. **GitHub-Only Institutional Memory:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
