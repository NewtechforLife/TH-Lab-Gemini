# Project 002: Preclinical Wet-Lab Validation Protocols

**Repository:** `TH-Lab-Gemini` · **Project:** `002-wetlab-protocols-and-partners` · **Cutoff:** December 2026 · **Status:** Experimental Design Reference (For Accredited Lab Review)

> **Scope & Safety Notice:** Protocols below are **preclinical experimental design references** intended strictly for review and SOP adaptation by accredited wet-lab research organizations (BSL-1/2, IACUC/GLP-compliant). They are **not** clinical dosing instructions or medical advice.

## 0. Cross-Cutting Analytical QC & Rigor Standards

### Independent Test-Article QC (Pre-Assay Gate)
Lesson learned from the PEARL compounded-rapamycin exposure gap (~33% of commercial sirolimus blood levels) and single-sponsor trial concentration: **no assay begins until test articles pass independent verification.**
- **Identity & Purity:** LC-MS/MS + ¹H NMR confirmation; target purity ≥98% (small molecules) or SEC-HPLC monomer ≥95% (biologics).
- **Endotoxin & Sterility (Biologics / In Vivo):** LAL endotoxin <0.1 EU/mg; mycoplasma-free PCR screen on all cell lines prior to seeding.
- **Formulation & Stability:** Confirm vehicle solubility (no precipitation at C_max), 24 h / 72 h chemical stability in serum-containing media, and batch Certificate of Analysis (CoA) archived before dosing.
- **Bioanalytical Check (In Vivo):** Pre-specified trough/peak plasma exposure via LC-MS/MS (or ligand-binding ELISA for anti-IL-11 mAb) in a satellite PK cohort before efficacy scoring.

### Universal Experimental Rigor
- **Blinding & Randomization:** Coded compound IDs for image scoring, histology, and frailty assessments; stratified randomization by baseline senescence burden or sex.
- **Sex-Balanced Design:** All *in vivo* studies MUST include **both sexes** powered independently (addressing NIA ITP male-biased hits and PEARL female-biased lean-mass gains).
- **Multi-Clock Consensus:** Epigenetic/transcriptomic age readouts must use ≥2 orthogonal clocks alongside functional/phenotypic endpoints (never a single clock alone).

---

## 1. Rapamycin (Sirolimus) — Positive Control & mTORC1 Benchmark

- **Role in Panel:** Essential cross-species benchmark for nutrient sensing, autophagy induction, and mTORC1 suppression. Use **commercial/API-grade sirolimus** (avoid unverified compounded formulations).
- **Target Cell Models:**
  - IMR-90 or WI-38 primary human fibroblasts (replicative and irradiation-induced senescence).
  - Primary human hepatocytes (PHH) for metabolic/autophagic safety profiling.
  - Aged mouse/human primary myoblasts (muscle-aging alignment with PEARL).
- **Key Assays & Readouts:**
  - **Pathway engagement:** Immunoblot for p-S6K1 (Thr389), p-4E-BP1 (Thr37/46), p-ULK1 (Ser757), and p-Akt (Ser473) to monitor mTORC1 vs. unintended mTORC2 feedback.
  - **Autophagy flux:** LC3-II/LC3-I ratio and p62/SQSTM1 clearance ± bafilomycin A1.
  - **Senomorphic / SASP suppression:** SA-β-gal staining + multiplex ELISA (IL-6, IL-8, CCL2, IL-11).
  - **Cytotoxicity / viability:** CellTiter-Glo & LDH release curves (24 h, 72 h, 7 d).
- **Controls:** Vehicle (DMSO ≤0.1%), commercial sirolimus dose-response (reference curve), Torin 1 (dual mTORC1/2 positive control for selectivity comparison).
- **In Vivo Design Note:** Late-life intermittent vs. continuous exposure design in aged mice (≥18–20 months, male + female cohorts); track fasting glucose/HbA1c (monitoring male glycemic signal observed in PEARL), body composition (DXA/EchoMRI), grip strength, and tissue p-S6 IHC.
- **Go / No-Go Decision Gate:**
  - **GO:** ≥60% p-S6K1 suppression with intact autophagy flux (bafilomycin-sensitive LC3-II rise) and >50% reduction in IL-6/IL-8 SASP without >15% viability loss in proliferating healthy controls.
  - **NO-GO / STOP:** Premature mTORC2 suppression (p-Akt Ser473 loss) causing metabolic/cytotoxic drift at benchmark concentrations.

---

## 2. Dasatinib + Quercetin (D+Q) — Senolytic Benchmark with p16 Stratification

- **Role in Panel:** Primary dual-agent senolytic benchmark designed to resolve divergent clinical signals (missed 2024 bone RCT primary endpoint vs. met 2026 fibrotic MASH RCT primary endpoint) via **baseline senescence burden stratification**.
- **Target Cell Models:**
  - **High- vs. low-senescence fibroblasts:** IMR-90 / WI-38 stratified across low (`p16^low`), moderate, and high (`p16^high`, irradiation/doxorubicin-induced) passage tiers.
  - **MASH / fibrosis model:** Primary human hepatic stellate cells (HSCs, TGF-β-activated myofibroblast transition) + PHH co-culture / 3D liver spheroids.
  - **Osteoarthritic / tissue validation (Tier 2):** Human OA chondrocyte pellets or *ex vivo* cartilage explants.
