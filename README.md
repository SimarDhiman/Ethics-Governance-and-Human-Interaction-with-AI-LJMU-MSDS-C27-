# Thesis Analysis Notebooks — *Ethics, Governance and Human Interaction with AI*

**Author:** SIMAR (Student ID PN1196263) · MS Data Science, Liverpool John Moores University
**Supervisor:** Dr. Bharti Bisht · **Year:** 2026

Jupyter notebooks containing the data analysis behind the thesis. They produce the figures and
tables for **Chapter 4 (AI misuse)**, **Chapter 5 (governance evaluation)** and **Chapter 6 (gap
analysis & recommendations)**. A single rule runs throughout: *every number on every chart is
computed from the data — nothing is hardcoded.* Each notebook is committed **with its outputs**, so
the full analysis can be read on GitHub without running anything.

## Summary

The study tests, on real public data, whether AI governance keeps pace with AI misuse. It uses three
datasets as one evidence chain: **RAID** shows AI-generated text is only partly detectable (best
cross-validated macro-F1 ≈ 0.72; ~0.74 held-out), unevenly across models and content domains, and
easily evaded by paraphrasing; **AIID** shows real-world misuse (fraud, deepfakes, misinformation) is
the largest and fastest-growing category of documented AI incidents, and is predominantly deliberate
and post-deployment; and **WAIE** shows global governance converges on transparency but neglects
*truthfulness* (named in just 8.5% of 200 documents). The strands are combined in a **governance gap
matrix** that maps misuse risks against governance mechanisms (EU AI Act, OECD, NIST, WAIE), turning
each gap into an evidence-based recommendation.

## Notebooks (run in order)

| # | Notebook | What it does |
|---|---|---|
| 00 | `00_build_raid_sample` | Reads the 11 GB RAID `train.csv` and draws a balanced, stratified working sample. |
| 01 | `01_raid_eda` | Exploratory analysis: human-vs-AI length distributions, chi-square, per-model variation. |
| 02 | `02_raid_classify` | TF-IDF + Logistic Regression / SVM / Naïve Bayes detector with 5-fold CV; per-model and per-domain detection; adversarial robustness; and the generation-setting (decoding) effect with bootstrap CIs and a model/domain confound control. |
| 03 | `03_waie_governance` | Principle-coverage ranking across 200 governance documents; regional heatmap; binding vs voluntary; temporal trend; and a truthfulness construct-validity check. |
| 04 | `04_aiid_incidents` | Filters real-world misuse incidents (MIT risk taxonomy + keyword list); growth and harm-type breakdown; and the intent/timing analysis (with confidence intervals). |
| 05 | `05_gap_matrix` | Builds the governance gap matrix (risk types × mechanisms) and reports inter-rater reliability (Cohen's κ with a bootstrap CI). |
| 06 | `06_synthesis` | Priority view, consolidated dashboard, and the recommendations table. |

Dependencies: 05 and 06 use the outputs of 02–04.

## Data access (datasets are public, not included here)

Download from the official sources:

- **RAID** — Robust AI Detection benchmark (Dugan et al., 2024): https://github.com/liamdugan/raid · data: https://dataset.raid-bench.xyz/
- **AI Incident Database (AIID)** (McGregor, 2021): https://incidentdatabase.ai/ · MIT AI Risk Repository: https://airisk.mit.edu/
- **Worldwide AI Ethics (WAIE)** (Corrêa et al., 2023): https://github.com/Nkluge-correa/worldwide_AI-ethics

## How it was run

Developed and executed in **Python 3.12**. Each notebook prints its library versions at the top and
uses a **fixed random seed (42)**, so results are reproducible. Core packages: pandas, numpy, scipy,
scikit-learn, matplotlib, seaborn, pyarrow, pymongo, jupyter, nbformat, pyyaml.

*Notebooks are provided as the analysis record with saved outputs. To re-execute end-to-end they
expect the three datasets downloaded locally (links above).*
