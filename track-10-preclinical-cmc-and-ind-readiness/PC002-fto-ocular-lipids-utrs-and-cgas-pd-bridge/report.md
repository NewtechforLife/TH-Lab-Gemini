# Track 10 — PC002: Ocular Biodegradable Lipids, FTO-Conscious UTRs, and Translational cGAS PD Bridge

**Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)  
**Target Path:** `track-10-preclinical-cmc-and-ind-readiness/PC002-fto-ocular-lipids-utrs-and-cgas-pd-bridge/report.md`  
**Governance:** `RULES_TEMPLATE.md` (`a4dc8c2`, Core & Drug-Discovery Domain Add-On)  
**Verified Anchor Base (READ-ONLY):**
- `PC001` (`94efcb4`, `VERIFIED`): `AT010-S2 [H]` (`54 T3 / 75`, `3–5 d ON / 9–11 d OFF`, `MW 280–480 Da`, `cLogP 1.5–4.0`, `TPSA 75–120 Å²`), `AT010-O1 [H]` (`52 T3 / 72`, `NM_001455.4`, `2,022 nt`).
- `Track 9 FINAL_SYNTHESIS.md` (`f7a1ea1`, `VERIFIED`).

> **Disclaimer (Non-Legal Advice):** Patent summaries reflect preliminary Google Patents checks (December 2026) for scientific triage only, not a formal FTO opinion. Licensed IP counsel must clear any lipid, linker, or UTR sequence before IND-enabling CMC lock.

---

## Executive Summary

`PC002` resolves two preclinical bottlenecks from `PC001` (`94efcb4`): (1) **ocular LNP/UTR biodegradability & FTO** for `AT010-O1 [H]` (`NM_001455.4`, `2,022 nt`), and (2) **cross-species `cGAS` validation & NHP/hPBMC PD bridge** for `AT010-S2 [H]`. Under the **Paper-Stage `[H]` Anti-Hype Cap**, Track 9/PC001 scores remain locked (`Axis 1 ≤54`, `T3`). Incremental wet-lab budget is **$480K–$820K `[Est]`** over **20–28 weeks `[Est]`**.

---

## Part 1 — `AT010-O1 [H]` Ocular Biodegradable Lipids & FTO-Conscious UTRs

### 1.1 Primary Literature (2022–2026)

Intravitreal (IVT) mRNA delivery (`2,022 nt` ORF + UTRs/poly(A)) to retinal ganglion cells (RGCs) must cross the **vitreous humor** and **inner limiting membrane (ILM)** with rapid clearance and low inflammation:

- **Ester/Cleavable Lipids:** Dong et al. (*Mol Pharm.* 2025; `PMID: 40331524`) showed `SM-102` LNPs outperformed `DLin-MC3-DMA` after IVT injection with minimal systemic leakage and **5-month biocompatibility**. Lipidoid-`A4B3C7` (`PMC12248289`, July 2025) uses an H₂O₂-cleavable iminoboronate ester for Müller-cell transcytosis to the outer retina. PEGylated `ECO` pH-sensitive amino-lipid NPs delivering **plasmid DNA** achieved 6-month retinal expression (`PMC12532031`, `PMID: 38443629`, *Pharm Res.* 2024; pDNA benchmark, not transient mRNA). Acute ocular tolerability without Iba-1/IL-6 spike at 6 h was confirmed in mouse/human explants (`PMC11235142`, `PMID: 38980261`).
- **Peptide-Conjugated & PEG-Free RGC Carriers:** Herrera-Barrera et al. (*Sci Adv.* 2023; `PMID: 36630502`, `PMC9833661`) used in vivo phage display to guide LNPs to photoreceptors, Müller glia, and RPE in mice and NHPs. AAV-peptide-conjugated `GS4-LNP` (`PMID: 43064332`, *Nanomedicine* Nov 2026) highlighted payload-dependent photoreceptor bottlenecks. **PEG-free** reconstituted HDL nanoparticles (`rHDL NPs`, `PMID: 40248840`, *J Ocul Pharmacol Ther.* 2025) achieved selective IVT **RGC** uptake, avoiding anti-PEG/CARPA risk. Small (~50 nm), anionic/neutral particles improve vitreous mobility (`PMC12798011`).
- **UTR Alternatives:** BioNTech's `AES`-`mtRNR1` 3′-UTR (`PMID: 30638957`, `PMC6453560`) is patent-protected (`US11492628B2`). Public-domain human globin (`HBA1`/`HBB`) UTRs serve as baselines (`DOI: 10.1038/s41467-022-28776-w`). Open 2025 alternatives include `VP6`/`SOD` 3′-UTRs with A/G poly(A) tail (`PMID: 40822034`, `PMC12355064`), matching or exceeding `AES` in HeLa/AB1079 cells, and `UTR-Insight` (`PMC11796101`, *BMC Genomics* 2025) for selecting endogenous human 5′-UTRs.

