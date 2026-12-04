# BRAF V600E Melanoma vs. Colorectal Cancer: EGFR Expression and BRAF Inhibitor Sensitivity

**Author:** Sandy Juan (27676414)

## Scientific question

Why do BRAF V600E–mutant melanomas respond to BRAF inhibitors, while BRAF V600E–mutant colorectal cancers largely do not?

Published work proposes that in colorectal cancer, blocking BRAF triggers feedback reactivation of MAPK signaling through EGFR, while melanoma cells express little EGFR and lack this escape route. This project uses public cell line data from DepMap to test three hypotheses in BRAF V600E cell lines:

1. **H1:** Colorectal lines are less sensitive to the BRAF inhibitor encorafenib than melanoma lines.
2. **H2:** Colorectal lines express more EGFR than melanoma lines.
3. **H3:** Higher EGFR expression is associated with lower sensitivity to encorafenib.

## Main results

Analysis set: 32 BRAF V600E cell lines with encorafenib response and EGFR expression data (5 colorectal, 27 melanoma).

| Hypothesis | Test | Result |
|---|---|---|
| H1: encorafenib sensitivity | Mann–Whitney U | Colorectal less sensitive (median AUC 0.83 vs. 0.58), not significant (p = 0.15) |
| H2: EGFR expression | Mann–Whitney U | Colorectal higher (median 3.49 vs. 0.75 log2(TPM+1)), **p = 0.013** |
| H3: EGFR vs. sensitivity | Spearman correlation | No association (ρ = 0.10, p = 0.60) |

A robustness check with a second BRAF inhibitor, dabrafenib, showed the same pattern (H1 p = 0.086; H3 ρ = 0.21, p = 0.22). The main limitation is the small number of BRAF V600E colorectal lines with drug data (n = 5).

## Repository contents

```
.
├── README.md                      This file
├── analysis.ipynb                 Full analysis pipeline (R)
├── writeup.pdf   
├── results/
│   ├── figure1.png                Figure 1 (display item for the write-up)
│   └── summary_stats.csv          All statistical test results
└── docs/
    ├── implementation_plan.md     Analysis plan, design decisions with rationale
    └── ai_chat_history/           Full AI (Claude) chat history used to build this project
```

The input data files are **not** included in this repository because they are too large (about 1.3 GB in total). See "Data" below.

## Data

All data are public and come from the DepMap portal: https://depmap.org/portal/data_page/

| File | Release | Contents | Used for |
|---|---|---|---|
| `Model.csv` | DepMap Public 26Q3 | Cell line metadata (cancer type) | Defining melanoma and colorectal groups |
| `OmicsSomaticMutations.csv` | DepMap Public 26Q3 | Somatic mutation calls | Identifying BRAF V600E cell lines |
| `OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv` | DepMap Public 26Q3 | Gene expression, log2(TPM + 1) | EGFR expression |
| `prism-repurposing-20q2-secondary-screen-dose-response-curve-parameters.csv` | PRISM Repurposing 20Q2 (Secondary Screen) | Dose-response curve parameters, including AUC | BRAF inhibitor sensitivity |

**Where to get the files:**

- **On CoCalc:** all four files are in the folder `P00_Final_Project/`, which are downloaded from the website.
- **From DepMap:** on the DepMap Data page

**Data references:**
- DepMap, Broad Institute (2026). DepMap Public 26Q3. https://depmap.org/portal/
- Corsello SM, et al. (2020). Discovering the anticancer potential of non-oncology drugs by systematic viability profiling. *Nature Cancer* 1, 235–248. (PRISM Repurposing dataset)

## How to reproduce the analysis

Option 1 : CoCalc
The notebook and all four data files are already set up in the course CoCalc project.

Option 2: Github
1. Clone this repository:
   ```bash
   git clone: https://github.com/sandy90126/BIOM5350-SandyJuan-project.git

## Pipeline overview

The notebook runs these steps in order:

1. **Load cell line metadata** and keep melanoma (`OncotreePrimaryDisease` = "Melanoma") and colorectal ("Colorectal Adenocarcinoma") lines.
2. **Keep BRAF V600E lines** using the default sequencing entry per cell line (`HugoSymbol` = BRAF, `ProteinChange` = p.V600E).
3. **Get drug sensitivity:** encorafenib (listed in PRISM as "LGX818", screen HTS002) AUC per cell line; lower AUC = more sensitive.
4. **Get EGFR expression:** log2(TPM + 1), default entry per cell line.
5. **Quality control:** keep only cell lines with all of the above (final n = 5 colorectal, 27 melanoma).
6. **Statistics:** Mann–Whitney U tests for group differences (H1, H2); Spearman correlation for the EGFR–sensitivity link (H3). Rank-based tests were chosen because the groups are small and normality cannot be assumed.
7. **Figure 1:** scatter plot of EGFR expression vs. encorafenib AUC, colored by cancer type.
8. **Robustness check:** repeat H1 and H3 with dabrafenib (screen MTS010).

All design decisions and their rationale are documented in `docs/implementation_plan.md`.

## Use of AI

This project was developed with the help of Claude (Anthropic) as a coding and planning assistant. All analysis decisions were made by the author (me), and are recorded with their rationale in `docs/implementation_plan.md`. The complete chat history is in `docs/ai_chat_history/`.

## References

- Corcoran RB, et al. (2012). EGFR-mediated re-activation of MAPK signaling contributes to insensitivity of BRAF mutant colorectal cancers to RAF inhibition with vemurafenib. *Cancer Discovery* 2(3), 227–235.
- Kopetz S, et al. (2019). Encorafenib, binimetinib, and cetuximab in BRAF V600E–mutated colorectal cancer. *New England Journal of Medicine* 381, 1632–1643.
- Prahallad A, et al. (2012). Unresponsiveness of colon cancer to BRAF(V600E) inhibition through feedback activation of EGFR. *Nature* 483, 100–103.
