# Track 7 — SL001: Sleep, Circadian Health & OSA — Landscape & Master Ledger

**Status:** VERIFIED (Independent Audit Passed · December 2026) | **Track:** Track 7 — Sleep, Circadian Health & OSA | **Date:** December 21, 2026 | **Baseline:** `RULES_TEMPLATE.md` (`c0ba358`)

## Executive Summary

Modeling estimates 936 million adults aged 30–69 have mild-to-severe OSA and 425 million have moderate-to-severe OSA globally (`PMID: 31300334`). This baseline ledger evaluates **15 interventions, screening strategies, delivery models, and deprescribing targets** using the 5-domain 100-point rubric (`Hard Outcome 30 | Bias Res. 20 | Safety 20 | Cost/Scale 20 | Impact 10`; `T1 ≥75`, `T2 55–74`, `T3 <55`).

1. **Behavioral/circadian foundations lead risk-adjusted value.** `CBT-I` (87, T1) is first-line for chronic insomnia; sleep regularity/light hygiene (81, T1) and alcohol/sedative avoidance (78, T1) offer minimal harm at scale.
2. **OSA treatment diverges on symptoms vs. hard CVD events.** `CPAP` (77, T1) normalizes AHI, reduces sleepiness, and modestly lowers BP, yet was **neutral on ITT CVD events** in `SAVE`/`RICCADSA`/`ISAACC` (`PMID: 27571048`; `PMID: 26914592`; `PMID: 31839558`). Behavioral weight loss (`Sleep AHEAD`, 78, T1) achieves durable AHI drops in T2D + obesity. `Tirzepatide` (`SURMOUNT-OSA`, 69, T2) gained FDA approval Dec 20, 2024 for obesity-related moderate-to-severe OSA, pending hard CVD trials, durability, and access.
3. **Chronic sedatives drive avoidable harm.** Anticholinergic antihistamines (40, T3) and chronic BZDs/Z-drugs (36, T3) carry fall, fracture, cognitive, and mortality signals—including Korean zolpidem fracture data (`PMID: 22880153`). `DORAs` (63, T2) offer safer maintenance than Z-drugs when `CBT-I` falls short, but lack hard outcome trials.

## Tier Distribution

| Tier | Band | Count | Share | IDs |
| --- | --- | --- | --- | --- |
| **T1** | ≥75 | 6 | 40.0% | `SL-01`–`SL-06` |
| **T2** | 55–74 | 7 | 46.7% | `SL-07`–`SL-13` |
| **T3** | <55 | 2 | 13.3% | `SL-14`–`SL-15` |
| **Total** | — | **15** | **100.0%** | — |

## Master Ledger

