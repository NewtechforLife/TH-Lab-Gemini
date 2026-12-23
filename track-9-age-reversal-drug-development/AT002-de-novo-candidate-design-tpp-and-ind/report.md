# Track 9 — AT002: De Novo Age-Reversal Candidate Design, TPP & IND Roadmap

- **Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)
- **Prior Round:** `AT001 (d532447)` | **Track 3:** `3d98b34` | **Governance:** `RULES_TEMPLATE.md (c0ba358)`
- **Date:** December 23, 2026
- **Scope:** Rational de novo drug-design specification for two IND-translatable preclinical concepts (`TH-REV-01`, `TH-REV-02`). Research reference only; not medical advice.
- **Epistemic Rule:** *Verified Primary Biology* (`[B]`) cites peer-reviewed papers or official registries only. Architectures, pulse schedules, synergies, and Go/No-Go gates are **Novel Rational Design Hypotheses** (`[H]`, zero candidate-specific wet-lab data; no fabricated numbers or fake patents).

## 1. Design Rationale & Solutions to AT001's 5 Bottlenecks

Per `AT001 (d532447)`, zero human-proven Tier 1 systemic age-reversal drugs exist (`T1: 0 | T2: 8 | T3: 7`). `AT002` engineers two complementary candidates directly resolving `AT001`'s five translational bottlenecks:

| AT001 Bottleneck | Failure Mode | `TH-REV-01` (Lead: Genetic/LNP) | `TH-REV-02` (Backup: Non-Genetic) |
|---|---|---|---|
| **1. Oncogenicity / Dedifferentiation** (`L-033`) | Prolonged OSK/OSKM or *c-Myc* drives identity loss/teratoma. | Drops *c-Myc*; uses transient, non-integrating **OSK modRNA** capped below PNR `[H]`. | Zero pluripotency TFs; pathway pulsing + clearance/humoral replacement `[H]`. |
| **2. Reversible Control** | Persistent AAV (`ER-100`) needs 8-wk oral doxycycline. | Innate modRNA decay + co-delivered **`iCasp9`/AP1903 kill-switch** `[H]`. | Standard drug clearance enables pulse-on / washout-off titration `[H]`. |
| **3. Delivery & CMC Scale** (`L-031`) | Systemic AAV faces liver sink, nAbs, high COGS. | Cell-free IVT **modRNA/LNP** ocular micro-dose + **3′-UTR `miR-122`/`miR-142`** de-targeting `[H]`. | Standard small-molecule + recombinant protein GMP `[H]`. |
| **4. Off-Target / Cytopenia** (`L-033`) | BCL-xL inhibitors cause thrombocytopenia; chronic rapamycin impairs `mTORC2`. | Compartmentalized intravitreal route + miRNA silencing limits systemic leakage `[H]`. | **Intermittent `mTORC1`-biased pulsing** + **VHL-recruiting BCL-xL PROTAC** (low platelet E3) `[H]`. |
| **5. Clock-Only Hype** (`L-022`) | DNAm clock shifts oversold as organ rejuvenation (`L-006`). | Primary endpoints: **`HVF MD`, `BCVA`, `pERG`, `OCT RNFL`** (clocks exploratory) `[H]`. | Primary endpoints: **organ function** (`FEV1`/6MWD or cognitive/`E/e′`) `[H]`. |

### Entry Indication Selection (`TH-REV-01`)

| Indication | Delivery & Exposure | Objective Endpoint (≤6–12 mo) | Onco-Risk | Peer Overlap | Decision |
|---|---|---|---|---|---|
| **Optic Nerve (NAION / OAG)** | Intravitreal micro-dose; immune-privileged | `HVF MD (dB)`, `BCVA`, `pERG`, `OCT` | **Lowest** | `ER-100` (AAV+dox, `NCT07290244`) | **SELECTED** |
| Aged Liver (MASH) | IV LNP (hepatic tropism) | MRE stiffness, ALT/AST, biopsy NAS | Mod–High | `NewLimit` (2027 Ph1 plan) | Deferred |
| Skeletal Muscle (Sarcopenia) | IM/IV LNP (poor uptake) | `SPPB`, gait speed, grip strength | Moderate | `MF-300` (Ph2b oral) | Deferred |

**Peer Differentiation:** `ER-100` (Life Bio) uses persistent **AAV + 8-wk oral doxycycline**; `TH-REV-01` uses non-integrating **modRNA/LNP + miRNA de-targeting + `iCasp9`**. `NewLimit` focuses on undisclosed AI TF cocktails for liver/immune (`L-006`). `Retro` targets lysosomal/systemic reprogramming without public human reprogramming readouts. `Turn Bio` (ERA™ mRNA, acquired by Daewoong/HanAll May 2026) lacks dual `miR-122/142` + `iCasp9` gating and a public NAION/OAG TPP.

