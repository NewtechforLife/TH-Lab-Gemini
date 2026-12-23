# AT009 — Clean-FTO Novel Modalities & Target Discovery (Track 9)

**Status:** VERIFIED (Independent Audit Passed with Minor Corrections Applied · December 2026)  
**Path:** `track-9-age-reversal-drug-development/AT009-clean-fto-novel-modalities-and-target-discovery/report.md`  
**Date:** 2026-12-23  
**Boundary/Hash Check:** `RULES_TEMPLATE.md=c0ba358`, `Track 3=3d98b34`, `AT001=d532447`, `AT002=284735a`, `AT003=baca73b`, `AT004=8b7b242`, `AT005=f5815f2`, `AT006=099133f`, `AT007=1f33f38`, `AT008=345d65a`, `AT009=2e1513e`  
**Rubric (`AT004+`):** Axis 1 (`30/20/20/20/10`=100) | Axis 2 (`30/20/20/15/10/5`=100). Paper-stage `[H]` designs are strictly capped at **Axis 1 ≤54 (`T3`)**.

> **Non-Legal-Advice Disclaimer:** Patent references reflect targeted public screening (Google Patents/WIPO/USPTO) and are **not** a formal Freedom-to-Operate (FTO) legal opinion or legal advice. Retain patent counsel before synthesis, vector build, or IND-enabling work.

> **Governance (`L-006` / `L-022` / `L-033`):** `L-006` patent-first verification precedes any "open/clean" label; `L-022` penalizes injury-only (`EZH2`) and NAD+ surrogate-heavy (`CD38`/`78c`) evidence; `L-033` enforces safety gating for innate-immunity suppression (`cGAS-STING`), oncogene leakage (`EZH2`), and sex-dimorphic toxicity (`78c`).

## Executive Picks

- **Lead Ocular FTO-First (`AT009-O1 [H]`):** Self-extinguishing non-viral transient RNA pulse (`LNP-mRNA`, zero small-molecule switch) — **52 (`T3`) / 68**. Avoids the `miniXon2` / `Tet-Off` switch estate (`WO2026180727A1`) via pure PK-gated cytoplasmic decay, though `OSK` cargo method patents (`US12409207B2`, `WO2020069373A1`) require a non-OSK payload or license.
- **Lead Systemic FTO-First (`AT009-S2 [H]`):** Reversible non-covalent `cGAS-STING` / inflammaging modulator (distinct from `H-151` covalent scaffold) — **52 (`T3`) / 73**. Beats `TH-REV-02 v4 [H]` (`54/71`) and `v5 [H]` (`54/72`) on Axis 2 via oral small-molecule manufacturability; requires pulsed dosing to manage antiviral/anti-tumor infection risk (`L-033`).
- **Blocked/Encumbered Benchmarks:** Anti-`IL-11` mAb (`Widjaja 2024`, `+22.5%` M / `+25%` F median lifespan) scores **54 / 71** but is heavily blocked (Boehringer Ingelheim, VVB Bio, Mabwell→**Calico** `9MW3811`). Chemical reprogramming (`WO2025006954A2`, Harvard) and `CMA`/`LAMP2A` (`US11834424B2`, Einstein/Life Bio) carry active patents.

---

## Part 1 — Ocular / CNS Reversal Beyond `OSK` & `miniXon2`