| ID | Intervention / Strategy | Hard Outcome (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier | Primary Evidence & Key Caveat |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `SL-01` | **CBT-I** (in-person & digital) | 24 | 16 | 20 | 18 | 9 | 87 | **T1** | SOL −19m, WASO −26m, SE +10% (`PMID: 26054060`); dCBT-I improves QOL (`PMID: 30264137`). Limited blinding; no mortality RCTs. |
| `SL-02` | **Sleep regularity & light** (AM bright, PM low blue) | 21 | 12 | 20 | 20 | 8 | 81 | **T1** | UK Biobank: regularity predicts mortality > duration (`PMID: 37738616`). Observational; no mortality RCTs. |
| `SL-03` | **Alcohol & sedative avoidance** | 18 | 13 | 20 | 20 | 7 | 78 | **T1** | Alcohol linked to ~25% higher OSA risk (`PMID: 29458744`). Largely observational. |
| `SL-04` | **Behavioral weight loss** (`Sleep AHEAD`) | 21 | 15 | 19 | 15 | 8 | 78 | **T1** | 10-yr RCT: durable weight & AHI drop in T2D (`PMID: 32721163`). ~50% missing PSG; 16% CPAP use. |
| `SL-05` | **CPAP** (symptomatic mod–severe OSA) | 20 | 16 | 18 | 14 | 9 | 77 | **T1** | Improves sleepiness/BP; **null ITT CVD** in `SAVE`/`RICCADSA`/`ISAACC` (`PMID: 27571048`; `PMID: 26914592`; `PMID: 31839558`). |
| `SL-06` | **STOP-BANG & HSAT triage** | 17 | 15 | 19 | 18 | 7 | 76 | **T1** | STOP-BANG ≥3: 87% sens/49% spec (`PMID: 26658438`). Asymptomatic screening = USPSTF **I** (`PMID: 36378202`). |
| `SL-07` | **Mandibular advancement devices (MAD)** | 18 | 14 | 17 | 13 | 7 | 69 | **T2** | BP effect near CPAP (`PMID: 26624827`). Lower AHI efficacy; dental/TMJ AEs; no CVD RCTs. |
| `SL-08` | **Tirzepatide** (`SURMOUNT-OSA`) | 22 | 17 | 14 | 7 | 9 | 69 | **T2** | Phase 3 (n=469): large AHI/weight drop (`PMID: 38912654`, `NCT05412004`); FDA Dec 2024. High cost; no OSA CVD trial yet. |
| `SL-09` | **Positional therapy** | 14 | 12 | 19 | 17 | 5 | 67 | **T2** | Cochrane: beats control, inferior to CPAP (`PMID: 31041813`). Positional OSA only; variable adherence. |
| `SL-10` | **DORAs** (`daridorexant`/`lemborexant`/`suvorexant`) | 16 | 16 | 15 | 9 | 7 | 63 | **T2** | Phase 3 onset/maintenance benefit (`PMID: 35065036`; `PMID: 32585700`; `PMID: 27998379`). Costly; industry-funded. |
| `SL-11` | **Korea NHIS CPAP model** | 15 | 10 | 18 | 13 | 7 | 63 | **T2** | Raises 3-mo compliance (`PMID: 33561916`); n=102,564 cohort shows retention gap (`PMID: 41130143`, *Epub* Oct 2025). |
| `SL-12` | **Low-dose melatonin** | 12 | 12 | 17 | 17 | 4 | 62 | **T2** | Helps jet lag (`PMID: 12076414`); insomnia SOL −7.1m, TST +8.3m (`PMID: 23691095`). AASM advises *against* insomnia (`PMID: 27998379`). |
| `SL-13` | **Shift-work mitigation** (light/naps/edu) | 11 | 9 | 18 | 17 | 5 | 60 | **T2** | Cochrane (17 RCTs, n=556): low/very-low certainty (`PMID: 27549931`). No hard injury/CVD RCTs. |
| `SL-14` | **Anticholinergic antihistamines** (`diphenhydramine`/`doxylamine`) | 6 | 10 | 6 | 16 | 2 | 40 | **T3** | ACT cohort: dementia HR 1.54 for >1,095 TSDDs (`PMID: 25621434`). Beers 2023 **Avoid** (`PMID: 37139824`); AASM *against* (`PMID: 27998379`). |
| `SL-15` | **Chronic BZDs / Z-drugs** (`zolpidem` etc.) | 8 | 9 | 4 | 12 | 3 | 36 | **T3** | AD case-control (`PMID: 25208536`); mortality HR 3.60–5.32 (`PMID: 22371848`); KR fracture aOR 1.72 (`PMID: 22880153`). Deprescribe. |

## Key Findings & Bias Flags

- **`L-006` (Sponsor/Funding Bias & COI — DORAs & Tirzepatide):** Phase 3 trials (`NCT03545191`, `NCT03575104`, `NCT02952820`, `NCT05412004`) are sponsor-funded, 3–12 mo duration, using AHI/diary surrogates rather than hard CVD endpoints. `SURMOUNT-OSA` mean BMI ~38.7–39.1 limits transferability to leaner East Asian OSA phenotypes.
- **`L-022` (Hard Outcomes vs. Surrogates — CPAP Adherence Subgroups):** Per-protocol analyses (`≥4 h/night`) in `SAVE`/`RICCADSA`/`ISAACC` suggest lower CV events, whereas prespecified ITT analyses were **neutral** (`PMID: 27571048`; `PMID: 26914592`; `PMID: 31839558`). Do not treat adherence subgroups or AHI/BP surrogates as causal primary evidence for hard CVD outcomes.
- **`L-031` (Real-World Benefit — Behavioral Trials: Blinding & Attrition):** `CBT-I` (`PMID: 26054060`; `PMID: 30264137`) cannot fully blind participants. `Sleep AHEAD` (`PMID: 32721163`) had ~50% missing 10-yr PSG and 16% concurrent CPAP use; evaluate tangible patient-important outcomes rather than theoretical effect sizes.
- **`L-032` (Screening Biases — STOP-BANG/HSAT Spectrum Bias):** Meta-analytic accuracy (`PMID: 26658438`) reflects clinic/surgical high-pretest cohorts. USPSTF 2022 (`PMID: 36378202`) keeps an **I statement** for asymptomatic general-population screening.
- **`L-033` (Overdiagnosis, False Positives & Downstream Harms — Hypnotics & Screening):** Sleep disruption and anxiety precede dementia diagnosis, biasing observational associations (`PMID: 25621434`; `PMID: 25208536`). Mortality HRs in `PMID: 22371848` remain implausibly large even at <18 pills/year. Still, acute fractures (`PMID: 22880153`), tolerance, downstream harms, and Beers 2023 (`PMID: 37139824`) lock T3 status.

## East Asia & Korea Context

- **Phenotype & Burden:** East Asia carries high OSA prevalence (`PMID: 31300334`), often driven by craniofacial anatomy at lower BMI than Western trials.
- **NHIS CPAP Coverage:** July 2018 Korean NHI reimbursement cut cost barriers and improved 3-mo compliance (`PMID: 33561916`), but 9-mo adherence fell (47% NHI vs. 22% pre-insurance). Nationwide data (n=102,564; `PMID: 41130143`, *Epub* Oct 2025) supports flexible maintenance rules and incentives.
- **Hypnotic Fracture Risk:** Korean HIRA case-crossover analysis (1,508 fractures) found `zolpidem` increased fracture odds (**aOR 1.72, 95% CI 1.37–2.16**; `PMID: 22880153`).

## Queue for SL002+

1. **`SL002`** — Digital `CBT-I` & `DORA` deprescribing pathways in Korea/East Asia (tapering `zolpidem`/BZDs).
2. **`SL003`** — `Tirzepatide` / incretin therapy in leaner Asian-phenotype OSA (NHIS cost-effectiveness & off-drug rebound).
3. **`SL004`** — `CPAP` responder phenotyping (hypoxic burden, sleepy vs. non-sleepy) & combination therapy.
4. **`SL005`** — Consumer sleep wearables vs. PSG, orthosomnia harms, and circadian regularity cardiometabolic trials.

## Verified Primary Sources

1. Trauer JM et al. Cognitive Behavioral Therapy for Chronic Insomnia. *Ann Intern Med*. 2015;163(3):191–204. [PMID: 26054060](https://pubmed.ncbi.nlm.nih.gov/26054060/) | [DOI: 10.7326/M14-2841](https://doi.org/10.7326/M14-2841)
2. Espie CA et al. Digital CBT-I RCT. *JAMA Psychiatry*. 2019;76(1):21–30. [PMID: 30264137](https://pubmed.ncbi.nlm.nih.gov/30264137/) | [DOI: 10.1001/jamapsychiatry.2018.2745](https://doi.org/10.1001/jamapsychiatry.2018.2745) (`ISRCTN60530898`)
3. Windred DP et al. Sleep regularity & mortality (UK Biobank). *Sleep*. 2024;47(1):zsad253. [PMID: 37738616](https://pubmed.ncbi.nlm.nih.gov/37738616/) | [DOI: 10.1093/sleep/zsad253](https://doi.org/10.1093/sleep/zsad253)
4. Slanger TE et al. Non-pharmacological interventions for shift work. *Cochrane Database Syst Rev*. 2016;(8):CD010641. [PMID: 27549931](https://pubmed.ncbi.nlm.nih.gov/27549931/) | [DOI: 10.1002/14651858.CD010641.pub2](https://doi.org/10.1002/14651858.CD010641.pub2)
5. Benjafield AV et al. Global prevalence & burden of OSA. *Lancet Respir Med*. 2019;7(8):687–698. [PMID: 31300334](https://pubmed.ncbi.nlm.nih.gov/31300334/) | [DOI: 10.1016/S2213-2600(19)30198-5](https://doi.org/10.1016/S2213-2600(19)30198-5)
6. Nagappa M et al. STOP-Bang validation meta-analysis. *PLoS One*. 2015;10(12):e0143697. [PMID: 26658438](https://pubmed.ncbi.nlm.nih.gov/26658438/) | [DOI: 10.1371/journal.pone.0143697](https://doi.org/10.1371/journal.pone.0143697)
7. USPSTF. Screening for OSA in Adults. *JAMA*. 2022;328(19):1945–1950. [PMID: 36378202](https://pubmed.ncbi.nlm.nih.gov/36378202/) | [DOI: 10.1001/jama.2022.20304](https://doi.org/10.1001/jama.2022.20304)
8. McEvoy RD et al. CPAP for CV events in OSA (SAVE). *N Engl J Med*. 2016;375(10):919–931. [PMID: 27571048](https://pubmed.ncbi.nlm.nih.gov/27571048/) | [DOI: 10.1056/NEJMoa1606599](https://doi.org/10.1056/NEJMoa1606599) | `NCT00738179`
9. Peker Y et al. RICCADSA RCT. *Am J Respir Crit Care Med*. 2016;194(5):613–620. [PMID: 26914592](https://pubmed.ncbi.nlm.nih.gov/26914592/) | [DOI: 10.1164/rccm.201601-0088OC](https://doi.org/10.1164/rccm.201601-0088OC) | `NCT00519597`
10. Sánchez-de-la-Torre M et al. ISAACC RCT. *Lancet Respir Med*. 2020;8(4):359–367. [PMID: 31839558](https://pubmed.ncbi.nlm.nih.gov/31839558/) | [DOI: 10.1016/S2213-2600(19)30271-1](https://doi.org/10.1016/S2213-2600(19)30271-1)
11. Bratton DJ et al. CPAP vs MAD & BP meta-analysis. *JAMA*. 2015;314(21):2280–2293. [PMID: 26624827](https://pubmed.ncbi.nlm.nih.gov/26624827/) | [DOI: 10.1001/jama.2015.16303](https://doi.org/10.1001/jama.2015.16303)
12. Malhotra A et al. Tirzepatide for OSA & Obesity (SURMOUNT-OSA). *N Engl J Med*. 2024;391(13):1193–1205. [PMID: 38912654](https://pubmed.ncbi.nlm.nih.gov/38912654/) | [DOI: 10.1056/NEJMoa2404881](https://doi.org/10.1056/NEJMoa2404881) | `NCT05412004`
13. U.S. FDA. FDA Approves First Medication for OSA (Zepbound). Press Release, Dec 20, 2024. [https://www.fda.gov/news-events/press-announcements/fda-approves-first-medication-obstructive-sleep-apnea](https://www.fda.gov/news-events/press-announcements/fda-approves-first-medication-obstructive-sleep-apnea)
14. Kuna ST et al. Sleep AHEAD 10-Yr Results. *Am J Respir Crit Care Med*. 2021;203(2):221–229. [PMID: 32721163](https://pubmed.ncbi.nlm.nih.gov/32721163/) | [DOI: 10.1164/rccm.201912-2511OC](https://doi.org/10.1164/rccm.201912-2511OC)
15. Srijithesh PR et al. Positional therapy for OSA. *Cochrane Database Syst Rev*. 2019;5(5):CD010990. [PMID: 31041813](https://pubmed.ncbi.nlm.nih.gov/31041813/) | [DOI: 10.1002/14651858.CD010990.pub2](https://doi.org/10.1002/14651858.CD010990.pub2)
16. Simou E et al. Alcohol & risk of sleep apnoea. *Sleep Med*. 2018;42:38–46. [PMID: 29458744](https://pubmed.ncbi.nlm.nih.gov/29458744/) | [DOI: 10.1016/j.sleep.2017.12.005](https://doi.org/10.1016/j.sleep.2017.12.005)
17. Mignot E et al. Daridorexant Phase 3 RCTs. *Lancet Neurol*. 2022;21(2):125–139. [PMID: 35065036](https://pubmed.ncbi.nlm.nih.gov/35065036/) | [DOI: 10.1016/S1474-4422(21)00436-1](https://doi.org/10.1016/S1474-4422(21)00436-1) | `NCT03545191`, `NCT03575104`
18. Kärppä M et al. Lemborexant SUNRISE 2. *Sleep*. 2020;43(9):zsaa123. [PMID: 32585700](https://pubmed.ncbi.nlm.nih.gov/32585700/) | [DOI: 10.1093/sleep/zsaa123](https://doi.org/10.1093/sleep/zsaa123) | `NCT02952820`
19. Sateia MJ et al. AASM Chronic Insomnia Guideline. *J Clin Sleep Med*. 2017;13(2):307–349. [PMID: 27998379](https://pubmed.ncbi.nlm.nih.gov/27998379/) | [DOI: 10.5664/jcsm.6470](https://doi.org/10.5664/jcsm.6470)
20. Herxheimer A, Petrie KJ. Melatonin for jet lag. *Cochrane Database Syst Rev*. 2002;(2):CD001520. [PMID: 12076414](https://pubmed.ncbi.nlm.nih.gov/12076414/) | [DOI: 10.1002/14651858.CD001520](https://doi.org/10.1002/14651858.CD001520)
21. Ferracioli-Oda E et al. Melatonin meta-analysis. *PLoS One*. 2013;8(5):e63773. [PMID: 23691095](https://pubmed.ncbi.nlm.nih.gov/23691095/) | [DOI: 10.1371/journal.pone.0063773](https://doi.org/10.1371/journal.pone.0063773)
22. Gray SL et al. Anticholinergics & incident dementia. *JAMA Intern Med*. 2015;175(3):401–407. [PMID: 25621434](https://pubmed.ncbi.nlm.nih.gov/25621434/) | [DOI: 10.1001/jamainternmed.2014.7663](https://doi.org/10.1001/jamainternmed.2014.7663)
23. 2023 AGS Beers Criteria Update Expert Panel. *J Am Geriatr Soc*. 2023;71(7):2052–2081. [PMID: 37139824](https://pubmed.ncbi.nlm.nih.gov/37139824/) | [DOI: 10.1111/jgs.18372](https://doi.org/10.1111/jgs.18372)
24. Billioti de Gage S et al. Benzodiazepine use & AD. *BMJ*. 2014;349:g5205. [PMID: 25208536](https://pubmed.ncbi.nlm.nih.gov/25208536/) | [DOI: 10.1136/bmj.g5205](https://doi.org/10.1136/bmj.g5205)
25. Kripke DF et al. Hypnotics & mortality/cancer. *BMJ Open*. 2012;2(1):e000850. [PMID: 22371848](https://pubmed.ncbi.nlm.nih.gov/22371848/) | [DOI: 10.1136/bmjopen-2012-000850](https://doi.org/10.1136/bmjopen-2012-000850)
26. Choi W, Bae M, Chung Y. Korea NHI & PAP compliance. *Clin Exp Otorhinolaryngol*. 2022;15(1):100–106. [PMID: 33561916](https://pubmed.ncbi.nlm.nih.gov/33561916/) | [DOI: 10.21053/ceo.2020.02362](https://doi.org/10.21053/ceo.2020.02362)
27. Chang JH et al. PAP adherence in 102,564 Korean OSA patients. *Sleep Med*. 2025 Dec;136:106859. [PMID: 41130143](https://pubmed.ncbi.nlm.nih.gov/41130143/) | [DOI: 10.1016/j.sleep.2025.106859](https://doi.org/10.1016/j.sleep.2025.106859) (*Epub* Oct 19, 2025)
28. Kang DY et al. Zolpidem & fracture risk in Korean elderly. *J Prev Med Public Health*. 2012;45(4):219–226. [PMID: 22880153](https://pubmed.ncbi.nlm.nih.gov/22880153/) | [DOI: 10.3961/jpmph.2012.45.4.219](https://doi.org/10.3961/jpmph.2012.45.4.219)

**Boundary/Hash Check:** `RULES_TEMPLATE.md=c0ba358` | Pending/Topline/Epub/Preprint: `PMID: 41130143` (*Epub* 2025 Oct 19); `tirzepatide` OSA hard CVD/mortality trials = *pending*; `CBT-I`/`DORA`/`MAD` mortality RCTs = *none completed*.
