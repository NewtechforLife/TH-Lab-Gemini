# Project 007: Partial Epigenetic Reprogramming — ER-100, Next-Gen OSK Platforms & Small-Molecule Cocktails

- **Date:** December 2026
- **Branch:** `main`
- **Methodology Version:** `v1.4` → `v1.5` (applies active rules `L-001`–`L-023`; introduces `L-024`–`L-026`)
- **NotebookLM Storage:** None (GitHub-only per repository directive)
- **External Lab Outreach:** None (`L-010` — gated until candidate evaluation matures)

## Executive Summary

Project 007 evaluates **partial epigenetic reprogramming** (transient expression of OSK: OCT4, SOX2, KLF4, omitting oncogenic c-MYC) across three modalities: localized viral gene therapy (**ER-100**, Life Biosciences intravitreal AAV2-OSK), systemic/transient next-generation reprogramming (**Rejuvenate Bio systemic AAV-OSK** and **Turn Bio ERA™ mRNA / TRN-001**), and **Small-Molecule OSK Cocktails** (Yang et al., 2023).

**Key Finding:** **ER-100** achieved a historic milestone in 2026 as the first partial epigenetic reprogramming therapy cleared by the FDA (IND cleared January 28, 2026) and to report first-in-human safety data (`NCT07290244`, October 8, 2026). Through Day 56 in `n=3` open-angle glaucoma (OAG) patients at Dose Level 1 (`2 × 10^11 vg`), zero DLTs or SAEs occurred and 2/3 showed preliminary visual field gains (`≥28%` of tested points improving by `>4 dB`). However, under our falsification-first rubric, **ER-100 scores 60/100**—trailing **Rapamycin (79)**, **Acarbose (70)**, **Canagliflozin (69)**, **D+Q (69)**, **Urolithin A (67)**, **Anti-IL-11 (66)**, and **Klotho (65)**—due to single-sponsor unblinded `n=3` interim data (`L-006`, `L-025`), localized ocular scope (`L-015`), 56-day oral doxycycline + prednisolone taper burden (`L-026`), and unproven long-term human oncogenicity/durability (`L-008`, `L-023`). **Systemic AAV-OSK** scores **47/100** (remaining-lifespan denominator inflation `L-024`), **Turn Bio ERA™ mRNA (TRN-001)** scores **39/100** (stalled/pending clinical readout `L-017`/`L-020`), and **Small-Molecule OSK Cocktails** remain at **32/100** (still cellular-only with zero mammalian lifespan replication).

---

## Candidate-by-Candidate Evaluation (Falsification-First)

### 1. ER-100 (Life Biosciences — Intravitreal AAV2-OSK, Tet-On Doxycycline) — **60/100**
- **Regulatory Disease Anchor (`L-001`):** Targets **Open-Angle Glaucoma (OAG)** and **Non-Arteritic Anterior Ischemic Optic Neuropathy (NAION)**—clear, approvable ophthalmic indications rather than unapprovable "aging." FDA cleared the IND on **January 28, 2026**.
- **Human Clinical Evidence (`NCT07290244`, last update May 19, 2026; interim readout October 8, 2026 at Eyecelerator):**
  - Sentinel cohort: `n=3` adults with OAG, single intravitreal injection at Dose Level 1 (`2 × 10^11 vg`).
  - Switch & Immune Regimen (`L-026`): Activated by **daily systemic oral doxycycline for 8 weeks (56 days)** plus a **prednisolone taper** to suppress AAV2-associated ocular inflammation. Up to **5-year long-term follow-up** planned for safety and vision outcomes.
  - **Safety:** Well-tolerated through Day 56. Zero dose-limiting toxicities (DLTs), zero adverse events of special interest, zero SAEs. Reported AEs were attributed to the intravitreal procedure, steroid taper, or pre-existing conditions. DSMB approved escalation to **Dose Level 2 (`6 × 10^11 vg`)**.
  - **Preliminary Observations (`L-025`):** 2 of 3 participants showed visual field improvements at Day 56 (`≥28%` of tested points improving by `>4 dB`). Strictly classified as *preliminary safety-phase feasibility observations* in an open-label `n=3` cohort—**not** powered efficacy proof.