- **Key Assays & Readouts:**
  - **Senolytic Selectivity Index (SI):** `IC50 (proliferating healthy) / IC50 (senescent)` via CellTiter-Glo / IncuCyte live-dead imaging across intermittent "hit-and-run" pulses (e.g., 24–48 h pulse + 5 d washout).
  - **Senescence markers:** Baseline & post-washout SA-β-gal, RT-qPCR for `CDKN2A` (p16^INK4a) and `CDKN1A` (p21^CIP1), γH2AX foci, and Cleaved Caspase-3/7 apoptosis readout.
  - **Fibrosis & SASP:** α-SMA, COL1A1, TIMP-1 expression; multiplex SASP cytokines (IL-6, IL-8, MMP-3, CCL2).
  - **Off-target safety:** Primary human cardiomyocyte viability/hERG/CYP3A4 interaction screen (reflecting dasatinib clinical exclusion criteria).
- **Controls:** Vehicle, single-agent arms (**Dasatinib alone**, **Quercetin alone** for synergy/Bliss score), Navitoclax/ABT-263 (apoptosis positive control, flagging thrombocytopenia liability).
- **In Vivo Design Note:** Intermittent pulsed dosing in diet-induced (CDAA) MASH/fibrotic mice (baseline biopsy-confirmed fibrosis, male + female cohorts) and aged mice; pre-stratify by baseline blood/tissue p16 mRNA tertiles (matching Farr et al., 2024 exploratory finding).
- **Go / No-Go Decision Gate:**
  - **GO:** Selectivity Index (SI) ≥5× in `p16^high` senescent cells vs. healthy controls, ≥40% reduction in SA-β-gal/p16-positive area post-washout, and ≥25% reduction in α-SMA/COL1A1 in HSCs.
  - **NO-GO / STOP:** SI <2×, non-selective apoptosis in proliferating hepatocytes/cardiomyocytes, or zero efficacy enrichment in `p16^high` vs. `p16^low` strata.

---

## 3. Anti-IL-11 Neutralizing Antibody — Inflammaging & ERK–mTORC1 Biologic

- **Role in Panel:** Highest-upside novel target linking inflammaging directly to the ERK–AMPK–mTORC1 axis and cellular senescence (Widjaja et al., *Nature* 2024).
- **Target Cell Models:**
  - Serially passaged primary human fibroblasts (replicative senescence) treated with recombinant human IL-11 vs. anti-IL-11 / anti-IL-11Rα neutralizing antibody.
  - Primary human hepatocytes and hepatic stellate cells (fibro-inflammatory stress).
- **Key Assays & Readouts:**
  - **Core signaling axis:** Western blot / MSD multiplex ratios for p-ERK1/2, p-p90RSK, p-LKB1, p-AMPK, p-mTOR/p-p70S6K, and p-STAT3.
  - **Senescence & SASP suppression:** p16^INK4a, p21^CIP1, PCNA/Cyclin D1 restoration, SA-β-gal, and supernatant cytokines (IL-6, IL-8, IL-33, CCL2).
  - **Mitochondrial & telomere maintenance:** Oxygen consumption rate (Seahorse XF OCR), mtDNA/nDNA copy number, and terminal restriction fragment / qPCR telomere length in serial-passage cohorts.
  - **Species cross-reactivity & immunogenicity:** Confirm binding affinity (`KD` by SPR/BLI) for both human and mouse IL-11/IL-11Rα if bridging to murine cohorts.
- **Controls:** Isotype-matched IgG control, recombinant IL-11 challenge control, U0126 (MEK inhibitor) and Rapamycin (mTORC1 inhibitor) mechanistic comparators.
- **In Vivo Design Note:** Late-onset treatment in aged mice (≥18 months, **both sexes**) with species-matched surrogate mAb; endpoints include frailty index, grip strength, indirect calorimetry, liver/visceral-WAT/muscle histopathology (Picrosirius Red fibrosis), and circulating CRP/SASP markers. Include hematology/immune surveillance monitoring for infection risk (informed by CANTOS anti-IL-1β fatal-infection signal).
- **Go / No-Go Decision Gate:**
  - **GO:** Complete blockade of IL-11-induced p-ERK/p-mTORC1 phosphorylation, ≥30% reduction in p16/p21 and SASP cytokines during serial passage, and clean immune/cytotoxicity profile in primary leukocytes.
  - **NO-GO / STOP:** Lack of human-cell cross-reactivity, compensatory IL-6/gp130 signaling rebound, or unacceptable off-target immunosuppression flags.

---

## 4. Urolithin A — Mitophagy Inducer & Orthogonal Combination Matrix

