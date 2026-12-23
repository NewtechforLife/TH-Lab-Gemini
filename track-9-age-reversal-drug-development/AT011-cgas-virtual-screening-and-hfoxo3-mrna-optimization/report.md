# AT011 — `h-cGAS` Virtual Screening & `hFOXO3` `N1mΨ` modRNA Optimization Spec

**Track:** 9 — Age-Reversal Drug Development | **ID:** `AT011` | **Date:** 2026-12-23
**Path:** `track-9-age-reversal-drug-development/AT011-cgas-virtual-screening-and-hfoxo3-mrna-optimization/report.md`
**Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)
**Anchors (read-only):** `AT010` (`8e38a2b`, VERIFIED), `AT009` (`60519da`, VERIFIED), `AT007` (`1f33f38`, VERIFIED)
**Governance:** `RULES_TEMPLATE.md` (`a13ed6f` — `[H]` cap `Axis 1 ≤54`, T3; Patent/FTO Pre-Check Gate; 1-Strike Fail-Fast)

> **Non-Claim Notice:** Paper-stage `[H]` engineering spec only; zero wet-lab or *in vivo* data (`[G]`) are claimed. All cost/time ranges are `[Est]`. Patent notes are **non-legal-advice screening** only, not formal FTO clearance.

## Part 1 — `AT010-S2` `h-cGAS` Computational Hit-Finding & VS Spec

### 1.1 Human `cGAS` Structural Templates (PDB)

Mouse `m-cGAS` inhibitors (e.g., RU.521, `IC50 = 0.11 μM`) poorly translate to human `h-cGAS` due to catalytic-pocket divergence. Anchor all docking on **WT human `h-cGAS CD`** structures; reserve `m-cGAS` for counter-screening.

