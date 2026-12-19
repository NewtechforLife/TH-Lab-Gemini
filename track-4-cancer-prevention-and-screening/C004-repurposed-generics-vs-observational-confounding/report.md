# Track 4 — C004: Repurposed Generics vs. Observational Confounding

**Status:** VERIFIED (Independent Re-Audit Complete · December 2026)  
**Track:** Track 4 — Cancer Prevention and Screening  
**Cycle:** C004 (Repair of empty commit `ce8e580`)  
**Updated:** December 19, 2026  

---

## 1. Executive Summary

Observational pharmacoepidemiology frequently suggests dramatic 30%–50% cancer incidence reductions for low-cost repurposed generics (statins, metformin, non-aspirin NSAIDs) and newer metabolic drugs (GLP-1 receptor agonists). When tested against **randomized controlled trials (RCTs)**, **pooled individual-patient meta-analyses**, or **target trial emulations (TTEs)**, most broad population chemoprevention claims shrink substantially or collapse to null.

- **General-population statins** show **no cancer incidence or mortality benefit** across 27 RCTs (~175,000 participants; RR 1.00, 95% CI 0.96–1.05 for incidence; RR 1.00, 95% CI 0.93–1.08 for mortality; CTT 2012, `PMID: 22276132`).
- **Targeted statin use in chronic hepatitis B (CHB)** with dyslipidemia shows a biologically plausible, adjusted signal for lower hepatocellular carcinoma (HCC) incidence (HR 0.56, 95% CI 0.39–0.80) and liver-related mortality (HR 0.59, 95% CI 0.35–0.99) in a Korean NHIS target trial emulation (Sinn et al., 2023, `PMC10601275`), though residual confounding persists without a completed large-scale RCT and all-cause mortality was null (HR 0.93, 95% CI 0.78–1.11). This is the **only Tier 2 candidate (`67/100`)** in C004—specifically as an adjunct indication in high-risk CHB patients who already have a dyslipidemia indication.
- **Metformin** failed in the landmark phase 3 **MA.32** double-blind RCT in non-diabetic high-risk operable breast cancer (iDFS HR 1.01, 95% CI 0.84–1.21; overall survival HR 1.10, 95% CI 0.86–1.41; Grade 3 nonhematological toxic events 21.5% vs. 17.5%, P=.003; Goodwin et al., 2022, `PMID: 35608580`), illustrating how observational survival advantages vanish under randomization.
- **GLP-1 receptor agonists (GLP-1RAs)** show divergent signals between real-world TTEs and RCT meta-analyses: the OneFlorida+ TTE (n=86,632) found lower overall cancer risk (HR 0.83, 95% CI 0.76–0.91; `PMID: 40839273`), whereas a 50-RCT meta-analysis (≥52 weeks) was null overall (MH-OR 1.05, 95% CI 0.98–1.13) while flagging reduced uterine cancer in obesity trials (MH-OR 0.24, 95% CI 0.06–0.94) alongside a thyroid cancer signal (MH-OR 1.55, 95% CI 1.05–2.27; Silverii et al., 2025, `DOI: 10.1111/dom.16489`).
- **Non-aspirin NSAIDs / COX-2 inhibitors (celecoxib)** genuinely prevent sporadic colorectal adenomas (surrogate endpoint; 3-year RR 0.67 at 200 mg BID and RR 0.55 at 400 mg BID; APC trial, `PMID: 16943400`), but cause unacceptable dose-dependent cardiovascular harm (APC CV HR 2.3–3.4, `PMID: 15713944`; 6-trial pooled CV risk HR 3.1 (95% CI 1.5–6.1) at 400 mg BID, `PMID: 18378608`), rendering routine chemoprevention clinically untenable (`42/100`, Tier 3).

---

## 2. Quantitative Evidence Summary

