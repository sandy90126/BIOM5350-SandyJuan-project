# Implementation Plan — BIOM/CIS/MTR 5350 Final Project

**Author:** Sandy Juan
**AI assistant used:** Claude (Anthropic). The full chat history is in `docs/ai_chat_history/`.

---

## 1. Scientific question

Why do BRAF V600E–mutant melanomas respond to BRAF inhibitors, while BRAF V600E–mutant colorectal cancers largely do not?

## 2. Background and hypothesis

BRAF inhibitors (e.g., vemurafenib, dabrafenib) are effective in BRAF V600E melanoma but show little single-agent activity in BRAF V600E colorectal cancer. Published work proposes that in colorectal cancer, inhibiting BRAF relieves negative feedback and causes **EGFR-mediated reactivation of MAPK signaling**. Melanoma cells express little EGFR, so they lack this escape route.

**Hypothesis:** Among BRAF V600E cell lines in DepMap:
1. Melanoma lines are more sensitive to BRAF inhibitors than colorectal lines.
2. Colorectal lines express higher levels of EGFR than melanoma lines.
3. Higher EGFR expression is associated with lower sensitivity to BRAF inhibitors.

## 3. Design decisions (made by Sandy, with rationale)

| # | Decision | Choice | Rationale |
|---|----------|--------|-----------|
| 1 | Drug sensitivity dataset | PRISM (DepMap) only | Simpler: it uses the same cell line IDs as the other DepMap files, so no ID mapping is needed. |
| 2 | Cell lines included | BRAF V600E only (melanoma vs. colorectal) | Directly answers the question; keeps the analysis focused. |
| 3 | CRISPR dependency analysis | Not included | The deadline is tight (Dec 7), and the core analyses already tell a complete story. Mentioned as future work. |
| 4 | Statistical tests | Mann–Whitney U (group comparisons) and Spearman correlation | Confirmed Dec 2. Group sizes are small, so normality cannot be assumed; both tests are rank-based and robust to outliers (see Section 6). |
| 5 | Display item | One figure: a single scatter plot (EGFR expression vs. BRAF inhibitor AUC, colored by cancer type) instead of three panels | Following TA feedback. The scatter plot shows all three hypotheses at once: the separation of colors along the y-axis shows the sensitivity difference (H1), along the x-axis the EGFR difference (H2), and the overall trend the link between them (H3). Confirmed Dec 2. |
| 6 | Data storage | Files downloaded manually from the DepMap portal (DepMap Public 26Q3; PRISM Repurposing Secondary Screen) and uploaded to the course CoCalc project, in the same folder as the notebook | So TAs and professors can access the exact same files the analysis used (the assignment allows data to be stored on CoCalc). Decided Dec 2. |
| 7 | Programming language | R (Jupyter notebook with an R kernel; tidyverse for data handling, ggplot2 for the figure) | R is the language taught in the course, so the code follows lecture practices and Sandy can read and explain every step. Decided Dec 2. |
| 8 | Disease definitions | Melanoma = `OncotreePrimaryDisease` "Melanoma" (Skin lineage); Colorectal = "Colorectal Adenocarcinoma" (Bowel lineage). All other Skin/Bowel diseases (e.g., Merkel cell carcinoma, small bowel cancer, adenomas, non-cancerous) and uveal melanoma (Eye lineage) are excluded. | To keep the data simple and clean: two clearly defined groups that match the scientific question. Decided Dec 2. |
| 9 | Drug for main analysis | Encorafenib (PRISM name "LGX818"), screen HTS002 (5 colorectal, 27 melanoma BRAF V600E lines). Dabrafenib (screen MTS010; 5 colorectal, 30 melanoma) is reported in one sentence as a robustness check. Multi-kinase inhibitors (sorafenib, regorafenib) and research-only RAF inhibitors are excluded; screens are not mixed within a drug. | Dabrafenib is less directly linked to colorectal cancer treatment, while encorafenib + cetuximab (an EGFR antibody) is the approved therapy for BRAF V600E colorectal cancer (BEACON trial). Dabrafenib is also the best-known BRAF inhibitor, approved in melanoma for over 10 years, so encorafenib lets me analyze something newer. Decided Dec 2. |

## 4. Data sources (all public, from the DepMap portal: https://depmap.org/portal/data_page/)

