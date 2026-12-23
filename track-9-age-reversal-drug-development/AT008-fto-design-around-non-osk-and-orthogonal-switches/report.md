# Track 9 — AT008: FTO Design-Around Architectures — Non-OSK Reprogramming, Orthogonal Switches & Non-Klotho Rejuvenation (`TH-REV-01 v5` & `TH-REV-02 v5`)

**Status:** VERIFIED (Independent Final Re-Audit Passed · December 2026) | **Date:** 2026-12-23
**Path:** `track-9-age-reversal-drug-development/AT008-fto-design-around-non-osk-and-orthogonal-switches/report.md`  
**Disclaimer (Non-Legal Advice):** *Factual R&D and public patent-whitespace mapping only—not legal advice or a formal FTO opinion. Commercial/clinical execution requires licensed patent counsel.*  
**Bias & Evidence (`L-006`/`L-022`/`L-033`):** Primary sources only; preprints explicitly flagged; negative/safety data included. `[H]` = hard-evidenced baseline; `[G]` = conditional post-Stage-0-gate target.  
**Boundary / Hash Check Line:** `RULES_TEMPLATE.md=c0ba358` | `Track 3=3d98b34` | `AT001=d532447` | `AT002=284735a` | `AT003=baca73b` | `AT004=8b7b242` | `AT005=f5815f2` | `AT006=099133f` | `AT007=1f33f38` | Pending/Preprints: `bioRxiv 2025.06.05.657370` (SB000), `bioRxiv 2026.01.13.699211` (2c), `NAR 2026 gkag702` (`Tet_splice_apdimer_2`), `Cell 2026` (`PMID:41713415`), `NCT04774952` (`RMC-5552`).

## Executive Summary

`AT007` (`1f33f38`) flagged three blocking IP zones: Harvard/Life Bio **`WO2020069373A1`** (OSK), CHOP **`US20230340498A1` / `WO2023225160A1`** (`miniXon2`/`LMI070`), and NYU **`US12227777B2`** (active, adj. exp. 2042-05-23) + UC **`US10864256B2`** (`KL1-Fc` cognition). `AT008` proposes two FTO-cleaner `v5` leads:

- **`TH-REV-01 v5 [H]`:** Single-AAV **`hFOXO3` (673 aa / 2,022 bp CDS) + `Tet_splice_apdimer_2` (~250 bp RNA-only riboswitch, est.)** = **`3,512 bp`** total (`1,188 bp` headroom ≤4.7 kb), eliminating `AT006`'s dual-AAV penalty (`4,142 + 3,482 bp`), OSK, and `LMI070`. Honest trade-off: `-3 pt` Ax2 (`73 → 70`), `Ax1 = 53` (`T3`).
- **`TH-REV-02 v5 [H]`:** Engineered soluble **`hGPLD1` (840 aa / 2,523 bp CDS; Fc-free or liver-AAV `4,013 bp`) + pulsed `mTORC1`-selective `RMC-5552`-class** — acts on luminal brain-endothelial `TNAP` **without crossing the BBB**, bypassing `KL1-Fc` IP and `PF4` HIT/thrombosis risk, though facing pending UC Regents `GPLD1` claims (`US20220118060A1` / `PCT/US2020/016549` / `EP20752592.4A`). `Ax1 = 54` (`T3`), `Ax2 = 72`.
- **Audit Gate Note:** Neither `v5 [H]` baseline clears **`T2` (`Ax1 ≥ 55`)** until Stage 0 data and formal FTO counsel review are completed; `[G]` scores below remain strictly **conditional post-Stage-0-gate targets**.

## Part 1 — Bypassing `WO2020069373A1` (OSK) & `US20230340498A1`/`WO2023225160A1` (`LMI070`)

### 1.1 Non-OSK Partial Reprogramming Factors & Human CDS Lengths

