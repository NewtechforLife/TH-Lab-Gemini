# Track 9 — AT007: FTO Patent Landscape & CRO-Ready Stage 0/1 Wet-Lab Specs

- **Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)
- **Path:** `track-9-age-reversal-drug-development/AT007-fto-patents-and-cro-wetlab-specs/report.md`
- **Date:** 2026-12-23 | **Governance:** `L-006`, `L-022`, `L-033`
- **Boundary/Hash Check Line:** `RULES_TEMPLATE.md=c0ba358` | `Track 3=3d98b34` | `AT001=d532447` | `AT002=284735a` | `AT003=baca73b` | `AT004=8b7b242` | `AT005=f5815f2` | `AT006=099133f` | `AT007=517b74b`

> **Non-Legal-Advice Disclaimer:** Part 1 is a **factual landscape of public patent filings and disclosures** for R&D prioritization only. It is **not** legal advice or a formal Freedom-to-Operate (FTO) opinion. Commercial or clinical use requires formal claim review by licensed patent counsel.

---

## Part 1 — Verified Patent & FTO Landscape

### 1.1 Ocular / CNS OSK Partial Reprogramming (Harvard / Life Biosciences)

| Filing | Assignee / Inventors | Dates & Status | Scope & `TH-REV-01 v4` Impact |
|---|---|---|---|
| [WO2020069373A1](https://patents.google.com/patent/WO2020069373A1/en) | Harvard Univ. / D. Sinclair, Y. Lu | Prio 2018-09-28; Filed 2019-09-27 (PCT/US2019/053545); Pub 2020-04-02. Family pending (US18/583,147, US18/583,191, JP2024198706A). | Engineered nucleic acids / viral vectors (AAV, etc.) encoding `OCT4`, `KLF4`, `SOX2` (`OSK`) for ocular/CNS regeneration & age reversal. |
| [WO2020069339A1](https://patents.google.com/patent/WO2020069339A1/en) | Harvard Univ. / D. Sinclair, Y. Lu, N. J. Davidsohn | Prio 2018-09-28; Pub 2020-04-02. | Mutant `rtTA` / dox-inducible switch used in Life Biosciences' `ER-100` (`AAV2-OSK` + dox). |

- **Licensing & Design-Around:** Harvard licensed OSK IP via Iduna Therapeutics / Life Biosciences (`ER-100`, Phase 1 `NCT07290244`; [Lu et al., Nature 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7752134/)). Exclusivity and royalty terms are undisclosed. `TH-REV-01 v4` bypasses `WO2020069339A1` (replacing rtTA with `miniXon2`) and uses dual-AAV (`C1a`/`C1b`), **but broad ocular/CNS AAV-OSK claims (`WO2020069373A1`) remain a High-Risk blocking layer**.

### 1.2 `Xon` / `miniXon` / `miniXon2` RNA Splicing Switches (CHOP)

| Filing | Assignee / Inventors | Dates & Status | Scope & `TH-REV-01 v4` Impact |
|---|---|---|---|
| [US20230340498A1](https://patents.google.com/patent/US20230340498A1/en) | CHOP / B. L. Davidson, A. Mas Monteys, A. A. Hundley, P. T. Ranum | Prio 2020-02-12; PCT/US2021/017950; Pub 2023-10-26. **Pending** (US, EP, CN, AU, JP, KR, CA). | Chimeric minigenes (`Xon`) regulated by splicing modulator drugs (e.g., `LMI070`/branaplam) for inducible AAV expression. |
| [WO2023225160A1](https://patents.google.com/patent/WO2023225160A1/en) | CHOP | Prio 2022-05-18; Pub 2023-11-23. | Explicitly covers **`Xon`, `miniXon`, `miniXS3B`, `miniXS3B2`** responsive to `LMI070`. |

- **Options:** (a) License `miniXon2` field-of-use from CHOP, or (b) screen a de novo synthetic pseudo-exon switch responsive to a non-branaplam ligand (higher cost/time).

### 1.3 `α-Klotho` / `KL1` Protein & Fc-Fusion Therapeutics

| Filing | Assignee / Inventors | Dates & Status | Scope & `TH-REV-02 v4` Impact |
|---|---|---|---|
| [US10864256B2](https://patents.google.com/patent/US10864256B2/en) | Univ. of California / D. Dubal | Prio 2015-02-06; **Granted 2020-12-15**; exp. **2036-02-05** (US, EP, AU, JP active; US19/028,837 pending). | Systemic/peripheral Klotho polypeptides or fragments (**incl. `KL1`**) for cognitive enhancement / neurodegenerative aging. |
| [WO2017085317A1](https://patents.google.com/patent/WO2017085317A1/en) | UAB & ICREA / M. Chillón Rodríguez et al. | Filed 2016-11-21; Pub 2017-05-26 (CN, CA active/pending). | Secreted splicing variant **`s-KL`** (protein & gene therapy) for CNS cognitive/behavioral impairments. |
| [WO2017210607A1](https://patents.google.com/patent/WO2017210607A1/en) | Klotho Therapeutics Inc. / J. F. Tarsio et al. | Filed 2017-06-02 (KR, AU active; CN, JP pending). | Recombinant α-Klotho variants (≥85% identity) with **Fc domain fusion** half-life extension & serum-KL dosing. |
| [US20210054355A1](https://patents.google.com/patent/US20210054355A1/en) | New York University / M. Mohammadi | `PCT/US2019/013282`, filed 2019-01-11, pub 2021-02-25 — **GRANTED as `US12227777B2` on 2025-02-18** (Active; adj. exp. **2042-05-23**). | Soluble α-Klotho fragments/proteins with **Fc fusion** for dimerization (`KL1`/`KL2` TIM barrels). |

- **Distinction (`KL1`-only vs. `sKL` vs. Fc-fusion):** `TH-REV-02 v4` (`hKL1 aa 34–506` + `(G4S)3` + `IgG1-LALA-LS Fc`, ~157.3 kDa dimer `[H]`) may support narrow composition novelty via `LALA-LS`/linker design, **but systemic cognition method-of-use (`US10864256B2`) and Fc-Klotho filings (`WO2017210607A1`) create Moderate–High FTO risk**. Design-arounds: non-cognitive indications or non-Fc half-life extension, pending claim-chart review.

### 1.4 Adjacent Assets: `15-PGDH` (`MF-300`) & `DT2216` BCL-xL PROTAC

| Program / Filing | Assignee / Inventors | Dates & Status | FTO Posture & Options |
|---|---|---|---|
| `15-PGDH` [WO2020252146A1](https://patents.google.com/patent/WO2020252146A1/en) | Stanford / H. M. Blau et al. | Prio 2019-06-11; Filed 2020-06-11. | Aged tissue/muscle rejuvenation via `15-PGDH` inhibition (`SW033291`, ASO/siRNA). Licensed to **Epirium Bio** (`MF-300`, Ph1 `NCT07613684`). |
| `15-PGDH` [US20240100027A1](https://patents.google.com/patent/US20240100027A1/en) | Stanford / Palla, Singla, Blau, Bhutani | Prio 2020-12-09; Pub 2024-03-28 (Pending). | Joint/cartilage regeneration via `15-PGDH` inhibition ([Stanford PR, Nov 2025](https://med.stanford.edu/news/all-news/2025/11/joint-cartilage-aging.html)). |
| `DT2216` [US12118414B2](https://patents.google.com/patent/US12118414B2/en) | BioVentures, LLC (distinct from WO2023107606A1's University of Florida Research Foundation, Inc.) / G. Zheng, D. Zhou et al. | Prio 2018-01-22; **Granted 2024-10-15**; est. exp. **2039-01-22**. | Formula (I) VHL-recruiting BCL-xL/BCL-2 PROTACs sparing platelets ([Blood 2019](https://ashpublications.org/blood/article/134/Supplement_1/303/426215/DT2216-a-BCL-XL-Proteolysis-Targeting-Chimera)). |
| `DT2216` [WO2023107606A1](https://patents.google.com/patent/WO2023107606A1/en) | UF / UFRF | Prio 2021-12-09; Pub 2023-06-15. | Dual BCL-xL/BCL-2 degraders (EP/AU/CN/KR pending). |

- **Posture:** Both estates are crowded (e.g., Amgen/Rodeo, Humanwell `HW201877`, Alchemab `ATLX-2847`, Kyorin in `15-PGDH`). Avoid claimed chemotypes; favor **in-licensing/clinical supply** or **distinct E3-ligase/biologic scaffolds**.

### 1.5 IP Risk & Design-Around Matrix

| Asset / Element | Risk | Blocking Family | Design-Around / Licensing Path |
|---|---|---|---|
| **OSK Dual-AAV (`TH-REV-01 v4`)** | **High** | `WO2020069373A1` (Harvard/Life Bio) | License Harvard/Life Bio for ocular/CNS; evaluate non-OSK factor subsets. |
| **rtTA / Dox Switch (Legacy)** | **Open** | `WO2020069339A1` (Harvard) | Already bypassed in `TH-REV-01 v4` via splicing switch. |
| **`miniXon2` / `LMI070` Switch** | **High** | `US20230340498A1`, `WO2023225160A1` (CHOP) | License from CHOP or engineer non-branaplam pseudo-exon switch. |
| **`KL1-Fc` (`TH-REV-02 v4`)** | **Moderate–High** | `US10864256B2` (UC), `US12227777B2` / `US20210054355A1` (NYU, active, adj. exp. 2042-05-23), `WO2017210607A1`, `WO2017085317A1` | Claim-chart `LALA-LS`/`(G4S)3` vs. active NYU Fc-fusion claims (`US12227777B2`); license UC/NYU/UAB for CNS or pivot indication. |
| **`15-PGDH` (`MF-300`)** | **High** | `WO2020252146A1`, `US20240100027A1` (Stanford/Epirium) | In-license for sarcopenia/OA, or pursue non-overlapping biologic/chemotype. |
| **`DT2216` BCL-xL PROTAC** | **High** | `US12118414B2`, `WO2023107606A1` (UF/Dialectic) | In-license or design novel non-Formula (I) E3 ligase/warhead scaffold. |

---

## Part 2 — CRO-Ready Stage 0/1 Construct, QC & Assay Specs

Anchored to `AT006` (`099133f`) and `AT005` (`f5815f2` gates `A1–A3`, `B1–B3`). **No external CRO outreach performed.**

### 2.1 `TH-REV-01 v4` Dual-AAV (`C1a` 4,142 bp; `C1b` 3,482 bp)

- **Constructs:** `C1a` (`O-P2A-S`, **4,142 bp**) + `C1b` (`K iso2`, **3,482 bp**), both under 4.7 kb ITR limit; controls: buffer/empty capsid + **`ER-100`-mimic** (`AAV2-OSK` + dox/rtTA).

| QC Attribute | Method | Target Spec (Stage 0/1 Research-Plus) |
|---|---|---|
| Plasmid Identity / ITR | Whole-plasmid seq + `SmaI` digest | 100% match to `AT006`; intact ITR flip/flop bands (`≥90%`) |
| Titer | **ddPCR** (ITR + transgene) | `≥1×10¹³ vg/mL` per vector (1:1 co-transduction ready) |
| Full / Empty Ratio | Cryo-TEM, AUC, or A260/280 | `≥70%` full capsids; report % partials |
| Aggregation | DLS | Monodisperse (~25 nm), `PDI <0.2` |
| Residual hcDNA / HCP | qPCR / HEK293 ELISA | `<10 ng` hcDNA per `1×10¹² vg`; `<100 ng/mL` HCP |
| Endotoxin / Sterility | Kinetic LAL / USP `<71>` + Myco PCR | **`<0.1 EU/mL`**; sterile; Mycoplasma negative |
| rcAAV | HEK293 + Ad amplification qPCR | **Negative** (`<1` in `1×10⁹–10¹⁰ vg`) |

- **Stage 0 `iPSC-RGC` Assay (`A1–A3`):** 1:1 `C1a:C1b` MOI (`1e4–1e5 vg/cell`); `LMI070` 7-pt curve (`0–100 nM`, 24–72 h ON, 7 d washout OFF).
  - **`A1` Leakiness:** RT-qPCR/WB **`<2%`** of max ON-state in OFF/DMSO arm *(proposed Stage 0 gate, new in AT007)*.
  - **`A2` Induction:** `≥10×` fold-induction at EC50; matched `O:S:K` vs. **`ER-100`-mimic**.
  - **`A3` Safety:** Cleaved caspase-3/LDH clean, neurites intact, `NANOG`/`TRA-1-60` negative.

### 2.2 `TH-REV-02 v4` (`hKL1(aa 34–506)-(G4S)3-IgG1-LALA-LS Fc`, ~157.3 kDa `[H]`)

- **Process:** Expi293 (Stage 0) / CHO (Stage 1) transient batch → Protein A capture → SEC/IEX polishing → 0.22 µm sterile fill.

| QC Attribute | Method | Target Spec |
|---|---|---|
| Monomer / HMW | Analytical SEC-HPLC | **`≥95%` monomer** *(proposed Stage 0 gate, new in AT007)*; **`<5%` HMW** |
| Mass & Structure | Red./Non-red. SDS-PAGE + Intact LC-MS | ~157 kDa dimer / ~79 kDa monomer `[H]`; `±5 Da` deglyc.; N-glycan check |
| Endotoxin / Conc. | Kinetic LAL / A280 | **`<0.1–0.5 EU/mg`**; target `≥2 mg/mL` |

- **Stage 0 Orthogonality Panel (`B1–B3`) vs. native `hKL1` & full `sKL`:**
  - **`B1` Bioactivity:** Anti-Wnt (`TOPFlash`) / anti-TGF-β (`pSMAD2/3`) / neuronal resilience within 3× of native `hKL1`/`sKL`.
  - **`B2` Phosphaturia Negative Control:** `FGFR1c/βKlotho` (or `αKlotho`) + `FGF23` **pERK1/2** — confirm minimal signaling vs. full `sKL`.
  - **`B3` FcRn / Effector Check:** SPR/BLI FcRn binding (**pH 6.0** high affinity from `LS` vs. **pH 7.4** fast release); `LALA` FcγR/C1q null-binding.

### 2.3 Stage 0/1 Roadmap (`M1–M12`) & Indicative Costs (`[Est]`)

| Phase | Timeline | Milestones & Gates | Direct Cost Band `[Est]`* |
|---|---|---|---|
| **M1–M2: Cloning & QC** | Wks 1–8 | Synthesize `C1a`, `C1b`, `ER-100`-mimic, `TH-REV-02 v4`; seq + `SmaI` ITR QC. | `$2k–$6k` `[Est]` |
| **M3–M4: Production** | Wks 9–16 | Ultra-purified AAV (3 preps) + ddPCR; Expi293 `hKL1-Fc` + Protein A/SEC/LC-MS. | AAV `$4.2k–$15k`; Prot `$1k–$5k` `[Est]` |
| **M5–M7: Stage 0 Gates** | Wks 17–28 | Execute **`A1–A3`** (`iPSC-RGC`) & **`B1–B3`** (`KL1-Fc` panel). **Gate 1 (M7).** | `$25k–$75k` `[Est]` |
| **M8–M12: Stage 1 Pilot** | Wks 29–52 | Post-Gate 1: pilot in vivo PK/PD, ON/OFF cycling, serum phosphate. **Gate 2 (M12).** | `$80k–$250k+` `[Est]` |

*\*Pricing Basis (`[Est]`):* Anchored to published **VectorBuilder** AAV tiers ([catalog](https://en.vectorbuilder.com/products-services/service/aav-packaging.html): ultra-purified `$1,399–$3,099`/prep; research-plus `$4,699+`), **SignaGen** pre-made controls (`$488`/30 µL; [catalog](https://signagen.com/products/aav-gfp-aav-serotype-1/)), **UNC Vector Core** (quote-based; [site](https://www.med.unc.edu/vectorcore/aav-custom-prep/)), and **Sino Biological** rAb/Fc-fusion starting rates (`$350+`/rAb; [catalog](https://www.sinobiological.com/services/recombinant-antibody-production-service)). Assay/in-vivo bands require competitive RFQs.

---

## Verified Primary Sources

1. [WO2020069373A1 (Harvard/OSK)](https://patents.google.com/patent/WO2020069373A1/en)
2. [WO2020069339A1 (Harvard/rtTA)](https://patents.google.com/patent/WO2020069339A1/en)
3. [Lu et al., Nature 2020 (PMC7752134)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7752134/)
4. [US20230340498A1 (CHOP/Xon)](https://patents.google.com/patent/US20230340498A1/en)
5. [WO2023225160A1 (CHOP/miniXon)](https://patents.google.com/patent/WO2023225160A1/en)
6. [US10864256B2 (UC/Dubal/KL1)](https://patents.google.com/patent/US10864256B2/en)
7. [WO2017085317A1 (UAB/s-KL)](https://patents.google.com/patent/WO2017085317A1/en)
8. [WO2017210607A1 (Klotho Ther./Fc)](https://patents.google.com/patent/WO2017210607A1/en)
9. [US20210054355A1 (NYU / sKL Fc fusion — granted as US12227777B2, 2025-02-18)](https://patents.google.com/patent/US20210054355A1/en) (Active; adj. exp. 2042-05-23)
10. [WO2020252146A1 (Stanford/15-PGDH)](https://patents.google.com/patent/WO2020252146A1/en)
11. [US20240100027A1 (Stanford/15-PGDH joint)](https://patents.google.com/patent/US20240100027A1/en)
12. [Stanford Medicine PR (Nov 2025)](https://med.stanford.edu/news/all-news/2025/11/joint-cartilage-aging.html)
13. [US12118414B2 (UF/BCL-2 degraders)](https://patents.google.com/patent/US12118414B2/en)
14. [WO2023107606A1 (UF/dual degraders)](https://patents.google.com/patent/WO2023107606A1/en)
15. [He et al., Blood 2019 (DT2216)](https://ashpublications.org/blood/article/134/Supplement_1/303/426215/DT2216-a-BCL-XL-Proteolysis-Targeting-Chimera)
16. [VectorBuilder AAV Packaging](https://en.vectorbuilder.com/products-services/service/aav-packaging.html)
17. [UNC Vector Core AAV](https://www.med.unc.edu/vectorcore/aav-custom-prep/)
18. [SignaGen Pre-Made AAV](https://signagen.com/products/aav-gfp-aav-serotype-1/)
19. [Sino Biological Fc-Fusion](https://www.sinobiological.com/services/recombinant-antibody-production-service)

---

## Queue for AT008+ / Track 9 FINAL_SYNTHESIS

- **Audit `AT007`:** Verify all 19 URLs, patent legal statuses, and `AT005`/`AT006` cross-links (`4,142 bp`, `3,482 bp`, `157.3 kDa [H]`, `A1–A3`, `B1–B3`).
- **`AT008`:** Regulatory/CMC roadmap (FDA INTERACT / Pre-IND for dual-AAV + `LMI070` vs. `hKL1-Fc` BLA; Korean MFDS parallel comparison).
- **`Track 9 FINAL_SYNTHESIS`:** Consolidate `AT001–AT008` hash ledger, unified Go/No-Go tree, and executive summary.