| File | Contents | Used for |
|------|----------|----------|
| `Model.csv` | Cell line metadata, including cancer lineage | Identifying melanoma and colorectal lines |
| `OmicsSomaticMutations.csv` | Somatic mutation calls | Identifying BRAF V600E lines |
| `OmicsExpressionProteinCodingGenesTPMLogp1.csv` | Gene expression, log2(TPM + 1) | EGFR expression |
| PRISM Repurposing drug response (dose-response AUC) | Drug sensitivity per cell line and compound | BRAF inhibitor sensitivity |

Release: **DepMap Public 26Q3** (omics and metadata); **PRISM Repurposing 20Q2 Secondary Screen** (drug response; file `prism-repurposing-20q2-secondary-screen-dose-response-curve-parameters.csv`). The expression file in this release is named `OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv`. The files are stored in the course CoCalc project, next to the notebook (Decision 6); the README records where they came from so anyone can re-download them.

## 5. Pipeline steps

All steps run in one Jupyter notebook (`analysis.ipynb`, R kernel), top to bottom, on CoCalc.

1. **Load data** from the CoCalc project folder (the input files sit next to the notebook). Data files are not committed to GitHub (they are too large).
2. **Load and inspect** each file: dimensions, column names, missing values.
3. **Define groups:**
   - Melanoma lines (lineage = skin melanoma) carrying BRAF V600E
   - Colorectal lines (lineage = bowel/colorectal) carrying BRAF V600E
4. **Quality control:**
   - Keep only lines that have both drug response and expression data
   - Report the final number of cell lines per group (expected to be small for colorectal)
5. **Analysis 1, the phenomenon:** compare BRAF inhibitor AUC between groups. A lower AUC means more sensitive. Check which BRAF inhibitors are present in PRISM (e.g., dabrafenib, vemurafenib).
6. **Analysis 2, the mechanism:** compare EGFR expression between groups.
7. **Analysis 3, the link:** correlation between EGFR expression and BRAF inhibitor AUC across all included lines.
8. **Build Figure 1** (a single scatter plot; see Section 7) and save it to `results/figure1.png`.
9. **Save a summary table** of the statistical results (group sizes, medians, p-values, Spearman ρ) to `results/summary_stats.csv`. These numbers are reported in the Results text of the write-up, not as separate figures.

## 6. Statistical approach

- **Group comparisons (Analyses 1 and 2):** Mann–Whitney U test. It does not assume normally distributed data, which suits small groups.
- **Correlation (Analysis 3):** Spearman correlation. It is rank-based and robust to outliers.
- Significance threshold: p < 0.05. With only a few tests, multiple-testing correction is minor; I will note it.

## 7. Display item of merit (Figure 1, a single figure)

**Scatter plot of EGFR expression vs. BRAF inhibitor sensitivity in BRAF V600E cell lines**

- **x-axis:** EGFR expression, log2(TPM + 1)
- **y-axis:** BRAF inhibitor AUC (lower = more sensitive)
- **Each point:** one cell line, colored by cancer type (melanoma vs. colorectal)
- **Annotations:** Spearman ρ and p-value for the correlation; number of cell lines per group in the legend

How to read it: if the hypothesis holds, melanoma lines cluster in the **lower left** (low EGFR, sensitive) and colorectal lines in the **upper right** (high EGFR, resistant).

The group comparisons (Analyses 1 and 2) are reported in the text with their Mann–Whitney p-values.

## 8. Expected limitations

- Small sample size, especially for BRAF V600E colorectal lines: 14 colorectal lines carry BRAF V600E, but only 5 have encorafenib data in PRISM (vs. 27 melanoma)
- A single drug-response dataset (PRISM); results are not validated in GDSC
- Cell lines do not capture the tumor microenvironment or the in vivo feedback dynamics
- Correlation does not establish causation. In particular, cancer type itself could drive both EGFR level and drug response (confounding). EGFR dependency (CRISPR) is left as future work.

## 9. Repository structure

```
BIOM5350-BRAF-project/
├── README.md
├── analysis.ipynb
├── results/
│   ├── figure1.png
│   └── summary_stats.csv
└── docs/
    ├── implementation_plan.md
    └── ai_chat_history/
```

## 11. Consultation and feedback log

| Date | Source | Feedback | Change made |
|------|--------|----------|-------------|
| Dec 2, 2026 | TA | The rationale and hypotheses are good; recommended making one figure instead of three figures for three related analyses. | Replaced the three-panel figure with a single scatter plot that covers all three hypotheses|
