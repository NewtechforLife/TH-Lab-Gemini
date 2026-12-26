# Track 10 — PC003: FIH Phase 1/2a Protocol, MRSD/MABEL, Biomarkers & PDB Resolution

- **Track / Study:** Track 10 (`track-10-preclinical-cmc-and-ind-readiness`) / `PC003`
- **Status:** `VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)`
- **Date:** 2026-12-26
- **Anchors (Unmodified):** `PC002` (`565ff10`, `VERIFIED`), `PC001` (`94efcb4`, `VERIFIED`), `Track 9 FINAL_SYNTHESIS.md` (`f7a1ea1`, `VERIFIED`), `AT011` (`bf8c6a8`), `AT010` (`8e38a2b`), `RULES_TEMPLATE.md` (`a4dc8c2`)
- **Scope:** Paper-stage clinical protocol design only; zero external lab/CRO outreach. `Paper-Stage [H] Anti-Hype Cap` (`Axis 1 ≤54`, `T3`) strictly retained.

## Executive Summary

1. **`AT010-S2 [H]` (`54 T3 / 75`, Systemic Pulsed `h-cGAS` Inhibitor):** Sets FIH starting dose via **FDA MRSD (2005)** (`SF ≥10×`) cross-checked with a **MABEL** cap from `PC002` `2′,3′-cGAMP`/`IFN-β`/`CXCL10` PD bridge. Defines SAD/MAD + **`3–5 d ON / 9–11 d OFF`** pulsed cohorts with sentinel dosing and HSV/CMV/cytopenia/IFN-rebound stopping rules, benchmarked against **`MF-300` (`NCT07921420`, `74 T2 / 77`)**.
2. **`AT010-O1 [H]` (`52 T3 / 72`, Switchless `hFOXO3` LNP-modRNA):** Designs an intravitreal, **unilateral worse-eye-first**, sentinel-staggered OAG FIH trial pairing IOI/IOP monitoring with **BCVA, OCT RNFL/GCC, VF, and pERG**, benchmarked against **`ER-100` (`NCT07290244`, `66 T2 / 78`)**. Proposes a non-integrating mRNA **LTFU** posture under **FDA LTFU (2020)**.
3. **Structural Queue (`PDB: 6MJU`, `6MJW`):** Verifies the **2 Chain A mutations** (UniProt `Q8N884`) as **`K427E/K428E`** via RCSB PDB and depositor primary paper (`Lama et al., Nat Commun 2019`, `PMID: 31113940`, `PMC6529454`).

## Part 1 — `AT010-S2 [H]` FIH Phase 1/2a Protocol (Pulsed `h-cGAS` Inhibitor)

### 1.1 Baseline Anchors (`PC002` / `PC001` / Track 9)
- **Score / Cap:** `54 T3 / 75` (`Axis 1 ≤54`, paper-stage `[H]`). **Props:** `MW 280–480 Da`, `cLogP 1.5–4.0`, `TPSA 75–120 Å²`.
- **Regimen:** `3–5 d ON / 9–11 d OFF` (NHP bridge: D1–4 ON / D5–14 OFF × 2; target `C_trough ≥ IC90_hPBMC [H]`).
- **Pre-FIH Gates (`PC002`):** G1 `cyno/h-cGAS IC₅₀ ≤3×` (45 bp dsDNA); G2 `≥70% 2′,3′-cGAMP` inhibition at `C_trough [H]`; G3 `poly(I:C) <20%` IFN-β/CXCL10 suppression; G4 OFF-phase `ISG15/MX1/IFN-β <2×` BL; G5 no Grade ≥2 HSV/CMV reactivation, IL-6/CRP `<2× ULN`.