Canonical UniProt lengths; CDS incl. stop = `(aa + 1) × 3 bp`. *(OSK benchmark: `POU5F1`/OCT4 `360 aa / 1,083 bp` + `SOX2` `317 aa / 954 bp` + `KLF4` `513 aa / 1,542 bp` = `3,579 bp` CDS alone → forces dual-AAV in `AT006`.)*

| Factor / Set | Status (2022–2026) | CDS (nt incl. stop) | Single-AAV (≤4.7 kb)? | Risk / `L-022`/`L-033` Flag |
| :--- | :--- | :---: | :---: | :--- |
| **`hFOXO3`** *(v5 lead)* | Peer-reviewed TF (`O43524`) | **673 aa / 2,022 bp** | **YES (`3,512 bp`)** | No peer-reviewed true epigenetic age-reversal data in aged mammalian RGCs (stress-resistance/neuroprotection evidence only) |
| **`hASCL1`** *(comparator)* | Pioneer neurogenic TF (`P50553`) | **236 aa / 711 bp** | **YES (`2,201 bp`, scAAV)** | Cell-identity shift risk outside target glia |
| **`hREST`** *(comparator)* | Neuroprotective repressor (`Q13127`) | 1,097 aa / 3,294 bp | NO (`4,784 bp` est.) | Over ssAAV limit w/ promoter+switch+pA |
| **`SB000`** *(Shift Bio)* | **PREPRINT** (`bioRxiv 2025.06.05.657370`) | **Undisclosed** | Unknown | Watch-list only; no disclosed sequence |
| **Chemical `2c`/`6C`/`7c`** | *Aging* 2023 (`PMID:37437248`) + **PREPRINT** `2c` (`bioRxiv 2026.01.13.699211`) | N/A (small mol.) | N/A | **`PMID:41589348` (2026):** *in vivo* **lipid-droplet toxicity** |
| **NewLimit `NLMT-cx0001`** | Public research site (2025) | Undisclosed multi-TF | N/A | Proprietary; monitor 2027 IND target |

### 1.2 Orthogonal Non-`Xon` / Non-`LMI070` Gene Switches

| Switch Class | System & Primary Source | Size (bp) | Control / Leakiness | Ocular PK & Ligand Safety | Immunogenicity | IP Whitespace |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **RNA Riboswitch** *(v5)* | **`Tet_splice_apdimer_2`** (*NAR* 2026, `PMID:42446938`) | **~180–250** (est. `250`) | **>300-fold** ON/OFF; low basal leak | *NAR* 2026 (54(13):gkag702, Hedwig et al., pub. July 14, 2026) tested **tetracycline** (not doxycycline) in **mouse liver** (no ocular *in vivo* proof); reported **`EC50` = 23.1 µM** for `Tet_splice_apdimer_1` (no `EC50` attributed to `Tet_splice_apdimer_2`) | **Minimal** (RNA-only) | **Patented / Pending — WO2026180727A1 (Boehringer Ingelheim / Univ. Konstanz, SEQ ID NO: 4)** |
| **−1 PRF Switch** | `Y362`/`Y387` (*NAR* 2026, `gkag426`) | ~150–300 | High ON; `EC50` 0.5–0.7 µg/mL | Within FDA oral Tet range (1–5 µg/mL) | Minimal (`DD` adds tag) | Newer academic |
| **`IKZF3` ZF2 Degron** | `25 aa` ZF (`PMC10885662`, `WO2021188286A2`) | **~75** | Rapid tunable degradation | IMiD teratogenicity liability | Low (human ZF) | **Moderate** (`WO2021188286A2`) |
| **`dTAG` Degron** | `FKBP12(F36V)` (`PMC6295913`, `US20220098251A1`) | ~324 (108 aa) | Very tight knock-down | Bespoke PROTAC; poor ocular data | Low (human mutant) | **Mod–High** (`US20220098251A1`) |
| **`SMASh` Tag** | HCV NS3pro-NS4A + asunaprevir (`PMC10885662`) | ~850–900 | Strong shutoff | Limited CNS/ocular PK | **High** (HCV viral epitopes) | Published, viral risk |
| **Risdiplam Splicing** | *SMN2* mini-exon (`PMC12701963`, `WO2021158999A1`) | ~200–400 | Clinical precedent | Strong oral/CNS exposure | Low (human motif) | **Crowded/High** |