- **Role in Panel:** Safe, GRAS-listed mitochondrial quality-control candidate complementing nutrient-sensing (mTOR) and NAD+ precursor pathways.
- **Target Cell Models:**
  - Primary human skeletal muscle myoblasts / differentiated myotubes (aged vs. young donors).
  - Primary human dermal fibroblasts or aged cardiomyocytes under mild oxidative stress.
- **Key Assays & Readouts:**
  - **Mitophagy flux:** mt-Keima or mito-QC ratiometric fluorescence reporter + phospho-PINK1 / Parkin activation and LC3-II mitochondrial enrichment.
  - **Bioenergetics:** Seahorse XF Mito Stress Test (basal OCR, maximal respiration, spare respiratory capacity, ATP-linked respiration).
  - **Mitochondrial content & inflammation:** mtDNA/nDNA ratio, respiratory-chain protein expression, intracellular ROS (MitoSOX), and secreted CRP/IL-6.
- **Combination Matrix Design (4×4 Checkerboard):**
  - Test **Urolithin A × Rapamycin** (mitophagy + macroautophagy/mTORC1 suppression) and **Urolithin A × β-NMN** (mitochondrial clearance/turnover + NAD+ fuel restoration).
  - Quantify drug interaction via **Bliss Independence** and **Loewe Additivity** scores across OCR spare capacity, mitophagy index, and cytotoxicity.
- **Controls:** Vehicle (DMSO), CCCP/oligomycin+antimycin A (mitophagy depolarization positive controls), single-agent arms across matched concentration ladders.
- **In Vivo Design Note:** Aged mice (≥18–20 months, male + female) assessing running endurance/rotarod, forelimb grip strength, plasma acylcarnitines/ceramides/CRP, and skeletal muscle proteomics (mitochondrial respiratory chain).
- **Go / No-Go Decision Gate:**
  - **GO:** ≥1.5× increase in mitophagy reporter index, statistically significant restoration of Seahorse maximal/spare OCR without membrane collapse, and Bliss synergy score >0 for at least one combination arm.
  - **NO-GO / STOP:** Purely cytostatic mitochondrial uncoupling, ATP depletion >20%, or antagonistic viability loss in combination matrices.

---

## 5. Exploratory Screening Note: Small-Molecule OSK Reprogramming Cocktails

- **Scope:** Strictly **Tier 1 exploratory cellular screening** (inspired by Yang et al., *Aging* 2023). Small-molecule chemical cocktails carry fundamentally higher identity-loss and oncogenic risks than repurposing benchmarks and **must not** advance to systemic *in vivo* studies without passing rigid safety gates.
- **Target Cell Models:** Aged/senescent primary human dermal fibroblasts (high-passage vs. young matched donor controls).
- **Key Safety & Efficacy Gates:**
  - **Transcriptomic & Epigenetic Multi-Clock:** Bulk RNA-seq transcriptomic age clock + ≥2 independent DNAm clocks confirming reproducible youthful shift (≥10–20% relative clock reduction across replicates).
  - **Strict Identity-Loss Gate:** Single-cell RNA-seq confirming retention of lineage-specific markers (e.g., `COL1A1`, `VIM`, `FAP` in fibroblasts) with **zero** sustained reactivation of pluripotency genes (`NANOG`, `TRA-1-60`, `LIN28A`) post-withdrawal.
  - **Teratogenicity / Oncogenicity Gate:** Soft-agar colony formation assay, karyotyping/genomic stability check, and p53-pathway integrity screening.
  - **Dose-Response & Pulsed Window:** Short exposure window (≤5–7 days) followed by 7-day washout to confirm durability vs. rebound toxicity.
- **Go / No-Go Decision Gate:**
  - **GO (to localized tissue-explant testing only):** Reproducible multi-clock rejuvenation + intact somatic identity + zero anchorage-independent growth or karyotypic abnormalities.
  - **NO-GO / STOP:** Any sustained pluripotency marker expression, dysregulated proliferation, or soft-agar colony formation at any active concentration.

---

## 6. Summary Decision Matrix (Stage-Gate Overview)

| Candidate | Priority Tier | Primary Assay Anchors | Key Failure Mode to Screen First |
| :--- | :--- | :--- | :--- |
| **Rapamycin (API)** | Benchmark | p-S6K1, LC3-II flux, SASP ELISA | mTORC2 feedback & male glycemic drift |
| **Dasatinib + Quercetin** | Tier 1 (Senolytic) | SI (`p16^high` vs. healthy), α-SMA HSC fibrosis | Low selectivity index / non-specific cytotoxicity |
| **Anti-IL-11 mAb** | Tier 1 (Biologic) | p-ERK/p-LKB1/p-mTORC1, p16/p21, Seahorse OCR | Lack of species cross-reactivity / immune suppression |
| **Urolithin A (± NMN / Rapa)** | Tier 1 (Mito/Combo) | mt-Keima, Seahorse OCR, Bliss synergy matrix | ATP depletion / redundant combo effect |
| **Small-Molecule OSK** | Exploratory | Multi-clock RNA-seq/DNAm, scRNA-seq identity | Dedifferentiation / pluripotency / oncogenic risk |
