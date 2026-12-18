# R002 — Stem-Cell & Tissue-Niche Rejuvenation Small Molecules: Deep Falsification Audit

> **Track:** `track-3-true-age-reversal/` (Track 3 of TH-Lab-Gemini)
> **Status:** Deep-Dive Audit & Score Revision (as of December 2026)
> **Framework:** Universal rules `L-001`–`L-034` (spotlight: `L-006` replication/sponsor bias, `L-008` identity/tumorigenicity, `L-021` inverted-U/non-monotonic/tissue-opposite dosing, `L-023` mouse-to-human cancer evolution gap, `L-024` remaining-vs-total lifespan, `L-025` Phase 1 discount, `L-031` real-world impact)
> **Disclaimer:** Preclinical & early-clinical research synthesis only — **not medical advice**. Licensed under CC BY 4.0.

---

## 1. Executive Summary

Following **`R001`**, this deep-dive audits **small-molecule stem-cell and tissue-niche rejuvenators** — currently the most clinically advanced and scalable path toward genuine tissue-level restoration without Yamanaka-factor gene therapy.

### Key Findings (December 2026)
1. **Closest to Human Tissue Rejuvenation — `MF-300` (Oral 15-PGDH Inhibitor, **74/100**, +1 from `R001`):** Completed Phase 1 in healthy volunteers (Sept 2025: no SAEs/DLTs, dose-dependent target engagement) and received **positive FDA End-of-Phase 1 (Type C) alignment** supporting a **Phase 2b sarcopenia trial**. **Top blocker (`L-023`):** `15-PGDH` (`HPGD`) is a **known tumor suppressor** — chronic systemic inhibition raises colon and KRAS-driven pancreatic tumor concerns in preclinical models.
2. **`CASIN` Downgraded on PK Reality (**52/100**, down from 58 in `R001`):** Despite exciting cross-tissue preclinical restoration (aged HSC polarity, human NK cells, aging brain motor rescue in 2026), `CASIN` suffers from **hydrophobicity, low oral bioavailability, and rapid excretion**, forcing nanoparticle (`PLGA-PEG-COOH`) or *ex vivo* engineering rather than a simple oral pill.
3. **High-Profile Peers Audited:**
   - **`OT + A5i` (Oxytocin + Alk5 Inhibitor, **54/100**):** Dramatic **male-only** frail-mouse extension (*Aging-US* Aug 2025: +14% total / +73.7% mean remaining lifespan, `L-024`), but **null/harm trend in females** (115.3d vs 144.7d control) and tiny cohorts (*n*=10–14/arm).
   - **`EP4` Receptor Modulators (**48/100**):** Exhibit a classic **tissue-opposite sign contradiction (`L-021`)** — muscle repair vs. cartilage regeneration (where *antagonist* `HL-43` restores hyaline cartilage).
   - **`Azelaprag` (BioAge APJ Agonist, **40/100** — Halted Benchmark):** STRIDES Phase 2 halted Dec 2024 after **liver transaminitis in 11/204 patients (5.4%)**, then discontinued Jan 2025 — a textbook **`L-025`/`L-033`** warning against early-phase hype.

---

## 2. Candidate Deep-Dives & Falsification Audits

### 2.1 15-PGDH Inhibitors (`MF-300` / `SW033291` / `(+)-SW209415`)
- **2025–2026 Clinical Status (`MF-300`, Epirium Bio):**
  - First-in-human oral Phase 1 completed dosing July 2025; topline Sept 24, 2025 showed **only mild-to-moderate AEs, zero SAEs/DLTs**, and **dose-dependent target engagement + biologic effect**.
  - Positive **FDA Type C (End-of-Phase 1)** meeting supports advancing **`MF-300`** into a **Phase 2b clinical trial in sarcopenia** (targeted 2026).
- **Preclinical Breadth (`SW033291` / `(+)-SW209415`):** Restores aged mouse muscle mass/strength and neuromuscular junction quality, drives **articular cartilage regeneration** in aged mice (*PMC13127300*, Nov 2025), and accelerates bone-marrow transplant recovery independently of age (*PMC6058768*).
- **Cancer & Safety Audit (`L-023` — Critical Gate):**
  - `15-PGDH` (`HPGD`) degrades oncogenic `PGE2` and acts as a **tumor suppressor** (also represses `GLI1` in colon cancer). Knockdown **increases azoxymethane-induced colon tumors** in mice, and inhibition promotes **KRAS-driven pancreatic tumor expansion** (*Int Immunopharmacol* 2021).
  - *Counter-evidence:* Second-generation `(+)-SW209415` did **not** potentiate human hematopoietic xenograft growth at 2× marrow `PGE2` (*PMC6058768*).
  - **Verdict:** Short-pulse/localized/intermittent dosing (or high-risk sarcopenia patients with colonoscopy/cancer screening) is far more defensible than lifelong preventive use in healthy adults.

