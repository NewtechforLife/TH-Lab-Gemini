# Track 9 — AT004: Revised Dual-Axis Rubric Re-Baseline & v3 Efficacy Upgrades

**Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)  
**Date:** December 23, 2026 | **Governance:** `RULES_TEMPLATE.md` (`c0ba358`)  
**Prior Foundations:** Track 3 (`3d98b34`) · AT001 (`d532447`) · AT002 (`284735a`) · AT003 (`f049bce`)  
**Tags:** `[B]` Verified biological/clinical fact (primary source) · `[H]` Unvalidated design hypothesis

## 1. Revised AT004+ Dual-Axis Rubric (Dec 23, 2026)

To resolve AT003's four rubric distortions (double-counted safety, CMC conflated with differentiation, missing PD bridge, mixed `[H]` vs. clinical framing), all Bucket A/B candidates are re-baselined below:

- **Axis 1 — Evidence Maturity (unchanged 100 pts, sole home for CMC/COGS):** `Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale & CMC (20) | Impact (10) | Total (100)` (`T1 ≥75`, `T2 55–74`, `T3 <55`).
- **Axis 2 — Age-Reversal Efficacy & Design Potential (REVISED 100 pts):** `Effect Size (30) | Durability & Eff./Dose (20) | Target Delivery & Pen. (20) | Therapeutic Index (15) | Translational PD Bridge (10) | Delta vs. BiC (5) | Total (100)`.
- **Anti-Hype Bound:** Paper-stage `[H]` upgrades remain locked at Axis 1 **T3** (`51`/`54`) and capped below clinical/NHP leaders on Axis 2 until wet-lab data exist.

## 2. Bucket A — Local / Retinal Partial Reprogramming

### 2.1 Axis 1 — Evidence Maturity (`30/20/20/20/10 = 100`)

| Rank | Candidate | Stage / Class | Hard (30) | Bias (20) | Safety (20) | Cost/CMC (20) | Impact (10) | Total | Tier |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | ER-100 (`NCT07290244`) | Ph1 IVT AAV-OSK | 21 | 12 | 12 | 13 | 8 | 66 | T2 |
| 2 | Turn Bio (eTurna / ERA) | Preclin mRNA | 15 | 10 | 13 | 11 | 5 | 54 | T3 |
| 3 (tie) | TH-REV-01 v1 (AT002) | Paper-stage LNP | 10 | 8 | 14 | 14 | 5 | 51 | T3 |
| 3 (tie) | TH-REV-01 v2 (`[H]`) | Paper-stage upgr. | 10 | 8 | 15 | 13 | 5 | 51 | T3 |
| 3 (tie) | TH-REV-01 v3 (`[H]`) | Paper-stage upgr. | 10 | 8 | 15 | 13 | 5 | 51 | T3 |

*Notes:* ER-100 Oct 8, 2026 DL1 readout (Eyecelerator) is a non-peer-reviewed topline (`L-006`/`L-022`). `TH-REV-01 v3` holds `51 (T3)` with zero wet-lab data.

### 2.2 Axis 2 — Revised Efficacy & Design Potential (`30/20/20/15/10/5 = 100`)

| Rank | Candidate | Effect (30) | Dur. (20) | Deliv. (20) | TI (15) | PD Bridge (10) | ΔBiC (5) | Total | Δ Lead |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | ER-100 (`NCT07290244`) | 24 | 17 | 13 | 11 | 8 | 5 | 78 | 0 |
| 2 | TH-REV-01 v3 (`[H]`) | 19 | 13 | 14 | 12 | 7 | 4 | 69 | -9 |
| 3 | TH-REV-01 v2 (`[H]`) | 17 | 13 | 11 | 12 | 5 | 3 | 61 | -17 |
| 4 | Turn Bio (eTurna / ERA) | 16 | 9 | 11 | 11 | 5 | 3 | 55 | -23 |
| 5 | TH-REV-01 v1 (AT002) | 17 | 7 | 9 | 10 | 4 | 3 | 50 | -28 |

