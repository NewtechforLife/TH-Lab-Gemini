# Track 10 — PC001: Preclinical ADME/Tox, Ocular LNP-modRNA CMC & IND-Enabling Blueprint

- **Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)
- **Path:** `track-10-preclinical-cmc-and-ind-readiness/PC001-adme-tox-ocular-lnp-cmc-and-ind-blueprint/report.md`
- **Mission Anchor (Read-Only):** `Track9_FINAL_SYNTHESIS.md` (`f7a1ea1`, `VERIFIED`); `AT011` (`bf8c6a8`, `VERIFIED`, Stage 0 `$145–295k [Est]`); `AT010` (`8e38a2b`)
- **Governance:** `RULES_TEMPLATE.md` (`a4dc8c2`, Core & Drug-Discovery Add-On)

> **Scope:** Translates Track 9 paper-stage `[H]` leads **`AT010-S2 [H]`** (oral `h-cGAS` inhibitor) and **`AT010-O1 [H]`** (ocular LNP-modRNA `hFOXO3`) into IND-enabling ADME/DMPK, tox, CMC, patent/FTO pre-check, and FDA/MFDS blueprints. Both remain strictly capped under **`Paper-Stage [H] Anti-Hype Cap` (`Axis 1 ≤54`, `T3`)**. Unsourced cost, timeline, and preliminary QC targets are tagged `[Est]`.

## 1. Part 1 — `AT010-S2 [H]` ADME, PK/PD, Tox & GLP Blueprint