| Agent / Indication | Primary Study / Design | Cohort Size / Follow-Up | Primary Cancer / Surrogate Endpoint | Key Harm / Null / Mortality Finding | Primary Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Statins — CHB / High-Risk HCC Adjunct** | Korean NHIS Target Trial Emulation (propensity-score matched) | 2,915 users vs. 8,525 nonusers (cholesterol ≥200 mg/dL); 207 HCC events | Incident HCC: **HR 0.56** (95% CI 0.39–0.80); 0.2 vs. 0.3 per 1,000 PY | Liver-related mortality **HR 0.59** (95% CI 0.35–0.99); all-cause mortality **HR 0.93** (95% CI 0.78–1.11); no completed RCT | Sinn et al., *BMC Gastroenterol* 2023 (`PMID: 37880589`, `PMC10601275`) |
| **Statins — General Population** | CTT Collaboration IPD Meta-Analysis (27 RCTs) | ~175,000 (134,537 statin vs. control, 4.8 y; 39,612 more vs. less, 5.1 y) | Incidence (statin vs. control): **RR 1.00** (95% CI 0.96–1.05); more vs. less: **RR 1.00** (95% CI 0.93–1.07) | Cancer mortality: **RR 1.00** (95% CI 0.93–1.08) vs. control; **RR 0.93** (95% CI 0.82–1.06) more vs. less; low LDL-C (<2 mmol/L): **RR 0.92** (99% CI 0.76–1.10) | CTT Collaboration, *PLoS One* 2012 (`PMID: 22276132`, `PMC3261846`) |
| **GLP-1RAs — Obesity-Associated Cancer (TTE)** | OneFlorida+ EHR Target Trial Emulation (2014–2024, 1:1 PS-matched) | 86,632 matched adults (43,317 users vs. 43,315 nonusers) | Overall 14 cancers: **HR 0.83** (95% CI 0.76–0.91, P=.002); endometrial **HR 0.75** (0.57–0.99); ovarian **HR 0.53** (0.29–0.96); meningioma **HR 0.69** (0.48–0.97) | Nonsignificant increased kidney cancer trend: **HR 1.38** (95% CI 0.99–1.93, P=.04); observational residual confounding | Dai et al., *JAMA Oncol* 2025 (`PMID: 40839273`, `PMC12371547`) |
| **GLP-1RAs — All Cancers & Safety Signals (RCTs)** | Meta-Analysis of 50 RCTs (≥52 weeks duration) | 50 diabetes/obesity RCTs | Overall cancer: **MH-OR 1.05** (95% CI 0.98–1.13); uterine cancer in obesity trials: **MH-OR 0.24** (95% CI 0.06–0.94) | Thyroid cancer increased: **MH-OR 1.55** (95% CI 1.05–2.27); colorectal cancer in shorter trials: **MH-OR 1.27** (95% CI 1.03–1.57; likely diagnostic bias) | Silverii et al., *Diabetes Obes Metab* 2025 (`PMID: 40437949`, `DOI: 10.1111/dom.16489`) |
| **Metformin — Adjuvant Breast Cancer** | MA.32 Phase 3 Double-Blind Placebo-Controlled RCT | 3,649 non-diabetic patients (ER/PgR+ primary cohort n=2,533; median f/u 96.2 mo) | ER/PgR+ iDFS: **HR 1.01** (95% CI 0.84–1.21, P=.93); ER/PgR− iDFS: **HR 1.01** (95% CI 0.79–1.30, P=.92) | ER/PgR+ overall survival (death): **HR 1.10** (95% CI 0.86–1.41, P=.47); Grade 3 nonhematological toxic events **21.5% vs. 17.5%** (P=.003) | Goodwin et al., *JAMA* 2022 (`PMID: 35608580`, `PMC9131745`, `NCT01101438`) |
| **Celecoxib — Sporadic Colorectal Adenoma** | APC Phase 3 Double-Blind Placebo-Controlled RCT | 2,035 randomized (679 placebo, 685 200 mg BID, 671 400 mg BID); 3-y f/u | Year-3 adenoma detection: 60.7% placebo vs. 43.2% (200 mg BID, **RR 0.67**, 0.59–0.77) vs. 37.5% (400 mg BID, **RR 0.55**, 0.48–0.64) | CV events in APC: 200 mg BID **RR 2.6** (1.1–6.1) / **HR 2.3** (0.9–5.5); 400 mg BID **RR 3.4** (1.5–7.9) / **HR 3.4** (1.4–7.8); early DSMB halt | Bertagnolli et al., *NEJM* 2006 (`PMID: 16943400`); Solomon et al., *NEJM* 2005 (`PMID: 15713944`) |
| **Celecoxib — Pooled CV Safety** | Cross-Trial IPD Safety Analysis (6 placebo-controlled RCTs) | 7,950 non-arthritis patients (planned f/u 3–7 y) | N/A (safety endpoint) | Composite CV events: Pooled overall: **HR 1.6** (95% CI 1.1–2.3); 400 mg QD: **HR 1.1** (95% CI 0.6–2.0); 200 mg BID: **HR 1.8** (95% CI 1.1–3.1); 400 mg BID: **HR 3.1** (95% CI 1.5–6.1) (dose-regimen trend P=0.0005) | Solomon et al., *Circulation* 2008 (`PMID: 18378608`, `PMC2965408`) |

