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

## 6. Token-Efficiency Rules (Approved Dec 20, 2026)

### Core Rules (Always-On)
1. **Single-File Commit Separation & 1-Strike Fail-Fast:** Authoring sessions write only `report.md` / `FINAL_SYNTHESIS.md` (defer `README.md`, `llms.txt`, and status-banner updates to a separate lightweight batch commit at track close). If a browser/GitHub write error occurs once, stop retrying immediately and return the complete finalized Markdown or exact patch text.
2. **Audit Focus on Boundary Status Items & Referenced Commit Hashes:** Before finishing a report, authors append a compact check line listing all `pending / topline / Epub / preprint` time-sensitive items and any referenced prior-round commit hashes. Independent verifiers condense routine arithmetic/source checks into a single summary line and focus full verification on those boundary items and commit-hash matches.
3. **Exact `Replace → With` Patch Format for Independent Audits (Approved Dec 24, 2026):** Independent verifiers output every required correction as an exact `Replace` → `With` string pair so follow-up edit sessions can patch in 1 pass without re-searching primary literature.
4. **Verbatim Carry-Over for Synthesis Reports (Approved Dec 25, 2026):** In `FINAL_SYNTHESIS.md`, copy numeric ranges, physicochemical specs, and abbreviation definitions verbatim from the latest `VERIFIED` sub-report instead of re-summarizing; only attach `L-xxx` tags that exactly match their `RULES_TEMPLATE.md` definitions.
5. **4-Line Track Closeout Manifest (Approved Dec 25, 2026):** Keep closeout prompts compact using 4 lines: `Files:` (`FINAL_SYNTHESIS.md`, `README.md`, `llms.txt` base hashes), `Patch:` (exact audit `Replace → With`), `Status:` (`VERIFIED` · `ALL N TRACKS COMPLETE`), `Check:` (sequential 3 commits, reload verification, zero stray root files).
6. **Weekly Batching for Rule Updates (Approved Dec 26, 2026):** Batch minor rule additions into 1 commit before a new track or once weekly instead of daily standalone rule-file commits.

### Domain Add-On Rules (Conditional — Drug Discovery / Structural Tracks Only, e.g. Track 9–10)
1. **Patent/FTO Pre-Check Gate (Approved Dec 23, 2026):** For every cited patent/application, verify on Google Patents before committing: (1) exact Assignee, (2) latest granted number (`B2` conversion vs. `A1`/`WO` pre-grant pub), and (3) legal status (`Active` / `Pending` / `Ceased`). Run at least 1 target/switch-name patent search before labeling any candidate `Open` or `Clean`.
2. **Paper-Stage `[H]` Anti-Hype Cap (`T3 ≤54`, Approved Dec 23, 2026):** Unvalidated paper-stage `[H]` designs are strictly capped at **Axis 1 `≤54` (`T3`)** — never promote `[H]` candidates into `T2` based solely on theoretical packaging or IP design-around gains without Stage 0/in vivo proof.
3. **RCSB PDB Header Pre-Check Gate (Approved Dec 24, 2026):** Whenever a report cites PDB IDs, verify on the RCSB PDB structure page: (1) resolution (Å), (2) co-crystallized ligand name / CCD ID, and (3) any crystallization mutations (e.g., `K427E/K428E`) before writing.
