# AT006 -- AAV Packaging Budget (`TH-REV-01 v4`) and Long-Acting `sKL`/`KL1` Fc-Fusion Design (`TH-REV-02 v4`)

- **Track:** Track 9 -- Age Reversal Drug Development (`TH-Lab-Gemini`)
- **Path:** `track-9-age-reversal-drug-development/AT006-aav-packaging-and-skl-fc-construct-design/report.md`
- **Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)
- **Method:** Verified NCBI RefSeq / CCDS / UniProtKB coordinates and Python-verified arithmetic (`RULES_TEMPLATE.md=c0ba358`, 1-Strike Fail-Fast). Unvalidated engineering hypotheses are tagged `[H]`. No fabricated affinity or half-life claims.

## Executive Summary & Go/No-Go Verdicts

1. **`TH-REV-01 v4` (Inducible Single-AAV OSK) -- NO-GO for Single-AAV; GO for Dual-AAV (`C1`) / Non-Viral RNA Pivot:** Canonical `ITR-hNrn1-PEC1-miniXon2G-OSK-WPRE3-bGH-ITR` spans **5,744 bp** (`KLF4` iso1) or **5,642 bp** (`KLF4` iso2), exceeding the **4,700 bp** reliable packaging ceiling by **+942 to +1,044 bp**. Even maximally stripped (`hSyn`, no `WPRE`, `49 bp` spA, no `GSG`, `130 bp` ITRs), it measures **4,867 bp** (**+167 bp** over 4.7 kb), inside the high-truncation / low-full-capsid zone. Dual-AAV split (`V1: O-P2A-S = 4,142 bp`; `V2: K iso2 = 3,482 bp`) retains full `hNrn1-PEC1`, `miniXon2G`, `WPRE3`, `bGH`, and `145 bp` ITRs, mirroring Life Biosciences' **`ER-100`** dual-vector AAV2 Tet-On design.
2. **`TH-REV-02 v4` (`sKL`/`KL1` Fc-Fusion) -- Lead Recommendation `[H]`:** **`hKL1 (Q9UEF7 aa 34-506)-(G4S)3-IgG1-LALA-LS Fc`** (~715 aa mono / ~78.7 kDa, **~157.3 kDa** dimer unglycosylated) is selected over full ectodomain `sKL` (`aa 34-981`, ~261.8 kDa dimer unglycosylated). Removing `KL2` (`aa 515-953`) abrogates canonical `FGF23-FGFR1c` coreceptor signaling and hypophosphatemia risk while improving CHO yield and SC viscosity for a target **Q2W-Q4W** PK window (`AT005` `3.5-6x` baseline inverted-U target `[H]`).

## Part 1 -- `TH-REV-01 v4` Exact AAV Packaging Budget (`ITR-to-ITR <= 4.7 kb`)

### 1.1 Verified Component Sizes (NCBI RefSeq / Primary Literature)

| Component | Accession / Source | aa | Exact nt / bp | Engineering Role |
|---|---|---:|---:|---|
| **`POU5F1` (OCT4A iso1)** | `NM_002701.6` / `NP_002692.2` | 360 | 1,080 (1,083 w/ stop) | Pioneer factor; exon 1 unique to OCT4A |
| **`SOX2` (MANE Select)** | `NM_003106.4` / `NP_003097.1` | 317 | 951 (954 w/ stop) | Single-exon intronless CDS |
| **`KLF4` (iso1, GKLFa)** | `NM_001314052.2` / `NP_001300981.1` | 513 | 1,539 (1,542 w/ stop) | Longer N-terminal isoform |
| **`KLF4` (iso2, shorter)** | `NM_004235.6` / `NP_004226.3` | 479 | 1,437 (1,440 w/ stop) | Saves **102 bp** vs. iso1 |
| **`P2A` / `T2A` / `E2A`** | Picornavirus 2A | 19/18/20 (+3 GSG) | 57/54/60 (+9 GSG) | Ribosome skipping (2A cleavage) |
| **`miniXon2` core** | `PMC11440066` (Chi et al., 2024) | -- | **445 bp** | LMI070 splice switch (vs. 1,193 bp Xon) |
| **`miniXon2G`** | `PMC11440066` | -- | **502-511 bp** | `445 bp` + `P2A` (57 nt) or `GSG-P2A` (66 nt) |
| **`hNrn1-PEC1`** | `IOVS 2026;67(4):18` / `PMC13077719` | -- | **757 bp** | RGC-selective (>83% RBPMS+), injury-resilient |
| **`hSyn` (Synapsin I)** | `PMC2783723` | -- | **468 bp** | Pan-neuronal standard (~469 bp rounded) |
| **`WPRE3`** | `PMC7352801` | -- | **247 bp** | Truncated enhancer (~6x boost) |
| **`bGH` / `SV40` / `spA`** | Standard rAAV / Levitt 1989 | -- | **225 / 135 / 49 bp** | Polyadenylation signals |
| **AAV2 ITRs (x2)** | WT / truncated | -- | **290 (`2x145`) / 260 (`2x130`)** | Packaging/replication hairpins |