*Re-baseline delta:* ER-100 rises `76 → 78` (CMC removed from `ΔBiC`; `pERG`/OCT score `8/10` on PD Bridge). `TH-REV-01 v2` drops `63 → 61` prior to v3's PD Bridge package.

### 2.3 `TH-REV-01 v2 → v3` Targeted Upgrades (`61 → 69, +8`)

- **Gap 1 — IVT ILM Crossing & Route Realism (`Deliv.: 11 → 14, +3 [H]`):** Prior `PMC9833661` / `PMID:36630502` (Sci Adv 2023 `[B]`) delivered `MH42`/`MH50` peptide-LNPs to PR/Müller/RPE primarily via **subretinal** injection (did not prove human/NHP IVT ILM crossing to RGCs). `v3` switches to **small (~50 nm), anionic, PEGylated lipid vesicles/LNPs** tuned for vitreous mobility and GCL localization (`PMC12798011` / `PMID:41354925` — **secondary review** of general small/anionic/PEGylated liposomes, not proven intact human/NHP ILM crossing into adult RGCs `[B]`), anchored by lipid-composition design (`DSPC→DOPE` + PEGylation) tested **ex vivo post-collagenase ILM disruption** (`PMID:41116066`, Jun 2026 `[B]`; intact-ILM NHP/human RGC delivery remains unproved). Enzymatic (collagenase/pronase E) and photodisruption (`PMC9416162` `[B]`) ILM disruption are **excluded** from the core clinical TPP due to hemorrhage and microglial activation risk (`[B]`). Because ILM skews IVT AAV toward inner retina/RGCs (`PMC12662786`, Nov 2025 `[B]`), an engineered IVT AAV serves as a fallback gate if ~50 nm anionic PEG-LNP fails NHP ILM crossing (`[H]`).
- **Gap 2 — RGC-Sparing Retinal Selectivity (`Effect: 17 → 19, +2 [H]`):** Reject `miR-124` (neuron-enriched, `PMC10894836` `[B]`) and `miR-204` (expressed in **adult GCL/INL** alongside RPE/ciliary body/lens via `Trpm3`, `PMC11140208` `[B]`; `IOVS` `[B]`) to avoid silencing target RGCs. Keep `miR-122`/`miR-142` for systemic escape only; screen **Müller-glia-enriched `miR-143`, `miR-145`, `miR-199a-5p`, `miR-199b`, `miR-214`** (`PMC10894836` `[B]` — review citing **postnatal mouse** late RPC/CD73+ rod vs. Müller data, Quintero et al., not direct adult human/mammalian RGC profiling) with host-gene/qPCR validation since poly-A scRNA-seq misses mature miRNAs (`PMC11140208` `[B]`).
- **Gap 2b — Non-Clock PD Bridge (`PD Bridge: 5 → 7, +2 [H]`; `ΔBiC: 3 → 4, +1 [H]`):** Anchor Go/No-Go on **pERG N95 amplitude** (`PMC13203952` `[B]`) and **OCT RNFL/GCIPL thickness slopes**, plus preclinical axonal regeneration (not standalone DNAm age) (`L-022`). Repeat-dosable NAb-free RNA yields `+1 ΔBiC` vs. single-dose AAV (`[H]`).