### 2.2 Cdc42 Inhibitors (`CASIN`, `ZCL278`, `MBQ-167`)
- **Preclinical Rejuvenation Strength:** Restores aged HSC polarity, rebalances aged human **NK-cell** cytotoxicity (*PMC12883145*), extends mouse lifespan, and rescues motor/transcriptional aging signatures in PD/aging-brain models (bioRxiv Aug 2026).
- **PK & Formulation Reality Check (Why `CASIN` Dropped 58 → 52):** Poor aqueous solubility (**hydrophobic**), **low oral bioavailability**, and **rapid systemic clearance** (*Pharmaceutics* 2024;16:1301) prevent straightforward oral dosing — driving academic teams toward `PLGA-PEG-COOH` nanoparticles.
- **Replication & Analogues (`L-006`):** Cross-lab validation exists on Cdc42 broadly (`ZCL278` restores mitochondrial function in kidney injury, *PMC12837847*; `MBQ-167` advanced in HER2 oncology), yet **no independent GLP/Phase 1 anti-aging trial** exists for `CASIN`. Cytoskeletal/immune pleiotropy poses chronic safety risk (`L-008`).

### 2.3 Peer Niche / Tissue-Regeneration Small Molecules
- **`OT + A5i` (Oxytocin + Alk5 / TGF-βR1 Inhibitor — Conboy Lab):** Published *Aging-US* Aug 2025 (`article/206304`). Cyclic 2-week on / 2-week off dosing in frail 25-mo mice extended **median *total* lifespan +14%** and **mean *remaining* lifespan +73.7%** (+157.2% median remaining, **`L-024`**) in **males only (*p* = 0.0125)**; **females showed no benefit / trend to shorter survival (115.3d vs. 144.7d control)**. Tiny cohort (*n*=10–14/group), no independent replication yet, and TGF-β inhibition carries dual early-stage cancer risk (`L-023`).
- **`EP4` Prostaglandin Receptor Modulators:** Tissue-context paradox (**`L-021`**): `PGE2–EP4` signaling stimulates aged muscle stem cells (while excess chronic stimulation impairs force/regeneration), yet in osteoarthritic cartilage, the selective **EP4 *antagonist* `HL-43`** (*Cell Discovery* 2022) promoted stable hyaline cartilage repair. Systemic `EP4` drugs risk off-target organ conflict.
- **`Azelaprag` (BioAge Labs — Oral APJ / Apelin Agonist — Falsified Benchmark):** Promising Phase 1b muscle/metabolism data collapsed in **STRIDES Phase 2** (halted Dec 6, 2024): **11 of 204 participants (5.4%) developed liver transaminitis**; program discontinued Jan 2025.

---

## 3. Updated `R002` Niche Small-Molecule Scorecard (0–100)

*Rubric (same as `R001`):* Authenticity (30) · Cancer/Systemic Safety (20) · Human Readiness (20) · Delivery/Scalability (15) · Reproducibility/Transparency (15).

| Rank | Molecule / Class | Auth. (30) | Safety (20) | Human (20) | Deliv. (15) | Reprod. (15) | **Total** | Δ vs `R001` | Primary Go/No-Go Gate |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | **`MF-300`** (Oral 15-PGDH inhibitor, Epirium) | 20 | 14 | 15 | 13 | 12 | **74** | **+1** | Phase 2b sarcopenia efficacy + long-term colon/pancreas cancer surveillance (`L-023`). |
| 2 | **`SW033291` / `(+)-SW209415`** (Preclinical 15-PGDH) | 20 | 13 | 5 | 12 | 12 | **62** | *New split* | Non-rodent tox & human IND path vs. `MF-300`. |
| 3 | **`OT + A5i`** (Oxytocin + Alk5 inhibitor) | 20 | 10 | 7 | 11 | 6 | **54** | *New* | Independent replication, explain **female null/harm**, TGF-β `L-023` safety. |
| 4 | **`CASIN`** (Cdc42 inhibitor) | 19 | 11 | 4 | 8 | 10 | **52** | **−6** | Solve oral PK/bioavailability (or commit to *ex vivo* HSC/NK cell therapy). |
| 5 | **`EP4` Modulators** (`HL-43` antag. / agonists) | 15 | 11 | 4 | 10 | 8 | **48** | *New* | Localized intra-articular/tissue delivery to avoid muscle-vs-cartilage sign conflict (`L-021`). |
| 6 | **`ZCL278` / `MBQ-167`** (Cdc42 analogues) | 12 | 10 | 6 | 9 | 9 | **46** | *New* | Demonstrate true systemic *aging* reversal beyond injury/oncology niches. |
| 7 | **`Azelaprag`** (APJ agonist — **Discontinued**) | 10 | 5 | 6 | 11 | 8 | **40** | *Benchmark* | **Stopped:** 11/204 Phase 2 hepatotoxicity (`L-033` safety gate). |