## 2. Lead Candidate — `TH-REV-01` Target Product Profile (TPP)

| Domain | Specification (`[B]` = Verified Primary Biology; `[H]` = Design Hypothesis) |
|---|---|
| **Candidate / Indication** | `TH-REV-01` — Transient tissue-gated reprogramming `[H]`; **Sub-acute NAION** (primary PoC) & refractory **OAG** (expansion) `[B/H]`. |
| **MoA** | Sub-pluripotent human **OSK** (*OCT4/SOX2/KLF4*; **no *c-Myc***) restoring youthful epigenetic state via **TET2** without erasing RGC identity (*Lu 2020*; *Sarkar 2020*) `[B]`. |
| **Payload & Vector** | N1-methylpseudouridine-modified, capped **modRNA** encoding OSK encapsulated in inner-retina-tuned ionizable **LNPs** for intravitreal dosing `[H]`. |
| **miRNA De-Targeting** | Tandem **3′-UTR `miR-122`** (~5.6× Huh7 hepatic reduction, *PMC11758401* `[B]`) + **`miR-142`** (hematopoietic silencing; *PMC12673502* is a *review*, Kang et al., *Nat Biomed Eng*, Oct 2025, not primary ocular de-targeting evidence) — strictly **systemic-leakage containment** (hepatic/hematopoietic), NOT intra-retinal RGC specificity. Ocular non-RGC off-target tropism (Müller glia, bipolar/amacrine cells, RPE, trabecular meshwork / anterior segment) remains an open Stage 0/1 experimental gate `[H]`. |
| **OFF / Kill-Switch** | Inducible **`iCasp9`** suicide switch triggered by inert dimerizer **AP1903 (rimiducid)** (*PMC4211380*, *PMC7581441* `[B]`), repositioned strictly as an *exploratory acute-window backup hypothesis* rather than a core lead-architecture safety guarantee `[H]`. **Biological/safety limitations:** (a) transient modRNA decay (~24–72 h expression per pulse) leaves late-onset dysplastic/teratoma risk unmitigated by `AP1903`; (b) activating `iCasp9` apoptosis inside post-mitotic, non-regenerating RGCs carries irreversible vision-loss risk (plus added payload/innate-immune/CMC burden). Primary risk mitigation prioritizes dose/washout control and Stage 1 12-month onco screening. |
| **Pulse Regimen** | **1–3 intravitreal micro-doses** (~24–72 h expression per pulse), separated by ≥2–4 wk washout `[H]`; exact mg/cadence TBD empirically in Stages 0–1. |
| **Hard Endpoints (≤6–12 mo)** | **Primary:** `HVF MD (dB)`, `BCVA (ETDRS)`, `pERG N95`, `OCT RNFL/GCC` — **NOT DNAm clock alone** (`L-022`). **Exploratory:** aqueous cytokines, DNAm, anti-LNP Ab, systemic RNA qPCR. |
| **Safety Monitoring** | IOP, vitreous haze/inflammation, OCT morphology, visual acuity loss, systemic LFT/CBC, AP1903 rescue protocol availability `[H]`. |
| **CMC / Regulatory** | Cell-free **IVT mRNA + microfluidic LNP** (scalable GMP, dsRNA QC). **FDA CBER IND / MFDS Advanced Biopharmaceutical**; `ER-100` (`NCT07290244`) sets ocular endpoint precedent. |
| **IP Whitespace** | Open hypothesis (OSK modRNA + `miR-122/142` + `iCasp9` for RGC rejuvenation). **No patent claims**; formal FTO search queued for `AT003`. |

## 3. Backup Candidate — `TH-REV-02` (Orthogonal Non-Genetic Dual-Node Reset)

Non-gene-transfer, lower-COGS fallback minimizing oncogenicity for systemic/non-ocular aging indications:

- **Node A (Bioenergetic/Proteostasis Reset):** Intermittent oral **`mTORC1`-selective inhibitor** (class ref: `AV078` `NCT07680322`; intermittent everolimus `NCT05835999` `[B]`). Acute pulsing promotes autophagy while sparing chronic `mTORC2`-driven insulin resistance (*JCI 2013* `[B]`).
- **Node B — Sub-Option 2A (Platelet-Sparing Senolysis):** **VHL-recruiting BCL-xL PROTAC** (class ref: `DT2216` `NCT04886622`; `PZ15227` *Aging Cell Apr 2026* `[B]`). Low platelet E3 ligase levels reduce thrombocytopenia (*PMC8293695* `[B]`), suited for localized fibrotic/airway aging (e.g., COPD; `FEV1`/6MWD endpoints).
- **Node B — Sub-Option 2B (Humoral Factor Reset):** Low-dose **`α-Klotho` (`sKL`/`KL1`)** or **`PF4`/`CXCL4` mimetic** (*Castner, Nat Aging 2023* `[B]`: NHP cognition improved with U-shaped dose curve; *Nature 2023* & *PMC10773073* `[B]`), targeting cognitive/diastolic (`E/e′`) endpoints.
- **Hypothesis & CMC:** Washout-separated alternating pulses lower single-agent exposure `[H]`. Combination DDI/cytopenia untested. Uses established synthetic/biologic GMP and FDA/MFDS combo IND guidance.

