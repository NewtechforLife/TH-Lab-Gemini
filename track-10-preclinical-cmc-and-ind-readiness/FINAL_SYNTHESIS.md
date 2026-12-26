# Track 10 Final Synthesis: Preclinical, CMC & IND Readiness (`PC001`–`PC003`)

**Repository:** `NewtechforLife/TH-Lab-Gemini` · **Track:** 10 (`track-10-preclinical-cmc-and-ind-readiness/`)  
**Scope:** Synthesizes verified sub-reports `PC001` (`94efcb4`), `PC002` (`565ff10`), and `PC003` (`04be1e3`), bridging Track 9 leads (`f7a1ea1`) into IND-enabling preclinical/CMC & FIH Phase 1/2a readiness.  
**Governance:** `RULES_TEMPLATE.md` (`a4dc8c2`, Core + Drug-Discovery Domain Add-On rules) · **Status:** `Draft Complete — Awaiting Independent Audit (December 2026)`

---

## 1. Executive Verdict

Track 10 translates Track 9 (`f7a1ea1`) paper-stage leads—systemic **AT010-S2 [H]** (oral cGAS–STING modulator) and ocular **AT010-O1 [H]** (IVT LNP-`N1mΨ` modRNA encoding WT `hFOXO3`)—into a gate-controlled preclinical, CMC, FTO, and FIH Phase 1/2a plan. Consistent with `T1 = 0` in Track 9 (no intervention has demonstrated definitive, reversible human biological age reversal with hard morbidity/mortality benefit), both assets remain `[H]` and strictly capped at **`T3 ≤54`** (`AT010-S2 [H]`: `54 T3 / 75`; `AT010-O1 [H]`: `52 T3 / 72`) until Stage 0 *in vitro* / *in vivo* proof.