| Component | v2 | v3 (`[H]`) | Δ | Key Anchor |
| --- | --- | --- | --- | --- |
| Effect Size (30) | 17 | 19 | +2 | Müller-sparing `miR-143/145/199a-5p/199b/214` (`PMC10894836`) `[H]` |
| Durability (20) | 13 | 13 | 0 | A7 linear mRNA retained; ocular durability untested `[H]` |
| Delivery & Pen. (20) | 11 | 14 | +3 | ~50 nm anionic PEG-LNP IVT (`PMC12798011`; `PMID:41116066`) `[H]` |
| Ther. Index (15) | 12 | 12 | 0 | Non-integrating RNA, no iCasp9, no enzymatic ILM digest `[H]` |
| PD Bridge (10) | 5 | 7 | +2 | pERG N95 + OCT RNFL/GCIPL (`PMC13203952`) `[H]` |
| ΔBiC (5) | 3 | 4 | +1 | Repeat-dosable, NAb-free vs. AAV (`PMC12662786`) `[H]` |
| **Total (100)** | **61** | **69** | **+8** | **-9 vs. ER-100 (78); Axis 1 locked at 51 (T3)** |

## 3. Bucket B — Systemic Restoration / Rejuvenation

### 3.1 Axis 1 — Evidence Maturity (`30/20/20/20/10 = 100`)

| Rank | Candidate | Stage / Class | Hard (30) | Bias (20) | Safety (20) | Cost/CMC (20) | Impact (10) | Total | Tier |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | MF-300 (`NCT07921420`) | Ph2b 15-PGDH inh. | 20 | 14 | 15 | 17 | 8 | 74 | T2 |
| 2 | AV078 / Everolimus | Ph2 (`NCT07680322`/`05835999`) | 15 | 14 | 15 | 17 | 8 | 69 | T2 |
| 3 | DT2216 / PZ15227 | Ph1 (`NCT04886622`)/Preclin | 17 | 13 | 12 | 16 | 8 | 66 | T2 |
| 4 | α-Klotho (`sKL`/`KL1`) | NHP (`PMID:37400721`) | 20 | 14 | 14 | 11 | 5 | 64 | T2 |
| 5 | PF4 (`CXCL4`) | Mouse (`PMID:37587343`) | 17 | 12 | 14 | 10 | 5 | 58 | T2 |
| 6 (tie) | TH-REV-02 v1 (AT002) | Paper-stage combo | 9 | 9 | 15 | 15 | 6 | 54 | T3 |
| 6 (tie) | TH-REV-02 v2 (`[H]`) | Paper-stage upgr. | 9 | 9 | 16 | 14 | 6 | 54 | T3 |
| 6 (tie) | TH-REV-02 v3 (`[H]`) | Paper-stage upgr. | 9 | 9 | 16 | 14 | 6 | 54 | T3 |

### 3.2 Axis 2 — Revised Efficacy & Design Potential (`30/20/20/15/10/5 = 100`)

| Rank | Candidate | Effect (30) | Dur. (20) | Deliv. (20) | TI (15) | PD Bridge (10) | ΔBiC (5) | Total | Δ Lead |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | MF-300 (`NCT07921420`) | 21 | 15 | 17 | 11 | 8 | 5 | 77 | 0 |
| 2 | α-Klotho (`sKL`/`KL1`) | 22 | 14 | 12 | 11 | 6 | 4 | 69 | -8 |
| 3 | TH-REV-02 v3 (`[H]`) | 19 | 15 | 14 | 11 | 6 | 3 | 68 | -9 |
| 4 | AV078 / Everolimus | 14 | 15 | 17 | 11 | 6 | 3 | 66 | -11 |
| 5 (tie) | DT2216 / PZ15227 | 16 | 13 | 13 | 10 | 7 | 4 | 63 | -14 |
| 5 (tie) | TH-REV-02 v2 (`[H]`) | 18 | 15 | 14 | 10 | 3 | 3 | 63 | -14 |
| 7 | PF4 (`CXCL4`) | 17 | 11 | 11 | 10 | 4 | 3 | 56 | -21 |
| 8 | TH-REV-02 v1 (AT002) | 13 | 11 | 14 | 10 | 3 | 3 | 54 | -23 |