## 4. Explicit 5-Column Design Feasibility Rubric (`30/20/20/20/10 = 100`)

Mirrors `AT001 (d532447)` weights. **Anti-Hype Rule:** `TH-REV-01/02` are scored as **paper-stage designs** (`Functional Reversal` capped at `9–10/30` — zero candidate-specific wet-lab data). Tiers: `T1 (≥75)` | `T2 (55–74)` | `T3 (<55)`.

| Candidate / Modality | Class / Stage | Functional/Structural Reversal (30) | Reproducibility & Bias Res. (20) | Safety & Onco-Risk (20) | Delivery/CMC/Scale (20) | IND/FiH Feasibility (10) | Total (100) | Tier |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `MF-300` (15-PGDH inhib.) | `AT001` Benchmark (Ph2b) | 20 | 14 | 15 | 17 | 8 | 74 | T2 |
| `AV078` / Interm. Everolimus | `AT001` Benchmark (Ph2) | 15 | 14 | 15 | 17 | 8 | 69 | T2 |
| `ER-100` (Intravitreal AAV-OSK) | `AT001` Benchmark (Ph1) | 21 | 12 | 12 | 13 | 8 | 66 | T2 |
| `DT2216` / `PZ15227` (PROTAC) | `AT001` Benchmark (Ph1/Pre) | 17 | 13 | 12 | 16 | 8 | 66 | T2 |
| `α-Klotho` (`sKL`/`KL1`) | `AT001` Benchmark (NHP/Pre) | 20 | 14 | 14 | 11 | 5 | 64 | T2 |
| **`TH-REV-02` (Dual-Node Reset)** | **De Novo (Paper Stage)** | **9** | **9** | **15** | **15** | **6** | **54** | **T3** |
| **`TH-REV-01` (Gated OSK LNP)** | **De Novo (Paper Stage)** | **10** | **8** | **14** | **14** | **5** | **51** | **T3** |

*Check:* `74` (20+14+15+17+8), `69` (15+14+15+17+8), `66` (21+12+12+13+8), `66` (17+13+12+16+8), `64` (20+14+14+11+5), `54` (9+9+15+15+6), `51` (10+8+14+14+5).

## 5. Preclinical Go/No-Go Roadmap & Early Kill Criteria

| Stage (Timeline) | Key Studies | Go Criteria | Early Kill Criteria |
|---|---|---|---|
| **0: In Vitro Human Aged Cells** *(0–6 mo)* | Primary aged human RGCs + Huh7/PBMC panel (`TH-REV-01`); SAECs/fibroblasts + platelets (`TH-REV-02`). | ≥75% miRNA off-target silencing; >90% AP1903 kill (24 h); intact RGC markers (`RBPMS`); platelet `EC50` margin >10×. | Persistent `NANOG`/`TRA-1-60`; <50% miRNA silencing; platelet margin <3×; acute LNP tox. |
| **1: Aged Mouse + 12-Mo Onco** *(6–24 mo)* | Optic-nerve crush/glaucoma (`pERG`, `OMR`, axons) + **12-mo oncogenicity/teratoma**; `TH-REV-02` functional + metabolic battery. | Replicated functional gain vs. scrambled-RNA LNP; **0/n tumors/teratomas** at 12 mo; clean CBC/`HOMA-IR`. | **Any OSK-linked teratoma/dysplasia**; no gain vs. control; grade ≥2 thrombocytopenia/IR. |
| **2: NHP Biodist. & GLP Tox** *(24–36 mo)* | Rhesus/cynomolgus intravitreal 2–3 pulse GLP tox, shedding, anti-PEG Ab, OCT/ERG; `TH-REV-02` PK/PD & DDI tox. | Transient grade ≤1 eye inflammation; minimal systemic RNA; intact retina; NOAEL ≥5–10× FiH margin. | Irreversible ERG/RNFL drop, severe uveitis, systemic OSK protein, unstable LNP CMC. |
| **3: Ph1/2a FiH IND** *(36+ mo)* | Sentinel 3+3 escalation (`n=1` + DSMB) in NAION/OAG → masked, sham-controlled Ph2a; ≥5-yr safety follow-up (`NCT07290244` ref). | No drug-linked SAEs/DLTs; dose-related `HVF MD`/`pERG`/`BCVA` gain justifying Ph2b/3. | Vision loss, retinal detachment, ocular malignancy, or no gain vs. sham in Ph2a. |