### 1.3 Single-AAV Packaging Budget & `TH-REV-01 v5` Lead

`2× AAV2 ITR (290)` + `hSyn/EF1α-short (470)` + `Tet_splice_apdimer_2 (250 bp; est., verify against WO2026180727A1 SEQ ID NO: 4)` + `hFOXO3 CDS (2,022)` + `WPRE3/pA (480)` = **`3,512 bp`** (**PASS**, `1,188 bp` headroom under `4,700 bp`). *`hASCL1` comparator = `2,201 bp` (fits even scAAV ~2.3 kb). RefSeq / UniProt IDs: `FOXO3` (`NM_001455.4`/`NM_201559.3`, `O43524`), `ASCL1` (`NM_004316.3`, `P50553`), `GPLD1` (`NM_001503.3`, `P80108`).*  
**Stage 0 Gate:** (1) Aged human iPSC-RGC screen comparing `hFOXO3` vs. `hASCL1` vs. `-1 PRF Y387` (epigenetic clock, survival, zero pluripotency); (2) ocular Tet PK/leakiness titration; (3) re-evaluate `SB000` only if sequence is peer-reviewed.

## Part 2 — Bypassing `US12227777B2` (NYU) & `US10864256B2` (UC `KL1-Fc`)

| Candidate | Primary Evidence (2022–2026) | Mechanism & Breadth | IP Whitespace (vs. `KL1-Fc`) | Liabilities (`L-022`/`L-033`) |
| :--- | :--- | :--- | :--- | :--- |
| **`hGPLD1`** *(v5 lead)* | Horowitz *Science* 2020; **Bieri *Cell* 2026 (`PMID:41713415`)** | Cleaves vascular **`TNAP`**, tightens BBB, rescues memory & lowers Aβ ~25% (5xFAD) **without BBB crossing** | **Bypasses Klotho IP (`US12227777B2`/`US10864256B2`), but faces UC Regents pending GPLD1 composition/method claims (`US20220118060A1` / `PCT/US2020/016549` / `EP20752592.4A` — Villeda/Horowitz/Fan)** | **No NHP or human causal rejuvenation data.** `PMC12181451` (`NCT04645134`): endogenous human plasma `GPLD1` null vs. cognition (`p=0.751`); secondary negative signal: higher GPLD1 correlated with *poorer* processing speed (`r = 0.461, p = 0.027`) |
| **`PF4`/`CXCL4`** | Schroer *Nature* 2023 (`PMID:37587343`); Park *Nat Aging* 2023 (`PMID:37587231`) | Immune reset & `CXCR3` synaptic plasticity | Downstream of Klotho (`Park 2023`) | **HIT / thrombosis risk**; tetramer CMC |
| **`Urolithin A`** | Singh *Cell Rep Med* 2022; Liu *JAMA Netw Open* 2022 (`GRN 000791`) | `PINK1`/Parkin muscle mitophagy (10–12% strength gain) | Commodity supplement (weak CoM) | Weak direct cognition/multi-organ reset |
| **KL inducers / PROTACs** | `DT2216` blocked by `US12118414B2` (`AT007`) | Senolysis / endogenous KL upregulation | High risk / potential method overlap | Needs formal claim-charting |

**Selected Lead — `TH-REV-02 v5 [H]`:** Engineered soluble **`hGPLD1` (`840 aa / 2,523 bp`, `P80108`; Fc-free OR liver-AAV `4,013 bp` w/ `Tet_splice_apdimer_2`) + pulsed bi-steric `mTORC1`-selective `RMC-5552`-class** (`NCT04774952`, `PMC12666311`; ~40-fold mTORC1/mTORC2 selectivity, **4%** clinical hyperglycemia). Zero overlap with `MF-300` (`15-PGDH`) or `KL1-Fc`.  
**Stage 0 Gate:** (1) Plasma `TNAP`-cleavage PD assay bridging the `PMC12181451` human-observational gap; (2) Fc-free recombinant vs. liver-AAV `hGPLD1` (± pulsed `RMC-5552` analogue) on BBB permeability, cognition, and coagulation/liver safety.