---

## 3. Observational vs. RCT/TTE Confounding Analysis

Why do repurposed generic drugs repeatedly look like miracle cancer preventives in retrospective cohorts, only to fail in RCTs? Three structural biases dominate:

1. **Immortal Time Bias:** When cohort analyses classify patients as "ever-users" of metformin or statins after cancer diagnosis or cohort entry, person-time elapsed *before* drug initiation is misclassified as exposed time—during which the patient could not have died or developed cancer by definition. Target trial emulation (aligning time zero, eligibility, and treatment assignment) removes this artificial survival buffer.
2. **Healthy-User / Healthcare-Engagement Bias:** Patients who adhere long-term to preventive statins, metformin, or newer anti-obesity medications (GLP-1RAs) also complete screenings more reliably, smoke less, exercise more, and access higher-continuity care. Conversely, severely ill patients have preventive drugs deprescribed ("sick-stopper" bias). Propensity-score matching cannot capture unmeasured socioeconomic, dietary, or frailty gradients.
3. **Surrogate vs. Mortality & Detection Bias:**
   - **Adenoma ≠ Cancer Mortality:** Celecoxib robustly lowers 3-year colorectal adenoma recurrence (APC trial), a valid surrogate for polyp suppression, yet cardiovascular morbidity and mortality far outweigh any speculative downstream CRC mortality reduction in average-risk patients.
   - **Diagnostic Ascertainment Bias:** In Silverii et al. (2025), GLP-1RA users showed an excess of colorectal cancer only in *shorter-term* RCTs (MH-OR 1.27, 95% CI 1.03–1.57), consistent with heightened GI symptom workups (colonoscopy) rather than rapid carcinogenesis. Similarly, the thyroid cancer signal (MH-OR 1.55) warrants monitoring for both surveillance bias and true biological risk.
   - **Non-randomized Null vs. Benefit:** CTT's 27 RCTs (~175,000 patients) eliminated confounding and showed zero overall cancer incidence or mortality reduction from statins (RR 1.00), while MA.32 ruled out a clinically meaningful adjuvant metformin benefit in non-diabetic breast cancer (iDFS HR 1.01; OS HR 1.10).

---

## 4. Track 4 Scoring Rubric

Scoring follows `RULES_TEMPLATE.md`: `Mort/Inc (30) + Bias Res. (20) + Safety (20) + Cost/Scale (20) + Impact (10) = Total (100)`.  
Tier thresholds: **Tier 1** (`≥75`), **Tier 2** (`55–74`), **Tier 3** (`<55`).