## 6. Governance Flags & Queue for `AT003+`

- **Bias/Evidence Flags (`RULES_TEMPLATE.md c0ba358`):** **`L-006`** — zero undisclosed corporate data inflated scores; paper-stage tags enforced. **`L-022`** — clock-only claims rejected; hard organ endpoints govern TPPs. **`L-031`** — local NAION/OAG & scalable small-molecule/biologic routes prioritized. **`L-032`** — scrambled-LNP blinding & sham-controlled Ph2a mitigate pilot skew. **`L-033`** — dual safety switch + 12-mo onco + intermittent `mTORC1`/VHL-PROTAC mitigate teratoma & cytopenia.
- **Queue for `AT003+`:** (1) Codon/UTR sequence & tandem `miR-122/142` spacer optimization; (2) scRNA-seq identity-drift & dsRNA/TLR innate-immune assay plan; (3) VHL BCL-xL PROTAC linker docking & `sKL`/`KL1` half-life engineering (`TH-REV-02`); (4) Formal patent prior-art/FTO search vs. `Turn Bio/Daewoong`, `Life Bio`, `LNP/miR`, and `iCasp9` estates.

## Verified Primary Sources

- `NCT07290244` — ER-100 Phase 1: https://clinicaltrials.gov/study/NCT07290244 | Oct 8, 2026 Readout: https://www.lifebiosciences.com/life-biosciences-announces-first-in-human-data-from-ongoing-phase-1-trial-evaluating-er-100-in-optic-neuropathies/
- Lu et al., *Nature* 2020 (OSK vision): https://pubmed.ncbi.nlm.nih.gov/33268865/ | Sarkar et al., *Nat Commun* 2020 (mRNA reprogramming): https://pubmed.ncbi.nlm.nih.gov/32210226/
- `miR-122` LNP de-targeting: https://pmc.ncbi.nlm.nih.gov/articles/PMC11758401/ | *Review* (`PMC12673502`, Kang et al., *Nat Biomed Eng*, Oct 2025 — review, not primary ocular de-targeting evidence): https://pmc.ncbi.nlm.nih.gov/articles/PMC12673502/
- `iCasp9`/AP1903 safety switch: https://pmc.ncbi.nlm.nih.gov/articles/PMC4211380/ | AAVS1-iCASP9 iPSC: https://pmc.ncbi.nlm.nih.gov/articles/PMC7581441/
- `NCT07921420` (MF-300 Ph2b): https://clinicaltrials.gov/study/NCT07921420 | `NCT07680322` (AV078 Ph2): https://clinicaltrials.gov/study/NCT07680322
- Rapalogs & `mTORC1`/`mTORC2` (*JCI* 2013): https://www.jci.org/articles/view/64099
- BCL-xL PROTAC platelet-sparing: https://pmc.ncbi.nlm.nih.gov/articles/PMC8293695/ | COPD ex vivo: https://pmc.ncbi.nlm.nih.gov/articles/PMC13078126/
- DT2216 Ph1 (`NCT04886622`): https://pmc.ncbi.nlm.nih.gov/articles/PMC12613848/ | Combo Ph1b: https://clinicaltrials.gov/study/NCT06964009
- Castner et al., *Nat Aging* 2023 (α-Klotho NHP): https://pubmed.ncbi.nlm.nih.gov/37400721/
- PF4 Review: https://pmc.ncbi.nlm.nih.gov/articles/PMC10773073/ | PF4 *Nature* 2023: https://pubmed.ncbi.nlm.nih.gov/37587343/
- HanAll Biopharma–Turn Bio licensing agreement (official PR URL): https://www.prnewswire.com/news-releases/hanall-biopharma-signs-licensing-agreement-with-turn-biotechnologies-to-develop-novel-treatments-for-eye-and-ear-diseases-302156468.html | Daewoong eTurna U.S. patent decision (Aug 27, 2026; press report of USPTO decision): https://www.koreaittimes.com/news/articleView.html?idxno=156490 | NewLimit: https://www.newlimit.com/

**Boundary/Hash Check Line:** `AT001=d532447 | Track 3=3d98b34 | RULES_TEMPLATE.md=c0ba358 | Unvalidated Hypotheses: TH-REV-01 (no-c-Myc OSK modRNA/LNP + miR-122/142 + iCasp9/AP1903, pulse regimen, RGC efficacy), TH-REV-02 (pulsed mTORC1 + VHL BCL-xL PROTAC or sKL/PF4 synergy, DDI/safety), FTO/IP whitespace | Inherited Pending/Topline/Preprint: NCT07921420 (not yet recruiting), NCT07290244 (n=3 topline, DL2 ongoing), NCT05835999 (results pending), NCT07680322 (recruiting), bioRxiv 10.64898/2026.01.13.699211, PMC13172396/PMC13172526`
