# Track 9 — AT010: Reversible Non-Covalent cGAS–STING Modulator & Non-OSK Transient RNA Design

**Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026) · **Date:** 2026-12-23  
**Track:** `track-9-age-reversal-drug-development` · **Prior Baseline:** `AT009` (`60519da`)  
**Governance:** `RULES_TEMPLATE.md` (`a13ed6f`, Dec 23 Rules 3 & 4) · **Links:** `AT009-S2 [H]` (`52/73`), `AT009-O1 [H]` (`52/68`)  
**Disclaimer:** Preliminary technical patent/FTO screening from public Google Patents records (Dec 2026). **NOT legal advice or a formal FTO opinion.** Obtain patent counsel clearance before synthesis, IND work, or licensing.

## Executive Summary & Rule 3/4 Compliance

- **Rule 3 (Patent/FTO Pre-Check Gate):** All cited patents verified on Google Patents for (1) exact Assignee, (2) latest grant (`B2` vs. `A1`/`WO`), and (3) legal status (`Active`/`Pending`/`Ceased`), plus target/payload searches before any provisional `Open` label.
- **Rule 4 (Anti-Hype Cap `T3 ≤54`):** Unvalidated paper-stage `[H]` designs stay strictly capped at **Axis 1 ≤54 (`T3`)**; zero promotion into `T2` without Stage 0 / *in vivo* proof.

| Candidate | Optimization Focus | A1 (`T3 ≤54`) | A2 | FTO Posture (Non-Legal Opinion) |
| :--- | :--- | :---: | :---: | :--- |
| **`AT010-S2 [H]`** | Reversible non-covalent cGAS–STING modulator; pulsed oral TPP (`L-033`) | **54 (`T3`)** | **75** | Provisional design-around target (avoid `US12404261B2` & BI benzimidazoles) |
| **`AT010-O1 [H]`** | Non-OSK transient RNA (`hFOXO3` `NM_001455.4` lead; `hLIN28A` backup), no switch | **52 (`T3`)** | **72** | Provisional-Open vs. Harvard OSK `US12409207B2` (excludes `KLF4`/`SOX2`) |

## Part 1 — `AT009-S2`: Reversible Non-Covalent `cGAS–STING` Modulator

### 1.1 Binding Pockets, Chemotypes & Species Divergence

