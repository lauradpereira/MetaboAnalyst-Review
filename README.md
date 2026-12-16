# MetaboAnalyst 6.0 | A review of metabolomics workflows

[Read the report](docs/report.pdf) · [View the slides](docs/slides.pdf)

How do we get from a table of metabolite concentrations to a hypothesis about a biological pathway? We reviewed how [MetaboAnalyst 6.0 (https://www.metaboanalyst.ca/) handles each step and used a urinary metabolomics dataset to explore what its plots can tell us.

## What we reviewed

| Question | Topics covered in the report |
| --- | --- |
| Where does the analysis start? | Raw LC–MS spectra, peak intensity tables, metabolite identifiers and sample metadata |
| How are samples made comparable? | Peak detection and alignment, missing values, normalisation, transformation and scaling |
| How are group differences assessed? | Fold change, hypothesis testing, false discovery rate, PCA and PLS-DA |
| How are results interpreted? | Metabolite set enrichment, pathway topology and the uncertainty of metabolite annotation |
| What makes an analysis reproducible? | The web interface and MetaboAnalystR, exported R commands, software versions, reference databases and analysis settings |

## Worked example · Cancer cachexia

We used the `human_cachexia` example dataset in MetaboAnalyst to explore **77 urine samples from cancer patients with and without cachexia**. The three plots in Figure 2 of the report address different questions. 

**Do the groups separate?** The first two principal components explain 62.3% of the variance (57.4% and 4.9%). The groups overlap considerably. The percentage describes variation across samples and says nothing on its own about classification accuracy.

**Which metabolites stand out?** The volcano plot flags 32 features as “Up” and 0 as “Down” under the displayed thresholds. The direction depends on the group comparison. To assess statistical significance across many tests, we also need the adjusted p-values.

**Which pathways merit follow-up?** The highest point in the pathway plot lies near the left edge. It has strong enrichment evidence but low topological impact. Reading both axes helps distinguish pathways with strong statistical evidence from those where the matched metabolites occupy central positions.

## Project materials

The [report](docs/report.pdf) and [12-slide presentation](docs/slides.pdf) are in Portuguese. The figures come from our MetaboAnalyst session. This repository documents the review and example outputs. It does not include raw data, an exported R command history or scripts to reproduce the plots.

For the underlying software, see the [MetaboAnalyst 6.0 paper](https://doi.org/10.1093/nar/gkae253) and the [MetaboAnalystR repository](https://github.com/xia-lab/MetaboAnalystR).

**Eduardo Cardoso · Inês Januário · Laura Pereira**<br>
Ómicas (Q/BIOQ3002) · Universidade do Porto · 2026/2027