**Core OSK ORFs (Python-verified):** `O-P2A-S-T2A-K1+stop` = **3,684 nt**; `O-P2A-S-T2A-K2+stop` = **3,582 nt**; `O-GSG*P2A-S-GSG*T2A-K2+stop` = **3,600 nt**.

### 1.2 Exact Python-Verified Construct Table

| Design | Cassette (ITR-to-ITR) | Total bp | vs 4.7kb | vs 4.9kb | Verdict |
|---|---|---:|---:|---:|---|
| **A1** | `ITR(145)-hNrn1-PEC1-miniXon2G(GSG)-OSK(iso1)-WPRE3-bGH-sp(12)-ITR(145)` | **5,744** | **+1,044** | **+844** | FAIL |
| **A2** | `ITR(145)-hNrn1-PEC1-miniXon2G(GSG)-OSK(iso2)-WPRE3-bGH-sp(12)-ITR(145)` | **5,642** | **+942** | **+742** | FAIL |
| **A3** | `ITR(145)-hNrn1-PEC1-miniXon2G(GSG)-OSK(iso2)-[no WPRE]-bGH-sp(12)-ITR(145)` | **5,395** | **+695** | **+495** | FAIL |
| **A4** | `ITR(145)-hSyn(468)-miniXon2G(GSG)-OSK(iso2)-WPRE3-SV40(135)-sp(12)-ITR(145)` | **5,263** | **+563** | **+363** | FAIL |
| **B1** | `ITR(145)-hNrn1-PEC1-miniXon2G(noGSG)-OSK(iso2,noGSG)-spA(49)-sp(6)-ITR(145)` | **5,186** | **+486** | **+286** | FAIL |
| **B2** | `ITR(145)-hSyn(468)-miniXon2G(noGSG)-OSK(iso2,noGSG)-spA(49)-sp(6)-ITR(145)` | **4,897** | **+197** | **-3** | NO-GO |
| **B3** | `ITR(130)-hSyn(468)-miniXon2G(noGSG)-OSK(iso2,noGSG)-spA(49)-sp(6)-ITR(130)` | **4,867** | **+167** | **-33** | NO-GO |
| **C1a** | **Dual V1:** `ITR(145)-hNrn1-PEC1-miniXon2G(GSG)-O-GSG*P2A-S-WPRE3-bGH-sp(12)-ITR(145)` | **4,142** | **-558** | **-758** | **PASS** |
| **C1b** | **Dual V2:** `ITR(145)-hNrn1-PEC1-miniXon2G(GSG)-K(iso2)-WPRE3-bGH-sp(12)-ITR(145)` | **3,482** | **-1,218** | **-1,418** | **PASS** |
| **C2** | No-switch: `ITR(145)-hSyn(468)-OSK(iso2,noGSG)-WPRE3-spA(49)-sp(12)-ITR(145)` | **4,648** | **-52** | **-252** | NO-GO* |
| **C3** | No-switch: `ITR(145)-hNrn1-PEC1-OSK(iso2,noGSG)-SV40(135)-sp(12)-ITR(145)` | **4,776** | **+76** | **-124** | NO-GO* |

*Constitutive `C2`/`C3` drop the `miniXon2G` safety switch (unacceptable reprogramming safety risk).

### 1.3 Construct Schematics