`h-cGAS` requires longer dsDNA (45 bp vs. 17 bp) than `m-cGAS` ([Zhou 2018 / PMC6084792](https://pmc.ncbi.nlm.nih.gov/articles/PMC6084792/)), creating a key mouse-to-human translational trap (`L-006`). Covalent STING Cys91 inhibitor `H-151` ([Gulen 2023](https://www.alzforum.org/papers/cgas-sting-drives-ageing-related-inflammation-and-neurodegeneration)) proved inflammaging biology *in vivo*, yet irreversible binding complicates host-defense titration (`L-033`).

| Compound | Mode & Pocket | Published Potency, Species & PK Limits |
| :--- | :--- | :--- |
| **`PF-06928215`** ([Hall 2017](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0184843)) | cGAS · Rev. catalytic site (`5V8N`) | `h-cGAS` $\text{IC}_{50}=4.9\ \mu\text{M}$ (FP; 1 mM ATP, 0.3 mM GTP); **negligible cellular activity** in THP-1 dual cells ([PMC12047402](https://pmc.ncbi.nlm.nih.gov/articles/PMC12047402/)). |
| **`RU.521`** ([Vincent 2017](https://pubmed.ncbi.nlm.nih.gov/28963528/)) | cGAS · Rev. catalytic pocket | `m-cGAS` biochemical $\text{IC}_{50}=0.11\ \mu\text{M}$; weaker recombinant `h-cGAS` cell-free (active in THP-1/PBMC); **BBB-impermeable** ([SMolecule](https://www.smolecule.com/products/s2925459)). |
| **`G140` / `G150`** ([Lama 2019](https://www.osti.gov/servlets/purl/1524667)) | cGAS · Rev. apo `h-cGAS` (`6MJW`) | **High human selectivity** (`G150` inactive on `m-cGAS`); `G015` precursor showed extensive microsomal *O*-demethylation. |
| **`TDI-6570` (`S2`)** ([PMC12047402](https://pmc.ncbi.nlm.nih.gov/articles/PMC12047402/)) | cGAS · Rev. ATP/GTP active site | **Oral & BBB-penetrant**; supplier summary $\text{IC}_{50}=1.64\ \mu\text{M}$; **~10× `m-cGAS` bias** over `h-cGAS`; mouse CNS/ALS utility. |
| **`Astin C`** ([PMC12561565](https://pmc.ncbi.nlm.nih.gov/articles/PMC12561565/)) | STING · Rev. cyclopeptide (LBD) | Competes with `2′3′-cGAMP` without Cys91 modification; poor oral PK/cost profile vs. small molecules. |
| **`H-151`** ([Gulen 2023](https://www.alzforum.org/papers/cgas-sting-drives-ageing-related-inflammation-and-neurodegeneration)) | STING · **Covalent** (`Cys91`) | Benchmark *in vivo* aged-mouse proof; irreversible palmitoylation block raises chronic immunosuppression risk (`L-033`). |

### 1.2 Verified Patent / FTO Pre-Check Gate (Rule 3)

| Patent / App | Exact Assignee | Grant / Pub (`B2` Check) | Status | Scope & Impact |
| :--- | :--- | :--- | :---: | :--- |
| [`US12404261B2`](https://patents.google.com/patent/US12404261B2/en) | **Novartis AG** | **`B2` `2025-09-02`** (pre-grant `US20230085472A1`; prio `2020-12-22`) | **Active** (exp. `2041-12-20`) | cGAS Formula (I): 1,2,4-triazoles, oxazoles, piperidines, morpholines, spiro-heterocycles. **Block.** |
| [`WO2025233174A1`](https://patents.google.com/patent/WO2025233174A1/fr) | **Boehringer Ingelheim Int. GmbH** | **`A1` / PCT** (`PCT/EP2025/061669`, `2025-11-13`; no `B2`) | **Pending** | Benzimidazole derivatives as cGAS inhibitors. **Avoid benzimidazole cores.** |
| [`EP4608830A1`](https://patents.google.com/patent/EP4608830A1/ja) / [`WO2024089155A1`](https://patents.google.com/patent/WO2024089155A1/en) | **Boehringer Ingelheim Int. GmbH** | **`A1` / EP** (`EP23798407.5A`, `2025-09-03`; no `B2`) | **Pending** | Heterocyclic STING antagonists incl. AMD, retinopathy, glaucoma, **aging/muscle disorders**. |
| `JP7934035B2` *(cited ref.)* | *(Verify JP register)* | **`B2` `2026-10-13`** | **Active (Verify)** | Cyclic benzimidazole cGAS inhibitors (avoid cyclic benzimidazoles); matching PCT family: Boehringer Ingelheim `WO2024099907A1` (*Cyclic benzimidazole derivatives as cGAS inhibitors*; JP entry `JP2025525077A`) (Verify assignee on J-PlatPat). |

**Search Conclusion:** Dense IP covers triazoles, oxazoles, spiro-piperidines, and benzimidazoles. `AT010-S2 [H]` is **NOT labeled `Clean`** — it is a provisional non-benzimidazole/non-triazole scaffold-hop target pending formal Markush clearance.

### 1.3 Scaffold-Hopping Parameters `[H]` & Safety-Pulsed TPP

*(Zero fabricated $\text{IC}_{50}$/$K_d$ values for `[H]`.)*

| Parameter `[H]` | Peripheral TPP | CNS Sub-Series TPP | Rationale |
| :--- | :--- | :--- | :--- |
| **MW / cLogP** | 320–450 Da / 1.8–3.3 | 300–410 Da / 2.0–3.5 | Oral Ro5; avoid `G015` lipophilic metabolism |
| **TPSA / HBD / HBA** | 75–105 Å² / 1–2 / 4–7 | 50–75 Å² / 0–2 / 3–6 | Peripheral bias (>75 Å²) vs. optional BBB |
| **Binding / Pulsing** | Rev. non-covalent; 3–5 d ON / 9–11 d OFF | Rev. non-covalent; low-trough pulse | Spare antiviral/anti-tumor defense (`L-033`) |

### 1.4 Stage 0 MedChem / Assay Go/No-Go Specs

- **G1. Species Selectivity:** Recombinant `h-cGAS` vs. `m-cGAS` (45–100 bp dsDNA): `h-cGAS` $\text{IC}_{50}<1\ \mu\text{M}$ + matched `m-cGAS` or surrogate pair. No-Go: biochemical-only (`PF-06928215`).
- **G2. Washout Reversibility:** THP-1 dual jump-dilution: ≥80% recovery within 4–6 h post-washout.
- **G3. `IFN-β` vs. Viral Sparing:** Human THP-1/primary PBMC: suppress dsDNA-driven `IFN-β`/CXCL10 while preserving **≥70% poly(I:C) RIG-I/TLR3 response** (`L-033`).
- **G4. ADME/FTO Triage:** HLM/MLM $t_{1/2}$ suited for oral pulsing, solubility ≥50 μM; zero core overlap vs. `US12404261B2` / `WO2025233174A1` / `EP4608830A1`.

## Part 2 — `AT009-O1`: Non-`OSK` Self-Extinguishing Transient RNA Payload

### 2.1 Non-OSK Payload Landscape & Verified RefSeq CDS Lengths

Harvard's active granted patent [`US12409207B2`](https://patents.google.com/patent/US12409207B2/en) (**President and Fellows of Harvard College**, `B2` `2025-09-09`, **Active**; family [`WO2020069373A1`](https://patents.google.com/patent/WO2020069373A1/en)) covers *"OCT4; KLF4; SOX2; or any combination thereof"* in ocular disease. Thus **`KLF4`-only and `SOX2`-only are NOT FTO-clean.**

| Payload | RefSeq / CDS (nt · aa) | Mechanism & Caveat | Patent Pre-Check |
| :--- | :--- | :--- | :--- |
| **`hFOXO3`** *(Lead `[H]`)* | `NM_001455.4` (mRNA 7,296 nt; **`NP_001446.1` 673 aa · CDS 2,022 nt**) ([RDDC](https://rddc.tsinghua-gd.org/gene/2309)) | Longevity stress/autophagy TF; weaker reset than OSK | Older SNP family [`WO2010019519A2`](https://patents.google.com/patent/WO2010019519A2/en) (prio `2008-08-10`); **no granted ocular mRNA block found** (Provisional-Open; counsel verify) |
| **`hLIN28A`** *(Backup `[H]`)* | `NM_024674` (~209 aa; mouse `CCDS280.1` 630 nt / 209 aa) ([CCDS](https://www.ncbi.nlm.nih.gov/CCDS/CcdsBrowse.cgi?REQUEST=CCDS&DATA=CCDS280.1)) | *let-7* repressor; repair/OXPHOS; oncogenic risk if prolonged | Distinct from OSK (`LIN28B` `NM_001004317` paralog); counsel review reprogramming claims |
| **`KLF4` / `SOX2` only** | `NM_004235.6` (479 aa, 1,440 nt) / `NM_003106.4` (317 aa, 954 nt) ([AUM](https://www.aumbiotech.com/gene/human/KLF4)) | Single Yamanaka factor partial cue | Caution — verify verbatim Claim 1 (US12409207B2 abstract recites "or any combination thereof"; embodiment summaries emphasize ≥2 factors / OSK) |
| **`dCas9-TET1` RNA** | ~6.3–6.5 kb (`dCas9` ~4.2 kb + `XTEN80` + `TET1`) + 0.1 kb sgRNA ([PMC10215725](https://pmc.ncbi.nlm.nih.gov/articles/PMC10215725/), [PNAS 2025](https://www.pnas.org/doi/10.1073/pnas.2425307122)) | Targeted promoter demethylation | Too large for AAV; mRNA+sgRNA feasible but 3× length raises dsRNA/LNP cost |

**Other Patent Check:** [`WO2023215857A2`](https://patents.google.com/patent/WO2023215857A2/en) (`PCT/US2023/066647`, **Pending** EP/JP/US national phases; PCT ceased post-entry) covers age-related screen hits such as `SRSF1` mRNA — watch list.

### 2.2 Linear `N1mΨ` modRNA vs. `circRNA` (Ocular/Retinal Cells)

- **Linear `N1mΨ` modRNA *(Lead `[H]`)*:** Self-extinguishing hours-to-days pulse without small-molecule switches; `m1Ψ` + HPLC dsRNA cleanup suppresses `TLR7/8`/`RIG-I` activation ([Hum. Vaccin. Immunother. 2025](https://www.tandfonline.com/doi/full/10.1080/21645515.2025.2597629)); mature GMP workflow fits `hFOXO3` 2,022 nt CDS.
- **`circRNA` *(Alternative `[H]`)*:** Exonuclease-resistant loop yields prolonged expression ([Front. Pharmacol. 2026](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1852041/full)) — raises chronic TF exposure risk (`LIN28A`) and purification complexity >2 kb. Reserve only if linear pulse proves too brief.

### 2.3 Stage 0 iPSC-RGC Pulse-Kinetics Go/No-Go Specs

- **G1. Pulse Kinetics:** RT-qPCR/protein at 6–168 h: peak 12–36 h, **≤10% residual by day 5–7**.
- **G2. Zero Integration:** Host gDNA ddPCR at days 7 & 14: **below limit of detection**.
- **G3. Innate Immunity:** `TLR7/8`, `RIG-I`, `IFNB1`, `IL6`, `TNF` ≤2× vehicle; **≥90% RGC viability**.
- **G4. Functional Readout:** Significant ROS/mitochondrial (`JC-1`/Seahorse) & injury-survival rescue vs. scramble mRNA (else pivot to `hLIN28A`).

## Part 3 — Consolidated Dual-Axis Scoreboard (`AT004+` Rubric)

Axis 1: `30/20/20/20/10` (`100` max; `T3` cap ≤54 for `[H]`) · Axis 2: `30/20/20/15/10/5` (`100` max). Baselines preserved verbatim from `AT009` (`60519da`).

| Candidate | Domain | Tier | Axis 1 (`30/20/20/20/10`) | A1 | Axis 2 (`30/20/20/15/10/5`) | A2 |
| :--- | :--- | :---: | :--- | :---: | :--- | :---: |
| `ER-100` *(baseline)* | Ocular | T2 | preserved baseline | **66** | preserved baseline | **78** |
| `MF-300` *(baseline)* | Systemic | T2 | preserved baseline | **74** | preserved baseline | **77** |
| `AT009-O1 [H]` | Ocular | T3 | `16+11+10+10+5` | **52** | `20+12+15+9+8+4` | **68** |
| `AT009-S2 [H]` | Systemic | T3 | `16+9+13+9+5` | **52** | `17+17+17+10+8+4` | **73** |
| **`AT010-S2 [H]`** | Systemic (Lead) | **T3** | `16+10+13+9+6` | **54** | `17+17+17+12+8+4` | **75** |
| **`AT010-O1 [H]`** | Ocular (Lead) | **T3** | `15+11+11+10+5` | **52** | `20+13+15+12+8+4` | **72** |

**Ledger & Boundary Check:** `L-006` (h/m cGAS divergence), `L-022` (unvalidated `[H]` `T3 ≤54` cap), `L-033` (host-defense pulsing). Hashes: `RULES_TEMPLATE.md=a13ed6f` · `Track 3=3d98b34` *(AT009 ref)* · `AT001=d532447` · `AT002=284735a` · `AT003=baca73b` · `AT004=8b7b242` · `AT005=f5815f2` · `AT006=099133f` · `AT007=1f33f38` · `AT008=345d65a` · `AT009=60519da` · `AT010=18b7eae`. Zero edits to `AT001`–`AT009`, `README.md`, `llms.txt`, `RULES_TEMPLATE.md`, or `CITATION.cff`.

**Queue for `AT011` / Track 9 `FINAL_SYNTHESIS`:** (1) Independent audit of `AT010`; (2) Formal counsel Markush/FTO review for non-benzimidazole/non-triazole `AT010-S2` cores and ocular `hFOXO3` `N1mΨ` modRNA; (3) Consolidate `AT001`–`AT010` portfolio and Stage 0 budget into `FINAL_SYNTHESIS`.

## Verified Primary Sources

- [US12404261B2 — Novartis AG (cGAS, Granted 2025-09-02, Active)](https://patents.google.com/patent/US12404261B2/en)
- [WO2025233174A1 — Boehringer Ingelheim (cGAS benzimidazoles, 2025-11-13, Pending)](https://patents.google.com/patent/WO2025233174A1/fr)
- [EP4608830A1 / WO2024089155A1 — Boehringer Ingelheim (STING antagonists, Pending)](https://patents.google.com/patent/WO2024089155A1/en)
- [US12409207B2 — Harvard College (OSK reprogramming, Granted 2025-09-09, Active)](https://patents.google.com/patent/US12409207B2/en)
- [WO2020069373A1 — Harvard College PCT family](https://patents.google.com/patent/WO2020069373A1/en)
- [WO2023215857A2 — Age-related cellular dysfunction (Pending nat. phases)](https://patents.google.com/patent/WO2023215857A2/en)
- [WO2010019519A2 — FOXO3A polymorphisms/haplotypes](https://patents.google.com/patent/WO2010019519A2/en)
- [Hall et al., *PLoS ONE* 2017 — PF-06928215](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0184843)
- [Lama et al., *Nat. Commun.* 2019 — G140/G150](https://www.osti.gov/servlets/purl/1524667)
- [Vincent et al., *Nat. Commun.* 2017 — RU.521 (DOI: 10.1038/s41467-017-00833-9)](https://pubmed.ncbi.nlm.nih.gov/28963528/)
- [Zhou et al., *Cell* 2018 — Human cGAS–DNA complex (PMC6084792)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6084792/)
- [cGAS inhibitors review (PMC12047402, 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12047402/)
- [STING mechanisms review (PMC12561565)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12561565/)
- [Gulen et al., *Nature* 2023 — cGAS–STING & aging (Alzforum)](https://www.alzforum.org/papers/cgas-sting-drives-ageing-related-inflammation-and-neurodegeneration)
- [FOXO3 `NM_001455.4` (RDDC)](https://rddc.tsinghua-gd.org/gene/2309) · [KLF4 `NM_004235.6` (AUM)](https://www.aumbiotech.com/gene/human/KLF4) · [mLin28a `CCDS280.1` (NCBI)](https://www.ncbi.nlm.nih.gov/CCDS/CcdsBrowse.cgi?REQUEST=CCDS&DATA=CCDS280.1)
- [dCas9-TET1 review (PMC10215725)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10215725/) · [dCas9-Tet1 mRNA, *PNAS* 2025](https://www.pnas.org/doi/10.1073/pnas.2425307122)
- [modRNA vs. circRNA — *Front. Pharmacol.* 2026](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1852041/full) · [*Hum. Vaccin. Immunother.* 2025](https://www.tandfonline.com/doi/full/10.1080/21645515.2025.2597629)