### 1.1 `AT009-O1 [H]` — Self-Extinguishing Non-Viral Transient RNA (`LNP-mRNA`, Zero Switch) **[LEAD]**
- **Mechanism:** Cytoplasmic, non-integrating modified mRNA (e.g., N1-methylpseudouridine) in retinal-tropic LNPs replaces AAV-DNA + `Tet_splice_apdimer_2` / `miniXon2` / doxycycline. Self-extinguishes via native mRNA decay (**pure PK-gated pulse**).
- **Evidence (2022–2026):** Intravitreal mouse LNP-mRNA / `saRNA` study (`J Control Release` Sep 2025, `PMID: 40659060`) flagged retinal delivery efficiency and ocular immunogenicity as key unresolved bottlenecks. Non-ocular `OSK` mRNA-LNP attenuated liver fibrosis (*J Control Release* Dec 2025, 390:114569), yet **aged-mammal RGC vision-restoration parity with `ER-100` remains unproven**.
- **Patents:** *Switch-open* (avoids `WO2026180727A1`). *Cargo-constrained:* `US12409207B2` (Sinclair & Lu, granted 2025-09-09; `WO2020069373A1` family) covers OSK aging-reversal/ocular regeneration methods; `WO2023288285A1` covers mixed `saRNA` `OSK`/`OSKM` cocktails. Full FTO requires pairing this LNP-mRNA pulse with a **non-OSK cargo** or license.
- **Score:** Axis 1 `16+11+10+10+5 = 52 (T3)` | Axis 2 `20+12+15+9+8+4 = 68`.

### 1.2 `AT009-O2` — Chemical Partial Reprogramming (`Yang 2023` 6C / `Schoenfeldt 2025` 2C)
- **Evidence:** `Yang et al.` (*Aging* Jul 2023, `PMID: 37437248`, `PMC10373966`) reversed transcriptomic age in human cells via 6 chemical cocktails (NCC assay). `Schoenfeldt et al.` (*EMBO Mol Med* Aug 2025, `PMID: 40588563`, `PMC12340157`) extended *C. elegans* lifespan with a 2-chemical combo. **Gap (`L-022`):** Zero aged-mammal ocular/RGC vision-restoration data.
- **Patents:** **Blocked (Method of Use)** — Harvard University filed **`WO2025006954A2`** (priority 2023-06-30; pub 2025-01-02; incl. `EP4735120A2`, `KR1020267002634A` / `KR20260047564A`) claiming chemically induced reprogramming to reverse cellular aging.
- **Score:** Axis 1 `13+12+6+9+4 = 44 (T3)` | Axis 2 `21+17+18+5+7+5 = 73`.

### 1.3 `AT009-O3` — Non-OSK Epigenetic / Axon Regeneration (`EZH2` / `TET1`-`DNMT`)
- **Evidence:** `EZH2` overexpression drives optic nerve axon regeneration via H3K27me3 repression (`Lingo3`, `Omg`, `Wfdc1`) and methylation-independent pathways (`Jun`, `Npy`, `Igf1`; `Crhbp`/`Slc6a13`) (*J Clin Invest* 2023/2024, `PMID: 38015636`, `PMC10849760`). `TET1`/`TET2` remain required for OSK demethylation (`PMC7752134`). **Gap (`L-022`/`L-033`):** Injury-only (ONC) regeneration—no aged-mammal methylation clock reset or natural-aging vision recovery; oncogenic `EZH2` risk caps safety.
- **Patents:** Granted Chinese patent **`CN115957311B`** claims `EZH2` for optic nerve myelin regeneration. No blocking US/EP patent for natural-aging ocular reversal identified in targeted search (not a formal FTO opinion).
- **Score:** Axis 1 `12+5+11+8+4 = 40 (T3)` | Axis 2 `15+13+14+10+7+4 = 63`.

---

## Part 2 — Systemic Multi-Organ Reversal

### 2.1 `AT009-S1` — Anti-`IL-11` mAb (`X203` / `9MW3811` / `BI 765423`) **[IP BLOCKED]**
- **Evidence:** `Widjaja et al.` (*Nature* Aug 2024, `PMID: 39020175`, `PMC11291288`) showed `Il11` KO extends lifespan **+24.9%**; anti-IL-11 initiated at 75 weeks improved metabolism/muscle/frailty and extended **median lifespan +22.5% (males) / +25% (females)**. Capped at `T3 (54)` pending independent multi-lab aging replication and human aging endpoints.
- **Patents:** **Heavily Blocked** — Duke-NUS/Enleofen (`US11339216B2`, `WO2018109174`, `WO2018109170` → **Boehringer Ingelheim** `BI 765423`; `WO2021255182A1` → **VVB Bio**); healthspan filing `CN116829583A`. On June 26, 2025, **Mabwell** granted **Calico Life Sciences** exclusive ex-Greater China rights to Phase I **`9MW3811`**.
- **Score:** Axis 1 `18+8+14+10+4 = 54 (T3)` | Axis 2 `23+17+16+3+9+3 = 71` (IP `3/15`).

