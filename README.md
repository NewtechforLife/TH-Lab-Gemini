# TH-Lab-Gemini

Open, **self-improving research repository** for computational and literature-based **gerotherapeutic candidate discovery**. Our long-term goal is to systematically examine **all plausible anti-aging / gerotherapeutic candidates**, accumulate methodological lessons after every cycle, and arrive at a rigorously defended conclusion on which candidates are most effective—ahead of accredited external wet-lab validation.

> **Scope Notice:** Content in this repository represents pre-clinical literature synthesis and candidate prioritization for research review only. It is **not** individualized medical advice, clinical guidance, or endorsement of off-label use.

## Evolving Methodology Framework (`methodology/`)

Every upcoming research cycle (`004+`) builds directly on these three living governance documents:

- **[LESSONS_LEARNED.md](methodology/LESSONS_LEARNED.md)** — Versioned ledger (`L-001`–`L-014+`, `v1.1`) of failure modes, replication reversals, formulation/PK gaps, and concrete rules enforced across future studies.
- **[CANDIDATE_MASTER_LEDGER.md](methodology/CANDIDATE_MASTER_LEDGER.md)** — Standardized **0–100 Multi-Criteria Scoring Rubric**, live leaderboard (`v1.1`), and the systematic `Queued` backlog (`Projects 004–008`).
- **[RESEARCH_WORKFLOW.md](methodology/RESEARCH_WORKFLOW.md)** — Repeatable **6-step evolving research cycle**, hard operational constraints (GitHub-only, no NotebookLM, maturity before lab outreach), and the mandatory **3-item plain-language reporting rule** (`연구주제 / 연구목적 / 결론`).

## Repository Directory Map

```text
TH-Lab-Gemini/
├── README.md
├── methodology/
│   ├── LESSONS_LEARNED.md           # Living ledger of methodological lessons (L-001–L-014)
│   ├── CANDIDATE_MASTER_LEDGER.md   # Master leaderboard, 0-100 rubric & Project 004-008 queue
│   └── RESEARCH_WORKFLOW.md         # 6-step evolving research cycle & reporting rule
└── research/
    ├── 001-gerotherapeutic-candidates/
    │   ├── report.md                # Baseline candidate comparison & top shortlist
    │   └── sources.md               # Verified primary references (PubMed, PMC, FDA)
    ├── 002-wetlab-protocols-and-partners/
    │   ├── validation-protocols.md  # Preclinical wet-lab protocols, QC & go/no-go gates
    │   └── partner-labs.md          # Verified South Korea & international CROs / institutes
    └── 003-metabolic-itp-and-glynac/
        ├── report.md                # Falsification-first review: Acarbose, Canagliflozin, 17α-E2, Metformin, GlyNAC
        └── sources.md               # Verified primary sources (NIA ITP, bioRxiv, PubMed/PMC)
```

## Research Progress

| ID | Topic | Cutoff Date | Status | Key Outputs |
| :--- | :--- | :--- | :--- | :--- |
| `001` | Anti-Aging / Gerotherapeutic Candidate Discovery | December 2026 | Complete (Baseline v1.0) | [Report](research/001-gerotherapeutic-candidates/report.md) · [Sources](research/001-gerotherapeutic-candidates/sources.md) |
| `002` | Preclinical Wet-Lab Protocols & Partner Labs | December 2026 | Complete (Held Pending Queue Maturity `L-010`) | [Protocols](research/002-wetlab-protocols-and-partners/validation-protocols.md) · [Partner Labs](research/002-wetlab-protocols-and-partners/partner-labs.md) |
| `003` | Metabolic ITP Candidates & GlyNAC Deep-Dive | December 2026 | Complete (`v1.1` Ledger + `L-012`–`L-014`) | [Report](research/003-metabolic-itp-and-glynac/report.md) · [Sources](research/003-metabolic-itp-and-glynac/sources.md) |
| `004` | Next-Gen Senolytics (Navitoclax, UBX1325, Fisetin, uPAR CAR-T) | TBD | **`Queued` (Recommended Next)** | See [Master Ledger](methodology/CANDIDATE_MASTER_LEDGER.md) |

## Research Standards

1. **Primary-Source & Falsification First:** Every score traces to PubMed/PMC DOIs, ClinicalTrials.gov records, or regulatory filings—explicitly auditing null trials, post-hoc endpoints (`L-014`), and replication reversals (`L-004`).
2. **Disease-Anchored & Sex-Disaggregated:** Evaluate candidates against approvable disease indications (`L-001`) and separate male vs. female / early- vs. late-start outcomes (`L-002`, `L-012`).
3. **Analytical & Multi-Clock Rigor:** Require independent LC-MS/MS QC (`L-005`) and ≥2 orthogonal aging clocks paired with functional readouts (`L-003`).
4. **GitHub-Only Institutional Memory:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