### 1.2 Starting Dose: FDA MRSD (2005) + MABEL
Per **FDA MRSD (2005)**, **ICH M3(R2)**, and **EMA FIH Rev. 1 (2017)**, start at $\min(\text{MRSD}_{\text{tox}},\text{Dose}_{\text{MABEL}})$ (no MTD target in healthy volunteers):
- **HED Formula:** $\text{HED (mg/kg)} = \text{NOAEL}_{\text{animal}} \times (K_{m,\text{animal}} / K_{m,\text{human}})$, with FDA standard $K_m$: human `37`, dog `20`, cyno `12`, rat `6`, mouse `3` (`60 kg` adult).
- **Illustrative `[H]`/`[Est]` Input** (placeholder until GLP 28-day tox): assumed cyno NOAEL `30 mg/kg/day` → `HED = 30 × (12/37) = 9.73 mg/kg` (`584 mg`). Default **`SF = 10×`** → `MRSD = 0.97 mg/kg` (`~58 mg/day [Est]`). Given mouse/human pocket divergence (`Y248`, `S434`, `N482`; `PMID: 31113940`), apply **`SF = 20–30×`** → **`0.32–0.49 mg/kg` (`~19–29 mg/day [Est]`)**.
- **MABEL Ceiling:** Anchor Cohort 1 exposure to **`≤20–30%` *ex vivo* `2′,3′-cGAMP` inhibition** (`IC₂₀–IC₃₀`, hPBMCs, 45 bp dsDNA) `[H]`.

### 1.3 SAD/MAD + Pulsed Cohort Design

| Part | Population & Regimen | Cohorts `[Est]` | Sentinel / Stagger | Escalation Gate |
| :--- | :--- | :--- | :--- | :--- |
| **A: SAD** | Healthy 18–55 y + ≥65 y bridge; single oral | 5–6 × `n=8` (6:2) | **2 sentinels** (1:1), 48 h blinded | D7 SRC review: safety, PK, `%cGAMP`; AUC cap vs. NOAEL |
| **B: MAD** | Healthy ≥65 y / mild inflammaging; **`4 d ON / 10 d OFF` × 2** | 3–4 × `n=8–10` | **2 sentinels**, Cycle 1 ON + 48 h OFF | G4 (no IFN rebound `<2×` BL) & G5 (zero HSV/CMV) |
| **C: Ph 2a** | Inflammaging/SDOC sarcopenia overlap; **`4 d ON / 10 d OFF` × 6** (12 wks) | 2 doses + PBO, `n=25–30`/arm | DMC quarterly; HSV/CMV serostatus strat. | `≥70%` trough `cGAMP` inhib. + intact `poly(I:C)` recall |