### 1.1 Baseline & Regulatory Framework
Verbatim from `f7a1ea1` (`AT010` `8e38a2b` target physchem): reversible non-covalent peripheral oral `h-cGAS` inhibitor (`MW 280–480 Da`, `cLogP 1.5–4.0`, `TPSA 75–120 Å²` `[Est]` target window, **`3–5 d ON / 9–11 d OFF`**; `Axis 1 54 T3 / Axis 2 75` vs. `MF-300` `74 T2 / 77`).
- **[ICH M3(R2)](https://www.fda.gov/media/71542/download)** & **[Q&A(R2)](https://www.fda.gov/media/82725/download):** 2-species nonclinical safety package (rodent + non-rodent), TK, PPB, and human metabolite ID (>10% total exposure).
- **[ICH S7A](https://database.ich.org/sites/default/files/S7A_Guideline.pdf) / [S7B](https://database.ich.org/sites/default/files/S7B_Guideline.pdf):** CV/CNS/respiratory core battery; `hERG` (`IKr`) + in vivo QT telemetry.
- **[ICH S9](https://www.ema.europa.eu/en/scientific-guidelines/ich-s9-non-clinical-evaluation-anticancer-pharmaceuticals):** Non-oncology chronic aging indications do **not** qualify for S9 streamlining (contrast baseline only).

### 1.2 ADME / DMPK Gating Criteria (Hit-to-Lead → Candidate)
Pulsed `3–5 d ON / 9–11 d OFF` dosing demands rapid ON-window engagement, clean OFF-window washout, and peripheral restriction.

| Parameter | Model | Go Gate `[Est]` | Rationale |
| :--- | :--- | :--- | :--- |
| Microsomal `t_1/2` | H/M/R/Cyno LM | `≥30–60 min` (`CL_int <20–30 µL/min/mg`) | QD/BID ON-phase dosing |
| CYP & TDI | 3A4/2D6/2C9 | `IC50 >10 µM`; shift `<1.5–2×` | Older-adult DDI safety |
| Cardiac (S7B) | `hERG` patch-clamp | `IC50 >10 µM` (`≥30×` free `C_max`) | Pre-GLP QT gate |
| Solubility | `FaSSIF` / `FeSSIF` | `≥50–100 µg/mL`; ratio `≤3×` | Low food effect |
| PPB | RED (H/M/R/Cyno) | `f_u ≥1–5%` | Unbound PD scaling |
| CNS Restriction | `MDCK-MDR1`; rat | `ER ≥2.5–3.0`; `K_p,uu <0.1–0.2` | Peripheral restriction |
| Metabolite ID | Hepatocytes | Zero unique human metab. `>10%` | ICH M3(R2) compliance |

### 1.3 Class-Specific Tox, Host-Defense & Species-Selectivity Trap
- **Species-Selectivity Trap:** **Zhou et al., *Cell* 2018** ([PMID: 30007416](https://pubmed.ncbi.nlm.nih.gov/30007416/), PDB [`6CT9`](https://www.rcsb.org/structure/6ct9), `2.26 Å`, `2` mutations, ligand `ZN` + `17 bp` synthetic dsDNA) proved **`h-cGAS` requires long `45 bp` dsDNA and fails to activate 2′3′-cGAMP synthesis with `17 bp` dsDNA**, unlike `m-cGAS`. Human-selective inhibitors (**Lama et al., *Nat Commun* 2019**, [PMID: 31113940](https://pubmed.ncbi.nlm.nih.gov/31113940/): `G140`/`G150`, NF-κB/IFNB1 `IC50` `1.36`/`0.90 µM`, `LD50` `>100`/`53.0 µM`) are weak on mouse cGAS. **Required bridge:** humanized `h-cGAS` KI/TG rodent, NHP (cyno) whole-blood/PBMC assay, or ex vivo human donor PBMC dsDNA→cGAMP/IFN-β PD bridge.
- **Infection Susceptibility:** Suppressing cGAS blunts dsDNA viral/bacterial sensing. Mitigate via pulsed `3–5 d ON / 9–11 d OFF` recovery windows, viral-reactivation monitoring, and intact TLR3/7/8/RIG-I challenge panels.
- **OFF-Phase IFN Rebound:** Washout of reversible inhibition may trigger transient Type I IFN (`CXCL10`/`IFIT1`/`MX1`) rebound; sample recovery Days 1, 3, 7, and 14 post-final dose.
- **GLP Repeat-Dose Tox `[Est]`:** **28-day GLP** (rat + cyno/dog, `5 d ON / 9 d OFF × 2 cycles` + 4-wk recovery): `4–6 mo`, **`$1.1–1.8M`** (+ non-GLP DRF `$250–400k`, S7A/S7B `$250–450k`, genotox `$120–200k`). **13-week GLP** (Ph2 chronic support): `7–9 mo`, **`$2.2–3.5M`**.

## 2. Part 2 — `AT010-O1 [H]` Ocular LNP-modRNA CMC, Biodistribution & FTO

### 2.1 Delivery Route, Lipid & Immunogenicity Profile (2022–2026)
Verbatim from `f7a1ea1`: switchless linear `N1mΨ` `hFOXO3` (`NM_001455.4`, 2,022 nt) ocular LNP-modRNA (`Axis 1 52 T3 / Axis 2 72` vs. `ER-100` `66 T2 / 78`).
- **Intravitreal (IVT) vs. Subretinal (SR):** IVT is repeatable and outpatient but blocked by the **inner limiting membrane (ILM)**. **De Clerck et al., *Drug Deliv Transl Res* 2026** ([PMID: 41116066](https://pubmed.ncbi.nlm.nih.gov/41116066/), Epub 2025 Oct 20) showed **DSPC→DOPE** replacement and tuned PEGylation enhance delivery post-ILM disruption ex vivo. **Chambers et al., *Transl Vis Sci Technol* 2024** ([PMID: 38980261](https://pubmed.ncbi.nlm.nih.gov/38980261/), *L-006 COI: Moderna co-authors*) showed IVT LNPs transfect mouse Müller glia/RPE and human retinal explants without acute 6 h `Iba-1`/`IL-6` inflammation. SR bypasses ILM surgically (vitrectomy/tear risk). **Herrera-Barrera et al., *Sci Adv* 2023** ([PMID: 36630502](https://pubmed.ncbi.nlm.nih.gov/36630502/)) delivered peptide-guided (`MH42`) LNPs subretinally to NHP photoreceptors, Müller glia, and RPE.
- **Ionizable Lipid:** **Dong et al., *Mol Pharm* 2025** ([PMID: 40331524](https://pubmed.ncbi.nlm.nih.gov/40331524/), Epub 2025 May 7) showed **`SM-102`-LNPs** outperformed `DLin-MC3-DMA` for IVT mRNA with minimal systemic exposure and **5-month biocompatibility** in mice.
- **PEG Shedding / CARPA:** Short-acyl `C14` PEG-DMG sheds faster than `C18` DSPE-PEG (uptake vs. stability trade-off). Pre-existing/induced **anti-PEG IgM/IgG** risks complement (**CARPA**) and ABC effects ([PMC12413056](https://pmc.ncbi.nlm.nih.gov/articles/PMC12413056/); [PMC12330262](https://pmc.ncbi.nlm.nih.gov/articles/PMC12330262/)); evaluate low-mol% PEG-DMG or alternatives (`pSar`/`POEGMA`/`PMOZ`).

### 2.2 CMC Release Spec & Stability Matrix
Aligned with [EMA Draft mRNA Guideline (2025)](https://www.ema.europa.eu/en/documents/scientific-guideline/draft-guideline-quality-aspects-mrna-vaccines_en.pdf) *(by analogy; formal scope is infectious-disease mRNA vaccines)*, [FDA GT CMC Guidance](https://www.fda.gov/media/113760/download), [FDA Endotoxins Q&A / USP `<85>`](https://www.fda.gov/media/83477/download), and [MFDS Guideline (안내서-1217-01, 2022)](https://www.mfds.go.kr/brd/m_1060/view.do?seq=15067).

| Stage | CQA | Method | Target Spec `[Est]` |
| :--- | :--- | :--- | :--- |
| DS | Identity | RT-qPCR / NGS | Conforms to `NM_001455.4` |
| DS | mRNA Integrity | CE (CGE) / IP-RP-HPLC | `≥75–85%` full-length |
| DS | 5′-Capping Eff. | LC-MS (RNase H) | **`≥90–95%`** |
| DS | Poly(A) Tail | LC-MS / IP-RP-HPLC | `~100–120 nt` |
| DS | Residual dsRNA | Dot-blot / J2 ELISA | **`<0.5%`** (target `<0.1%`) |
| DS | Residual DNA | qPCR (template) | `≤100 ng/mg` mRNA (`<LOD`) |
| DP | Size / PDI | DLS | `60–110 nm`; `PDI ≤0.20` |
| DP | Encapsulation (EE) | RiboGreen | **`≥85–90%`** |
| DP | Lipid Content | HPLC-CAD / ELSD | `90–110%` label claim |
| DP | Endotoxin | LAL / rFC (USP `<85>`/`<86>`) | Intraocular `≤0.2 EU/mL` *(ref. USP `<1085>` anterior-segment benchmark)* |
| DP | Sterility | USP `<71>` | No growth |
| DP | pH / Osmolality | Meter / f.p. | `6.8–7.4`; `270–330 mOsm/kg` |
| DP | Particulates | Light obsc. / MFI | USP `<789>` ophthalmic |

**Stability `[Est]`:** `−80 °C` or `−20 °C` (12–24 mo) + in-use thaw/hold (`2–8 °C` 24–72 h; RT 4–6 h) tracking integrity, EE%, size/PDI, and `hFOXO3` expression potency.

### 2.3 Ocular GLP Tox, Biodistribution & ddPCR Gate
Per [FDA Retinal GT Guidance](https://www.fda.gov/media/124641/download), [FDA Preclinical CGT](https://www.fda.gov/media/87564/download), and [ICH S6(R1)](https://database.ich.org/sites/default/files/S6_R1_Guideline_0.pdf):
- **Species:** Rabbit (screening; lacks macula, `~1.5 mL` vitreous) vs. **NHP (cyno; pivotal GLP species — macula/fovea, human-like ILM, `~3.0–4.0 mL` vitreous)**.
- **Endpoints:** Slit-lamp/SUN uveitis grading, ophthalmoscopy, **IOP** tonometry, **OCT**, **ERG**, histopathology, aqueous/vitreous `IL-6`/`MCP-1`/`C3a`/`C5a`, ocular vs. systemic biodistribution, and **ddPCR genomic-integration check (`≤LOD`)** in retina/RPE/liver.

### 2.4 Patent / FTO Pre-Check Gate (`RULES_TEMPLATE.md` `a4dc8c2`)
*Non-Legal-Advice Disclaimer: Automated Google Patents technical pre-check only — not legal FTO advice. Engage patent counsel before CMC lock.*

| Patent / Pub No. | Type | Current Assignee | Legal Status | Relevance |
| :--- | :--- | :--- | :--- | :--- |
| [`US10703789B2`](https://patents.google.com/patent/US10703789B2/en) | Granted (`B2`, 2020-07-07) | ModernaTx Inc *(2025-11-19 sec. int.: Ares Capital Corp.)* | **`Active`** *(exp. `2033-03-09`)* | `80–160 nm` LNP + `N1mΨ` mRNA (cap/UTRs/poly-A ≥100 nt). |
| [`WO2023242827A2`](https://patents.google.com/patent/WO2023242827A2/en) | PCT Pub (`A2`/`A3`, 2023-12-21) | CRISPR Therapeutics AG | PCT **`Ceased`**; US/EP/JP/CN/AU **`Pending`** | Ocular LNP delivery (`MYOC`/glaucoma). Shows active IP density. |

- **Status:** **`Encumbered / Counsel Review Required`** (never `Open`/`Clean`). Mitigate via novel biodegradable lipid + non-overlapping `hFOXO3` UTRs.

## 3. Part 3 — Unified Track 10 IND-Enabling Roadmap & Anti-Hype Cap

### 3.1 Baseline Score Carry-Over (Verbatim `f7a1ea1`)
| Candidate | Modality | Axis 1 / Tier | Axis 2 | Audit / Cap Status |
| :--- | :--- | :---: | :---: | :--- |
| `MF-300` *(Ref)* | Oral cGAS inh. | `74` (`T2`) | `77` | Track 9 `VERIFIED` |
| `ER-100` *(Ref)* | Ocular reprogram. | `66` (`T2`) | `78` | Track 9 `VERIFIED` |
| **`AT010-S2 [H]`** | Oral `h-cGAS` inh. | **`54` (`T3`)** | **`75`** | **Capped (`≤54`, `T3`)** |
| **`AT010-O1 [H]`** | Ocular LNP-modRNA | **`52` (`T3`)** | **`72`** | **Capped (`≤54`, `T3`)** |

### 3.2 IND-Enabling Roadmap, Kill Gates & Cost/Timeline (`[Est]`)
| Phase | Asset | Core Scope | Kill Gate (Go/No-Go) | Dur. `[Est]` | Cost `[Est]` |
| :--- | :--- | :--- | :--- | :---: | :---: |
| Stage 0 (`AT011`) | Both | Virtual screen, modRNA QC | Primary hit / linear `N1mΨ` ORF | `2–4 mo` | `$145–295k` |
| Stage 1 ADME | S2 | LM, CYP/TDI, `hERG`, `K_p,uu`, hPBMC | `hERG >10 µM`; `ER ≥2.5`; hPBMC active | `4–6 mo` | `$350–600k` |
| Stage 1 Form. | O1 | Lipid/DOPE/PEG opt., rabbit pilot | `60–110 nm`, `EE ≥85%`, low uveitis | `4–6 mo` | `$400–750k` |
| Stage 2 DRF/CMC | Both *(combined)* | Non-GLP DRF, method qual., tox lot | `TI ≥10×`; dsRNA `<0.5%`; cap `≥90%` | `4–6 mo` | `$1.0–1.8M` *(`~$0.5–0.9M`/lead)* |
| Stage 3 GLP Tox | S2 | 28-d 2-sp., S7A/B, genotox, IND | `≥10×` FIH margin; no IFN rebound | `6–9 mo` | `$1.5–2.6M` |
| Stage 3 GLP Ocular | O1 | NHP IVT/SR tox, BD, ddPCR, stab. | No ERG/OCT loss; ddPCR `≤LOD` | `6–9 mo` | `$2.0–3.5M` |
| **Total (Stg 1–3)** | **Per Lead** | Excl. Stage 0 & 13-wk Ph2 tox | All gates + FTO counsel sign-off | `14–21 mo` | **`$2.4–4.2M` S2 / `$3.0–5.2M` O1** |

### 3.3 FDA / MFDS (Korea) Pre-IND Alignment
- **US FDA:** Early **INTERACT** (`AT010-O1 [H]`, CBER/OTP) on route/NHP-only/ddPCR scope, plus **Pre-IND (Type B)** for both assets (CDER for S2; CBER for O1) before GLP NHP initiation.
- **Korea MFDS:** Parallel pre-IND consultation under **`mRNA 기반 유전자치료제의 품질평가 가이드라인` (안내서-1217-01, 2022-08-30)** ([MFDS](https://www.mfds.go.kr/brd/m_1060/view.do?seq=15067)) to harmonize LNP CQA specs and avoid duplicated animal studies.

## Verified Primary Sources
- [PMID: 30007416](https://pubmed.ncbi.nlm.nih.gov/30007416/) — Zhou W, et al. *Cell.* 2018;174(2):300–311.e11 (`10.1016/j.cell.2018.06.026`; PDB [`6CT9`](https://www.rcsb.org/structure/6ct9), `2.26 Å`)
- [PMID: 31113940](https://pubmed.ncbi.nlm.nih.gov/31113940/) — Lama L, et al. *Nat Commun.* 2019;10(1):2261 (`10.1038/s41467-019-08620-4`)
- [PMID: 40331524](https://pubmed.ncbi.nlm.nih.gov/40331524/) — Dong S, et al. *Mol Pharm.* 2025;22(6):3297–3307 (`10.1021/acs.molpharmaceut.5c00248`; Epub 2025-05-07)
- [PMID: 41116066](https://pubmed.ncbi.nlm.nih.gov/41116066/) — De Clerck K, et al. *Drug Deliv Transl Res.* 2026;16(6):1860–1876 (`10.1007/s13346-025-01987-6`; Epub 2025-10-20)
- [PMID: 38980261](https://pubmed.ncbi.nlm.nih.gov/38980261/) — Chambers CZ, et al. *Transl Vis Sci Technol.* 2024;13(7):7 (`10.1167/tvst.13.7.7`; *L-006 COI: Moderna*)
- [PMID: 36630502](https://pubmed.ncbi.nlm.nih.gov/36630502/) — Herrera-Barrera M, et al. *Sci Adv.* 2023;9(2):eadd4623 (`10.1126/sciadv.add4623`)
- [PMC12413056](https://pmc.ncbi.nlm.nih.gov/articles/PMC12413056/) / [PMC12330262](https://pmc.ncbi.nlm.nih.gov/articles/PMC12330262/) — PEG immunogenicity & stealth alternatives
- [ICH M3(R2)](https://www.fda.gov/media/71542/download) & [Q&A(R2)](https://www.fda.gov/media/82725/download); [ICH S7A](https://database.ich.org/sites/default/files/S7A_Guideline.pdf); [ICH S7B](https://database.ich.org/sites/default/files/S7B_Guideline.pdf); [ICH S6(R1)](https://database.ich.org/sites/default/files/S6_R1_Guideline_0.pdf); [EMA ICH S9](https://www.ema.europa.eu/en/scientific-guidelines/ich-s9-non-clinical-evaluation-anticancer-pharmaceuticals)
- [FDA Retinal GT](https://www.fda.gov/media/124641/download); [FDA Preclinical CGT](https://www.fda.gov/media/87564/download); [FDA GT CMC](https://www.fda.gov/media/113760/download); [FDA Endotoxins / USP `<85>`](https://www.fda.gov/media/83477/download)
- [EMA Draft mRNA Quality (`EMA/CHMP/BWP/82416/2025`)](https://www.ema.europa.eu/en/documents/scientific-guideline/draft-guideline-quality-aspects-mrna-vaccines_en.pdf); [MFDS 안내서-1217-01](https://www.mfds.go.kr/brd/m_1060/view.do?seq=15067)
- Google Patents: [`US10703789B2`](https://patents.google.com/patent/US10703789B2/en) (`Active`, ModernaTx Inc); [`WO2023242827A2`](https://patents.google.com/patent/WO2023242827A2/en) (PCT `Ceased`, national `Pending`, CRISPR Therapeutics AG)

## Queue for PC002+ / FINAL_SYNTHESIS
1. `PC002`: Independent audit + Stage 0 `h-cGAS` (`45 bp`/`100 bp` dsDNA) & human PBMC PD bridge SOP lock.
2. `PC003`: Expanded FTO across `SM-102`/`ALC-0315`/`LP01` & non-PEG lipid design-around.
3. `PC004`: Track 10 `FINAL_SYNTHESIS.md` + deferred 4-line closeout manifest (`README.md`, `llms.txt`).

**Ledger & Boundary Check:** `Track9_FINAL_SYNTHESIS=f7a1ea1` | `AT011=bf8c6a8` | `AT010=8e38a2b` | `RULES_TEMPLATE.md=a4dc8c2` | `PC001=a7bf281` | Pending/Epub/Boundary: `PMID: 41116066` (Epub 2025-10-20; 2026 Jun), `PMID: 40331524` (Epub 2025-05-07), `EMA/CHMP/BWP/82416/2025` (Draft), `WO2023242827A2` (natl `Pending`), `US10703789B2` (2025-11-19 Ares Capital sec. int., `Active`), `PMID: 38980261` (`L-006` COI), `[H]` capped `Axis 1 ≤54 (T3)`, and `[Est]` specs/costs/timelines.