### 2.2 `AT009-S2 [H]` — Reversible `cGAS-STING` Modulator (Non-`H-151` Scaffold) **[LEAD]**
- **Evidence:** `Gulen et al.` (*Nature* Aug 2023, `PMID: 37532932`, `PMC10412454`) showed `H-151` STING inhibition in naturally aged mice attenuated peripheral/CNS microglial inflammation, protected neurons, and improved physical/cognitive function.
- **Safety (`L-033`):** Chronic suppression impairs host antiviral and anti-tumor DNA-sensing immunity; mandates **intermittent/pulsed dosing, reversible PK, and IFN/cGAMP biomarker gating**.
- **Patents:** Specific scaffolds covered (`US12404261B2` / `US20230085472A1` Novartis cGAS; `EP4608830A1` STING antagonist; `WO2025233174A1` cGAS inhibitor (benzimidazole derivatives) — Boehringer Ingelheim International GmbH; `WO2020227159A2` citing `H-151`). **No single blocking patent identified in targeted search preventing a distinct reversible non-covalent scaffold** for pulsed inflammaging reset (not a formal FTO opinion).
- **Score:** Axis 1 `16+9+13+9+5 = 52 (T3)` | Axis 2 `17+17+17+10+8+4 = 73`. Note: Gulen et al. (2023) tested covalent **H-151** (not a reversible scaffold), so the `73` Axis 2 score reflects *oral small-molecule CMC tractability* pending in vivo aged-mammal validation of a reversible series.