- **CMC & Tox (`PC001`, `94efcb4`):** Defines ADME/DMPK gates, `28-day GLP` FIH tox (`13-week GLP` Ph 2 support), and ophthalmic LNP-modRNA specs (`USP <1085>` ref. `≤0.2 EU/mL`; EMA Draft mRNA Guideline `EMA/CHMP/BWP/82416/2025` cited *by analogy*—formal scope: infectious-disease mRNA vaccines). IND-enabling envelope: **`14–21 mo`**, **`S2 $2.4–4.2M` / `O1 $3.0–5.2M [Est]`** (Stage 2 DRF/CMC `$1.0–1.8M`, `~$0.5–0.9M/lead`).
- **FTO & PD Bridge (`PC002`, `565ff10`):** Lipid/UTR estates (`US8158601B2`, `US10166298B2`, `US9867888B2`, `US11492628B2`, `US10485884B2`, `US20240300972A1`) and `PC001` flags (`US10703789B2`, `WO2023242827A2`) require design-around / counsel review (never *Open*/*Clean*). Cross-species `h/cyno/m-cGAS` assays must standardize on **`45 bp` dsDNA** vs. `17 bp` (`m-cGAS` trap, `PMC6084792`) with an NHP/hPBMC PD bridge at **`$480K–$820K` / `20–28 wk [Est]`** incremental cost.
- **FIH Ph 1/2a & Structure (`PC003`, `04be1e3`):** Dosing anchors to FDA MRSD (2005) $K_m$ (`human 37`, `dog 20`, `cyno 12`, `rat 6`, `mouse 3`) + ex vivo MABEL (`IC₂₀–IC₃₀`, hPBMCs, `45 bp` dsDNA). Ocular LTFU aligns with **MFDS LTFU Reg. (Art. 9)** (up to `15-yr` gene-therapy follow-up; `30-yr` system record retention). Docking uses `PDB: 6MJU` (`2.45 Å`) and `6MJW` (`2.40 Å` in `PC002`/`PC003`; see Section 5), reverting Chain A **`K427E/K428E`** to WT. Combined Ph 1/2a: **`$14.3M–$25.3M [Est]` / `36–48 mos [Est]`**.

Guardrails (`RULES_TEMPLATE.md`): `L-006` (sponsor/COI bias check on comparators), `L-022` (hard clinical outcomes vs. surrogates like `2′,3′-cGAMP`/`ISG15`), `L-031` (patient safety/function over novelty).

---

## 2. Master Lead Specification & Dual-Axis Cap Table (Verbatim Carry-Over from `f7a1ea1` / `PC001`–`PC003`)

| Asset / Role | Modality / Benchmark | Tier & Score (Axis 1 / Axis 2) | Core Specs & Dosing / Construct (Verbatim) | FIH / Release Key Specs |
| --- | --- | --- | --- | --- |
| **`AT010-S2 [H]`** *(Lead, Systemic)* | Reversible, non-covalent human-selective cGAS–STING modulator | **`54 T3 / 75`** (`16+10+13+9+6=54` / `17+17+17+12+8+4=75`; cap `T3 ≤54`) | Pulsed oral: **`3–5 d ON / 9–11 d OFF`**; **`MW 280–480 Da`**, **`cLogP 1.5–4.0`**, **`TPSA 75–120 Å²`**. Avoids benzimidazole, cyclic benzimidazole, azepino[4,5-b]indolone, triazole cores. ADME `[Est]`: LM $t_{1/2}$ `≥30–60 min` (`CL_int <20–30 µL/min/mg`), CYP `3A4/2D6/2C9` & hERG `IC50 >10 µM` (TDI `<1.5–2×`, `≥30×` free $C_{\max}$), FaSSIF/FeSSIF `≥50–100 µg/mL` (`≤3×`), `f_u ≥1–5%`, MDCK-MDR1 `ER ≥2.5–3.0` (`K_p,uu <0.1–0.2`), zero unique human metab. `>10%`. | `SAD` (`18–55 y + ≥65 y`, `5–6×n=8`, `2 sentinels, 48 h`) → `MAD` (`≥65 y`, `4 d ON/10 d OFF × 2`, `3–4×n=8–10`) → `Ph 2a` (`×6, 12 wks`, `2 doses + PBO, n=25–30/arm`). |
| **`MF-300`** *(Baseline)* | Systemic (`NCT07921420`) | **`74 T2 / 77`** | Ph 2b (`N=225`, start `2027-01-01`); `75/200 mg QD × 24 wks`. | T2 clinical comparator (`L-006`). |
| **`AT010-O1 [H]`** *(Lead, Ocular)* | Zero-switch, self-extinguishing linear `N1mΨ` modRNA (WT `hFOXO3`) | **`52 T3 / 72`** (`15+11+11+10+5=52` / `20+13+15+12+8+4=72`; cap `T3 ≤54`) | **`NM_001455.4`**, **`2,022 nt` CDS / `673 aa`**, excludes `KLF4`/`SOX2`. `12–36 h peak / ≤10% residual D5–7`, `ddPCR ≤LOD`, `hLIN28A` backup. LinearDesign: `CAI 0.85–0.92`, `GC ~55–62%`, `U-depletion + 100% m1ΨTP`, `Cap-1`, low-dsRNA T7/NiLoT, cellulose/RP-HPLC, uAUG-free 5′-UTR, `A30LA70` poly(A). DS: integrity `≥75–85%`, capping `≥90–95%`, poly(A) `~100–120 nt`, dsRNA `<0.5%` (target `<0.1%`), DNA `≤100 ng/mg (<LOD)`. DP: `60–110 nm`, `PDI ≤0.20`, `EE ≥85–90%`, lipid `90–110%`, `pH 6.8–7.4`, `270–330 mOsm/kg`, `USP <789>/<71>`, `−80/−20 °C (12–24 mo)`. | `PC001`: **`USP <1085>` ref. `≤0.2 EU/mL`**. `PC003` (`FDA 2020`): `USP <771> ≤2.0 EU/dose/eye or ≤0.5 EU/mL` (`50–100 µL [Est]`). FIH: unilateral IVT `3→10→30 µg`, `50 µL [Est]`, `N=12–18`, `3+3/BOIN`, `14-d` stagger (OAG: `IOP <30 mmHg`, `VF MD −6 to −20 dB`). |
| **`ER-100`** *(Baseline)* | Ocular (`NCT07290244`) | **`66 T2 / 78`** | Inducible AAV + oral doxycycline; Ph 1 ongoing. | T2 clinical comparator (`L-006`). |

---

## 3. Complete Track 10 Index (`PC001`–`PC003`)

| ID | Commit | Report Link (Relative) | 1-Line Summary |
| --- | --- | --- | --- |
| **`PC001`** | `94efcb4` | [PC001-adme-tox-ocular-lnp-cmc-and-ind-blueprint/report.md](./PC001-adme-tox-ocular-lnp-cmc-and-ind-blueprint/report.md) | ADME/DMPK, GLP tox, ocular LNP-modRNA CMC (`USP <1085>` `≤0.2 EU/mL`, EMA Draft mRNA Guideline analogy caveat), `US10703789B2`/`WO2023242827A2`, `14–21 mo`, `S2 $2.4–4.2M` / `O1 $3.0–5.2M [Est]`. |
| **`PC002`** | `565ff10` | [PC002-fto-ocular-lipids-utrs-and-cgas-pd-bridge/report.md](./PC002-fto-ocular-lipids-utrs-and-cgas-pd-bridge/report.md) | FTO ocular lipids/UTRs (`6` patent families), `h/cyno/m-cGAS` `45 bp` vs. `17 bp` NHP/hPBMC PD bridge (`G1–G5`), incremental `$480K–$820K` / `20–28 wk [Est]`. |
| **`PC003`** | `04be1e3` | [PC003-fih-phase1-2a-protocol-mrsd-and-biomarkers/report.md](./PC003-fih-phase1-2a-protocol-mrsd-and-biomarkers/report.md) | FIH Ph 1/2a protocols, FDA MRSD (2005) $K_m$ + MABEL, MFDS LTFU Reg. (Art. 9: `15-yr`/`30-yr`), `PDB: 6MJU`/`6MJW` `K427E/K428E`, `$14.3M–$25.3M [Est]` / `36–48 mos [Est]`. |

---

## 4. Integrated End-to-End Budget, Timeline & Go/No-Go Matrix (`[Est]`)

**Anti-Double-Counting Rule:** Track 9 Stage 0 (`$145–295k`), `PC001` IND-enabling (Stg 1–3), and `PC002` incremental (`$480K–$820K`) are separated below. In `PC003`, the `Pre-IND / GLP Bridge` (`$2.5M–$4.8M`, `9–15 mos ovlp.`) **already includes** `PC002` residual + GLP tox/CMC—do **not** sum it on top of `PC001`+`PC002`.

| Stage / Phase | Ref | Scope | Timeline `[Est]` | Cost `[Est]` | Key Go/No-Go Gate & Note |
| --- | --- | --- | --- | --- | --- |
| **Stage 0 (Paper→Bench)** | `f7a1ea1` | `S2 $70–145k` + `O1 $75–150k` | `12–18 wk` (`2–4 mo`) | **`$145–295k`** | *Excl. from Stg 1–3.* Go: `h-cGAS` binding; `12–36 h` `hFOXO3`, `ddPCR ≤LOD`. |
| **`PC001` Stage 1** | `94efcb4` | `S2` ADME (`$350–600k`) + `O1` Form. (`$400–750k`) | `4–6 mo` each | `$750k–$1.35M` | Go: `CYP/hERG >10 µM`, `K_p,uu <0.1–0.2`; `60–110 nm`, `EE ≥85–90%`. |
| **`PC001` Stage 2** | `94efcb4` | Both: non-GLP DRF + pilot CMC (`~$0.5–0.9M/lead`) | `4–6 mo` | **`$1.0–1.8M`** | Go: DRF margin enabling 28-day GLP dose selection. |
| **`PC001` Stage 3** | `94efcb4` | `S2` GLP (`$1.5–2.6M`; `28-d` `$1.1–1.8M`) + `O1` GLP (`$2.0–3.5M`) | `6–9 mo` each | `$3.5–6.1M` | *Excl. `13-wk GLP` Ph 2 (`7–9 mo`, `$2.2–3.5M`).* Go: clean NOAEL & release. |
| **`PC001` Subtotal (Stg 1–3)** | `94efcb4` | Per-lead IND-enabling (excl. Stg 0 & 13-wk tox) | **`14–21 mo`** | **`S2 $2.4–4.2M` / `O1 $3.0–5.2M`** | Baseline both-lead sum: `$5.4–9.4M [Est]`. |
| **`PC002` Incremental** | `565ff10` | `O1` Lipid/UTR (`$180K–$300K`, `10–14 wk`) + `S2` cGAS/NHP bridge (`$300K–$520K`, `12–16 wk`) | **`20–28 wk`** ovlp. | **`$480K–$820K`** | *Incremental to `PC001` Stg 1–2.* Go `G1–G5`: `cyno/h IC₅₀ ≤3×` (`45 bp`), `≥70%` cGAMP inh., `poly(I:C) <20%`, rebound `<2×`, no Gr `≥2` HSV/CMV. |
| **`PC003` S2 Ph 1 / 2a** | `04be1e3` | Ph 1 (`12–16 mo`, `$3.2–5.5M`) + Ph 2a (`14–18 mo`, `$4.5–8.0M`) | `26–34 mos` seq. | `$7.7M–$13.5M` | MRSD $K_m$ (`37/20/12/6/3`): cyno NOAEL `30 mg/kg/d` → HED `9.73 mg/kg (584 mg)`, `SF 10×` → `~58 mg/d`; `SF 20–30×` (`Y248/S434/N482`) → `~19–29 mg/d`. MABEL: `IC₂₀–IC₃₀`. |
| **`PC003` O1 Ph 1/2a** | `04be1e3` | Unilateral IVT `3→10→30 µg`, `N=12–18` | `18–24 mos` | `$3.8M–$6.5M` | `MFDS LTFU Reg. (Art. 9)`: `15-yr` / `30-yr` retention; `12-mo` active + `2–3 yr` opt. |
| **`PC003` MFDS IND Delta** | `04be1e3` | Dual FDA / MFDS IND coordination | `+2–4 mos delta` | `$0.25M–$0.50M` | Incremental regulatory fee/delta. |
| **`PC003` Total (`Ph 1/2a`)** | `04be1e3` | `Pre-IND/GLP Bridge` (`$2.5–4.8M`, `9–15 mos ovlp.`) + `S2` + `O1` + MFDS delta | **`36–48 mos [Est]`** | **`$14.3M–$25.3M [Est]`** | *Excl. Ph 2b/3.* Bridge overlaps `PC001`/`PC002`; do not double-count. |

---

## 5. Key Patent/FTO & Structural Summary

> **Non-Legal-Advice Disclaimer:** Patent statuses below reflect public Google Patents records checked in December 2026 (`PC001`, `PC002`) for research prioritization only and **do not constitute legal advice** or a formal FTO opinion. All items remain **`Encumbered / Counsel Review Required`** (never *Open*/*Clean*). Independent IP counsel review is mandatory prior to synthesis or IND filing.