- **Preclinical Foundation:** Supported by Lu et al. (*Nature*, 2020), showing intravitreal AAV-OSK reversed epigenetic aging markers in retinal ganglion cells and restored vision in aged mice with no adverse effects over 18 months.
- **Key Risks & Deductions:**
  - **Compartmentalization (`L-015`):** Intravitreal delivery keeps vector exposure largely localized to the eye, which de-risks systemic teratogenicity but limits whole-body gerotherapeutic breadth (`12/20`).
  - **Co-Medication & Switch Burden (`L-026`):** Requires 56 days of systemic oral doxycycline and a prednisolone taper. Leaky Tet-On expression after doxycycline withdrawal remains a key long-term monitoring issue across the 5-year follow-up.
  - **Single-Sponsor & Small-n Bias (`L-006`, `L-025`):** Unblinded sponsor-reported interim data in `n=3` patients; independent replication is absent (`4/10` Independence).
  - **Human Oncogenicity Gate (`L-008`, `L-023`):** 56 days is far too short to rule out delayed clonal expansion, dedifferentiation, or ocular/retinal dysplasia.

### 2. Systemic AAV-OSK (Rejuvenate Bio / Macip et al., 2024) — **47/100**
- **Preclinical Lifespan Data & Denominator Trap (`L-024`):** Macip CC, Hasan R, Lu YR, Davidsohn N, et al. (*Cellular Reprogramming*, Feb 2024, 26(1):24–32, `doi:10.1089/cell.2023.0072`) reported a **+109% increase in median *remaining* lifespan** when AAV-OSK was initiated in very old **124-week-old** mice.
  - *Critical Audit (`L-024`):* Reporting *remaining* median lifespan from a late-life baseline mathematically inflates headline percentages compared to total-lifespan metrics used by the NIA Interventions Testing Program (ITP). The cohort was small, single-sponsor (`L-006`), and has **not** been replicated in genetically heterogeneous UM-HET3 ITP mice.
- **Safety & Cancer-Evolution Gap (`L-008`, `L-023`):** Systemic viral delivery of reprogramming factors across dividing peripheral tissues carries substantially higher long-term oncogenicity, dedifferentiation, and immunogenicity risk than localized post-mitotic retinal ganglion cell delivery.
- **Human Translation:** Zero human clinical trials active or cleared as of late 2026 (`2/15` Human).

### 3. Transient mRNA OSK (Turn Bio — ERA™ Platform / TRN-001) — **39/100**
- **Modality Advantage (`L-015`):** Non-integrating, transient mRNA delivery avoids permanent AAV genomic persistence, caps vector immunogenicity, and offers tighter temporal pulse control over reprogramming factor exposure (`11/20` Safety).
- **Pipeline & Clinical Status (`L-017`, `L-020`):** Despite licensing partnerships (e.g., 2024 Korean dermatology/aesthetics partnership noted in brokerage reporting), **no active peer-reviewed human Phase 1/2 readout or active ClinicalTrials.gov efficacy readout** has posted as of late 2026. Prior dermatology/cartilage IND timelines experienced delays, and community/industry reports noted stalled M&A discussions. Discounted accordingly under `L-017` (pending/delayed trial) and `L-020` (pipeline viability).
- **Independence (`L-006`):** Relies primarily on company disclosures without independent academic mammalian lifespan replication (`3/10`).

### 4. Small-Molecule OSK Cocktails (Yang et al., 2023) — **32/100** (Unchanged vs. P001)
- **Foundational Paper:** Yang JH, Petty CA, Dixon-McDougall T, ..., Sinclair DA (*Aging (Albany NY)*, July 2023, 15(13):5966–5989, `doi:10.18632/aging.204896`) identified 6 chemical cocktails restoring youthful transcriptomic age markers in `<1 week` *in vitro* without erasing cell identity.
- **2026 Deep Re-Evaluation:** All chemical partial reprogramming evidence—including topical skin applications reviewed in `PMC13366444`—remains **strictly cellular/preclinical**. There are zero human trials, zero mammalian lifespan studies, and no independent replication of durable, safe systemic rejuvenation.
- **Major Disqualifiers (`L-003`, `L-008`, `L-021`, `L-022`):**
  - Heavy reliance on single transcriptomic/epigenetic clock shifts rather than multi-clock consensus + functional resilience (`L-003`, `L-022`).
  - Systemic administration of small-molecule chromatin/pathway modulators carries acute risks of somatic identity loss, inverted-U/non-monotonic toxicity (`L-021`), and teratogenicity/oncogenicity (`L-008`).

---

## Modality Comparison Matrix