### 2.3 `AT009-S3` — `CMA` / `LAMP2A` Activators (`CA` Derivatives)
- **Evidence:** `Bourdenx et al.` (*Cell* May 2021, `PMID: 33891876`, `PMC8152331`) showed `CA` (RARα antagonist boosting `LAMP2A`) ameliorated proteostasis collapse in two AD mouse models; **no chronological multi-organ lifespan extension proven yet**.
- **Patents:** **Encumbered** — **`US11834424B2`** (granted 2023-12-05, Albert Einstein College of Medicine; Cuervo & Gavathiotis; Selphagy/**Life Biosciences**) claims Formula I `CMA` modulators incl. `CA39`/`CA77` analogs.
- **Score:** Axis 1 `14+7+11+8+4 = 44 (T3)` | Axis 2 `20+16+17+5+7+4 = 69`.

### 2.4 `AT009-S4` — `CD38` Inhibition (`78c`) **[FILTERED: `L-022` & TOXICITY]**
- **Evidence:** `Peclat et al.` (*Aging Cell* Mar 2022, `PMC9009115`) showed oral `78c` extended **male** lifespan ~10%, **but caused major side effects / no net longevity benefit in females**. Broad CD38 hype leans heavily on NAD+ surrogate boosting (`L-022`).
- **Patents:** **`US20240131047A1`**, **`WO2025133367A1`**, plus Mayo Clinic CD38 patents licensed to Elysium Health.
- **Score:** Axis 1 `13+9+11+8+4 = 45 (T3)` | Axis 2 `15+17+17+6+7+4 = 66`.

---

## Part 3 — Consolidated Dual-Axis Comparison & IP Matrix

### 3.1 Scoring Table (`AT004+` Rubric — Sums Verified)

| Candidate | Domain | Tier | Axis 1 (`30/20/20/20/10`) | A1 | Axis 2 (`30/20/20/15/10/5`) | A2 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `ER-100` *(AT005/008 baseline)* | Ocular | T2 | preserved baseline | **66** | preserved baseline | **78** |
| `MF-300` *(AT005/008 baseline)* | Systemic | T1/T2 | preserved baseline | **74** | preserved baseline | **77** |
| `TH-REV-01 v4 [H]` *(AT005/008)* | Ocular | T3 | preserved baseline | **53** | preserved baseline | **73** |
| `TH-REV-01 v5 [H]` *(AT008)* | Ocular | T3 | preserved baseline | **53** | preserved baseline | **70** |
| `TH-REV-02 v4 [H]` *(AT005/008)* | Systemic | T3 | preserved baseline | **54** | preserved baseline | **71** |
| `TH-REV-02 v5 [H]` *(AT008)* | Systemic | T3 | preserved baseline | **54** | preserved baseline | **72** |
| **`AT009-O1 [H]`** *(LNP-mRNA, no switch)* | **Ocular (Lead)** | **T3** | `16+11+10+10+5` | **52** | `20+12+15+9+8+4` | **68** |
| `AT009-O2` *(Chem. Reprog. 6C/2C)* | Ocular/Cells | T3 | `13+12+6+9+4` | **44** | `21+17+18+5+7+5` | **73** |
| `AT009-O3` *(EZH2 axon regen)* | Ocular (inj.) | T3 | `12+5+11+8+4` | **40** | `15+13+14+10+7+4` | **63** |
| `AT009-S1` *(Anti-IL-11 mAb)* | Systemic | T3 | `18+8+14+10+4` | **54** | `23+17+16+3+9+3` | **71** |
| **`AT009-S2 [H]`** *(Reversible cGAS-STING)* | **Systemic (Lead)** | **T3** | `16+9+13+9+5` | **52** | `17+17+17+10+8+4` | **73** |
| `AT009-S3` *(CMA / LAMP2A CA)* | Systemic/CNS | T3 | `14+7+11+8+4` | **44** | `20+16+17+5+7+4` | **69** |
| `AT009-S4` *(CD38 / 78c)* | Systemic | T3 | `13+9+11+8+4` | **45** | `15+17+17+6+7+4` | **66** |

### 3.2 IP-Status Matrix (Preliminary Screening Only)

| Target / Modality | Patents Identified | Assignee / Licensee | Posture |
| :--- | :--- | :--- | :--- |
| `OSK` / `miniXon2` (Base) | `WO2020069373A1`, `WO2026180727A1`, `US12409207B2` | Harvard / Life Bio | **Blocked** |
| LNP-mRNA / saRNA (`O1`) | `WO2023288285A1` (synthetic non-integrative mRNA/RNA vectors); `US12409207B2` | Turn Biotechnologies Inc. (Ceased; US17/812,710 Abandoned) / Harvard | **Switch-Open / Cargo-Bound** |
| Chem. Reprog. (`O2`) | `WO2025006954A2` (active national-phase filings: `EP4735120A2`, `KR1020267002634A`) | Harvard University | **Blocked (Method)** |
| `EZH2` Ocular (`O3`) | `CN115957311B` (Claim 1: 4-agent MS combo `AAV-EZH2 + AAV-CNTF + Montelukast + PLX3397`; no US/EP aging block found*) | Affiliated Hospital of Nantong University | **Regionally Open* (Safety Cap)** |
| Anti-`IL-11` (`S1`) | `US11339216B2`, `WO2018109174`, `WO2021255182A1`, `CN116829583A` | Duke-NUS/BI/VVB; Mabwell→**Calico** | **Heavily Blocked** |
| `cGAS-STING` (`S2`) | `US12404261B2`, `EP4608830A1`, `WO2025233174A1` (cGAS inhibitor (benzimidazole derivatives) — Boehringer Ingelheim International GmbH), `WO2020227159A2` (**Ceased/Abandoned**; Flagship Pioneering combination application, not an active H-151 block) | Novartis, Boehringer Ingelheim & scaffold owners | **Scaffold-Open** (novel series) |
| `CMA` / `LAMP2A` (`S3`) | `US11834424B2` (Formula I, `CA39`/`CA77`) | Albert Einstein / Life Bio | **Encumbered** |
| `CD38` / `78c` (`S4`) | `US20240131047A1`, `WO2025133367A1` + Mayo/Elysium | Mayo / Elysium / others | **Encumbered** |

*\*No blocking US/EP patent identified in targeted search (not a formal FTO opinion).*

## Queue for `AT010` / Track 9 `FINAL_SYNTHESIS`

1. Formal patent counsel review of non-OSK RNA cargoes (`AT009-O1 [H]`) and novel non-covalent STING/cGAS pockets (`AT009-S2 [H]`).
2. Preclinical gates: intravitreal LNP delivery vs. retinal immunogenicity (`PMID: 40659060`); intermittent aged-mouse STING viral-challenge safety window (`L-033`).
3. Final Track 9 choice: in-license (`IL-11`/`OSK`) vs. *de novo* clean-FTO build (`AT009-O1 [H]` non-OSK + `AT009-S2 [H]`).

## Verified Primary Sources

- Yang J-H et al. (2023) *Aging* 15:5966–5989. [PMC10373966 / PMID: 37437248](https://pmc.ncbi.nlm.nih.gov/articles/PMC10373966/)
- Schoenfeldt L et al. (2025) *EMBO Mol Med* 17:2071–2094. [PMID: 40588563](https://pubmed.ncbi.nlm.nih.gov/40588563/)
- Widjaja AA et al. (2024) *Nature* 632:157–165. [PMID: 39020175](https://pubmed.ncbi.nlm.nih.gov/39020175/)
- Calico & Mabwell (2025-06-26) *9MW3811 Exclusive License*. [Press Release](https://www.calicolabs.com/press/mabwell-bioscience-and-calico-life-sciences-announce-exclusive-licensing-agreement-for-novel-il-11-targeting-monoclonal-antibody/)
- Gulen MF et al. (2023) *Nature* 620:374–380. [PMID: 37532932](https://pubmed.ncbi.nlm.nih.gov/37532932/) / [PMC10412454](https://pmc.ncbi.nlm.nih.gov/articles/PMC10412454/)
- Bourdenx M et al. (2021) *Cell* 184:2696–2714.e25. [PMID: 33891876](https://pubmed.ncbi.nlm.nih.gov/33891876/)
- Peclat TR et al. (2022) *Aging Cell* 21:e13589. [PMC9009115](https://pmc.ncbi.nlm.nih.gov/articles/PMC9009115/)
- Wang X-W et al. (2023/2024) *J Clin Invest* 134:e163145. [PMID: 38015636](https://pubmed.ncbi.nlm.nih.gov/38015636/)
- *J Control Release* (2025) 385:114027. [PMID: 40659060](https://pubmed.ncbi.nlm.nih.gov/40659060/)
- Patents: [US12409207B2](https://patents.google.com/patent/US12409207B2/fr) | [WO2023288285A1](https://patents.google.com/patent/WO2023288285A1/en) | [WO2025006954A2](https://patents.google.com/patent/WO2025006954A2/fr) | [CN115957311B](https://patents.google.com/patent/CN115957311B/zh) | [CN116829583A](https://patents.google.com/patent/CN116829583A/zh) | [US12404261B2](https://patents.google.com/patent/US20230085472A1/zh) | [EP4608830A1](https://patents.google.com/patent/EP4608830A1/ja) | [WO2025233174A1](https://patents.google.com/patent/WO2025233174A1/fr) | [WO2020227159A2](https://patents.google.com/patent/WO2020227159A2/en) | [US11834424B2](https://patents.google.com/patent/US11834424B2/en) | [US20240131047A1](https://patents.google.com/patent/US20240131047A1/en) | [WO2025133367A1](https://patents.google.com/patent/WO2025133367A1/en)