| Intervention | Mort/Inc (30) | Bias Res. (20) | Safety (20) | Cost/Scale (20) | Impact (10) | Total (100) | Tier |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Statins — Targeted CHB / High-Risk HCC Adjunct** | 16 | 11 | 17 | 17 | 6 | **67** | **Tier 2** |
| **Statins — General Population (CTT 27 RCTs)** | 5 | 18 | 16 | 9 | 2 | **50** | **Tier 3** |
| **GLP-1RAs — Obesity-Associated Cancer Prevention** | 12 | 11 | 12 | 7 | 6 | **48** | **Tier 3** |
| **Metformin — General / Adjuvant (MA.32)** | 5 | 16 | 13 | 11 | 2 | **47** | **Tier 3** |
| **Non-Aspirin NSAIDs / COX-2 Inhibitor (Celecoxib)** | 11 | 16 | 4 | 8 | 3 | **42** | **Tier 3** |

---

## 5. Korea / East Asia & Global Translational Takeaways

- **Korea / East Asia CHB Context:** Chronic hepatitis B remains a leading driver of HCC in South Korea and East Asia. Sinn et al. (2023) leveraged the Korean National Health Insurance Service (NHIS) database to support active statin prescribing *specifically for CHB patients who already meet dyslipidemia indications* (total cholesterol ≥200 mg/dL), where dual cardiovascular and potential hepatic risk reduction aligns at very low generic cost. Routine statin prescribing solely for cancer prevention in normolipidemic individuals without CV risk is **not** supported by RCT evidence.
- **Metformin & Obesity:** In both East Asian and Western populations, metformin should remain anchored to glycemic/metabolic indications rather than off-label cancer prevention or adjuvant breast cancer therapy.
- **GLP-1RAs:** High drug cost, long-term adherence uncertainty, thyroid cancer signals (`MH-OR 1.55`), and lack of dedicated cancer-endpoint RCTs prevent positioning GLP-1RAs as population cancer-prevention agents today; cancer risk reduction remains a secondary hypothesis alongside weight loss and cardiometabolic benefit.
- **Celecoxib / Non-Aspirin NSAIDs:** Avoid routine chemoprevention use for sporadic colorectal neoplasia due to dose-dependent cardiovascular toxicity; reserve COX-2 inhibition strictly for approved indications (e.g., arthritis/pain with GI risk) or selected specialist hereditary polyposis contexts outside the scope of general population screening.

---

## 6. Queue for C005+ / FINAL_SYNTHESIS

1. Monitor ongoing or future **randomized trials of statins in CHB / compensated cirrhosis** to resolve residual confounding in Sinn et al. (2023).
2. Track **longer-term (>5-year) adjudicated cancer endpoints** in GLP-1RA cardiovascular outcomes trials (CVOTs) and obesity trials—specifically evaluating endometrial, ovarian, kidney, and thyroid cancer incidence separately from detection bias.
3. Synthesize Track 4 Tier 1–3 rankings in `FINAL_SYNTHESIS`, contrasting **proven structural prevention/screening** (HPV vaccination, FIT/colonoscopy, Korea *H. pylori*/endoscopy context from C001–C003) against **low-yield or confounded pharmacologic repurposing** (C004).

---

## Verified Primary Sources