### 1.2 Formulation Comparison Matrix (`AT010-O1 [H]`)

| Class | Example | Biodegradability / `t₁/₂` | Retinal Tropism / ILM | PEG / CARPA Risk | Preliminary FTO |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Non-ester legacy** | `DLin-MC3-DMA` | Slow clearance | Moderate RPE/Müller; weak RGC | Moderate (PEG) | **Active** (`US8158601B2`, exp. 2030-11-10) |
| **Branched-ester** | `SM-102` / `ALC-0315` | High (hydrolyzable); 5-mo tol. | Superior IVT vs. MC3 (`40331524`) | Moderate (PEG) | **Active** (`US9867888B2`, `US10166298B2`) |
| **Dynamic covalent** | `A4B3C7` ester lipidoid | Rapid H₂O₂ hydrolysis `[H]` | Müller transcytosis → outer retina | Low–Mod | Emerging academic |
| **Peptide-guided LNP** | Phage-display / `GS4-LNP` | Depends on base lipid | PR/RGC/Müller (NHP proven) | Moderate (PEG) | **Pending** (`US20240300972A1` family) |
| **PEG-free biomimetic** | `rHDL NP` | High (endogenous turnover) | Selective IVT **RGC** (`40248840`) | **Very Low** | Lower LNP overlap |

### 1.3 Patent / FTO Pre-Check Gate (Google Patents, Dec 2026)

| Patent ID | Assignee / Applicant | Scope | Filing / Grant | Status | Expiration / Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`US8158601B2`** | Alnylam / Sirna (BofA sec. int. 2025-10-01) | `DLin-MC3-DMA` LNP | 2009-06-10 / 2012-04-17 | **Active** | Adj. exp. **`2030-11-10`** |
| **`US10166298B2`** | Acuitas Therapeutics, Inc. (`WO2025184508A1` Pending) | `ALC-0315`-class lipids | 2016-10-28 / 2019-01-01 | **Active** | Ant. exp. **`2036-10-28`** |
| **`US9867888B2`** | ModernaTX, Inc. (`WO2017049245A2` family) | Ester amino-lipid delivery | 2017-04-21 / 2018-01-16 | **Active** | Ant. exp. **`2036-09-16`**; counsel check vs. `SM-102` analogs |
| **`US11492628B2`** | BioNTech SE; TRON (`WO2017059902A1`) | `AES`/`mtRNR1` 3′-UTR | 2015-10-07 / 2022-11-08 | **Active** | Adj. exp. **`2038-04-21`** (design around) |
| **`US10485884B2`** | BioNTech SE; TRON Mainz | RNA lipoplex (immunotherapy) | 2013-03-25 / 2019-11-26 | **Active** | Ant. exp. `2032-03-26` |
| **`US20240300972A1`** | Oregon State University (inv.: Eygeris, Sahay et al.; `WO2023049493A1` Ceased) | Thiophene ocular lipids | Pub. 2024-09-12 | **Pending (`A1`)** | Not yet granted `B2` |