| Patent / Pub ID | Assignee / Applicant | Scope | Filing / Grant | Status | Exp. / Note | Src |
| --- | --- | --- | --- | --- | --- | --- |
| **`US10703789B2`** | `ModernaTx Inc` *(sec. int. 2025-11-19: Ares Capital Corp.)* | mRNA/LNP platform | Granted `B2` (`2020-07-07`) | **`Active`** | Exp. `2033-03-09` | `PC001` |
| **`WO2023242827A2`** | `CRISPR Therapeutics AG` | PCT pub (`A2/A3`) | Pub. `2023-12-21` | **PCT Ceased; US/EP/JP/CN/AU `Pending`** | National phases Pending | `PC001` |
| **`US8158601B2`** | `Alnylam / Sirna` *(BofA sec. int. 2025-10-01)* | `DLin-MC3-DMA LNP` | `2009-06-10 / 2012-04-17` | **`Active`** | Adj. exp. `2030-11-10` | `PC002` |
| **`US10166298B2`** | `Acuitas Therapeutics, Inc.` *(`WO2025184508A1` Pending)* | `ALC-0315-class lipids` | `2016-10-28 / 2019-01-01` | **`Active`** | Ant. exp. **`2036-10-28`** | `PC002` |
| **`US9867888B2`** | `ModernaTX, Inc.` *(`WO2017049245A2` family)* | Ester amino-lipid delivery | `2017-04-21 / 2018-01-16` | **`Active`** | Ant. exp. **`2036-09-16`**; vs. SM-102 | `PC002` |
| **`US11492628B2`** | `BioNTech SE; TRON` *(`WO2017059902A1`)* | **`AES`-`mtRNR1`** 3′-UTR | `2015-10-07 / 2022-11-08` | **`Active`** | Adj. exp. `2038-04-21` (design around) | `PC002` |
| **`US10485884B2`** | `BioNTech SE; TRON Mainz` | RNA lipoplex (immunotherapy) | `2013-03-25 / 2019-11-26` | **`Active`** | Ant. exp. `2032-03-26` | `PC002` |
| **`US20240300972A1`** | **`Oregon State University`** *(Eygeris, Sahay et al.; `WO2023049493A1` Ceased)* | Thiophene ocular lipids | Pub. `2024-09-12` | **`Pending` (`A1`)** | Not yet granted `B2` | `PC002` |

