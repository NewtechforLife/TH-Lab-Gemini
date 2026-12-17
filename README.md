# TH-Lab-Gemini

Open, **self-improving research repository** for computational and literature-based **gerotherapeutic candidate discovery**. Our long-term goal is to systematically examine **all plausible anti-aging / gerotherapeutic candidates**, accumulate methodological lessons after every cycle, and arrive at a rigorously defended conclusion on which candidates are most effective—ahead of accredited external wet-lab validation.

> **Scope Notice:** Content in this repository represents pre-clinical literature synthesis and candidate prioritization for research review only. It is **not** individualized medical advice, clinical guidance, or endorsement of off-label use.

## Evolving Methodology Framework (`methodology/`)

Every upcoming research cycle (`003+`) builds directly on these three living governance documents:

- **[LESSONS_LEARNED.md](methodology/LESSONS_LEARNED.md)** — Versioned ledger (`L-001`–`L-011+`) of failure modes, replication reversals, formulation/PK gaps, and concrete rules enforced across future studies.
- **[CANDIDATE_MASTER_LEDGER.md](methodology/CANDIDATE_MASTER_LEDGER.md)** — Standardized **0–100 Multi-Criteria Scoring Rubric**, provisional scores for reviewed candidates, and the systematic `Queued` backlog (`Projects 003–008`).
- **[RESEARCH_WORKFLOW.md](methodology/RESEARCH_WORKFLOW.md)** — Repeatable **6-step evolving research cycle**, hard operational constraints (GitHub-only, no NotebookLM, maturity before lab outreach), and the mandatory **3-item plain-language reporting rule** (`연구주제 / 연구목적 / 결론`).

## Repository Directory Map

```text
TH-Lab-Gemini/
├── README.md
├── methodology/
│   ├── LESSONS_LEARNED.md           # Living ledger of methodological lessons (L-001+)
│   ├── CANDIDATE_MASTER_LEDGER.md   # Master tracker, 0-100 rubric & Project 003-008 queue
│   └── RESEARCH_WORKFLOW.md         # 6-step evolving research cycle & reporting rule
└── research/
    ├── 001-gerotherapeutic-candidates/
    │   ├── report.md                # Candidate comparison, top shortlist & overview
    │   └── sources.md               # Verified primary references (PubMed, PMC, FDA)
    └── 002-wetlab-protocols-and-partners/
        ├── validation-protocols.md  # Preclinical wet-lab protocols, QC & go/no-go gates
        └── partner-labs.md          # Verified South Korea & international CROs / institutes
```

## Research Progress

| ID | Topic | Cutoff Date | Status | Key Outputs |
| :--- | :--- | :--- | :--- | :--- |
| `001` | Anti-Aging / Gerotherapeutic Candidate Discovery | December 2026 | Complete (Baseline v1.0) | [Report](research/001-gerotherapeutic-candidates/report.md) · [Sources](research/001-gerotherapeutic-candidates/sources.md) |
| `002` | Preclinical Wet-Lab Protocols & Partner Labs | December 2026 | Complete (Held Pending Queue Maturity `L-010`) | [Protocols](research/002-wetlab-protocols-and-partners/validation-protocols.md) · [Partner Labs](research/002-wetlab-protocols-and-partners/partner-labs.md) |
| `003` | Nutrient-Sensing Deep-Dive (Canagliflozin, Acarbose, 17α-E2, Metformin, GlyNAC) | TBD | `Queued` | See [Master Ledger](methodology/CANDIDATE_MASTER_LEDGER.md) |

## Research Standards

1. **Primary-Source & Falsification First:** Every score traces to PubMed/PMC DOIs, ClinicalTrials.gov records, or regulatory filings—explicitly auditing null trials and replication reversals (`L-004`).
2. **Disease-Anchored & Sex-Disaggregated:** Evaluate candidates against approvable disease indications (`L-001`) and separate male vs. female outcomes (`L-002`).
3. **Analytical & Multi-Clock Rigor:** Require independent LC-MS/MS QC (`L-005`) and ≥2 orthogonal aging clocks paired with functional readouts (`L-003`).
4. **GitHub-Only Institutional Memory:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