**CMC Choice:** Avoid `AES`-`mtRNR1` (`US11492628B2`) and off-the-shelf `MC3`/`ALC-0315`/`SM-102` without licensing. Screen (a) endogenous `HBA1`/`HBB` + `UTR-Insight` 5′-UTR with `SOD`/`VP6`-inspired 3′-UTR (after IP check), and (b) custom degradable ester lipid vs. **PEG-free `rHDL`** benchmark.

---

## Part 2 — `AT010-S2 [H]` Cross-Species `cGAS` & NHP/hPBMC PD Bridge

### 2.1 RCSB PDB Header Pre-Check Gate

| PDB ID | Complex | Res. (Å) | `R-work / R-free` | Ligand (CCD ID) | Mutations / Note | Ref |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`6CT9`** | *H. sapiens* cGAS–DNA (`Q8N884`) | **2.26** | `0.199 / 0.228` | DNA duplex | **`K187N`, `L195R`** (mouse-like A-site) | `PMID: 30007416` |
| **`6MJU`** | *H. sapiens* cGAS + G108 | **2.45** | `0.222 / 0.256` | G108 (`JUM`) | 2 mutations `[Verify IDs]` | `PMID: 31113940` |
| **`6MJW`** | *H. sapiens* cGAS + G150 | **2.40** | `0.213 / 0.257` | G150 (`JUJ`) | 2 mutations `[Verify IDs]`; companion to `6MJU` | `PMID: 31113940` |
| **`8GIM`** | *M. musculus* cGAS–dsDNA–ATP | **2.63** | `0.190 / 0.230` | dsDNA + ATP (`Mg²⁺`) | Ternary catalytic state | `PMID: 38740774` |
| **`8SHU`** | *M. musculus* cGAS (apo) | **1.71** | `0.177 / 0.211` | None (Zn²⁺) | No mutations (`WT`) | `PMID: 38740774` |

**Species-Length Trap (`PMC6084792`):** `h-cGAS` requires **`45 bp` dsDNA** for activation, whereas `m-cGAS` activates strongly on **`17 bp` dsDNA**. All cross-species assays must standardize on **`45 bp` dsDNA** (and HT-DNA) across `h-cGAS`, `cyno-cGAS`, and `m-cGAS`.

### 2.2 Translational PD Bridge Protocol (`AT010-S2 [H]`)

**Clinical Benchmark:** Ventus Therapeutics reported Phase 1 completion of oral **`VENT-03`** (Oct 31, 2024; press release, not peer-reviewed), supporting once-daily tolerability and target inhibition. `AT010-S2 [H]` differentiates via **pulsed dosing (`3–5 d ON / 9–11 d OFF`)**.

1. **Assay Stack (Wks 1–8 `[Est]`):** Recombinant WT `h-cGAS`, `cyno-cGAS`, and `m-cGAS` (`45 bp` dsDNA vs. `17 bp` control; LC-MS/MS `2′,3′-cGAMP`). Ex vivo human donor PBMCs (`n ≥ 4`) and cyno whole blood/PBMCs challenged with **HT-DNA/`45 bp` dsDNA** (`poly(I:C)` negative control). Panel: `2′,3′-cGAMP`, `IFN-β`, `CXCL10`/`IP-10`, `ISG15`/`MX1` mRNA.
2. **NHP Pulsed PK/PD (`n=3–4`/group, Wks 9–20 `[Est]`):** **Days 1–4 ON** (target `C_trough ≥ IC90_hPBMC` `[H]`) / **Days 5–14 OFF** (×2 cycles). PK on Days 1/4 (`0–24 h`) + trough Days 5/7/10/14 (`C_max`, `C_trough`, `f_u,p`). PD challenge at baseline, Day 4 `2 h`/`24 h`, and OFF-phase rebound Days 6/8/11/14.
3. **Safety Sentinel Panel:** CBC, CRP, IL-6, liver/renal (Days 0, 4, 7, 14, 28) plus **HSV-1/2 and CMV PCR/IgM reactivation checks** with baseline serostatus stratification.