**RCSB PDB Structural Resolution (`PC003`):**
- **`PDB: 6MJU`**: *H. sapiens* cGAS CD (`372 dep. / 331 mod.`), **`2.45 Å`**, R-work/R-free `0.222 / 0.256`, ligand `G108 (JUM), ZN`, Chain A (Q8N884): **`K427E/K428E`** (surface).
- **`PDB: 6MJW`**: *H. sapiens* cGAS CD (`372 dep. / 328 mod.`), **`2.40 Å`** *(Track 9 `f7a1ea1`: `2.41 Å`)*, R-work/R-free `0.213 / 0.257`, ligand `G150 (JUJ), ZN`, Chain A (Q8N884): **`K427E/K428E`** (companion). Revert both residues to WT (`K427/K428`) before docking/MD (outside `Arg376–Tyr436–Phe488–Tyr248`).

---

## 6. Unified TH-Lab-Gemini 10-Track Master Map

| Track | Domain / Focus | Synthesis Link |
| --- | --- | --- |
| **Track 1** | Foundational Longevity & Geroprotection | [../research/FINAL_SYNTHESIS.md](../research/FINAL_SYNTHESIS.md) |
| **Track 2** | Dementia Prevention | [../track-2-dementia-prevention/FINAL_SYNTHESIS.md](../track-2-dementia-prevention/FINAL_SYNTHESIS.md) |
| **Track 3** | True Age Reversal | [../track-3-true-age-reversal/FINAL_SYNTHESIS.md](../track-3-true-age-reversal/FINAL_SYNTHESIS.md) |
| **Track 4** | Cancer Prevention & Screening | [../track-4-cancer-prevention-and-screening/FINAL_SYNTHESIS.md](../track-4-cancer-prevention-and-screening/FINAL_SYNTHESIS.md) |
| **Track 5** | Sarcopenia, Osteoporosis & Falls | [../track-5-sarcopenia-osteoporosis-and-falls/FINAL_SYNTHESIS.md](../track-5-sarcopenia-osteoporosis-and-falls/FINAL_SYNTHESIS.md) |
| **Track 6** | CVRM Prevention | [../track-6-cvrm-prevention/FINAL_SYNTHESIS.md](../track-6-cvrm-prevention/FINAL_SYNTHESIS.md) |
| **Track 7** | Sleep, Circadian & OSA | [../track-7-sleep-circadian-osa/FINAL_SYNTHESIS.md](../track-7-sleep-circadian-osa/FINAL_SYNTHESIS.md) |
| **Track 8** | Respiratory, Air & Oral Prevention | [../track-8-respiratory-air-oral-prevention/FINAL_SYNTHESIS.md](../track-8-respiratory-air-oral-prevention/FINAL_SYNTHESIS.md) |
| **Track 9** | Age-Reversal Drug Development (`f7a1ea1`) | [../track-9-age-reversal-drug-development/FINAL_SYNTHESIS.md](../track-9-age-reversal-drug-development/FINAL_SYNTHESIS.md) |
| **Track 10** | **Preclinical, CMC & IND Readiness *(This Report)*** | [./FINAL_SYNTHESIS.md](./FINAL_SYNTHESIS.md) |

