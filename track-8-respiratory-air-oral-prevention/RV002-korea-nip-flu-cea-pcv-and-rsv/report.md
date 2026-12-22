# Track 8 — RV002: Korea NIP Influenza CEA, PCV21/PCV20 Serotypes & RSV Durability/GBS

**Status:** VERIFIED (Independent Audit Passed · December 2026) | **Prior Round:** RV001 (`a9efc8e`, VERIFIED) | **Date:** December 22, 2026  
**Path:** `track-8-respiratory-air-oral-prevention/RV002-korea-nip-flu-cea-pcv-and-rsv/report.md`

**Pre-Commit 2-Line Audit Gate:**
1. All 5 rubric columns (`30/20/20/20/10`) are explicit with exact separator rows, verified sums, Tiers (`≥75` T1, `55–74` T2, `<55` T3), and deltas vs. `RV001` (`a9efc8e`).
2. All PMIDs, DOIs, NCT IDs, and official URLs come directly from live primary sources (`PubMed`, `PMC`, `Lancet`, `Circulation`, `NEJM`, `KJCP`, `Infect Chemother`, `CDC/MMWR`, `FDA`) verified Dec 22, 2026.

## Executive Summary

This round deepens the three adult-vaccine policy questions queued by `RV001` (`a9efc8e`) for South Korea's ≥65 y National Immunization Program (NIP):

1. **HD-IIV / aIIV / RIV4 vs. SD-IIV:** Pooled pragmatic RCTs (`FLUNITY-HD`, n=466,320; `PMID:41115437`, `PMID:41212981`) show HD-IIV reduces influenza/pneumonia hospitalization (rVE 8.8%), cardiorespiratory hospitalization (6.3%), CVD hospitalization (6.6%), and heart-failure hospitalization (21.3%), with null all-cause mortality (rVE 1.2%, p=0.38). Korea-specific CEAs (`Gong 2026`; `Nham 2023`) place HD-IIV well below WTP thresholds, tempered by Sanofi sponsorship (`L-006`) and static single-season models.
2. **PCV21 vs. PCV20 vs. PCV15+PPSV23:** After MFDS approved PCV21 (`CAPVAXIVE`, Aug 27, 2025), KSID 2026 (`doi:10.3947/ic.2026.0063`) recommends PCV21, PCV20, or sequential PCV15+PPSV23 equally for ≥65 y and high-risk 19–64 y. All three rely on OPA immunogenicity bridging (`L-022`), and PCV21 omits serotype 4, making updated Korean adult IPD surveillance essential.
3. **RSV Durability & GBS Safety:** `AReSVi-006` 3-season data (`PMID:40245915`) confirm single-dose `Arexvy` efficacy over 3 seasons (62.9%) with waning and no added benefit from Yr-2 revaccination. `Abrysvo` (`RENOIR` 2-season 81.5% for ≥3-sx LRTD) and `JAMA 2025` RWE (`PMC12398767`: 69% same-season vs. 48% prior-season hosp VE; IC 30%, CVD 56%) confirm durability, while `mResvia` shows faster waning and 0.3% RWE share. FDA's Jan 7, 2025 Safety Communication added GBS warnings (`Abrysvo` ~9/M, `Arexvy` ~7/M excess cases in 1–42 d); benefits outweigh risks pending 1.5M/1.9M PMR studies.

**Cross-Track Note (`RV001` Fix):** `RV001` body text's `"Cho et al., BMC Oral Health 2019"` maps to `Kim SJ, Kim K, Choi S, Chang J, Kim SM, Park SM, Cho HJ` (*BMC Pulm Med* 2019 Dec 30;19(1):268; `PMID:31888597`; `PMC6937706`; `doi:10.1186/s12890-019-1017-1`).

## 1. Enhanced Influenza Vaccines & Korea ≥65 y NIP CEA

### 1.1 `FLUNITY-HD` Hard Outcomes (`NCT06506812`)
Individual-level pooled analysis of `DANFLU-2` (Denmark, 2022–25) and `GALFLU` (Spain, 2023–25): **466,320 adults ≥65 y** (233,311 HD-IIV [60 μg HA/strain] vs. 233,009 SD-IIV [15 μg]; mean age 73.3 y; 48.9% ≥1 chronic condition; 23.1% CVD).