### 2.3 Quantitative Go/No-Go Gates

| Gate | Metric | Go Criterion | No-Go / Pivot |
| :--- | :--- | :--- | :--- |
| **G1** | `cyno`/`h-cGAS` IC₅₀ | **`≤3×`** (`45 bp` dsDNA) | `>10×` → humanized-PBMC NSG bridge |
| **G2** | ON-phase target engagement | **`≥70%`** `2′,3′-cGAMP` inhibition at `C_trough` `[H]` | `<50%` → PK/formulation redesign |
| **G3** | `poly(I:C)` selectivity | `<20%` inhibition of `IFN-β`/`CXCL10` | `≥40%` → off-target liability |
| **G4** | OFF-phase rebound (D6–14) | `ISG15`/`MX1`/`IFN-β` **`<2×`** baseline | `≥3×` → shorten ON-phase |
| **G5** | Infection/safety sentinel | No Grade ≥2 HSV/CMV reactivation; `IL-6`/`CRP` `<2×` ULN | Reactivation/cytopenia → dose reduction |

---

## Part 3 — Risk Register & Incremental Budget (`[Est]`)

**Paper-Stage `[H]` Anti-Hype Cap (copied verbatim from `PC001` `94efcb4` / `Track 9` `f7a1ea1`):**
- `AT010-S2 [H]`: **`54 T3 / 75`** (unchanged) | `AT010-O1 [H]`: **`52 T3 / 72`** (unchanged).

| Risk | Description | Sev. | Mitigation | Gate |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `US11492628B2` & `SM-102`/`MC3` FTO | High | `HBA1`/`HBB` + `UTR-Insight` 5′-UTR; novel ester lipid / `rHDL` | Pre-GLP IP clearance |
| **R2** | Weak primate ILM → RGC uptake | High | Peptide-guided LNP (`PMC9833661`) & `rHDL` (`40248840`) | NHP IVT screen |
| **R3** | `45 bp` vs. `17 bp` species trap | Med–High | Standardize `45 bp` dsDNA; audit `6MJU`/`6MJW` headers | **G1** (`≤3×`) |
| **R4** | Latent HSV/CMV reactivation | Med | Pulsed `3–5 d ON / 9–11 d OFF` + viral PCR sentinels | **G4–G5** |

**Incremental `PC002` Cost & Timeline (`[Est]`, incremental to `PC001` Stage 1–2 synthesis):**
- Lipid/UTR screen (`AT010-O1 [H]`): **$180K–$300K `[Est]`**, 10–14 wks `[Est]`.
- `h`/`cyno`/`m-cGAS` & NHP/hPBMC PD bridge (`AT010-S2 [H]`): **$300K–$520K `[Est]`**, 12–16 wks `[Est]`.
- **Total Incremental:** **$480K–$820K `[Est]`** (~20–28 wks overlapped).

---

## Verified Primary Sources