```text
[Design A2 -- FAIL: 5,642 bp (+942 bp over 4.7 kb)]
+------+----------+--------------+------+-------+-----+-------+------+-----+-----+------+------+
|ITR145|hNrn1-PEC1|miniXon2G(GSG)| OCT4 |GSG-P2A|SOX2 |GSG-T2A| KLF4 |WPRE3| bGH |sp(12)|ITR145|
|145bp |  757bp   |    511bp     |1080nt|  66nt |951nt|  63nt |1440nt|247bp|225bp| 12bp |145bp |
+------+----------+--------------+------+-------+-----+-------+------+-----+-----+------+------+

[Design C1a -- Dual-AAV Vector 1 -- PASS: 4,142 bp (-558 bp headroom)]
+------+----------+--------------+------+-------+---------+-----+-----+------+
|ITR145|hNrn1-PEC1|miniXon2G(GSG)| OCT4 |GSG-P2A|SOX2+stop|WPRE3| bGH |ITR145|
|145bp |  757bp   |    511bp     |1080nt|  66nt |  954nt  |247bp|225bp|145bp |
+------+----------+--------------+------+-------+---------+-----+-----+------+

[Design C1b -- Dual-AAV Vector 2 -- PASS: 3,482 bp (-1,218 bp headroom)]
+------+----------+--------------+-----------+-----+-----+------+
|ITR145|hNrn1-PEC1|miniXon2G(GSG)|KLF4 (iso2)|WPRE3| bGH |ITR145|
|145bp |  757bp   |    511bp     |  1440nt   |247bp|225bp|145bp |
+------+----------+--------------+-----------+-----+-----+------+
```

### 1.4 Fallback Architectures & `ER-100` Benchmark

- **Why `>4.7 kb` Fails CMC:** Above ~4.7 kb, rAAV packaging initiates from the 3' end and is truncated by nucleases once the capsid fills (`PMC8476707`, `PMC12207685`), creating partial genomes, depressed full-capsid %, and poor batch yield. `B2`/`B3` (4,867-4,897 bp) are unviable for GMP development.
- **Dual-AAV (`C1a+C1b`):** Keeps both vectors in the 3.0-4.4 kb sweet spot, retains `hNrn1-PEC1` specificity and `miniXon2G` safety gating, and allows tunable `O:S:K` stoichiometry. Trade-off: requires co-transduction and ~2x GMP vector lots.
- **Non-Viral modRNA / circRNA-LNP:** Bypasses the 4.7 kb ceiling with single-molecule transient expression (no chemical switch needed) and no anti-AAV nAb redosing barrier -- preferred backup for systemic delivery.
- **`ER-100` Benchmark (Life Biosciences):** Uses a **dual-vector AAV2 Tet-On system** (Vector 1 = rtTA transactivator; Vector 2 = Dox-inducible OSK; *DDW* Aug 2024). Phase 1 OAG/NAION escalated to **6x10^11 vg** (Life Biosciences pipeline, Oct 2026), validating that clinical OSK AAV requires dual-vector or non-viral RNA architecture.

## Part 2 -- `TH-REV-02 v4` Long-Acting `sKL`/`KL1` Fc-Fusion Construct Design

### 2.1 Verified Human alpha-Klotho (`KL`, UniProt `Q9UEF7`) Boundaries

Canonical **Isoform 1** (`Q9UEF7-1` / `NM_004795.4` / `NP_004786.2` / `CCDS9347.1`): **1,012 aa** (116,181 Da unglycosylated). Key natural variants: `KL-VS` (`F352V` / `rs9536314`, `C370S` / `rs9527025`) and `H193R` (`rs121908423`, impairs FGF23/FGFR1c signaling in HFTC3).

| Domain | aa Range (`Q9UEF7-1`) | Length | Structural / Functional Note |
|---|---|---:|---|
| Signal peptide | `1-33` | 33 aa | Cleaved in ER; mature N-term = `Glu34` |
| Ectodomain (`p-KL`/`sKL`) | `34-981` | 948 aa | ~109.8 kDa unglycosylated; 120-130 kDa glycosylated (`5334-KL`) |
| `KL1` (`GH1-1` + N-flank) | `34-506` (`KL1`: `57-506`) | 473 (450) | Lacks catalytic `Glu239`; anti-Wnt / anti-TGF-beta / anti-inflammatory |
| Linker | `507-514` | 8 aa | Connects `KL1` and `KL2` |
| `KL2` (`GH1-2`) | `515-953` | 439 aa | Lacks catalytic `Glu872`; **required for `FGFR1c` binding arm** |
| Transmembrane helix | `982-1002` | 21 aa | Single-pass type I membrane anchor |
| Cytoplasmic tail | `1003-1012` | 10 aa | Short intracellular domain |
| Isoform 2 (`Q9UEF7-2`) | `1-549` (mature `34-549`) | 549 (516) | Secreted splice variant; `535-549` replaced, `550-1012` absent |