| Endpoint | HD-IIV (%) | SD-IIV (%) | rVE (95% CI) | p-value | Source |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Flu or pneumonia hosp. (primary) | 0.56 | 0.62 | 8.8% (1.7–15.5) | 0.0082 | `PMID:41115437` |
| Cardiorespiratory hosp. | 2.02 | 2.16 | 6.3% (2.5–10.0) | 0.0006 | `PMID:41115437` |
| Lab-confirmed flu hosp. | 0.11 | 0.16 | 31.9% (19.7–42.2) | <0.0001 | `PMID:41115437` |
| All-cause hosp. | 8.54 | 8.73 | 2.2% (0.3–4.1) | 0.012 | `PMID:41115437` |
| All-cause mortality | 0.61 | 0.62 | 1.2% (−6.3–8.3) | 0.38 | `PMID:41115437` |
| Any CVD hosp. | 1.15 | 1.24 | 6.6% (1.6–11.4) | 0.010 | `PMID:41212981` |
| Heart-failure hosp. | 0.11 | 0.15 | 21.3% (7.6–33.0) | 0.003 | `PMID:41212981` |

Primary endpoint showed borderline heterogeneity (`DANFLU-2` 5.9% [−2.1–13.3] vs. `GALFLU` 23.7% [6.6–37.7]; p-interaction=0.055); SAEs were balanced (16,032 vs. 15,857). CVD benefits held irrespective of baseline CVD (p-interaction >0.66). A Dec 2026 *Eur Heart J* HF subgroup analysis ([`doi:10.1093/eurheartj/ehag709`](https://doi.org/10.1093/eurheartj/ehag709)) reported NNV=179 (113–449) with HF vs. 801 without HF. **COI (`L-006`):** Sanofi-funded; multiple Sanofi-employee co-authors.

### 1.2 Korea-Specific Cost-Effectiveness (NIP Coverage ~82.5–84.3%, Trivalent from 2025–26)
- **HD-TIV vs. aTIV (`Gong et al., 2026`, *Korean J Clin Pharm* 36(1):30–42):** Static decision tree (payer perspective, 4.5% discount, 2024–25 costs). ≥65 y cardio-respiratory **ICER: KRW 5.42M/QALY**; ≥75 y averted 14,760 hospitalizations at **KRW 1.47M/QALY** (cost-effective up to ~7× aTIV price KRW 30,000). **Caveat (`L-006`):** 3 authors at Sanofi-aventis Korea; no direct HD-TIV vs. aTIV RCT.
- **HD-QIV vs. SD-QIV (`Nham et al., 2023`, `PMC10653759`):** 2016–18 seasons; **ICER USD 6,467.56–7,902.46/QALY** (avg USD 7,190.44/QALY; USD 27,212.59/QALY under broader admission definition).
- **aQIV vs. SD-QIV (`PMC11085998`):** Switching ≥65 y reduced disease costs by USD 13.4M while raising combined program cost by USD 21.9M across all ages.

*Policy takeaway:* `FLUNITY-HD` hard outcomes support prioritizing **≥75 y or CVD/HF** cohorts first while awaiting independent (non-sponsor) head-to-head HD-TIV vs. aTIV CEA under current KDCA tender pricing.

## 2. Korea Adult IPD Surveillance & PCV21 / PCV20 / PCV15+PPSV23

Korea introduced pediatric PCV13 (97% coverage by 2023; PCV15 Apr 2024; PCV20 Oct 2025) and adult ≥65 y PPSV23 (54.5% in 2022) in 2013 (`PMC12511744`, `PMC12790897`). Serotypes **3 and 19A** remain dominant in adult IPD.

- **Korea Adult IPD Coverage (2019–2021, `PMC12511744` / `PMID:38183392`):** `PCV13` **31.9%** | `PCV15` **36.2%** | `PCV20` **54.3%** | `PPSV23` **58.6%** | **Non-vaccine 41.4%**.
- **PCV21 (`CAPVAXIVE`, MSD):** FDA-approved Jun 2024; **MFDS-approved Aug 27, 2025**. Adds 8 unique serotypes (`15A, 15C, 16F, 23A, 23B, 24F, 31, 35B`) plus 15B cross-reactivity (22 IPD serotypes total), while **omitting serotype 4** and 8 other pediatric serotypes. US ABCs 2018–22 (`MMWR 2025;74:1–8`): ~85% PCV21 vs. ~54% PCV20 (≥65 y), with Western US serotype 4 re-emergence in high-risk adults.
- **KSID 2026 Update (`Infect Chemother 2026;58(3):291–299`):** Recommends **equally** for ≥65 y & high-risk 19–64 y: (1) single-dose **PCV21**, (2) single-dose **PCV20**, or (3) **PCV15 → PPSV23**. Prior Korea CEA put PCV20 at USD 2,677/QALY vs. WTP USD 16,824/QALY (`PMC12511744`). **Gap (`L-022`):** All three are OPA-bridged (no adult clinical-efficacy RCTs), and published 2026 data lack Korean serotype 4 incidence.

## 3. RSV Durability (Yr 2–3) & Postmarketing GBS Safety

| Vaccine | Platform | Pivotal Durability | Real-World Hosp. VE | Status / Safety |
| :--- | :--- | :--- | :--- | :--- |
| **Arexvy** (GSK) | AS01E-adj. RSVPreF3 | `AReSVi-006` 3-season (`PMID:40245915`): **62.9%** (97.5% CI 46.7–74.8) over 30.6 mo (A 69.8%, B 58.6%); Yr 2 67.2% (`PMID:38253338`) | Pooled in `JAMA 2025` (`PMC12398767`): **69%** same season vs. **48%** prior; 55.5% of sample | 1 dose; Yr-2 revax no added benefit. FDA GBS warning (Jan 7, 2025) |
| **Abrysvo** (Pfizer) | Bivalent RSVpreF | `RENOIR` 2-season (`NEJM 2024`, `PMC11777579`): ≥3-sx **88.9%** S1, **77.8%** S2, **81.5%** (63.3–91.6) cumulative; MA 76.3% | Pooled in `JAMA 2025` (`PMC12398767`): **44.2%** of sample; IC 30% vs. 67% (p=0.02); CVD 56% vs. 80% (p=0.03) | 1 dose; CDC ≥75 y & 50–74 y high-risk. FDA GBS warning (Jan 7, 2025) |
| **mResvia** (Moderna) | mRNA-1345 (RSV-A) | `ConquerRSV` (`PMC11574772`): initial **83.7%** (≥2 sx), **82.4%** (≥3 sx); 8.6 mo **61.1%** (≥3 sx); 18.8 mo ref (`PMC13128023`) | **0.3%** (3/953) share in `JAMA 2025` (`PMC12398767`) | 1 dose; FDA supplement Aug 7, 2026 (`BL 125796/127`). ≥60 y & 18–59 y high-risk |

**FDA GBS Safety Communication (Jan 7, 2025):** Medicare SCCS (≥65 y, May 2023–Jul 2024; 1–42 d risk vs. 43–90 d control window) estimated **~9 excess GBS cases/M doses (`Abrysvo`)** and **~7/M (`Arexvy`)**. Evidence is insufficient to establish causality, and **FDA concluded benefits continue to outweigh risks**. Mandated PMR studies track **1.5M (`Abrysvo`)** and **1.9M ≥50 y (`Arexvy`)**. CDC recommends a **single lifetime dose** (not annual).

## 4. Re-Score Table (vs. `RV001`, `a9efc8e`)

Weights: `Hard Outcome (30)` | `Bias Res. (20)` | `Safety (20)` | `Cost/Scale (20)` | `Impact (10)`. Tiers: `≥75` T1, `55–74` T2, `<55` T3.  
Flags: `L-006`=sponsor/COI; `L-022`=hard outcomes vs. surrogates; `L-031`=real-world benefit; `L-032`=screening/healthy-user biases; `L-033`=overdiagnosis/false positives/downstream harms.

| ID | Intervention / Strategy | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Δ vs. RV001 | Tier | Key Evidence & L-xxx Flags |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| RV-02 | High-dose influenza vaccine (HD-IIV, ≥65 y) | 28 | 18 | 18 | 17 | 9 | 90 | +2 | T1 | FLUNITY-HD HF rVE 21.3%, CVD 6.6% (`PMID:41212981`); Korea CEA KRW 5.42M/QALY (`Gong 2026`); `L-006`, `L-031` |
| RV-03 | PCV20 / PCV21 pneumococcal conjugate | 24 | 15 | 19 | 17 | 8 | 83 | 0 | T1 | KSID 2026 equal rec PCV21/20/15+23; OPA-bridged, serotype 4 gap (`ic.2026.0063`); `L-022`, `L-031` |
| RV-04 | Recombinant (RIV4) & adjuvanted influenza | 23 | 16 | 18 | 15 | 8 | 80 | 0 | T1 | No head-to-head vs. HD-TIV; Korea aQIV cost offset (`PMC11085998`); `L-006` |
| RV-06 | Protein RSV: Arexvy / Abrysvo | 24 | 16 | 14 | 14 | 7 | 75 | -1 | T1 | Arexvy 3-season VE 62.9% (`PMID:40245915`); JAMA RWE IC/CVD drop; FDA GBS ~7–9/M; `L-006`, `L-031` |
| RV-08 | mRNA RSV: mResvia (mRNA-1345) | 19 | 15 | 17 | 14 | 6 | 71 | 0 | T2 | ConquerRSV 8.6 mo ≥3 sx 61.1% (`PMC11574772`); 0.3% JAMA RWE share; `L-006`, `L-022` |

*Unchanged from `RV001` (`a9efc8e`): `RV-01` (92, T1), `RV-05` (77, T1), `RV-07` (73, T2), `RV-09` (66, T2), `RV-10` (63, T2), `RV-11` (61, T2), `RV-12` (56, T2), `RV-13` (53, T3), `RV-14` (53, T3), `RV-15` (44, T3), `RV-16` (41, T3; `L-032`, `L-033`).*

## Verified Primary Sources

1. **Johansen ND et al.** *FLUNITY-HD* — *Lancet* 2025;406(10518):2425–34. [PMID:41115437](https://pubmed.ncbi.nlm.nih.gov/41115437/) | `doi:10.1016/S0140-6736(25)01742-8`
2. **Johansen ND et al.** *FLUNITY-HD CVD* — *Circulation* 2026;153(11):798–806. [PMID:41212981](https://pubmed.ncbi.nlm.nih.gov/41212981/) | `doi:10.1161/CIRCULATIONAHA.125.077801`
3. **Gong M et al.** *HD-TIV vs. aTIV CEA in Korea* — *Korean J Clin Pharm* 2026;36(1):30–42. [Full Text](https://www.ekjcp.org/journal/view.html?doi=10.24304/kjcp.2026.36.1.30) | `doi:10.24304/kjcp.2026.36.1.30`
4. **Nham E et al.** *Korea QIV-HD vs. QIV-SD CEA* — [PMC10653759](https://pmc.ncbi.nlm.nih.gov/articles/PMC10653759/)
5. **Korea aQIV CEA** — [PMC11085998](https://pmc.ncbi.nlm.nih.gov/articles/PMC11085998/)
6. **Song JY, Kwon KT et al. (KSID).** *2026 Adult PCV Update* — *Infect Chemother* 2026;58(3):291–9. [Full Text](https://www.icjournal.org/DOIx.php?id=10.3947/ic.2026.0063) | `doi:10.3947/ic.2026.0063`
7. **KSID 2025 Adult PCV Recommendations** — [PMC12511744](https://pmc.ncbi.nlm.nih.gov/articles/PMC12511744/)
8. **Korea Adult IPD Epidemiology** — *Infect Chemother* 2023;55(4):411–21. [PMID:38183392](https://pubmed.ncbi.nlm.nih.gov/38183392/) | `doi:10.3947/ic.2023.0112`
9. **CDC ACIP Adult PCV (≥50 y)** — *MMWR* 2025;74:1–8. [CDC MMWR](https://www.cdc.gov/mmwr/volumes/74/wr/mm7401a1.htm)
10. **Korea Pediatric PCV15/20 Guideline** — [PMC12790897](https://pmc.ncbi.nlm.nih.gov/articles/PMC12790897/)
11. **Ison MG et al.** *AReSVi-006 3-Season* — *Lancet Respir Med* 2025;13(6):517–29. [PMID:40245915](https://pubmed.ncbi.nlm.nih.gov/40245915/) | `doi:10.1016/S2213-2600(25)00048-7`
12. **Ison MG et al.** *AReSVi-006 2-Season* — [PMID:38253338](https://pubmed.ncbi.nlm.nih.gov/38253338/)
13. **Walsh EE et al.** *RENOIR 2-Season* — *N Engl J Med* 2024;391(15):1459–60. [PMC11777579](https://pmc.ncbi.nlm.nih.gov/articles/PMC11777579/) | `doi:10.1056/NEJMc2311560`
14. **Surie D et al.** *RSV 2-Season Hosp. VE* — *JAMA* 2025;334:1442–51. [PMC12398767](https://pmc.ncbi.nlm.nih.gov/articles/PMC12398767/)
15. **mResvia ConquerRSV & FDA** — [PMC11574772](https://pmc.ncbi.nlm.nih.gov/articles/PMC11574772/) | [PMC13128023](https://pmc.ncbi.nlm.nih.gov/articles/PMC13128023/) | [FDA MRESVIA](https://www.fda.gov/vaccines-blood-biologics/vaccines/mresvia)
16. **FDA GBS Safety Communication (Jan 7, 2025)** — [FDA Official Release](https://www.fda.gov/vaccines-blood-biologics/safety-availability-biologics/fda-requires-guillain-barre-syndrome-gbs-warning-prescribing-information-rsv-vaccines-abrysvo-and)
17. **CDC Adult RSV Guidance** — [CDC Guidance](https://www.cdc.gov/rsv/hcp/vaccine-clinical-guidance/adults.html)
18. **Kim SJ, Kim K, Choi S, Chang J, Kim SM, Park SM, Cho HJ.** *BMC Pulm Med* 2019;19(1):268. [PMID:31888597](https://pubmed.ncbi.nlm.nih.gov/31888597/) | `doi:10.1186/s12890-019-1017-1` *(RV001 `"Cho et al., BMC Oral Health 2019"` fix)*

## Queue for RV003+ / FINAL_SYNTHESIS
- **RV003:** Non-industry Korea CEA: HD-TIV vs. aTIV vs. RIV4 using KDCA tender prices and `FLUNITY-HD` HF/CVD rVEs.
- **RV004:** KDCA 2024–26 adult IPD serotype surveillance (PCV21 vs. PCV20; serotype 4 incidence).
- **RV005:** FDA GBS PMR readouts (1.5M `Abrysvo` / 1.9M `Arexvy`) and `mResvia` Yr 2–3 RWE pending (baseline context: `PMC13717415`, single-season 2025–26 VA RWE for mRNA-1345).
- **FINAL_SYNTHESIS:** Integrate vaccine (`RV-01`–`RV-08`) and environmental/oral (`RV-09`–`RV-16`) interventions post-verification.

**Boundary/Hash Check:** `RV001=a9efc8e | RULES_TEMPLATE.md=c0ba358 | Pending/Topline/Epub: FDA 1.5M Abrysvo & 1.9M Arexvy GBS PMR pending; mResvia Yr 2–3 RWE pending; KDCA 2024–26 adult IPD serotype 4 pending; Gong 2026 (Mar 2026, Sanofi COI); Song 2026 (Sep 2026, Epub Aug 27, 2026); FLUNITY-HD Circulation CVD (Mar 2026, Epub Nov 10, 2025); Eur Heart J HF (Dec 7, 2026, Vol. 47, Issue 46, pp. 6978–6983; Epub Aug 29, 2026, ehag709); FDA MRESVIA BL 125796/127 (Aug 7, 2026).`
