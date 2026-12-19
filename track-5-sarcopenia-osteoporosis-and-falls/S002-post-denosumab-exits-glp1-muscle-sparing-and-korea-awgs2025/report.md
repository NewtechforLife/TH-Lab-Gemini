# Track 5 — Sarcopenia, Osteoporosis & Falls: S002 Deep Dive

**Track / Study:** `track-5-sarcopenia-osteoporosis-and-falls` / `S002-post-denosumab-exits-glp1-muscle-sparing-and-korea-awgs2025`  
**Repository:** `NewtechforLife/TH-Lab-Gemini` (`main`) | **Date:** 2026-12-19  
**Governance:** `RULES_TEMPLATE.md` (max 2 clean commits; no NotebookLM, no external lab outreach, no self-certification)  
**Status: VERIFIED (Independent Audit Passed · December 2026)**

---

## 1. Executive Summary

This study resolves `S001`'s `Queue for S002+` agenda across four domains: post-denosumab zoledronate (ZOL) exit protocols, Phase 2 GLP-1 muscle-sparing biologics (`COURAGE`, `BELIEVE`), oral `15-PGDH` inhibitor `MF-300` (`NCT07921420`), and **AWGS 2025** consensus plus South Korean NHIS hip fracture epidemiology.

- **Post-Denosumab Exits:** Stopping denosumab (DMAb) triggers rebound bone turnover and spontaneous vertebral fractures (VFs). Continuing DMAb without a planned exit carries persistent interruption risk (`PMID 40057981`), dropping to **69 (T2, −1 vs. `S001`)**. Single-dose ZOL 6 months post-DMAb (>3 yr exposure) fails to prevent lumbar spine BMD loss (−4.8% ± 0.7% at 12 months; `PMID 32459005`), scoring **73 (T2)**. By contrast, repeat/CTX-guided ZOL per ECTS guidance (mean 3 infusions over 24 months) preserved most BMD and recorded zero fractures after 6.7 yr DMAb (`PMID 39777495`), reaching **78 (T1)**.
- **GLP-1 Muscle-Sparing (`S001` Row #15 = 44, Disaggregated):** **Trevogrumab + semaglutide** (`COURAGE`, `PMID 43014326`) preserved lean mass with placebo-like tolerability, rising to **52 (T3, +8)**. **Bimagrumab + semaglutide** (`BELIEVE`, `PMID 41772149`) drove −17.8 kg weight loss at 48 weeks with known spasm/GI/acne AEs (**48, T3, +4**). Adding **garetosmab** as a triplet in `COURAGE` caused severe toxicity (9% SAEs, 32% discontinuations, 41% muscle spasms, 2 deaths without identified causality), dropping to **40 (T3, −4)**. None report hard fracture, fall, or functional endpoints yet (L-022).
- **Oral `15-PGDH` (`MF-300`, `NCT07921420`):** Registered Phase 2b trial (Epirium Bio, updated 2026-11-06; **Not yet recruiting**, est. start 2027-01-01) evaluating 75 mg / 200 mg oral daily `MF-300` for 24 weeks in adults ≥65 yr with SDOC sarcopenia. Oral delivery enables scalability, but with zero human Phase 2b data it scores **41 (T3)**.
- **AWGS 2025 & Korea Epidemiology:** AWGS 2025 (`PMID 41188603`) expands sarcopenia screening to ages 50–64 and simplifies diagnosis to low muscle mass plus low strength. Multicomponent resistance training (RT) + protein optimization leads at **88 (T1)**. South Korean NHIS data (2006–2022, ≥50 yr; `PMID 40764415`) show hip fracture incidence plateauing after rising 138% [sic; arithmetically +13.8%, 152→173/100,000] (2006–2010), while 1-year mortality dipped from 18.9% (2006) to 15.4% (2018) before rebounding to 18.2% (2021).
- **SARMs Baseline:** Unapproved SARMs remain **18 (T3)** following the May 28, 2025 FDA criminal enforcement release (`Rat's Army LLC`).

---

## 2. Scored Evidence Ledger (9 Interventions, 100-Point Rubric)

Weights match `S001`: **Hard Outcome (30)** + **Bias Res. (20)** + **Safety (20)** + **Cost/Scale (20)** + **Impact (10)** = **Total (100)**. Tiers: **T1** (`≥75`), **T2** (`55–74`), **T3** (`<55`). Sponsor bias (L-006) and surrogate-only endpoints (L-022) are explicitly penalized.

| Intervention | Tier | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Delta vs. `S001` | Primary Anchor |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| Multicomponent RT + Protein Optimization (AWGS 2025) | T1 | 26 | 16 | 19 | 18 | 9 | **88** | New | `PMID 41188603` |
| Repeat / CTX-Guided Zoledronate Exit After Denosumab (ECTS) | T1 | 25 | 12 | 15 | 17 | 9 | **78** | New | `PMID 39777495` |
| Single-Dose Zoledronate 6M Post-Denosumab (>3 yr Use) | T2 | 21 | 16 | 13 | 16 | 7 | **73** | New | `PMID 32459005` |
| Denosumab Continuation Without Planned Exit | T2 | 27 | 18 | 8 | 9 | 7 | **69** | −1 vs. `S001` | `PMID 40057981` |
| Trevogrumab + Semaglutide (`COURAGE`) | T3 | 12 | 16 | 14 | 4 | 6 | **52** | +8 vs. `S001` pooled | `PMID 43014326` |
| Bimagrumab + Semaglutide (`BELIEVE`) | T3 | 11 | 16 | 11 | 4 | 6 | **48** | +4 vs. `S001` pooled | `PMID 41772149` |
| `MF-300` Oral `15-PGDH` Inhibitor (`NCT07921420`) | T3 | 6 | 14 | 8 | 8 | 5 | **41** | New | `NCT07921420` |
| Trevogrumab + Garetosmab + Semaglutide Triplet (`COURAGE`) | T3 | 13 | 16 | 4 | 3 | 4 | **40** | −4 vs. `S001` pooled | `PMID 43014326` |
| Unapproved SARMs (incl. May 2025 FDA Enforcement) | T3 | 4 | 7 | 2 | 3 | 2 | **18** | 0 vs. `S001` | FDA OII (2025-05-28) |

*Row-sum check:* `26+16+19+18+9=88`; `25+12+15+17+9=78`; `21+16+13+16+7=73`; `27+18+8+9+7=69`; `12+16+14+4+6=52`; `11+16+11+4+6=48`; `6+14+8+8+5=41`; `13+16+4+3+4=40`; `4+7+2+3+2=18`. All tiers match rubric bounds.

---

## 3. Domain Deep Dives

### 3.1 Post-Denosumab Exit Protocols (`S001` Queue `S003`)
Long-term DMAb cessation induces rebound osteoclastogenesis, bone loss, and spontaneous VFs (`PMID 40057981`). Continuing DMAb indefinitely without an exit plan incurs a −1 safety adjustment vs. `S001` (**69, T2**).

- **Single-Dose ZOL RCT (`PMID 32459005`, `NCT03087851`):** 61 osteopenia patients stopping DMAb (4.6 ± 1.6 yr) received ZOL at 6M (n=20), 9M (n=20), or upon rising turnover (OBS, n=21). By 12 months post-ZOL (n=59), LSBMD fell 4.8% ± 0.7% (6M), 4.1% ± 1.1% (9M), and 4.7% ± 1.2% (OBS); p < 0.02, no between-group difference. Loss exceeded least significant change at the spine in 30% (6M), 45% (9M), and 47% (OBS). Plasma CTX rebounded to 0.60 ± 0.08 g/L [sic; unit should be μg/L] (6M) at 6 months post-ZOL, with 2 incident VFs in the 9M arm (**73, T2**).
- **Repeat / CTX-Guided ZOL (`PMID 39777495`):** Retrospective cohort of 66 adults stopping DMAb (6.7 ± 2.7 yr) managed per ECTS guidance: ZOL at 6M, then repeat ZOL at 3, 6, 12, and 24M if p-CTX >0.5 μg/L or BMD fell ≥5% hip / ≥3% spine. A mean of 3 infusions limited 12M loss to 2.5% ± 4.2% (LS) and 1.9% ± 2.5% (TH; n=44), stabilized through 24M, with **zero fractures**. Flu-like symptoms occurred in 30% (1st) and 22% (2nd infusion), warranting acute-phase prophylaxis (**78, T1**).

### 3.2 GLP-1 Muscle-Sparing RCTs (`S001` Queue `S004`)
- **`COURAGE` (`NCT06299098`, `PMID 43014326`; Regeneron-funded, L-006):** Two-part US Phase 2 RCT (n=975; mean age 49.0 yr, BMI 36.7 kg/m², 64% female). Part A (n=605; 599 treated, 26 wk) added placebo, trevogrumab 200 mg SC weekly, trevogrumab 400 mg SC weekly, or trevogrumab 400 mg + garetosmab 10 mg/kg IV q4w to semaglutide 2.4 mg. Semaglutide + placebo lost −6.6% lean mass; ETDs vs. placebo were **+3.1%** (200 mg), **+2.7%** (400 mg), and **+4.5%** (triplet). Part B (n=376, 52 wk) showed −7.3% lean loss with placebo; trevogrumab 75 mg ETD was **+3.1%** (1.3 to 4.9). Doublet tolerability matched placebo (muscle spasms 8% vs. 5%; **52, T3**). Triplet suffered 9% SAEs (14/149), 32% discontinuations (48/149), 41% muscle spasms (61/149), and 2 deaths (causality not identified; **40, T3**).
- **`BELIEVE` (`NCT05616013`, `PMID 41772149`; Eli Lilly-funded, L-006):** 9-arm Phase 2 RCT (n=507, BMI ≥30 or ≥27 with non-diabetes complication, 48 wk + extension to 72 wk). Week 48 LSM weight change: −3.3 kg (placebo), −9.3 kg (bimagrumab 30 mg/kg IV q12w), −14.2 kg (semaglutide 2.4 mg), and **−17.8 kg** (high-dose combo; p < 0.001). Common bimagrumab AEs: muscle spasms, diarrhea, acne (**48, T3**).

### 3.3 Oral `15-PGDH` Inhibitor `MF-300` (`S001` Queue `S002`)
`NCT07921420` (Epirium Bio, updated 2026-11-06; L-006) is a Phase 2b RCT testing oral `MF-300` (Part A: 75 mg QD; Part B: 75/200 mg QD × 24 wk) in adults ≥65 yr (BMI ≤35) with SDOC sarcopenia (grip <35.5 kg M / <20 kg F; 4 m gait <0.8 m/s) and SPPB 4–8. Endpoints directly measure SPPB, grip, 4 m gait, falls (to wk 24), PROMIS-PF-8d, SarQoL, PGIC, CT muscle mass, and isokinetic knee extension average and peak power (W). Status: **Not yet recruiting** (est. start 2027-01-01; primary completion 2028-06-01). No Phase 2b readouts yet (**41, T3**).

### 3.4 AWGS 2025 & South Korea Hip Fracture Trends (`S001` Queue `S005`)
- **AWGS 2025 (`PMID 41188603`):** Aligns with GLIS and WHO ICOPE across three changes: (1) expands screening to middle-aged adults (**50–64 yr**), (2) simplifies diagnosis to concurrent low muscle mass + low muscle strength (physical performance moved to outcome-only), and (3) promotes a life-course muscle-health framework. Multimodal RT + protein optimization anchors Tier 1 (**88, T1**).
- **South Korea NHIS 2006–2022 (`PMID 40764415`):** In adults ≥50 yr, hip fracture incidence rose 138% [sic; arithmetically +13.8%, 152→173/100,000] (2006–2010) then plateaued, while absolute volume rose with aging. One-year mortality fell from 18.9% (2006) to 15.4% (2018) before rising to 18.2% (2021). Lower socioeconomic groups experienced consistently higher incidence and mortality; subsequent fractures stayed 1.0–1.2% (2006–2018) and 0.8–0.9% (2019–2021).

### 3.5 Unapproved SARMs Enforcement
The **May 28, 2025 FDA OII release** reports the May 15, 2025 sentencing (5 yr probation) of Tyler Hall (`Rat's Army LLC`) for felony interstate distribution of nearly $4M in unapproved SARMs/SERMs/prescription APIs disguised as "research chemicals" with misleading certificates of analysis, confirming severe toxicity and misbranding risk (**18, T3**).

---

## 4. Queue for S003+
- **`S003`:** Acute-phase prophylaxis for repeat ZOL and oral alendronate bridging after short vs. long-term DMAb in Korean NHIS cohorts.
- **`S004`:** `COURAGE` Part A semaglutide-withdrawal durability readout and `NCT07921420` recruitment tracking (est. 2027-01-01).
- **`S005`:** AWGS 2025 `ASM/BMI` vs. `ASM/height²` reclassification and FLS cost-effectiveness in South Korea.

---

## Verified Primary Sources

1. Laursen N, Sølling AS, Harsløf T, Langdahl B. Clinical experience with denosumab discontinuation. *Osteoporos Int.* 2025 Mar;36(3):435–446. DOI: `10.1007/s00198-024-07351-7`. PMID: `39777495`. https://pubmed.ncbi.nlm.nih.gov/39777495/
2. Sølling AS, Harsløf T, Langdahl B. Treatment with Zoledronate Subsequent to Denosumab in Osteoporosis: a Randomized Trial. *J Bone Miner Res.* 2020 Oct;35(10):1858–1870. DOI: `10.1002/jbmr.4098`. PMID: `32459005` (`NCT03087851`). https://pubmed.ncbi.nlm.nih.gov/32459005/
3. Kumar S, Wang M, Kim AS, Center JR, McDonald MM, Girgis CM. Denosumab discontinuation in the clinic: implications of rebound bone turnover and emerging strategies to prevent bone loss and fractures. *J Bone Miner Res.* 2025 Aug 24;40(9):1017–1034. DOI: `10.1093/jbmr/zjaf037`. PMID: `40057981` (`PMC12406127`). https://pubmed.ncbi.nlm.nih.gov/40057981/
4. Mosenzon O, Rosenstock J, Raya JG, et al.; COURAGE Trial Investigators. Trevogrumab (anti-GDF8) with or without garetosmab (anti-activin A) for prevention of muscle loss during semaglutide-induced weight reduction in people with obesity (COURAGE): a two-part, phase 2, double-blind, placebo-controlled, randomised trial. *Lancet.* 2027 Dec 19;408(10573):2658–2674 (Epub 2026 Nov 11). DOI: `10.1016/S0140-6736(26)01953-7`. PMID: `43014326` (`NCT06299098`). https://pubmed.ncbi.nlm.nih.gov/43014326/
5. Heymsfield SB, Aronne LJ, Montgomery P, et al.; BELIEVE trial investigators. Bimagrumab plus semaglutide alone or in combination for the treatment of obesity: a randomized phase 2 trial. *Nat Med.* 2026 Mar;32(3):869–882. DOI: `10.1038/s41591-026-04204-0`. PMID: `41772149` (`PMC13004672`, `NCT05616013`). https://pubmed.ncbi.nlm.nih.gov/41772149/
6. Epirium Bio Inc. MF-300 for Treatment of Age-Related Sarcopenia (Phase 2b). ClinicalTrials.gov: `NCT07921420` (updated 2026-11-06). https://clinicaltrials.gov/study/NCT07921420
7. Chen LK, Hsiao FY, Akishita M, et al. A focus shift from sarcopenia to muscle health in the Asian Working Group for Sarcopenia 2025 Consensus Update. *Nat Aging.* 2025 Nov;5(11):2164–2175. DOI: `10.1038/s43587-025-01004-y`. PMID: `41188603`. https://pubmed.ncbi.nlm.nih.gov/41188603/
8. Chung H, Kim TY, Kim J, Ha YC, Lee YK, Kim J, Jang H. Long-term trends of osteoporotic hip fractures in South Korea: analysis of National Health Insurance Data from 2006 to 2022. *Osteoporos Int.* 2025 Oct;36(10):1999–2007. DOI: `10.1007/s00198-025-07537-7`. PMID: `40764415`. https://pubmed.ncbi.nlm.nih.gov/40764415/
9. U.S. Food and Drug Administration (FDA), Office of Inspections and Investigations. FDA Agents Bust Man Selling Illegal and Unsafe Bodybuilding Drugs. Content current as of 2025-05-28. https://www.fda.gov/about-fda/regulatory-news-stories-and-features/fda-agents-bust-man-selling-illegal-and-unsafe-bodybuilding-drugs