### 1.4 Stopping Rules & Endpoints vs. `MF-300` (`NCT07921420`)
- **Stopping Rules** (cGAS-STING restricts HSV-1/HCMV; `DOI: 10.3389/fimmu.2025.1658579`, `DOI: 10.1128/jvi.01756-25`, `PMC12567438`): Any **Grade ≥2 HSV-1/2, VZV, or CMV reactivation** (cohort halt if `≥2/6` active PCR+); Grade ≥3 infection; ANC `<1.0×10⁹/L`, platelets `<75×10⁹/L`, `ALT/AST >5× ULN` (Hy's Law); or OFF-phase **`ISG15/MX1`/`IFN-β ≥3×` BL** (`IL-6/CRP ≥3× ULN`).
- **Endpoints:** *Primary:* TEAEs, SAEs, DLTs, HSV/CMV PCR, ECG/labs. *Secondary:* PK (`Cmax`, `AUC`, `t₁/₂`), *ex vivo* **`%2′,3′-cGAMP` inhibition**, **`CXCL10`**, **`IFN-β`**, **`ISG15/MX1` mRNA**. *Exploratory (Ph 2a):* `5xCST`, `SPPB`, grip, 4 m gait, `PROMIS-PF-8d`, DHT.

| Dimension | `AT010-S2 [H]` (`54 T3 / 75`) | `MF-300` (`NCT07921420`, `74 T2 / 77`) | Gap Note |
| :--- | :--- | :--- | :--- |
| **Stage / Dose** | Pre-IND `[H]`; oral pulsed `3–5 d ON / 9–11 d OFF` | **Ph 2b** (`N=225`, start `2027-01-01`); `75/200 mg` QD × 24 wks | Major maturity gap; pulsed safety unproven |
| **Endpoints** | Safety/DLT; PD `%cGAMP`; exploratory `5xCST`/`SPPB` | Prim: **`5xCST`**; Sec: `SPPB`, grip, gait, `PROMIS-PF-8d`, `SarQoL`, `ASMI`/CT, falls, DHT | Add CT/DXA & DHT only post-Ph 1 PD gate |

## Part 2 — `AT010-O1 [H]` FIH Phase 1/2a Ocular Protocol (`hFOXO3` LNP-modRNA)

### 2.1 Anchors, Indication Ethics & CMC Gates
- **Baseline:** `52 T3 / 72`, `NM_001455.4`, `2,022 nt` (switchless IVT mRNA-LNP targeting RGCs). Aligned with **FDA Retinal Disorders GT (2020)**, **FDA Early-Phase CGT (2015)**, **FDA LTFU (2020)**, and **MFDS Casebook (2025)**.
- **CMC Release (FDA 2020):** Endotoxin **USP `<771>`** (`≤2.0 EU/dose/eye` or `≤0.5 EU/mL`); particulates **USP `<789>`**; sterile final-configuration assay in `50–100 µL [Est]`.
- **Indication Rationale:** Healthy volunteers are ethically excluded for invasive IVT gene therapy (FDA 2015). **Primary FIH: moderate-to-advanced OAG** (IOP `<30 mmHg`, VF `MD −6 to −20 dB`) allows **worse-eye-first** unilateral dosing matching `ER-100`. **Secondary:** NAION (subacute/chronic rescue). **Deferred:** Geographic atrophy (only if `PC002` explants show strong RPE tropism; `PMID: 38980261`).

### 2.2 Unilateral Worse-Eye-First Design & Stopping Rules
- **Route:** Single unilateral **IVT** in worse-seeing eye; fellow eye is **not** dosed and **not** a formal control (FDA Retinal GT 2020 systemic/immune crossover caution).
- **Cohorts (`N=12–18 [Est]`, `3+3`/BOIN):** `3 µg` → `10 µg` → `30 µg` LNP-modRNA/eye (`50 µL [Est]`, `n=3–6`/cohort; `[H]`). Optional Ph 2a repeat dosing (`q4w–q8w × 2–3 [Est]`) only post-D56 safety.
- **Sentinel Stagger:** **First 1 patient/cohort** observed **14 days** (SUN slit-lamp, IOP, BCVA, fundus) before remaining patients (**≥7-day stagger**).
- **IOP / IOI Rules:** Post-IVT IOP at 30–60 min (intervention `>35 mmHg`). Rescue topical/periocular steroid for SUN `≥1+`. Cohort pause if `≥2` subjects have Grade `≥2` IOI, sustained IOP `≥10 mmHg` (>14 d), endophthalmitis, or BCVA loss `≥15 ETDRS letters`.

### 2.3 Endpoints vs. `ER-100` (`NCT07290244`) & LTFU Posture
- **Endpoints:** *Primary (D1–D112):* Ocular/systemic TEAEs, SUN IOI, IOP, shedding (tears/saliva/urine/blood), anti-LNP/PEG/FOXO3 Abs. *Secondary:* **BCVA** (ETDRS), **OCT RNFL & GCC/GCIPL**, **24-2 VF MD**, **`pERG` P50/N95 & ssPERG** (validated RGC viability readout; `PMID: 35566602`, `PMC11031459`).

| Dimension | `AT010-O1 [H]` (`52 T3 / 72`) | `ER-100` (`NCT07290244`, `66 T2 / 78`) | Gap Note |
| :--- | :--- | :--- | :--- |
| **Modality / Stage** | Switchless **LNP-modRNA** (non-viral, transient); Pre-IND `[H]` | Inducible **AAV** + oral doxycycline; **Ph 1 ongoing** | Major maturity gap; LNP avoids capsid immunity |
| **Population / Readouts** | OAG (prim.), NAION (sec.); **BCVA, OCT, VF, pERG** | OAG/NAION; labs, shedding, IOP, VF, ERG (D56/D112) | Parity on endpoints; no human LNP-RGC proof yet |

- **LTFU Posture (FDA LTFU 2020):** Unlike integrating vectors (up to **15 yrs**) or persistent episomal AAV (**~5 yrs**), non-integrating cytoplasmic modRNA clears rapidly over days–weeks (`PMID: 38980261`). Thus **15-yr genomic LTFU is not biologically warranted**: propose **12-mo active follow-up** (ophthalmic exams at M6/M12) + optional **2–3 yr passive registry** if repeat-dosed or biodistribution persists `>28 d`. Confirm **MFDS** classification during pre-IND (`첨단바이오의약품 장기추적조사`: up to 15-yr patient follow-up for gene therapy if designated; 30-yr system record retention).

## Part 3 — Structural Queue Resolution & Execution Budget (`[Est]`)

### 3.1 RCSB PDB Header Pre-Check Gate (`RULES_TEMPLATE.md` `a4dc8c2`)

| PDB ID | Construct | Res. (`Å`) | R-work / R-free | Ligand (CCD) | Verified Chain A Mutations (`Q8N884`) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`6MJU`** | *H. sapiens* cGAS CD (`372` dep. / `331` mod.) | `2.45 Å` | `0.222 / 0.256` | `G108` (`JUM`), `ZN` | **`2` mut.: `K427E/K428E`** (surface) | RCSB `6MJU` + `PMID: 31113940` |
| **`6MJW`** | *H. sapiens* cGAS CD (`372` dep. / `328` mod.) | `2.40 Å` | `0.213 / 0.257` | `G150` (`JUJ`), `ZN` | **`2` mut.: `K427E/K428E`** (companion) | RCSB `6MJW` + `PMID: 31113940` |

*Docking note:* `K427E/K428E` lie outside the `Arg376–Tyr436–Phe488–Tyr248` pocket; revert to WT (`K427/K428`) before prospective docking/MD. Cross-verified verbatim in `PMC6529454`.

### 3.2 Anti-Hype Cap Lock & Phase 1/2a Budget/Timeline (`[Est]`)
- **Locked Scores (verbatim, `Axis 1 ≤54`, `T3` cap):** `AT010-S2 [H]` = **`54 T3 / 75`** | `AT010-O1 [H]` = **`52 T3 / 72`** | `MF-300` = `74 T2 / 77` | `ER-100` = `66 T2 / 78`.

| Workstream | Scope / Regulatory Path | Duration `[Est]` | Cost (USD) `[Est]` | Key Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-IND / GLP Bridge** | `PC002` residual (`$480K–$820K`) + GLP tox/CMC | `9–15 mos` (ovlp.) | `$2.5M–$4.8M [Est]` | G1–G5; GMP RFQ |
| **`AT010-S2 [H]` Ph 1** | SAD + pulsed MAD (`n≈68–84`), sentinel/HSV/CMV | `12–16 mos` | `$3.2M–$5.5M [Est]` | FDA 30-d IND |
| **`AT010-S2 [H]` Ph 2a** | `n≈75–90`, `4 d ON / 10 d OFF` × 6 (12 wks) | `14–18 mos` | `$4.5M–$8.0M [Est]` | Part B G4/G5 |
| **`AT010-O1 [H]` Ph 1/2a** | IVT OAG (`n≈12–18`), 14 d sentinel, 12 mo F/U | `18–24 mos` | `$3.8M–$6.5M [Est]` | USP `<771>`/`<789>` |
| **MFDS Parallel IND** | Dual filing (`nedrug.mfds.go.kr`) + LTFU consult | `+2–4 mos` delta | `$0.25M–$0.50M [Est]` | Korean RA pkg |
| **Total (Ph 1/2a)** | Both assets combined (excl. Ph 2b/3) | **`36–48 mos [Est]`** | **`$14.3M–$25.3M [Est]`** | G1–G5 gates |

## Queue for `PC004+` / `FINAL_SYNTHESIS`
1. Confirm `US10166298B2` PTA/PTE (`ant. exp. 2036-10-28`) and `US20240300972A1` status via IP counsel (`PC002` carry-over).
2. Finalize GMP mRNA-LNP CMC RFQ (`USP <771>/<789>`), GLP 28-d pulsed NHP tox/IACUC, and replace illustrative `[H]` NOAEL/MRSD inputs.
3. Draft FDA Pre-IND (CDER/CBER OTP) & MFDS (`nedrug.mfds.go.kr`) packages incl. non-integrating mRNA LTFU rationale.

## Verified Primary Sources
- **PDB `6MJU` / `6MJW`:** [6MJU (G108)](https://www.rcsb.org/structure/6MJU) | [6MJW (G150)](https://www.rcsb.org/structure/6MJW) (`DOI: 10.2210/pdb6MJU/pdb`, `10.2210/pdb6MJW/pdb`)
- **Lama et al. (2019):** [*Nat Commun* 10:2261](https://pmc.ncbi.nlm.nih.gov/articles/PMC6529454/) (`PMID: 31113940`, `PMC6529454`, `DOI: 10.1038/s41467-019-08620-4`)
- **FDA Guidances:** [MRSD 2005 (PDF)](https://www.fda.gov/media/72309/download) | [LTFU 2020](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/long-term-follow-after-administration-human-gene-therapy-products) | [Retinal Disorders GT 2020](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/human-gene-therapy-retinal-disorders) ([PDF](https://www.fda.gov/media/124641/download)) | [Early-Phase CGT 2015](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/considerations-design-early-phase-clinical-trials-cellular-and-gene-therapy-products)
- **EMA / ICH / MFDS:** [EMA FIH Rev. 1 (2017)](https://www.ema.europa.eu/en/documents/scientific-guideline/guideline-strategies-identify-and-mitigate-risks-first-human-and-early-clinical-trials-investigational-medicinal-products-revision-1_en.pdf) | [ICH M3(R2)](https://www.ema.europa.eu/en/scientific-guidelines/ich-m3-r2-non-clinical-safety-studies-conduct-human-clinical-trials-pharmaceuticals) | [MFDS Casebook (2025)](https://data.mfds.go.kr/withuhub/boardDownload.es?mid=a10402020000&bid=0001&list_no=515&seq=1) | [MFDS LTFU Reg. (Art. 9)](https://www.law.go.kr/LSW//admRulLsInfoP.do?admRulId=73763&efYd=0)
- **Trials:** [`NCT07921420` (`MF-300`)](https://clinicaltrials.gov/study/NCT07921420) | [`NCT07290244` (`ER-100`)](https://clinicaltrials.gov/study/NCT07290244)
- **Immunity / Ocular:** [Viral latency & cGAS (*J Virol*, 2026)](https://journals.asm.org/doi/10.1128/jvi.01756-25) (`10.1128/jvi.01756-25`) | [HSV keratitis (*Front Immunol*, 2025)](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2025.1658579/full) (`10.3389/fimmu.2025.1658579`) | [HCMV (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12567438/) | [Ocular LNP-mRNA (*TVST*, 2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11235142/) (`PMID: 38980261`) | [PERG OAG (2022)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9101256/) (`PMID: 35566602`) | [Erlangen PERG (2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11031459/)

**Ledger & Boundary Check Line:** `PC002=565ff10`, `PC001=94efcb4`, `Track9_FINAL_SYNTHESIS=f7a1ea1`, `AT011=bf8c6a8`, `AT010=8e38a2b`, `RULES_TEMPLATE.md=a4dc8c2`, `PC003=5def959` | `PC003` Status: `VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)` | Pending/`[H]`/`[Est]`: illustrative GLP cyno NOAEL/MRSD & FIH doses `[H]`/`[Est]`, cohort sizes/budgets/timelines `[Est]`, `US10166298B2` PTA/PTE & `US20240300972A1` status (IP counsel), `NCT07921420` (planned start `2027-01-01`). No Track 1–9, `PC001`, `PC002`, `README.md`, `llms.txt`, `RULES_TEMPLATE.md`, `CITATION.cff`, or NotebookLM modified.