- [Dong et al. (2025) *Mol Pharm.* PMID: 40331524](https://pubmed.ncbi.nlm.nih.gov/40331524/) | [DOI: 10.1021/acs.molpharmaceut.5c00248](https://doi.org/10.1021/acs.molpharmaceut.5c00248)
- [Herrera-Barrera et al. (2023) *Sci Adv.* PMID: 36630502](https://pubmed.ncbi.nlm.nih.gov/36630502/) | [PMC9833661](https://pmc.ncbi.nlm.nih.gov/articles/PMC9833661/)
- [AAV peptide-conjugated LNPs (2026) *Nanomedicine.* PMID: 43064332](https://pubmed.ncbi.nlm.nih.gov/43064332/)
- [Dynamic covalent lipidoid-A4B3C7 (2025) PMC12248289](https://pmc.ncbi.nlm.nih.gov/articles/PMC12248289/)
- [Retinal mRNA-LNP human explants (2024) PMC11235142 (PMID: 38980261)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11235142/)
- [rHDL NPs for RGC delivery (2025) PMID: 40248840](https://pubmed.ncbi.nlm.nih.gov/40248840/)
- [PEGylated-ECO NPs (2024) PMC12532031](https://pmc.ncbi.nlm.nih.gov/articles/PMC12532031/) | [Retinal nanomedicine review PMC12798011](https://pmc.ncbi.nlm.nih.gov/articles/PMC12798011/)
- [Orlandini von Niessen et al. (2019) PMID: 30638957](https://pubmed.ncbi.nlm.nih.gov/30638957/) | [PMC6453560](https://pmc.ncbi.nlm.nih.gov/articles/PMC6453560/)
- [VP6/SOD 3′-UTRs (2025) PMID: 40822034](https://pubmed.ncbi.nlm.nih.gov/40822034/) | [PMC12355064](https://pmc.ncbi.nlm.nih.gov/articles/PMC12355064/)
- [UTR-Insight (2025) *BMC Genomics.* PMC11796101](https://pmc.ncbi.nlm.nih.gov/articles/PMC11796101/)
- [Zhou et al. (2018) *Cell.* PMID: 30007416](https://pubmed.ncbi.nlm.nih.gov/30007416/) | [PMC6084792](https://pmc.ncbi.nlm.nih.gov/articles/PMC6084792/) | [PDB: 6CT9](https://www.rcsb.org/structure/6ct9)
- [Lama et al. (2019) *Nat Commun.* PMID: 31113940](https://pubmed.ncbi.nlm.nih.gov/31113940/) | [PMC6529454](https://pmc.ncbi.nlm.nih.gov/articles/PMC6529454/) | [PDB: 6MJU](https://www.rcsb.org/structure/6MJU)
- [Wu et al. (2024) *Nat Commun.* PMID: 38740774](https://pubmed.ncbi.nlm.nih.gov/38740774/) | [PDB: 8GIM](https://rcsb.org/structure/8GIM)
- Google Patents: [`US8158601B2`](https://patents.google.com/patent/US8158601B2/en) | [`US10166298B2`](https://patents.google.com/patent/US10166298B2/en) | [`US9867888B2`](https://patents.google.com/patent/US9867888B2/en) | [`US11492628B2`](https://patents.google.com/patent/US11492628B2/en) | [`US10485884B2`](https://patents.google.com/patent/US10485884B2/en) | [`US20240300972A1`](https://patents.google.com/patent/US20240300972A1/en)
- Sponsor release (non-peer-reviewed): [Ventus VENT-03 Phase 1 (Oct 31, 2024)](https://www.ventustx.com/ventus-therapeutics-announces-successful-completion-of-phase-1-clinical-trial-of-vent-03-a-first-in-class-orally-administered-cgas-inhibitor/)

---

## Queue for `PC003+ / FINAL_SYNTHESIS`

- Confirm exact 2 mutated residue IDs in `PDB: 6MJU` and `PDB: 6MJW` mmCIF headers pre-docking.
- Confirm any PTA/PTE adjustment for `US10166298B2` (ant. exp. `2036-10-28`) and prosecution status of `US20240300972A1` via IP counsel.
- Prepare GMP CMC RFQ for endogenous-UTR mRNA and pilot NHP IACUC protocol package (`PC003`).

---

**Ledger & Boundary Check:** `PC001=94efcb4` | `Track9_FINAL_SYNTHESIS=f7a1ea1` | `AT011=bf8c6a8` | `AT010=8e38a2b` | `RULES_TEMPLATE.md=a4dc8c2` | `PC002=b0bc175` | Pending/estimate markers explicit (`[H]`, `[Est]`, `[Pending]`, `[Verify]`); zero external CRO contact; zero edits outside `PC002`.