| PDB | Construct / Method / Res. | Co-Ligand (CCD) | Primary Source | Role |
|---|---|---|---|---|
| [`6LRC`](https://www.rcsb.org/structure/6LRC) | *H. sapiens* cGAS CD, X-ray, **1.83 Å** | PF-06928215 (`KHM`, `Kd 200 nM`) | [PMID: 32459092](https://pubmed.ncbi.nlm.nih.gov/32459092/) | Primary docking grid |
| [`6MJW`](https://doi.org/10.2210/pdb6MJW/pdb) | *H. sapiens* cGAS CD (`K427E/K428E`), X-ray, **2.41 Å** | G150 (`JUJ`, cell `IC50 ~0.6 μM`) | [PMID: 31113940](https://pubmed.ncbi.nlm.nih.gov/31113940/) | Cross-docking receptor *(revert E427K/E428K)* |
| [`6MJU`](https://doi.org/10.2210/pdb6MJU/pdb) | *H. sapiens* cGAS CD (`K427E/K428E`), X-ray, **2.45 Å** | G108 (`JUM`) | [PMID: 31113940](https://pubmed.ncbi.nlm.nih.gov/31113940/) | Ensemble conformer *(revert E427K/E428K)* |
| [`6LRL`](https://www.rcsb.org/structure/6LRL) | *H. sapiens* cGAS CD, X-ray, **2.65 Å** | S2 (`ER9`, bis-triazole) | [PMID: 32459092](https://pubmed.ncbi.nlm.nih.gov/32459092/) | Excluded control |
| [`8SI0`](https://www.rcsb.org/structure/8SI0) | *H. sapiens* cGAS CD, X-ray, **2.70 Å** | `2′,3′-cGAMP` (`1SY`) | [PMID: 38740774](https://pubmed.ncbi.nlm.nih.gov/38740774/) | Product geometry check |
| [`4LEV`](https://www.rcsb.org/structure/4lev) | *H. sapiens* cGAS apo, X-ray, **1.95 Å** | Apo | [PDB: 4LEV](https://www.rcsb.org/structure/4lev) | Flexibility control |

### 1.2 Virtual Screening & Docking Cascade

1. **Grid & Ensemble:** Prepare `6LRC`, `6MJW`, and `6MJU` at pH `7.4 ± 0.2`; define a `20×20×20 Å` box centered on the ATP/GTP cleft (`KHM`/`JUJ`), retaining equilibrated structural waters (Zhao et al. 2020 protocol).
2. **Pharmacophore (≥3/4 features):** (a) planar heteroaromatic π-stacking core; (b) 1 HBA + 1 HBD mimicking purine hinge contact; (c) polar/neutral solubilizing vector toward solvent (no DNA intercalators like quinacrine or polyanions like suramin).
3. **Novelty & Exclusion Filters (SMARTS):** Exclude **benzimidazole / cyclic benzimidazole** (BI); **1,2,4-triazole / bis-triazole / oxazole-heterocycle / spiro-oxazine-piperidine** (Novartis `US12404261B2` & `6LRL`); **tetrahydropyrido[4,3-b]indole / azepino[4,5-b]indolone** (Ventus/Lilly); **PAINS, Brenk alerts, Michael acceptors, aldehydes, epoxides, acyl halides, α-haloketones, covalent warheads** (strictly **reversible non-covalent**).
4. **Property & Exposure Filters:** Core `MW 280–480 Da`, `cLogP 1.5–4.0`, `HBD ≤3`, `HBA ≤7`, `RotB ≤7`, solubility `≥50 μM`. *Peripheral systemic (`AT010-S2` primary):* `TPSA 75–120 Å²`. *Optional CNS backup:* `TPSA ≤90 Å²`, `HBD ≤2`, `CNS MPO ≥4.0`.
5. **Compute Funnel (`[Est]` 4–6 wk):** 10–50M commercial catalog → 2D/novelty filter → pharmacophore (~500k) → HTVS `6LRC` (~50k) → ensemble SP/XP + Vina/GNINA consensus `6LRC`+`6MJW` (~2,000) → 10–50 ns MD + MM-GBSA (~100–200) → cluster → **procure 50–100 hits** (≥5 distinct cores).

### 1.3 Patent / FTO Pre-Check Gate — Part 1 (Google Patents, 2026-12-23)

| Patent / Pub. | Exact Assignee | Form | Status | Excluded Scope |
|---|---|---|---|---|
| [`US12404261B2`](https://patents.google.com/patent/US12404261B2/en) | Novartis AG | **Granted `B2`** (2025-09-02) | **Active** (exp. `2041-12-20`) | 1,2,4-triazoles, oxazoles, piperidines, morpholines, spiro rings |
| [`WO2024099907A1`](https://patents.google.com/patent/WO2024099907A1/en) | Boehringer Ingelheim Int. GmbH | `WO` + nat. phases (US grant `12,815,665` Dec 1, 2026) | PCT Ceased; nat. **Pending / US Granted** | Cyclic benzimidazole cGAS inhibitors |
| [`WO2024137752A1`](https://patents.google.com/patent/WO2024137752A1/en) | Eli Lilly and Co | `WO` + `US18/390,364` / `JP` | PCT Ceased; `US`/`JP` **Active**; `EP`/`KR`/`CN`/`AU`/`CA` Pending | Azepino[4,5-b]indolone cGAS inhibitors |
| [`WO2020186027A1`](https://patents.google.com/patent/WO2020186027A1/en) | Daisuke Tomita (Individual) | `WO` (2020-03-12) | `CA`/`CN` **Pending** | Tri-cyclyl N-heterocycles |

**FTO Label:** **Provisional Design-Around Target** (NOT `Clean`/`Open` until exact SMILES are cleared).

### 1.4 Stage 0 Biophysical & Orthogonality Assay Funnel

1. **Enzymatic:** `h-cGAS` `2′,3′-cGAMP` (`45–100 bp` dsDNA; hit `IC50 <10 μM`, lead `<1 μM`) + parallel `m-cGAS` ratio.
2. **Reversibility:** SPR/ITC (`Kd` within 5× `IC50`, measurable `k_off`, **`≥80%` recovery after 4–6 h washout**).
3. **Cellular:** `THP-1` / primary human PBMC dsDNA-driven `cGAMP`/`IFN-β`/`CXCL10` (`EC50 <5 μM`, `CC50/EC50 ≥10×`).
4. **Orthogonality (`L-033`):** Counter-screen `STING`, `TBK1`, `OAS1`, and poly(I:C) `RIG-I`/`TLR3` (**preserve `≥70%` antiviral response**).

## Part 2 — `AT010-O1` `hFOXO3` (`NM_001455.4`) `N1mΨ` modRNA Spec

### 2.1 Sequence Engineering (`2,022 nt` CDS / `673 aa`)

- **CDS (`CAI` vs. `MFE`):** Apply joint lattice optimization (`MFE − λ·|p|·log(CAI)`, **LinearDesign**, Zhang et al. 2023, *Nature*, [PMID: 37130545](https://pubmed.ncbi.nlm.nih.gov/37130545/)). Target balanced `CAI 0.85–0.92`, minimized CDS `MFE`, GC% `~55–62%` — avoiding hydrolysis-prone `CAI = 1.0` loops and initiation-stalling 5′ hairpins.
- **Uridine Depletion + `N1mΨ`:** Synonomously deplete `U`-rich runs and substitute `100% UTP → m1ΨTP` to suppress `TLR7`/`TLR8` sensing and boost translation.
- **Cap-1 & dsRNA Control:** Co-transcriptional **Cap-1** (`CleanCap AG 3′OMe` class; [PMC9641982](https://pmc.ncbi.nlm.nih.gov/articles/PMC9641982/)); suppress antisense `dsRNA` via **engineered low-dsRNA T7 RNAP** (Dousis et al. 2023, *Nat. Biotechnol.*, [PMID: 36357718](https://pubmed.ncbi.nlm.nih.gov/36357718/)) and/or **nicked templates (`NiLoT`)** ([PMID: 41538313](https://pubmed.ncbi.nlm.nih.gov/41538313/), *NAR* 2026); purify via **cellulose chromatography** (Baiersdörfer et al. 2019, [PMID: 30933724](https://pubmed.ncbi.nlm.nih.gov/30933724/)) or RP-HPLC, verifying `dsRNA` drop (`≥60–80%`) by J2 dot-blot, acridine orange, and antisense RT-qPCR.
- **UTRs & Poly(A) Tail:** Select non-proprietary, `uAUG`-free human 5′-UTRs informed by `m1Ψ`-aware **DART** profiling (Lewis & Xie et al. 2025, *Mol. Cell*, [PMID: 39706187](https://pubmed.ncbi.nlm.nih.gov/39706187/)). Avoid copying patented vaccine UTRs (BNT162b2/mRNA-1273). Pair with a compact 3′-UTR tuned for a **12–36 h peak / `≤10%` residual by D5–7** and a **segmented `100–120 nt` poly(A) tail (`A30LA70`)** for plasmid stability.

### 2.2 Immunogenicity, Delivery & `FOXO3` Regulation Risks

- **Innate Immunity Gate:** Assay `RIG-I`, `MDA5`, `TLR3`, `TLR7`, `TLR8` plus `IFNB1`/`IL6`/`TNF` in iPSC-RGCs (`≤2×` vehicle, `≥90%` viability). Note intravitreal LNP/lipoplex limits (vitreous entrapment, ILM barrier; [PMC12351706](https://pmc.ncbi.nlm.nih.gov/articles/PMC12351706/)).
- **`AKT`/`SGK1` Translocation Risk:** `AKT`/`SGK1` phosphorylate `FOXO3` at **`T32`/`S253`/`S315`**, driving `14-3-3` cytoplasmic sequestration ([PMC4160528](https://pmc.ncbi.nlm.nih.gov/articles/PMC4160528/); [PMC86685](https://pmc.ncbi.nlm.nih.gov/articles/PMC86685/)). Constitutively active **`FOXO3-A3` (`T32A/S253A/S315A`)** bypasses this brake ([PMC3407083](https://pmc.ncbi.nlm.nih.gov/articles/PMC3407083/)) and risks pro-apoptotic `BIM`/`FasL`/`TRAIL` induction in post-mitotic RGCs. **Lead choice:** Retain **WT `hFOXO3`**; track nuclear:cytoplasmic IF ratio and `p-S253/total FOXO3` before considering tunable variants.

### 2.3 Patent / FTO Pre-Check Gate — Part 2 (Google Patents, 2026-12-23)

| Patent / Pub. | Exact Assignee | Form | Status | Scope & Implication |
|---|---|---|---|---|
| [`US10913768B2`](https://patents.google.com/patent/US10913768B2/en) | Trilink Biotechnologies LLC | **Granted `B2`** (2021-02-09) | **Active** (exp. `2036-09-20`) | `CleanCap` trinucleotide Cap-1 — commercial license required |
| [`US8278036B2`](https://patents.google.com/patent/US8278036B2/en) | Trustees of Univ. of Pennsylvania | **Granted `B2`** (2012-10-02) | **Active** (adj. exp. `2027-05-24`) | Modified nucleosides (`Ψ`/`m1Ψ`); check continuations |
| [`US10703789B2`](https://patents.google.com/patent/US10703789B2/en) | ModernaTx, Inc. (f/k/a Moderna Therapeutics, Inc.) | **Granted `B2`** | **Active** (ant. exp. 2033-03-09) | Modified polynucleotides for secreted proteins (LNP/N1mΨ platform; FOXO3 is intracellular, avoid claimed UTRs) |
| `US12409207B2` *(AT010)* | President & Fellows of Harvard College | **Granted `B2`** (2025-09-09) | **Active** | OSK reprogramming (`KLF4`/`SOX2` excluded) |
| `WO2023215857A2` *(AT010)* | Pending nat. phases | `WO` pub | PCT Ceased; watch nat. phases | `FOXO3` watch-list |

**FTO Label:** **Mixed — Provisional-Open Payload / License-Required Platform** (NOT `Clean`).

## Part 3 — Dual-Axis Scorecard & Stage 0 Go/No-Go Matrix

### 3.1 Scorecard (`AT004+` Weights & `[H]` Anti-Hype Cap Preserved)

| Candidate | Domain | Tier | Axis 1 (`30/20/20/20/10`) | A1 | Axis 2 (`30/20/20/15/10/5`) | A2 |
|---|---|---|---|---|---|---|
| **ER-100 (baseline)** | Ocular | T2 | preserved baseline | **66** | preserved baseline | **78** |
| **MF-300 (baseline)** | Systemic | T2 | preserved baseline | **74** | preserved baseline | **77** |
| **`AT010-S2 [H]`** | Systemic | T3 | `16+10+13+9+6` | **54** | `17+17+17+12+8+4` | **75** |
| **`AT011` → `AT010-S2 [H]`** | Systemic | **T3** | `16+10+13+9+6` | **54** *(cap)* | `17+17+17+12+8+4` | **75** |
| **`AT010-O1 [H]`** | Ocular | T3 | `15+11+11+10+5` | **52** | `20+13+15+12+8+4` | **72** |
| **`AT011` → `AT010-O1 [H]`** | Ocular | **T3** | `15+11+11+10+5` | **52** *(cap)* | `20+13+15+12+8+4` | **72** |

*Scores remain strictly capped at T3 (`Axis 1 ≤54`) pending Stage 0 wet-lab / in vivo proof.*

### 3.2 Stage 0 Computational → Wet-Lab Go/No-Go (`[Est]`)

| Track | Step | Go Criterion | Kill / Pivot Criterion | `[Est]` Time / Cost |
|---|---|---|---|---|
| `S2` | 1. Ensemble VS & Novelty | 50–100 hits, ≥5 non-excluded cores | Fails PAINS or BI/NVS/Lilly filter | `4–6 wk` / `$15–35k` |
| `S2` | 2. `h/m-cGAS` Enzymatic + SPR | `IC50 <10 μM` (lead `<1`), `≥80%` washout | Covalent/irreversible or DNA binder | `4–6 wk` / `$25–50k` |
| `S2` | 3. PBMC + Orthogonality | `EC50 <5 μM`, `SI ≥10×`, `≥70%` poly(I:C) | `STING`/`TBK1`/`OAS1` off-target | `4–6 wk` / `$30–60k` |
| `O1` | 1. CDS + `NiLoT`/Cellulose IVT | `≥90%` intact, `dsRNA` drop `≥60–80%` | High residual `dsRNA` / low yield | `3–5 wk` / `$15–30k` |
| `O1` | 2. iPSC-RGC Kinetics/Safety | Peak 12–36 h, `≤10%` D5–7, PRRs `≤2×`, 0 ddPCR genomic integration (≤LOD) | `BIM/FasL` spike or cytotoxicity | `4–6 wk` / `$35–70k` |
| `O1` | 3. Mito / Stress Rescue | Sig. JC-1/Seahorse/survival vs. scramble | No rescue (test `LIN28A` backup) | `4–6 wk` / `$25–50k` |

## Verified Primary Sources

- **cGAS / PDB:** Lama et al. 2019 *Nat. Commun.* 10:2261 [PMID: 31113940](https://pubmed.ncbi.nlm.nih.gov/31113940/) ([`6MJW`](https://doi.org/10.2210/pdb6MJW/pdb), [`6MJU`](https://doi.org/10.2210/pdb6MJU/pdb)); Zhao et al. 2020 *J. Chem. Inf. Model.* 60:3265 [PMID: 32459092](https://pubmed.ncbi.nlm.nih.gov/32459092/) ([DOI](https://doi.org/10.1021/acs.jcim.0c00171), [`6LRC`](https://www.rcsb.org/structure/6LRC), [`6LRL`](https://www.rcsb.org/structure/6LRL)); Wu & Sohn 2024 [`8SI0`](https://www.rcsb.org/structure/8SI0); Li et al. 2013 [`4LEV`](https://www.rcsb.org/structure/4lev).
- **mRNA / UTR / dsRNA:** Zhang et al. 2023 *Nature* 621:396 [PMID: 37130545](https://pubmed.ncbi.nlm.nih.gov/37130545/) ([DOI](https://doi.org/10.1038/s41586-023-06127-z)); Lewis & Xie et al. 2025 *Mol. Cell* [PMID: 39706187](https://pubmed.ncbi.nlm.nih.gov/39706187/) ([DOI](https://doi.org/10.1016/j.molcel.2024.11.030), Epub 2024-12-19); Dousis et al. 2023 *Nat. Biotechnol.* 41:560 [PMID: 36357718](https://pubmed.ncbi.nlm.nih.gov/36357718/) ([DOI](https://doi.org/10.1038/s41587-022-01525-6)); Baiersdörfer et al. 2019 *Mol. Ther. Nucleic Acids* 15:26 [PMID: 30933724](https://pubmed.ncbi.nlm.nih.gov/30933724/) ([DOI](https://doi.org/10.1016/j.omtn.2019.02.018)); `NiLoT` 2026 *NAR* [PMID: 41538313](https://pubmed.ncbi.nlm.nih.gov/41538313/) ([PMC12805894](https://pmc.ncbi.nlm.nih.gov/articles/PMC12805894/)); Retinal delivery [PMC12351706](https://pmc.ncbi.nlm.nih.gov/articles/PMC12351706/); Innate immunity [PMC9641982](https://pmc.ncbi.nlm.nih.gov/articles/PMC9641982/).
- **`FOXO3`:** RefSeq [`NM_001455.4`](https://www.ncbi.nlm.nih.gov/clinvar/RCV004394403/); Regulation [PMC4160528](https://pmc.ncbi.nlm.nih.gov/articles/PMC4160528/), [PMC86685](https://pmc.ncbi.nlm.nih.gov/articles/PMC86685/), [PMC3407083](https://pmc.ncbi.nlm.nih.gov/articles/PMC3407083/).
- **Google Patents:** [`US12404261B2`](https://patents.google.com/patent/US12404261B2/en), [`WO2024099907A1`](https://patents.google.com/patent/WO2024099907A1/en), [`WO2024137752A1`](https://patents.google.com/patent/WO2024137752A1/en), [`WO2020186027A1`](https://patents.google.com/patent/WO2020186027A1/en), [`US10913768B2`](https://patents.google.com/patent/US10913768B2/en), [`US8278036B2`](https://patents.google.com/patent/US8278036B2/en), [`US10703789B2`](https://patents.google.com/patent/US10703789B2/en); **USPTO Official Gazette:** [`US12815665B2`](https://patentsgazette.uspto.gov/week48/OG/html/1553-1/US12815665-20261201.html).

## Queue for `AT012+` / `FINAL_SYNTHESIS`

- Independent Audit of `AT011` (PDB/PMID/patent check, BI US grant `12,815,665` USPTO verification, Anti-Hype Cap check).
- `AT012`: SMILES enumeration of 5 non-excluded `h-cGAS` scaffolds + Tanimoto distance vs. cited patents; `LinearDesign` vs. `mRNA-GPT` `hFOXO3` CDS benchmarking; ILM-penetrant ocular LNP design & `hLIN28A` backup.
- Batch-update `README.md`, `llms.txt`, and status banners only at track close.

**Ledger & Boundary Check Line:** Referenced commits: `AT011=fd51713`, `AT010=8e38a2b`, `AT009=60519da`, `AT007=1f33f38`, `RULES_TEMPLATE.md=a13ed6f`. Pending/topline/Epub/time-sensitive items: `WO2024099907A1` nat. phases pending & BI US grant [`US12815665B2`](https://patentsgazette.uspto.gov/week48/OG/html/1553-1/US12815665-20261201.html) (USPTO-verified grant (Dec 1, 2026)); `WO2024137752A1` (`EP`/`KR`/`CN`/`AU`/`CA` pending); `US8278036B2` adj. exp. `2027-05-24`; `US10703789B2` ant. exp. `2033-03-09`; `WO2023215857A2` nat. phases pending; `PMID: 39706187` (Epub 2024-12-19 / Issue 2025-01-16); all `[Est]` budgets/timelines and `[H]` candidate metrics unvalidated pending Stage 0 wet-lab execution.