## Part 3 — Dual-Axis Scoreboard (`AT004+` Revised Rubric)

**Axis 1 (Evidence, 100 pts; T1 ≥75, T2 55–74, T3 <55):** `HO(30)` | `BR(20)` | `Sf(20)` | `CMC(20)` | `Im(10)`  
**Axis 2 (Efficacy/Design, 100 pts):** `ES(30)` | `DD(20)` | `DP(20)` | `TI(15)` | `PD(10)` | `Δ(5)` *(Baselines verbatim from `AT005=f5815f2`.)*

| Candidate / Benchmark | Tier | HO(30) | BR(20) | Sf(20) | CMC(20) | Im(10) | **Ax1** | ES(30) | DD(20) | DP(20) | TI(15) | PD(10) | Δ(5) | **Ax2** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A: #1 ER-100 (`NCT07290244`)** | T2 | 21 | 12 | 12 | 13 | 8 | **66** | 24 | 17 | 13 | 11 | 8 | 5 | **78** |
| **A: TH-REV-01 v4 `[H]`** (`AT005`) | T3 | 13 | 11 | 12 | 10 | 7 | **53** | 21 | 15 | 16 | 12 | 6 | 3 | **73** |
| **A: TH-REV-01 v4 `[G]`** (`AT005`) | T2 | 21 | 15 | 16 | 12 | 9 | **73** | 25 | 17 | 17 | 13 | 7 | 4 | **83** |
| **A: TH-REV-01 v5 `[H]`** *(FOXO3+Tet)* | T3 | 11 | 10 | 13 | 13 | 6 | **53** | 18 | 16 | 17 | 12 | 5 | 2 | **70** |
| **A: TH-REV-01 v5 `[G]`** *(cond. target)* | T2 | 19 | 14 | 17 | 15 | 8 | **73** | 23 | 18 | 18 | 13 | 7 | 4 | **83** |
| **B: #1 MF-300 (`NCT07921420`)** | T2 | 20 | 14 | 15 | 17 | 8 | **74** | 21 | 15 | 17 | 11 | 8 | 5 | **77** |
| **B: TH-REV-02 v4 `[H]`** (`AT005`) | T3 | 14 | 12 | 12 | 9 | 7 | **54** | 22 | 15 | 14 | 11 | 6 | 3 | **71** |
| **B: TH-REV-02 v4 `[G]`** (`AT005`) | T2 | 22 | 16 | 15 | 11 | 9 | **73** | 26 | 17 | 15 | 12 | 7 | 4 | **81** |
| **B: TH-REV-02 v5 `[H]`** *(GPLD1+mTORC1)* | T3 | 12 | 12 | 13 | 10 | 7 | **54** | 21 | 16 | 15 | 12 | 5 | 3 | **72** |
| **B: TH-REV-02 v5 `[G]`** *(cond. target)* | T2 | 20 | 16 | 16 | 12 | 9 | **73** | 25 | 17 | 16 | 13 | 7 | 4 | **82** |

### IP-vs-Potency Trade-Off (`v4 [H]` → `v5 [H]`)

| Program | Bypassed IP | Ax1 Δ | Ax2 Δ | Trade-Off Verdict |
| :--- | :--- | :---: | :---: | :--- |
| **`TH-REV-01`** | `WO2020069373A1`, `US20230340498A1`/`WO2023225160A1` | **`0`** (`53→53`) | **`-3`** (`73→70`) | Costs `HO -2, ES -3` (no OSK full reset); gains **`CMC +3` single-AAV (`3,512 bp`)** & `Sf +1` (no pluripotency/branaplam off-target; capped at `T3` pending ocular Tet PK & `WO2026180727A1` FTO review). |
| **`TH-REV-02`** | `US12227777B2`, `US10864256B2` | **`0`** (`54→54`) | **`+1`** (`71→72`) | Minor `ES -1, HO -2`; gains **`Sf +1`, `DP +1` (no BBB crossing)** & avoids `PF4` HIT/thrombosis and `KL1-Fc` dimer CMC (capped at `T3` pending NHP/human data & UC `GPLD1` FTO review). |