1. **Sinn DH, Kang D, Park Y, Kim H, Hong YS, Cho J, Gwak GY.** Statin use and the risk of hepatocellular carcinoma among patients with chronic hepatitis B: an emulated target trial using longitudinal nationwide population cohort data. *BMC Gastroenterol.* 2023 Oct 25;23(1):366. `PMID: 37880589` | `PMCID: PMC10601275` | `DOI: 10.1186/s12876-023-02996-w`. https://pmc.ncbi.nlm.nih.gov/articles/PMC10601275/
2. **Cholesterol Treatment Trialists' (CTT) Collaboration; Emberson JR, Kearney PM, Blackwell L, Newman C, Reith C, Bhala N, Holland L, Peto R, Keech A, Collins R, Simes J, Baigent C.** Lack of effect of lowering LDL cholesterol on cancer: meta-analysis of individual data from 175,000 people in 27 randomised trials of statin therapy. *PLoS One.* 2012;7(1):e29849. `PMID: 22276132` | `PMCID: PMC3261846` | `DOI: 10.1371/journal.pone.0029849`. https://pubmed.ncbi.nlm.nih.gov/22276132/
3. **Goodwin PJ, Chen BE, Gelmon KA, Whelan TJ, Ennis M, Lemieux J, Ligibel JA, Hershman DL, Mayer IA, Hobday TJ, et al.** Effect of Metformin vs Placebo on Invasive Disease-Free Survival in Patients With Breast Cancer: The MA.32 Randomized Clinical Trial. *JAMA.* 2022 May 24;327(20):1963–1973. `PMID: 35608580` | `PMCID: PMC9131745` | `DOI: 10.1001/jama.2022.6147` | `NCT01101438`. https://pubmed.ncbi.nlm.nih.gov/35608580/
4. **Dai H, Li Y, Lee YA, Lu Y, George TJ, Donahoo WT, Lee KP, Nakshatri H, Allen J, Guo Y, Sun RC, Guo J, Bian J.** GLP-1 Receptor Agonists and Cancer Risk in Adults With Obesity. *JAMA Oncol.* 2025 Oct 1;11(10):1186–1193. `PMID: 40839273` | `PMCID: PMC12371547` | `DOI: 10.1001/jamaoncol.2025.2681`. https://pubmed.ncbi.nlm.nih.gov/40839273/
5. **Silverii GA, Marinelli C, Bettarini C, Del Vescovo GG, Monami M, Mannucci E.** GLP-1 receptor agonists and the risk for cancer: A meta-analysis of randomized controlled trials. *Diabetes Obes Metab.* 2025 Aug;27(8):4454–4468. `PMID: 40437949` | `PMCID: PMC12232360` | `DOI: 10.1111/dom.16489`. https://pubmed.ncbi.nlm.nih.gov/40437949/
6. **Bertagnolli MM, Eagle CJ, Zauber AG, Redston M, Solomon SD, Kim K, Tang J, Rosenstein RB, Wittes J, Corle D, et al.; APC Study Investigators.** Celecoxib for the prevention of sporadic colorectal adenomas. *N Engl J Med.* 2006 Aug 31;355(9):873–884. `PMID: 16943400` | `DOI: 10.1056/NEJMoa061355` | `NCT00005094`. https://pubmed.ncbi.nlm.nih.gov/16943400/
7. **Solomon SD, McMurray JJV, Pfeffer MA, Wittes J, Fowler R, Finn P, Anderson WF, Zauber A, Hawk E, Bertagnolli M; APC Study Investigators.** Cardiovascular risk associated with celecoxib in a clinical trial for colorectal adenoma prevention. *N Engl J Med.* 2005 Mar 17;352(11):1071–1080. `PMID: 15713944` | `DOI: 10.1056/NEJMoa050405`. https://pubmed.ncbi.nlm.nih.gov/15713944/
8. **Solomon SD, Wittes J, Finn PV, Fowler R, Viner J, Bertagnolli MM, Arber N, Levin B, Meinert CL, Martin B, et al.; Cross Trial Safety Assessment Group.** Cardiovascular risk of celecoxib in 6 randomized placebo-controlled trials: the cross trial safety analysis. *Circulation.* 2008 Apr 22;117(16):2104–2113. `PMID: 18378608` | `PMCID: PMC2965408` | `DOI: 10.1161/CIRCULATIONAHA.108.764530`. https://pubmed.ncbi.nlm.nih.gov/18378608/