---

## 7. Status & Boundary/Hash Check Line

- **Status:** `Draft Complete — Awaiting Independent Audit (December 2026)`
- **Verified Commit Hashes (`main`):** `PC001=94efcb4`, `PC002=565ff10`, `PC003=04be1e3`, `Track9_FINAL_SYNTHESIS=f7a1ea1`, `RULES_TEMPLATE.md=a4dc8c2`, `README.md=4f49a37`, `llms.txt=903c515`, `CITATION.cff=d61a603`.
- **Boundary Items:** **`[H]`** `AT010-S2 [H]` (`54 T3 / 75`), `AT010-O1 [H]` (`52 T3 / 72`), `IC₂₀–IC₃₀` MABEL, `3→10→30 µg` IVT doses, `C_trough ≥ IC90_hPBMC`. **`[Est]`** Stage 0 (`$145–295k`), `PC001` (`S2 $2.4–4.2M` / `O1 $3.0–5.2M`, `14–21 mo`, Stg 2 `$1.0–1.8M`), `PC002` (`$480K–$820K`, `20–28 wk`), `PC003` (`$14.3M–$25.3M`, `36–48 mos`), MRSD (`~58 mg/d` at `SF 10×`, `~19–29 mg/d` at `SF 20–30×`). **`Pending`** `WO2023242827A2` national phases, `US20240300972A1` (OSU `A1`), `WO2025184508A1`, `EMA/CHMP/BWP/82416/2025` draft status, `MF-300` (`NCT07921420` start `2027-01-01`), `ER-100` (`NCT07290244` Ph 1 ongoing). **Audit flags:** `6MJW` resolution (`2.41 Å` in `f7a1ea1` vs. `2.40 Å` in `PC002`/`PC003`); endotoxin harmonization (`USP <1085> ≤0.2 EU/mL` vs. `USP <771> ≤2.0 EU/dose/eye or ≤0.5 EU/mL`); anti-double-count boundary across `PC001`+`PC002` and `PC003` bridge.