## Verified Primary Sources

- Patents: [`WO2020069373A1`](https://patents.google.com/patent/WO2020069373A1/en) (Harvard OSK), [`US20230340498A1`](https://patents.google.com/patent/US20230340498A1/en) & [`WO2023225160A1`](https://patents.google.com/patent/WO2023225160A1/ja) (CHOP `miniXon`/`LMI070`), [`US12227777B2`](https://patents.google.com/patent/US12227777B2/en) (NYU α-Klotho), [`US10864256B2`](https://patents.google.com/patent/US10864256B2/en) (UC Klotho), [`US20220098251A1`](https://patents.google.com/patent/US20220098251A1/en) (`dTAG`), [`WO2021188286A2`](https://patents.google.com/patent/WO2021188286A2/en) (`IKZF3` ZF), [`WO2021158999A1`](https://patents.google.com/patent/WO2021158999A1/en) (risdiplam/SMN2), [`WO2026180727A1`](https://patents.google.com/patent/WO2026180727A1/en) (Boehringer Ingelheim / Univ. Konstanz `Tet_splice_apdimer_2`, SEQ ID NO: 4), [`US20220118060A1`](https://patents.google.com/patent/US20220118060A1/en) (UC Regents `GPLD1` / `PCT/US2020/016549` / `EP20752592.4A`).
- Switches: [`PMID:42446938`](https://pubmed.ncbi.nlm.nih.gov/42446938/) / [`NAR gkag702`](https://academic.oup.com/nar/article/54/13/gkag702/8733977), [`NAR gkag426`](https://academic.oup.com/nar/article/54/9/gkag426/8672757), [`PMC6295913`](https://pmc.ncbi.nlm.nih.gov/articles/PMC6295913/), [`PMC10885662`](https://pmc.ncbi.nlm.nih.gov/articles/PMC10885662/), [`PMC12701963`](https://pmc.ncbi.nlm.nih.gov/articles/PMC12701963/).
- Reprogramming: [`PMID:37437248`](https://pubmed.ncbi.nlm.nih.gov/37437248/), [`PMC10373966`](https://pmc.ncbi.nlm.nih.gov/articles/PMC10373966/), [`PMID:41589348`](https://pubmed.ncbi.nlm.nih.gov/41589348/) / [`PMC12835892`](https://pmc.ncbi.nlm.nih.gov/articles/PMC12835892/), [`bioRxiv 2026.01.13.699211`](https://www.biorxiv.org/content/10.64898/2026.01.13.699211.full) (preprint), [`bioRxiv 2025.06.05.657370`](https://www.biorxiv.org/content/10.1101/2025.06.05.657370v1) (preprint).
- Non-Klotho & mTORC1: [`PMID:41713415`](https://pubmed.ncbi.nlm.nih.gov/41713415/) (`GPLD1` *Cell* 2026), [`PMC12181451`](https://pmc.ncbi.nlm.nih.gov/articles/PMC12181451/) (`NCT04645134` null), [`PMID:37587343`](https://pubmed.ncbi.nlm.nih.gov/37587343/) (`PF4` *Nature* 2023), [`PMID:37587231`](https://pubmed.ncbi.nlm.nih.gov/37587231/) (Klotho-PF4 *Nat Aging* 2023), [`PMC12666311`](https://pmc.ncbi.nlm.nih.gov/articles/PMC12666311/) (`RMC-5552` `NCT04774952`), [`PMC13440176`](https://pmc.ncbi.nlm.nih.gov/articles/PMC13440176/) (urolithin A).
