# Evolving Research Workflow (`TH-Lab-Gemini`)

**Repository:** `TH-Lab-Gemini` · **Version:** `v1.0` · **Last Updated:** December 2026

> Repeatable **6-step self-improving research cycle** required for every upcoming project (`003+`). This workflow ensures `TH-Lab-Gemini` accumulates methodological rigor over time instead of repeating past mistakes.

---

## Mandatory 6-Step Research Cycle (Projects `003+`)

### Step 1: Load Institutional Memory
- Read `methodology/LESSONS_LEARNED.md` in full to confirm every active rule (`L-001` through latest `L-0XX`).
- Read `methodology/CANDIDATE_MASTER_LEDGER.md` to review existing scores, flagged limitations, and the `Queued` backlog.

### Step 2: Select Next Queued Candidate Cluster
- Choose one cohesive cluster (typically 2–4 candidates sharing an aging hallmark or mechanism) from the `Queued` backlog in `CANDIDATE_MASTER_LEDGER.md`.
- Explicitly note why this cluster was selected now and which prior lessons directly constrain the evaluation.

### Step 3: Evidence & Falsification-First Investigation
- Gather **primary peer-reviewed sources** (PubMed/PMC/journal DOI), ClinicalTrials.gov registries, and regulatory filings (FDA/MFDS/EMA).
- **Mandatory Falsification Pass (`L-004`):** Actively search for null trials, failed replications, post-publication re-analyses, sponsor concentration (`L-006`), formulation/PK gaps (`L-005`), sex-specific divergence (`L-002`), and host-defense/mortality trade-offs (`L-009`).
- Reject single-clock claims lacking orthogonal confirmation (`L-003`) and anchor translational paths to approvable disease indications (`L-001`).

### Step 4: Standardized Rubric Scoring & Master Ledger Update
- Score every candidate in the cluster using the **0–100 Multi-Criteria Scoring Rubric** in `methodology/CANDIDATE_MASTER_LEDGER.md`.
- Update `CANDIDATE_MASTER_LEDGER.md`: move reviewed candidates out of `Queued`, record exact sub-scores, document score revisions for any re-evaluated prior candidates, and increment revision history.

### Step 5: Distill & Append New Lessons Learned
- Create or update `research/00X-<topic>/report.md` and `sources.md`.
- Extract **at least 1–2 concrete methodological lessons** discovered during the cycle and append them as `L-0XX` rows to `methodology/LESSONS_LEARNED.md` with actionable rules for all subsequent cycles.

### Step 6: Publish to GitHub & Deliver 3-Item Plain-Language Summary
- Commit and push all new/updated files cleanly to `https://github.com/NewtechforLife/TH-Lab-Gemini` on the `main` branch (**do NOT store outputs in NotebookLM**).
- Hold off on external wet-lab outreach or budget commitments until the priority queue matures (`L-010`).
- **Mandatory 3-Item Reporting Rule (`L-011`):** Whenever reporting a completed study to the user, ALWAYS conclude with a concise, plain-language summary covering **exactly these 3 items**:
  1. **연구주제 (Research Topic):** 한 줄로 이번 연구에서 다룬 주제
  2. **연구목적 (Research Purpose):** 왜 이 연구를 수행했는지 핵심 목적
  3. **결론 (Conclusion):** 가장 중요한 결과와 다음 행동 판단

---

## Hard Operational Constraints
- **No NotebookLM Storage:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
- **No Fabricated Citations or Scores:** Never invent DOIs, URLs, or numeric rubric scores for unreviewed `Queued` candidates.
- **Preclinical Scope Disclaimer:** Every report must state that findings are preclinical literature synthesis for accredited lab review—not individualized medical advice.
