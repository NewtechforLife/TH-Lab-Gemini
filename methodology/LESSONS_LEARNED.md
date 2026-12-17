# Methodological Lessons Learned (`TH-Lab-Gemini`)

**Repository:** `TH-Lab-Gemini` · **Version:** `v1.0` · **Last Updated:** December 2026 (post-Project 002)

> Living, versioned ledger of methodological lessons, failure modes, and scoring adjustments distilled after **every** research cycle. Every new project (`003+`) MUST read this file before beginning investigation and append new lessons (`L-0XX`) before closing.

---

## Active Lessons Log

| ID | Source Project | Category | Insight / Failure Mode Observed | Actionable Rule Applied to All Future Studies |
| :--- | :--- | :--- | :--- | :--- |
| **L-001** | Project 001 | Regulatory / Clinical Translation | The FDA does not recognize "aging" as a treatable indication, and broad multi-morbidity trials (e.g., TAME metformin) face multi-year funding delays (still raising funds as of Oct 2026). | **Disease-Anchor Requirement:** Evaluate every candidate's translational path against a concrete, approvable disease indication (e.g., MASH fibrosis, IPF, sarcopenia, optic neuropathy) rather than generic "anti-aging." |
| **L-002** | Project 001 & 002 | Sex-Specific Biology | Multiple NIA ITP mouse lifespan hits (canagliflozin, acarbose, 17α-estradiol) show strong **male-biased** survival gains, whereas PEARL reported lean-mass and pain improvements predominantly in **women**. | **Dual-Sex Disaggregation:** Never pool or extrapolate single-sex survival/efficacy claims. Flag sex-stratified effects explicitly in scoring and mandate **both sexes** in *in vivo* validation protocols. |
| **L-003** | Project 001 | Biomarkers / Aging Clocks | An October 2026 *Aging Cell* re-analysis found earlier biological-age reversals failed to replicate across independent clocks. Single-clock "years reversed" claims are fragile. | **Multi-Clock Consensus Rule:** Reject single-clock claims as standalone efficacy proof. Require ≥2 orthogonal clocks (e.g., epigenetic + proteomic/transcriptomic) paired with hard functional endpoints. |
| **L-004** | Project 001 | Replication / Negative Data | Longitudinal NIA/NIH data (*Science*, June 2025) overturned the 2023 *Science* taurine hypothesis, showing circulating taurine does not universally decline with age across humans, primates, and mice. | **Falsification-First Literature Pass:** Actively search for **post-publication replication failures, longitudinal contradictions, and null trials** before scoring any candidate. Retain overturned hypotheses as negative benchmarks. |
| **L-005** | Project 001 & 002 | Formulation & Exposure | In the PEARL trial, compounded rapamycin capsules reached only ~33% of commercial sirolimus blood levels (~66% lower effective dose), confounding efficacy interpretation. | **Independent Analytical QC Gate:** Never compare clinical or preclinical doses without verifying formulation PK/bioavailability. Require independent LC-MS/MS purity (≥98% small molecules / ≥95% monomer biologics) and PK confirmation prior to wet-lab efficacy scoring. |
| **L-006** | Project 001 & 002 | Bias & Data Independence | Urolithin A (Mitopure) has the strongest functional muscle RCTs among supplements, but major trials were funded by a single sponsor (Amazentis/Timeline); corrected meta-analysis (PMC13440176) attenuated pooled 6MWT significance. | **Sponsor-Concentration Penalty:** Apply explicit deduction in the *Data Independence* rubric criterion when pivotal evidence comes exclusively from one commercial sponsor or unadjusted multi-arm analyses. |
| **L-007** | Project 001 & 002 | Patient / Cell Stratification | D+Q missed its primary endpoint in the 2024 bone RCT (postmenopausal women), yet exploratory gains appeared in the highest T-cell `p16` tertile; in Oct 2026, D+Q met its primary endpoint in fibrotic MASH. | **Burden-Stratified Design:** Senolytics and targeted gerotherapeutics must not be scored on unstratified populations alone. Require baseline target-burden stratification (e.g., `p16^low` vs. `p16^high`) in scoring and wet-lab protocols. |
| **L-008** | Project 001 & 002 | Safety / Emerging Modalities | Small-molecule OSK chemical reprogramming cocktails reverse transcriptomic age in cells (<1 wk), but carry inherent risks of somatic identity loss, sustained pluripotency, and teratogenicity. | **Identity & Oncogenicity Hard Gate:** Score chemical/genetic reprogramming separately on reversibility, scRNA-seq lineage-identity retention, zero sustained pluripotency (`NANOG`/`LIN28A`/`TRA-1-60`), and soft-agar/karyotype safety before any *in vivo* advance. |
| **L-009** | Project 001 | Clinical Safety Trade-offs | Anti-IL-1β therapy (canakinumab, CANTOS) cut recurrent CV events independent of lipids (HR 0.83) but increased fatal infections and failed to reduce all-cause mortality (HR 0.94, p=0.31). | **All-Cause Mortality & Host-Defense Check:** For every immunomodulatory / inflammaging candidate, record infection risk and all-cause mortality separately from surrogate biomarker or disease-specific event reductions. |
| **L-010** | Project 002 | Research Discipline / Sequencing | Premature outreach to CROs or labs wastes leverage before the full candidate landscape is systematically mapped, scored, and pressure-tested against falsification criteria. | **Evidence Maturity Before Outreach:** Do not initiate external wet-lab outreach or commit testing budgets until the full priority queue has been systematically evaluated using the Master Ledger rubric. |
| **L-011** | Architecture Setup | Communication / Reporting | Long technical reports make it harder for decision-makers to immediately grasp what was studied, why, and what the bottom-line takeaway is. | **3-Item Plain-Language Summary Rule:** Every completed study report to the user MUST end with a concise, easy-to-read 3-item summary: (1) 연구주제 (Research Topic), (2) 연구목적 (Research Purpose), (3) 결론 (Conclusion). |

---

## Template for Appending Future Lessons (Project 003+)

```markdown
| **L-0XX** | Project 00X | [Category] | [Observed failure mode, replication conflict, PK/safety surprise, or new methodological insight] | **[Rule Title]:** [Concrete, verifiable rule change applied to all subsequent cycles] |
```

### Revision History
- **v1.0 (Dec 2026):** Initial ledger distilled from Project 001 (`001-gerotherapeutic-candidates`), Project 002 (`002-wetlab-protocols-and-partners`), and reporting requirements.