---

## 4. Head-to-Head Verdict & Preclinical Go/No-Go Gates (`R002`)

- **Winner for Near-Term Human Tissue Rejuvenation:** **`MF-300` (74/100)** — the *only* oral niche rejuvenator with clean Phase 1 human safety/PK/PD and FDA End-of-Phase 1 Phase 2b alignment.
- **Real-World Impact & Cost (`L-031`):** Oral small molecules (`MF-300`, generic `OT + A5i` if ever replicated in both sexes) are dramatically more scalable globally than AAV/LNP reprogramming or *ex vivo* organelle transplant.
- **Mandatory Go/No-Go Gates Before Chronic Preventive Use:**
  1. **Zero Tumor-Promotion Signal (`L-023`):** Especially GI polyp/adenoma and KRAS-mutant pancreas surveillance for `15-PGDH` inhibitors; early-carcinoma surveillance for `Alk5` inhibitors.
  2. **Both-Sex Replication:** No human translation from single-sex mouse survival curves (`OT + A5i`).
  3. **Phase 2 Safety Survival (`L-025`, `L-033`):** `Azelaprag`'s 5.4% liver-enzyme signal proves healthy-volunteer Phase 1 clearance never guarantees Phase 2 chronic safety.

---

## 5. Verified Primary Sources

1. **`MF-300` Phase 1 Topline & FDA Type C Meeting:** [Epirium Bio Press Release (Sept 24, 2025 PDF)](https://epirium.com/wp-content/uploads/2025/09/09-24-25-Epirium-Bio-Announces-Positive-Phase-1-Clinical-Trial-Results-Evaluating-MF-300-in-Healthy-Volunteers.pdf) | [BusinessWire (July 21, 2025)](https://www.businesswire.com/news/home/20250721709030/en/Epirium-Bio-Completes-Dosing-in-First-In-Human-Phase-1-Clinical-Trial-Evaluating-MF-300-A-First-In-Class-Oral-15-PGDH-Enzyme-Inhibitor-For-the-Treatment-of-Sarcopenia)
2. **15-PGDH Preclinical Cartilage & HSCT / Safety:** [Cartilage Regeneration (`SW033291`, PMC13127300, Nov 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13127300/) | [`(+)-SW209415` HSCT & Xenograft Check (PMC6058768)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6058768/) | [15-PGDH Tumor Suppressor Review (*Int Immunopharmacol* 2021)](https://www.ovid.com/journals/intim/pdf/10.1016/j.intimp.2021.108176~recent-advances-in-studies-of-15-pgdh-as-a-key-enzyme-for)
3. **`CASIN` PK/Formulation & Analogues (`ZCL278`, `MBQ-167`):** [PLGA-PEG Nanoformulation (*Pharmaceutics* 2024;16:1301)](https://www.researchgate.net/publication/384714907_PLGA-PEG_Nanoparticles_Loaded_with_Cdc42_Inhibitor_for_Colorectal_Cancer_Targeted_Therapy) | [Aged Human NK Cells (PMC12883145)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12883145/) | [`ZCL278` Mitochondrial Protection (PMC12837847)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12837847/)
4. **`OT + A5i` Sex-Specific Frail Mouse Lifespan:** Conboy lab, *Aging-US* Aug 2025. [Full Text](https://www.aging-us.com/article/206304/text)
5. **`EP4` Cartilage vs. Muscle Paradox:** Jin et al. *Cell Discovery* 2022;8:24 (`HL-43` antagonist) | [15-PGDH / EP4 Musculoskeletal Review (*Molecules* Nov 2026)](https://www.mdpi.com/1420-3049/31/23/4302/pdf)
6. **`Azelaprag` STRIDES Phase 2 Halt Benchmark:** [Fierce Biotech (Dec 9, 2024)](https://www.fiercebiotech.com/biotech/bioages-phase-2-obesity-study-derailed-liver-side-effects-2-months-after-ipo) | [BioAge Discontinuation Update (GlobeNewswire Jan 28, 2025)](https://www.globenewswire.com/news-release/2025/01/28/3016452/0/en/bioage-labs-announces-company-updates-on-apj-nlrp3-and-platform-programs.html)