### 2.2 `KL1`-Only vs. Full Ectodomain (`KL1+KL2`)

| Attribute | `KL1`-Only (`aa 34-506`) | Full `sKL` (`aa 34-981`) |
|---|---|---|
| `FGF23/FGFR1c` co-receptor | **Abrogated** (lacks `KL2` binding arm; `PMC6007875`) | **Retained** (active soluble co-receptor) |
| Phosphate / Vit-D risk | **Minimized** (no FGF23-driven phosphaturia) `[H]` | **Elevated** (lowers serum Pi in WT mice, `PMC6007875`) |
| FGF23-independent signals | Preserves Wnt, TGF-beta/TbetaRII, NF-kB modulation (`PMC11394293`) `[H]` | Both dependent & independent |
| Mass w/ IgG1-Fc (unglyco) | **~715 aa** (~78.7 kDa mono / **~157.3 kDa** dimer) | **~1,190 aa** (~130.9 kDa mono / **~261.8 kDa** dimer) |
| CMC / SC viscosity `[H]` | Lower aggregation, higher titer, better injectability | High MW (~262 kDa+), elevated viscosity risk |

**KL1-Only vs. Full-Length sKL Efficacy Caveat:** Recombinant KL1 alone enhanced cognition in mice at 10 ug/kg s.c. (Gupta S et al., *J Neurosci* 2022;42(19):4016-4025; `PMC9097772`), whereas NHP cognitive enhancement used the rhesus KL **full ectodomain**, NOT KL1-only (Castner SA et al., *Nat Aging* 2023;3(8):931-937; `PMC10432271`). Whether `hKL1-Fc` retains NHP/human cognitive potency (and inverted-U dynamics as a dimeric Fc fusion) remains an unproven `[H]` hypothesis.


### 2.3 Fc-Fusion & Half-Life Extension Options `[H]`

```text
[Lead Construct: TH-REV-02 v4 -- hKL1-(G4S)3-IgG1-LALA-LS Fc Homodimer (H)]
+------+---------------+--------+------+---------+---------+
|IgG SP|hKL1 (aa34-506)|(G4S)3  |Hinge | CH2     | CH3     |
|cleavd| (WT,no KL-VS) | 15 aa  |(IgG1)|L234A/235|M428L/434|
+------+---------------+--------+------+---------+---------+
                                  | (S-S homodimer)
```

| Format | Effector | FcRn / PK Mechanism | Trade-Offs (No Fabricated PK) |
|---|---|---|---|
| **IgG1-LALA-LS** *(Lead `[H]`)* | Silent | Enhanced pH-dependent FcRn | Strong stability, Protein A CMC, Q2W-Q4W SC fit (`PMC12239809`, `PMC11262234`) |
| **IgG1-LALA-YTE** | Silent | Enhanced FcRn | Clinically validated; minor thermal stability trade-off vs. `LS` |
| **IgG4-S228P** | Low (mouse mac active) | Native FcRn (~21 d mAb class) | Higher viscosity at high SC concentrations (`PMC11262234`) |
| **ABD / Nanobody** | None | HSA binding | Smaller (~65-70 kDa mono), potential CNS advantage `[H]`; no Protein A capture |

**Orientation & Literature Gap:** N-terminal `KL1-(G4S)3-Fc` protects the mature `Glu34` N-terminus and buffers the `Phe506` junction; use WT sequence (non-`KL-VS`). **No peer-reviewed 2022-2026 human Phase 1 PK dataset exists for `KL1`-Fc or `sKL`-Fc**; Q2W-Q4W SC dosing remains `[H]` pending cynomolgus PK and `AT005` `3.5-6x` inverted-U PD validation.

## Axis 1 / Axis 2 Impact & Governance