| Candidate | Delivery / Modality | Clinical Status (Late 2026) | Disease Anchor (`L-001`) | Key Risk / Falsification Note | Score (0–100) |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **ER-100** (Life Bio) | Intravitreal AAV2-OSK + oral doxycycline (56d) | Phase 1 ongoing (`NCT07290244`); `n=3` Day-56 interim clean | OAG / NAION | Unblinded `n=3` (`L-025`); switch/steroid burden (`L-026`); localized eye only | **60** |
| **Systemic AAV-OSK** (Rejuvenate Bio) | Systemic viral AAV-OSK | Preclinical only | None cleared | `+109%` *remaining* lifespan denominator inflation (`L-024`); systemic cancer risk (`L-023`) | **47** |
| **Transient mRNA OSK** (Turn Bio ERA / TRN-001) | Non-integrating mRNA | Preclinical / delayed IND | Dermatology / aesthetics (planned) | Pending/delayed clinical timeline (`L-017`/`L-020`); no public Phase 1 readout | **39** |
| **Small-Molecule OSK** (Yang et al., 2023) | Chemical cocktails | *In vitro* / preclinical only | None | High identity-loss/oncogenicity risk (`L-008`); zero mammalian lifespan replication | **32** |

---

## Head-to-Head vs. Top Leaderboard Benchmarks (`v1.5`)

| Candidate | Total Score | Cross-Species (20) | Human (15) | Safety (20) | Breadth (20) | Regulatory (15) | Independence (10) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Rapamycin (sirolimus)** | **79** | 19 | 12 | 12 | 14 | 13 | 9 |
| **Acarbose** *(esp. + Rapa)* | **70** | 16 | 9 | 13 | 11 | 13 | 8 |
| **Dasatinib + Quercetin (D+Q)** | **69** | 14 | 13 | 11 | 12 | 12 | 7 |
| **Anti-IL-11 mAb** | **66** | 17 | 6 | 12 | 14 | 10 | 7 |
| **Klotho (α-Klotho protein / AAV)** | **65** | 16 | 6 | 13 | 14 | 9 | 7 |
| **ER-100 (AAV2-OSK)** | **60** | 14 | 10 | 10 | 12 | 10 | 4 |
| **Systemic AAV-OSK** | **47** | 13 | 2 | 7 | 14 | 6 | 5 |
| **Transient mRNA OSK (TRN-001)** | **39** | 7 | 2 | 11 | 11 | 5 | 3 |
| **Small-Molecule OSK Cocktails** | **32** | 4 | 2 | 4 | 13 | 4 | 5 |

---

## Durability, Identity-Loss & Wet-Lab Screening Gates

When future external wet-lab validation is authorized (`L-010`), any partial reprogramming candidate must clear four hard gates before advancing beyond *in vitro* screening:
1. **Cell-Identity Preservation (`L-008`):** Single-cell RNA-seq verifying lineage markers remain stable with zero ectopic pluripotency (`NANOG`/teratoma-associated transcriptional signatures) during and after pulse withdrawal.
2. **Switch-Leakage & Co-Medication Audit (`L-026`):** For inducible AAV constructs, quantify basal OSK expression in the absence of doxycycline (`OFF` state) and separate vehicle/steroid/antibiotic effects from true OSK effects.
3. **Multi-Clock & Functional Resilience Consensus (`L-003`, `L-022`):** Require concordant improvement across **≥2 orthogonal epigenetic/transcriptomic clocks** paired with direct functional recovery (e.g., neuronal/retinal firing or stress recovery), persisting **≥30 days post-withdrawal**.
4. **Dose-Ladder & Inverted-U Check (`L-021`):** Multi-dose titration covering sub-therapeutic, optimal transient, and prolonged/high-dose failure zones to detect sharp toxicity cliffs.

---

## New Lessons Distilled (Appended to `LESSONS_LEARNED.md` `v1.5`)
- **`L-024` — Remaining vs. Total Lifespan Denominator Trap:** Normalize and distinguish *remaining* median lifespan in very old cohorts (e.g., Macip et al., 2024: `+109%` from 124 weeks) from *total* lifespan NIA ITP benchmarks.
- **`L-025` — Unblinded `n=3` Phase 1 Signal vs. Efficacy:** Treat small, open-label Phase 1 safety-phase functional improvements (e.g., ER-100 Day-56 visual field gains in 2/3 patients) strictly as preliminary feasibility signals, never efficacy proof.
- **`L-026` — Inducible-Switch & Co-Medication Burden:** Evaluate gene-therapy safety and feasibility inclusive of required switch-activator drugs (e.g., 56-day oral doxycycline) and immunosuppression regimens (e.g., prednisolone taper), not just the vector payload alone.