*Re-baseline delta:* Stripping CMC from `ΔBiC` boosts α-Klotho `68 → 69` (#2); DT2216 gains `62 → 63` on validated PBMC BCL-xL + platelet PK/PD. `TH-REV-02 v3` rises `63 → 68 (+5)` while staying below α-Klotho (69) and MF-300 (77).

### 3.3 `TH-REV-02 v2 → v3` Targeted Upgrades (`63 → 68, +5`)

- **Gap 1 — Safety Spacing, `sKL` PK & Orthogonality (`Effect: 18 → 19, +1; TI: 10 → 11, +1 [H]`):**
  - `DT2216` Ph1 (`NCT04886622`, `PMID:41225624`, Nov 2025 `[B]`) set oncology RP2D at **0.4 mg/kg IV BIW** (Cycle-1 platelet nadir `24k–297k/µL`, recovery `>50k` in 4 d and `>75k` in 1 wk, zero bleeding). `v3` separates aging use via **hit-and-run `Q4W–Q8W` intermittent dosing** (`[H]`, echoing `PZ15227` senolytic spacing, `PMC11927922` `[B]`) gated by pre-dose CBC recovery.
  - Daily IP `sKL` (`0.01 mg/kg/d × 10 wk`) reversed renal/stem-cell aging in mice (`PMC12647711` `[B]`), but rapid clearance demands sustained-release / Fc-fusion engineering (`PMC13610248`, Sep 2026 `[B]`) plus **mineral-metabolism safety monitoring** (Pi, Ca, Vit D, FGF23, glucose/insulin) (`[B]`).
  - `v3` is mechanistically orthogonal to `MF-300` (oral `15-PGDH` inhibitor elevating muscle `PGE2` in aged-mouse abstract `PMC11693172` `[B]`; lowering urinary `PGE-MUM` per **GSA Nov 2025 sponsor press release**, `n=82` healthy adults, non-peer-reviewed), supporting future factorial synergy testing (`[H]`).
- **Gap 2 — Cross-Species PD Bridge (`PD Bridge: 3 → 6, +3 [H]`):** Pair (1) serum `sKL` anchored to human biological-age inflection (`~791.85 pg/mL`, `doi:10.1371/journal.pone.0343429` `[B]` — cross-sectional **NHANES 2007–2010 observational association**, not a causal clinical target; note apparent source-paper label typo `"ln(Klotho) = 791.85 pg/ml"`), (2) PBMC `BCL-xL` + platelet recovery (`PMID:41225624` `[B]`) + FGF23/Pi panel, (3) unchanged urinary `PGE2`/`PGE-MUM` orthogonality check (`[H]`), and (4) mouse grip/rotarod → human **isokinetic power / SPPB** (`[H]`).

| Component | v2 | v3 (`[H]`) | Δ | Key Anchor |
| --- | --- | --- | --- | --- |
| Effect Size (30) | 18 | 19 | +1 | Orthogonal dual-node vs. 15-PGDH/PGE2 (`PMC11693172`) `[H]` |
| Durability (20) | 15 | 15 | 0 | Capped until Fc-`sKL` PK & Q4–8W pulse verified (`PMC13610248`) `[H]` |
| Delivery & Pen. (20) | 14 | 14 | 0 | Systemic IV/SC; BBB penetration unconfirmed `[H]` |
| Ther. Index (15) | 10 | 11 | +1 | Q4–8W pulse vs. BIW RP2D (`PMID:41225624`) + FGF23/Pi `[H]` |
| PD Bridge (10) | 3 | 6 | +3 | `sKL` (~792 pg/mL) + PBMC BCL-xL/platelets + SPPB `[H]` |
| ΔBiC (5) | 3 | 3 | 0 | High dual-axis CMC offsets upside `[H]` |
| **Total (100)** | **63** | **68** | **+5** | **Rank #3 (-1 vs. α-Klotho, -9 vs. MF-300); Axis 1: 54 (T3)** |

## 4. Governance (`L-006`/`L-022`/`L-033`) & Queue for AT005+

- **`L-006`:** ER-100 (Eyecelerator) and MF-300 (GSA 2025 press release) are sponsor toplines pending peer review. **`L-022`:** Epigenetic clocks are demoted to exploratory; Go/No-Go uses functional/structural endpoints (pERG N95, OCT RNFL/GCIPL, SPPB) and hard safety (platelets, FGF23/Pi). **`L-033`:** Excludes destructive ILM digestion/laser disruption and guards against thrombocytopenia, mineral imbalance, and over-depletion of reparative senescent cells.
- **AT005+ Queue:** (1) Human adult RGC vs. Müller host-gene check for `miR-143/145/199a-5p/199b/214` 3′-UTR seeds; (2) track `ER-100` DL2 (`6×10¹¹ vg`) & `MF-300` (`NCT07921420`) updates; (3) model Fc-`sKL` PK vs. `DT2216` platelet kinetics; (4) dispatch fresh independent audit of `AT004/report.md`.

## Verified Primary Sources

- [LNP design post-ILM disruption — Drug Deliv Transl Res 2026 (`PMID:41116066`)](https://pubmed.ncbi.nlm.nih.gov/41116066/)
- [Peptide-guided LNPs, neural retina — Sci Adv 2023 (`PMID:36630502`)](https://pubmed.ncbi.nlm.nih.gov/36630502/)
- [Nanomedicine-based retinal drug delivery — PMC 2025 (`PMC12798011`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12798011/)
- [ICG NP photodisruption of ILM — PMC 2022 (`PMC9416162`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9416162/)
- [AAV gene therapy retinal translation — PMC 2025 (`PMC12662786`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12662786/)
- [Müller glial miRNAs — PMC 2023 (`PMC10894836`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10894836/)
- [Conditional miR-204/miR-211 deletion in RPE — PMC 2024 (`PMC11140208`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11140208/)
- [MicroRNAs in mouse eye (miR-204 in GCL) — IOVS](https://iovs.arvojournals.org/article.aspx?articleid=2125788)
- [RGC degeneration in glaucoma, pERG N95 — PMC (`PMC13203952`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13203952/)
- [DT2216 Phase 1 solid tumors — J Hematol Oncol 2025 (`PMID:41225624`, `PMC12613848`, `NCT04886622`)](https://pubmed.ncbi.nlm.nih.gov/41225624/)
- [Senescent cells & PZ15227 CNS — PMC 2025 (`PMC11927922`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11927922/)
- [MF-300 15-PGDH inhibitor — PMC 2024 (`PMC11693172`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11693172/)
- [Epirium Bio MF-300 Ph1 GSA 2025 release (sponsor topline)](https://www.businesswire.com/news/home/20251117333357/en/Epirium-Bio-Presented-Positive-Phase-1-Safety-Pharmacokinetics-and-Pharmacodynamics-Data-for-MF-300-Supporting-its-Role-in-Muscle-Health-as-a-Late-Breaker-at-the-Gerontological-Society-of-America-Annual-Scientific-Meeting-2025)
- [Klotho-based therapeutics translation — PMC 2026 (`PMC13610248`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13610248/)
- [Klotho stem-cell aging & sKL IP — PMC 2025 (`PMC12647711`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12647711/)
- [Klotho & biological age acceleration — PLoS One 2026 (`doi:10.1371/journal.pone.0343429`)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0343429)

`Boundary/Hash Check Line: RULES_TEMPLATE.md=c0ba358 · Track 3=3d98b34 · AT001=d532447 · AT002=284735a · AT003=f049bce · Pending/topline/Epub/preprint: ER-100 Oct 8, 2026 Eyecelerator topline; MF-300 NCT07921420 (not yet recruiting) & GSA Nov 2025 Ph1 release; EVERLAST NCT05835999 (completed Jul 2026, peer review pending); AV078 NCT07680322 (Ph2 recruiting); PMID:41116066 (Jun 2026); PMID:41225624 (Nov 2025); PLoS One 2026 e0343429; TH-REV-01/02 v2–v3 elements tagged [H].`