- **Axis 1 (Cost/Scale & CMC):** Preserves `AT005=f5815f2` baselines. Dual-AAV (`C1`) doubles upstream lots vs. single-AAV (unfeasible >4.7 kb) but rescues full-capsid % and yield. `KL1`-Fc (~157 kDa) simplifies CHO/SC CMC vs. `sKL`-Fc (~262 kDa).
- **Axis 2 (Safety/Translation):** Dual-AAV preserves `miniXon2G` safety gating; `KL1`-only eliminates systemic FGF23/phosphate-wasting toxicity `[H]`.
- **`L-006`/`L-022`/`L-033`:** Primary DB coordinates + Python math (`L-006`); unvalidated PK/efficacy flagged `[H]` (`L-022`); `VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)` (`L-033`).
- **Queue for `AT007+`:** (1) `C1a/C1b` co-transduction stoichiometry (`1:1` vs `2:1`) and `miniXon2G` leakiness assay in human iPSC-RGCs; (2) `KL1`-Fc vs `sKL`-Fc FGFR1c/FGF23 p-ERK silence + cynomolgus SC PK; (3) `circRNA-LNP` backup optimization.

## Verified Primary Sources

- [Chi et al., *Cell Rep Methods* 2024;4(9):100842 (`PMC11440066` / `PMID:39236714`) -- `miniXon2` (445 bp)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11440066/)
- [Talla et al., *IOVS* 2026;67(4):18 (`PMC13077719` / `doi:10.1167/iovs.67.4.18`) -- `hNrn1-PEC1` (757 bp)](https://iovs.arvojournals.org/article.aspx?articleid=2811703)
- [Short Promoters in Viral Vectors (`PMC2783723`) -- `hSyn` (468 bp)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2783723/)
- [rAAV Vectors Review (`PMC7352801`) -- `WPRE3`, `bGH`, `SV40` pA](https://pmc.ncbi.nlm.nih.gov/articles/PMC7352801/)
- [rAAV Genome Packaging (`PMC8476707`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8476707/) & [AAV Heterogeneity (`PMC12207685`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12207685/)
- [Life Biosciences `ER-100` Dual-Vector AAV2 Tet-On (*DDW*, Aug 2024)](https://www.ddw-online.com/using-gene-therapy-to-live-longer-healthier-lives-31211-202408/)
- [Life Biosciences Pipeline (`ER-100`)](https://www.lifebiosciences.com/pipeline/)
- [UniProtKB `Q9UEF7` (`KLOT_HUMAN`)](https://www.uniprot.org/uniprotkb/Q9UEF7/entry)
- [Chen et al., *Nature* 2018 (`PMC6007875`) -- `alphaKlotho-FGFR1c-FGF23`](https://pmc.ncbi.nlm.nih.gov/articles/PMC6007875/)
- [FGF-23 & alpha-Klotho Functions (`PMC6258326`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6258326/)
- [Anti-Inflammatory Role of Klotho (`PMC11394293`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11394293/)
- [Antibody Fc Engineering (`PMC12239809`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12239809/)
- [IgG1/IgG4 S228P Viscosity & YTE/LS (`PMC11262234`)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11262234/)
- [R&D Systems Human Klotho (`aa 34-981`, `5334-KL`)](https://www.bio-techne.com/p/proteins-enzymes/recombinant-human-klotho-aa-34-981-protein-cf_5334-kl)
- [Gupta S et al., *J Neurosci* 2022;42(19):4016-4025 (`doi:10.1523/JNEUROSCI.2458-21.2022`; `PMID:35428698` / `PMC9097772`) -- recombinant KL1 alone enhanced cognition in mice (10 ug/kg s.c.)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9097772/)
- [Castner SA et al., *Nat Aging* 2023;3(8):931-937 (`doi:10.1038/s43587-023-00441-x`; `PMID:37400721` / `PMC10432271`) -- NHP cognitive enhancement used rhesus KL full ectodomain, NOT KL1-only](https://pmc.ncbi.nlm.nih.gov/articles/PMC10432271/)

**Boundary / Hash Check:** `RULES_TEMPLATE.md=c0ba358`, `Track 3=3d98b34`, `AT001=d532447`, `AT002=284735a`, `AT003=baca73b`, `AT004=8b7b242`, `AT005=f5815f2`, `AT006=9adda2e`
