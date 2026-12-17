# TH-Lab-Gemini

Open, **self-improving research repository** for computational and literature-based **gerotherapeutic candidate discovery**. Our long-term goal is to systematically examine **all plausible anti-aging / gerotherapeutic candidates**, accumulate methodological lessons after every cycle, and arrive at a rigorously defended conclusion on which candidates are most effective—ahead of accredited external wet-lab validation.

> **Scope Notice:** Content in this repository represents pre-clinical literature synthesis and candidate prioritization for research review only. It is **not** individualized medical advice, clinical guidance, or endorsement of off-label use.

## Evolving Methodology Framework (`methodology/`)

Every upcoming research cycle (`008+`) builds directly on these three living governance documents:

- **[LESSONS_LEARNED.md](methodology/LESSONS_LEARNED.md)** — Versioned ledger (`L-001`–`L-026`, `v1.5`) of failure modes, replication reversals, formulation/PK gaps, and concrete rules enforced across future studies.
- **[CANDIDATE_MASTER_LEDGER.md](methodology/CANDIDATE_MASTER_LEDGER.md)** — Standardized **0–100 Multi-Criteria Scoring Rubric**, live leaderboard (`v1.5`, 29 candidates scored), and the systematic `Queued` backlog (`Project 008`).
- **[RESEARCH_WORKFLOW.md](methodology/RESEARCH_WORKFLOW.md)** — Repeatable **6-step evolving research cycle**, hard operational constraints (GitHub-only, no NotebookLM, maturity before lab outreach), and the mandatory **3-item plain-language reporting rule** (`연구주제 / 연구목적 / 결론`).

## Repository Directory Map

```text
TH-Lab-Gemini/
├── README.md
├── methodology/
│   ├── LESSONS_LEARNED.md           # Living ledger of methodological lessons (L-001–L-026)
│   ├── CANDIDATE_MASTER_LEDGER.md   # Master leaderboard, 0-100 rubric (29 scored) & Project 008 queue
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
    └── 007-partial-reprogramming/
        ├── report.md                # ER-100, Systemic AAV-OSK, Turn Bio ERA™ mRNA / TRN-001, Small-Molecule OSK Cocktails
        └── sources.md               # Verified primary sources (Nature, Cell, ClinicalTrials.gov, PubMed/PMC)
```

## Research Progress

| ID | Topic | Cutoff Date | Status | Key Outputs |
| :--- | :--- | :--- | :--- | :--- |
| `001` | Anti-Aging / Gerotherapeutic Candidate Discovery | December 2026 | Complete (Baseline v1.0) | [Report](research/001-gerotherapeutic-candidates/report.md) · [Sources](research/001-gerotherapeutic-candidates/sources.md) |
| `002` | Preclinical Wet-Lab Protocols & Partner Labs | December 2026 | Complete (Held Pending Queue Maturity `L-010`) | [Protocols](research/002-wetlab-protocols-and-partners/validation-protocols.md) · [Partner Labs](research/002-wetlab-protocols-and-partners/partner-labs.md) |
| `003` | Metabolic ITP Candidates & GlyNAC Deep-Dive | December 2026 | Complete (`v1.1` Ledger + `L-012`–`L-014`) | [Report](research/003-metabolic-itp-and-glynac/report.md) · [Sources](research/003-metabolic-itp-and-glynac/sources.md) |
| `004` | Next-Gen Senolytics (UBX1325, uPAR CAR-T, Fisetin, Navitoclax) | December 2026 | Complete (`v1.2` Ledger + `L-015`–`L-017`) | [Report](research/004-nextgen-senolytics/report.md) · [Sources](research/004-nextgen-senolytics/sources.md) |
| `005` | Autophagy, Sirtuins & NAD+ (Spermidine, MIB-626, Standard NMN/NR, Resveratrol, SRT2104) | December 2026 | Complete (`v1.3` Ledger + `L-018`–`L-020`) | [Report](research/005-autophagy-sirtuins-nad/report.md) · [Sources](research/005-autophagy-sirtuins-nad/sources.md) |
| `006` | Systemic Rejuvenation & Telomeres (Klotho, TERT, TAC, TA-65) | December 2026 | Complete (`v1.4` Ledger + `L-021`–`L-023`) | [Report](research/006-systemic-rejuvenation-telomeres/report.md) · [Sources](research/006-systemic-rejuvenation-telomeres/sources.md) |
| `007` | Partial Epigenetic Reprogramming (ER-100, Systemic AAV-OSK, Turn Bio ERA™ mRNA / TRN-001, Small-Molecule OSK Cocktails) | December 2026 | Completed (Dec 2026) | [Report](research/007-partial-reprogramming/report.md) · [Sources](research/007-partial-reprogramming/sources.md) |
| `008` | Astaxanthin, Meclizine, Lithium (micro-dose), Ergothioneine | TBD | **`Queued` (Recommended Next)** | See [Master Ledger](methodology/CANDIDATE_MASTER_LEDGER.md) |

## Research Standards

1. **Primary-Source & Falsification First:** Every score traces to PubMed/PMC DOIs, ClinicalTrials.gov records, or regulatory filings—explicitly auditing null trials, pending-trial discounts (`L-017`), post-hoc endpoints (`L-014`), and replication reversals (`L-004`).
2. **Disease-Anchored & Sex-Disaggregated:** Evaluate candidates against approvable disease indications (`L-001`) and separate male vs. female / early- vs. late-start outcomes (`L-002`, `L-012`).
3. **Dose, Target-Tissue & Cancer-Safety Rigor:** Screen inverted-U dose ladders (`L-021`), require target-tissue engagement over blood/LTL surrogates (`L-018`, `L-022`), enforce human genomic-stability gates (`L-023`), penalize PK variability/discontinuations (`L-020`), and mandate independent LC-MS/MS QC (`L-005`).
4. **GitHub-Only Institutional Memory:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
