# RULES_TEMPLATE.md

Reusable governance template for lean research, clean commits, and independent audits. Both humans and AI agents can invoke all rules below with a single line: **`Follow RULES_TEMPLATE.md`.**

## 1. Session & Context Rule (`1 Round / 1 Audit = 1 Fresh Session`)
- Run **authoring**, **independent auditing**, and **revisions** in separate isolated sessions.
- Pass **only** the target `report.md` path and latest commit hash—do **not** paste prior tables, drafts, or session transcripts.

## 2. Core Guardrails
- **`Single-Source Repository Principle`**: *Official research outputs live solely on GitHub `NewtechforLife/TH-Lab-Gemini` (`main`); other stores (such as NotebookLM) are not written to unless the user explicitly directs it.*
- **No external lab outreach**.
- **Lean batching**: Max **2 clean commits** per study (`report.md` + `README.md`).
- **Real-world benefit (`L-031`)**: Prioritize tangible patient/user outcomes over theoretical novelty.
- **Generalizability Gate**: Record only universal, cross-cutting rules in `LESSONS_LEARNED.md` (no one-off study trivia).
- **Bias & Evidence Rules**:
  - `L-006`: Flag sponsor/funding bias and conflicts of interest.
  - `L-022`: Distinguish mortality/hard clinical outcomes from surrogate endpoints or stage-shift.
  - `L-032`: Check screening biases (lead-time, length-time, healthy-screenee).
  - `L-033`: Account for overdiagnosis, false positives, and downstream harms.

## 3. Mandatory 2-Line Pre-Commit Audit Gate
Complete both checks before committing to hit `PASS` on the first independent audit:
1. Every scoring table MUST include all **5 explicit rubric component columns** (`30/20/20/20/10` or track-defined weights) with verified row sums and Tier alignment.
2. Every **PMID, DOI, NCT ID, and official release URL** MUST come strictly from live **primary sources** (no secondary blogs) with verified title/journal/year match.

## 4. Mandatory Independent-Agent Verification Rule
- The author session **NEVER** self-audits or certifies its own report as final.
- A **brand-new separate verifier session** must independently audit every completed report before finalizing.

## 5. Output Format
- Return **direct plain GitHub URLs** + a concise plain-language Korean 3-item summary:
  1. `연구주제`
  2. `연구목적`
  3. `결론`
