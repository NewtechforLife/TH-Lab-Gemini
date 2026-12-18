# TH-Lab-Gemini

> **For Humans & AI Agents:** Start with [`llms.txt`](llms.txt) for structured repository navigation, [`CITATION.cff`](CITATION.cff) for citation metadata, and [`research/FINAL_SYNTHESIS.md`](research/FINAL_SYNTHESIS.md) for the definitive 54-candidate synthesis.
>
> **Keywords:** gerotherapeutics, longevity, aging, geroscience, senolytics, NIA ITP, rapamycin, shingles vaccine dementia, captopril, acarbose, canagliflozin, dasatinib quercetin | 노화치료제, 항노화, 장수, 노화연구, 라파마이신, 대상포진 백신 치매, 캡토프릴, 아카보스, 카나글리플로진, 세놀리틱스
>
> **License & Disclaimer:** Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Preclinical and literature evidence synthesis for research reference only — not medical advice.

> **Research Phase Status: COMPLETE (Projects 001–012 · 54/54 Scored Candidates · `L-001`–`L-034`, v2.0)**  
> **★ Capstone Synthesis & Validation Blueprint:** **[`research/FINAL_SYNTHESIS.md`](research/FINAL_SYNTHESIS.md)** — Definitive 54-candidate tiered portfolio breakdown, orthogonal combination hypotheses, methodology evolution summary, limitations, and accredited wet-lab reference blueprint (no external lab outreach performed per `L-010`; no NotebookLM storage).

Open, self-improving research repository for computational and literature-based gerotherapeutic candidate discovery. Our long-term goal was to systematically examine all plausible anti-aging / gerotherapeutic candidates, accumulate methodological lessons after every cycle, and arrive at a rigorously defended conclusion on which candidates deliver the highest real-world benefit to humanity—ahead of accredited external wet-lab validation.

> **Scope Notice:** Content in this repository represents pre-clinical literature synthesis and candidate prioritization for research review only. It is not individualized medical advice, clinical guidance, or endorsement of off-label use.

---

## Capstone Highlights (`FINAL_SYNTHESIS.md`)

- **Top Deliverable:** **[`research/FINAL_SYNTHESIS.md`](research/FINAL_SYNTHESIS.md)** (v2.0 Capstone, December 2026)
- **Full Portfolio Accounted For:** **54/54 scored candidates** across Tier 1 (6), Tier 2 (26), and Tier 3 (22) — zero omissions, zero duplicates.
- **Tier 1 Shortlist (Immediate Translation / Validation Priority):** **Rapamycin (79)** · **Shingles Vaccine / Shingrix & Zostavax (73)** · **Captopril (71)** · **Acarbose, esp. + Rapamycin (70)** · **Canagliflozin (69)** · **Dasatinib + Quercetin / D+Q (69)**.
- **Governance & Rules:** **`L-001`–`L-034`** (`LESSONS_LEARNED.md` v2.0, Generalizability Gate passed; discovery & synthesis phase complete).

---

## Track 2: Low-Cost Dementia & Alzheimer's Prevention

Building on Track 1's discovery of adult AS01-adjuvanted vaccine signals, **Track 2 (`track-2-dementia-prevention/`)** evaluates low-cost, globally scalable interventions to prevent clinical dementia and cognitive decline using a falsification-first framework (`L-001`–`L-034`, anchored on `L-031` Real-World Human Benefit & Impact).

- **[D001 — Inaugural Landscape & Master Ledger (12 Priority Interventions, Dec 2026)](track-2-dementia-prevention/D001-landscape-and-master-ledger/report.md)**
  - **Tier 1 Shortlist (≥ 75/100):** Intensive BP Control / `CRHCP` & `SPRINT-MIND` (**90**), Structured Multidomain Lifestyle / `FINGER` & `US POINTER` (**79**), Shingrix / AS01 Zoster (**76**), Hearing Aids / `ACHIEVE` High-Risk (**76**).
  - **Benchmark Contrast:** Anti-amyloid mAbs (Lecanemab / Donanemab, **46/100**) highlight the cost/safety gap (~$26k–$32k/yr, 2.8%–6.1% symptomatic ARIA-E) vs. scalable prevention.

---

## Evolving Methodology Framework (`methodology/`)

Every research cycle builds directly on these three living governance documents:

- **[`LESSONS_LEARNED.md`](methodology/LESSONS_LEARNED.md)** — Versioned ledger (`L-001`–`L-034`, `v2.0` — **COMPLETE**) of failure modes, replication reversals, formulation/PK gaps, the lean single-file batching workflow (`L-030`), the core real-world human-benefit principle (`L-031`), and the **Generalizability Gate** (cross-cutting universal rules only; one-off drug quirks remain inside each project's `report.md`).
- **[`CANDIDATE_MASTER_LEDGER.md`](methodology/CANDIDATE_MASTER_LEDGER.md)** — Standardized 0–100 Multi-Criteria Scoring Rubric and final leaderboard (`v2.0`, **54/54 scored candidates**).
- **[`RESEARCH_WORKFLOW.md`](methodology/RESEARCH_WORKFLOW.md)** — Repeatable 6-step evolving research cycle, hard operational constraints (GitHub-only, no NotebookLM, maturity before lab outreach), and the mandatory 3-item plain-language reporting rule (`연구주제 / 연구목적 / 결론`).

### Adopted Workflow & Guiding Principles (Post-Project 009)
- **Low-Approval Lean Batching Workflow (`L-030`):** Consolidate each project's evaluation report, scoring tables, and verified primary sources into a **single `report.md`** and minimize commit count to reduce approval friction while preserving full auditability.
- **Core Human-Benefit Principle (`L-031` — 실질적 효과 및 인류 기여 가치 평가):** Every study must evaluate genuine real-world human benefit—weighing meaningful effect size vs. safety margin, affordability/accessibility/scalability, and practical clinical impact—rather than academic novelty or marginal biomarker shifts alone.
- **Generalizability Gate (`LESSONS_LEARNED.md v2.0`):** Promote only cross-cutting methodological rules applicable across multiple future candidate classes and studies (`L-032` Causal Hierarchy for Non-RCT Human Evidence, `L-033` Primary vs. Secondary Prevention Risk-Flip Gate, `L-034` Platform/Adjuvant vs. Target-Specific Attribution); keep one-off, compound-specific quirks inside the corresponding project `report.md` (quality over quantity).

## Repository Directory Map
```text
TH-Lab-Gemini/
├── README.md
├── methodology/
│   ├── LESSONS_LEARNED.md           # Living ledger of methodological lessons (L-001–L-034, v2.0, Generalizability Gate)
│   ├── CANDIDATE_MASTER_LEDGER.md   # Master leaderboard, 0-100 rubric (54/54 scored, v2.0)
│   └── RESEARCH_WORKFLOW.md         # 6-step evolving research cycle & reporting rule
└── research/
    ├── FINAL_SYNTHESIS.md           # ★ Capstone synthesis of all 54 candidates, combos & validation blueprint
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
    │   └── report.md                # Single-file lean report + verified sources: Shingles Vaccine, Captopril, Glycine, PDE5i, Aspirin, NDGA, GLP-1 re-eval
    ├── 010-clinical-pivots-and-mechanistic-gaps/
    │   └── report.md                # Single-file lean report + verified sources: Elamipretide, Ca-AKG, TRIIM / TRIIM-X, 16α-Hydroxyestradiol
    ├── 011-new-itp-2026-vaccines-and-dohealth/
    │   └── report.md                # Single-file lean report + verified sources: RSV Vaccine (AS01), DO-HEALTH Combo, Epicatechin, High-Dose Flu/Tdap/Pneumo, Zoledronic Acid, Halofuginone, Mitoglitazone
    └── 012-final-rct-gaps-and-benchmarks/
        └── report.md                # Single-file lean report + verified sources: Finerenone, COSMOS MVM vs. Cocoa Extract, Myostatin/Activin + GLP-1 Combo, TPE/TPE+IVIG, Epicatechin re-score
```

## Research Progress — **COMPLETE (Projects 001–012, 54/54 Candidates)**

| ID | Topic | Cutoff Date | Status | Key Outputs |
| :---: | :--- | :--- | :--- | :--- |
| **001** | Anti-Aging / Gerotherapeutic Candidate Discovery | December 2026 | Complete (Baseline v1.0) | [Report](research/001-gerotherapeutic-candidates/report.md) · [Sources](research/001-gerotherapeutic-candidates/sources.md) |
| **002** | Preclinical Wet-Lab Protocols & Partner Labs | December 2026 | Complete (Reference Blueprint; No Outreach `L-010`) | [Protocols](research/002-wetlab-protocols-and-partners/validation-protocols.md) · [Partner Labs](research/002-wetlab-protocols-and-partners/partner-labs.md) |
| **003** | Metabolic ITP Candidates & GlyNAC Deep-Dive | December 2026 | Complete (v1.1 Ledger + `L-012`–`L-014`) | [Report](research/003-metabolic-itp-and-glynac/report.md) · [Sources](research/003-metabolic-itp-and-glynac/sources.md) |
| **004** | Next-Gen Senolytics (UBX1325, uPAR CAR-T, Fisetin, Navitoclax) | December 2026 | Complete (v1.2 Ledger + `L-015`–`L-017`) | [Report](research/004-nextgen-senolytics/report.md) · [Sources](research/004-nextgen-senolytics/sources.md) |
| **005** | Autophagy, Sirtuins & NAD+ (Spermidine, MIB-626, Standard NMN/NR, Resveratrol, SRT2104) | December 2026 | Complete (v1.3 Ledger + `L-018`–`L-020`) | [Report](research/005-autophagy-sirtuins-nad/report.md) · [Sources](research/005-autophagy-sirtuins-nad/sources.md) |
| **006** | Systemic Rejuvenation & Telomeres (Klotho, TERT, TAC, TA-65) | December 2026 | Complete (v1.4 Ledger + `L-021`–`L-023`) | [Report](research/006-systemic-rejuvenation-telomeres/report.md) · [Sources](research/006-systemic-rejuvenation-telomeres/sources.md) |
| **007** | Partial Epigenetic Reprogramming (ER-100, Systemic AAV-OSK, Turn Bio ERA™ mRNA / TRN-001, Small-Molecule OSK Cocktails) | December 2026 | Complete (v1.5 Ledger + `L-024`–`L-026`) | [Report](research/007-partial-reprogramming/report.md) · [Sources](research/007-partial-reprogramming/sources.md) |
| **008** | Recent ITP Hits & Longevity Nutrients (Astaxanthin, Meclizine, Lithium (micro-dose), Ergothioneine) | December 2026 | Complete (v1.6 Ledger + `L-027`–`L-031`, Lean Batching) | [Report (incl. Verified Sources)](research/008-itp-hits-and-longevity-nutrients/report.md) |
| **009** | Low-Cost Repurposed Drugs, Vaccines & GLP-1 Re-evaluation (Shingles Vaccine, Captopril, Glycine, PDE5i, Low-dose Aspirin, NDGA, GLP-1 re-eval) | December 2026 | Complete (v1.7 Ledger + Generalizability Gate + `L-032`–`L-033`, Lean Batching) | [Report (incl. Verified Sources)](research/009-repurposed-drugs-and-vaccines/report.md) |
| **010** | Clinical Pivots & Mechanistic Gaps (Elamipretide / SS-31 / Forzinity, Ca-AKG, TRIIM / TRIIM-X, 16α-Hydroxyestradiol) | December 2026 | Complete (v1.8 Ledger + Generalizability Gate: no new universal rules, `L-001`–`L-033`, Lean Batching) | [Report (incl. Verified Sources)](research/010-clinical-pivots-and-mechanistic-gaps/report.md) |
| **011** | 2025–2026 New NIA ITP Hits, Adult Vaccines/AS01 & DO-HEALTH (RSV Vaccine / Arexvy, DO-HEALTH Combo, Epicatechin, High-Dose Flu/Tdap/Pneumococcal, Zoledronic Acid, Halofuginone, Mitoglitazone) | December 2026 | Complete (v1.9 Ledger + `L-034`, 50 candidates total, Lean Batching) | [Report (incl. Verified Sources)](research/011-new-itp-2026-vaccines-and-dohealth/report.md) |
| **012** | Final RCT Gaps & Benchmarks (Finerenone, COSMOS MVM vs. Cocoa Extract, Myostatin/Activin + GLP-1 Combo, TPE / TPE+IVIG, Epicatechin re-score) | December 2026 | Complete (v2.0 Ledger — 54/54 candidates, Generalizability Gate passed) | [Report (incl. Verified Sources)](research/012-final-rct-gaps-and-benchmarks/report.md) |
| **Capstone** | **Final 54-Candidate Cross-Project Synthesis & Accredited Wet-Lab Validation Blueprint** | December 2026 | **COMPLETE (Research Phase Closed)** | **[`research/FINAL_SYNTHESIS.md`](research/FINAL_SYNTHESIS.md)** |

## Research Standards
- **Primary-Source & Falsification First:** Every score traces to PubMed/PMC DOIs, ClinicalTrials.gov records, or regulatory filings—explicitly auditing null trials, pending-trial discounts (`L-017`), post-hoc endpoints (`L-014`), short-lived control baselines (`L-028`), causal hierarchy for non-RCT human evidence (`L-032`), primary vs. secondary prevention risk-flips (`L-033`), platform/adjuvant vs. target-specific attribution (`L-034`), and replication reversals (`L-004`).
- **Disease-Anchored & Sex-Disaggregated:** Evaluate candidates against approvable disease indications (`L-001`) and separate male vs. female / early- vs. late-start outcomes (`L-002`, `L-012`).
- **Dose, Target-Tissue & Geriatric/Cancer Safety Rigor:** Screen inverted-U dose ladders (`L-021`), verify chow/delivered-dose PK via LC-MS/MS (`L-005`, `L-027`), require target-tissue engagement over blood/LTL surrogates (`L-018`, `L-022`), enforce human genomic-stability gates (`L-023`), apply AGS Beers Criteria® geriatric safety checks (`L-029`), and penalize PK variability/discontinuations (`L-020`).
- **Real-World Human Benefit & Lean Governance:** Audit genuine human value, affordability/accessibility, and practical impact in every study (`L-031`), keep documentation consolidated and low-overhead (`L-030`), and enforce the Generalizability Gate in `LESSONS_LEARNED.md`.
- **GitHub-Only Institutional Memory:** All research records live exclusively in `NewtechforLife/TH-Lab-Gemini` (`main` branch).
