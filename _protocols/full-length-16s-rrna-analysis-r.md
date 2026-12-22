---
title: "Full-Length 16S rRNA Analysis in R"
category: "DNA & Molecular Biology"
updated: 2026-12-22
summary: "Step-by-step R guide for reproducing the full-length 16S rRNA microbiome figures and statistics from Dias et al. (2026) using Emu abundance tables."
---

<div class="callout-note"><p><strong>Author:</strong> Contributed by <a href="https://scholar.google.com/citations?user=-vpzeKAAAAAJ&amp;hl=pt-BR" target="_blank" rel="noopener">Luana Dias</a> (Shields Lab). Adapted from <a href="https://doi.org/10.64898/2026.11.30.770414" target="_blank" rel="noopener">Dias et al. (2026)</a>, <em>Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms</em>. Raw reads: <a href="https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1566061" target="_blank" rel="noopener">BioProject PRJNA1566061</a> &middot; Scripts: <a href="https://github.com/theshieldslab/oralmicrobiomeresistome" target="_blank" rel="noopener">theshieldslab/oralmicrobiomeresistome</a>.</p></div>

## 1. One-Time Setup

1. Install **R** and **RStudio**.
2. Download the scripts from [theshieldslab/oralmicrobiomeresistome](https://github.com/theshieldslab/oralmicrobiomeresistome) (**Code → Download ZIP**, then unzip).
3. Run once in the RStudio Console:

```r
install.packages(c("tidyverse", "readxl", "openxlsx2", "writexl", "ggrepel", "ggsignif", "vegan", "circlize", "BiocManager"))
BiocManager::install(c("ComplexHeatmap", "ANCOMBC", "TreeSummarizedExperiment"))
```

## 2. Prepare the Master Input Excel File

All 16S scripts read one Excel workbook *(in Dias et al. 2026: `16S_Master_Summary_UPDATED_28_samples_FINAL.xlsx`)* containing **three sheets** with these exact names:

| Sheet name | Rows | Columns | Values |
| :--- | :--- | :--- | :--- |
| `Genus_Abundance` | One genus per row (first column) | `Patient 1` ... `Patient N` | Relative abundance (`0` to `1`) |
| `Species_Abundance` | One species per row (first column) | `Patient 1` ... `Patient N` | Relative abundance (`0` to `1`) |
| `caries risk` | One patient per row (**same order** as columns above) | `caries risk` | `low` or `high` |

<div class="callout-important"><p><strong>Check row/column order:</strong> Row 1 of <code>caries risk</code> must match <code>Patient 1</code>, row 2 must match <code>Patient 2</code>, and so on. The scripts match patients to risk groups by <strong>position</strong>, so a re-sorted sheet silently swaps group labels.</p></div>

**How abundance values were generated in Dias et al. (2026):** Nanopore reads were basecalled with **Dorado** (super-accuracy model, `SUP v4.3`), then quality-filtered and classified with **Emu v3.5.1** against the **rrnDB v5.6** and **NCBI Targeted Loci** databases.

## 3. Before Running Any Script

Open the script in RStudio and update the folder path near the top to match your computer:

```r
main_folder <- "/path/to/your/16s_folder"   # change to your folder
```

If you do not have 28 samples, search the script for `28` and replace it with your sample count. Click **Source** (top right of the script pane). All figures and Excel summaries save directly into `main_folder`.

## 4. Run the Analyses

Run in this order (each requires only the master Excel workbook unless noted):

### 4.1 Relative abundance (top 10 genera)
- **Script:** `script_Genus_relative_abundance_top10.R`
- **Shows:** Stacked bars of the 10 most abundant genera per patient.
- **Outputs:** `Genus_relative_abundance_top10_28samples.png/.jpg/.pdf` + Excel summary.
- **Check:** Colors are set for 10 named genera (`Streptococcus`, `Selenomonas`, ...). For new datasets, update `colors_10` to your top 10 genera or unmatched bars will appear grey.

### 4.2 Alpha diversity boxplot (Shannon)
- **Script:** `script_Shannon_diversity_boxplot_28_samples_FINAL.R`
- **Shows:** Shannon diversity in low vs. high caries risk groups with Wilcoxon `p`-value.
- **Outputs:** `Shannon_diversity_boxplot_28_samples_FINAL.png/.pdf` + Excel summary.

### 4.3 Alpha diversity per patient (Shannon lollipop)
- **Script:** `script_Shannon_diversity_lollipop_28_samples_FINAL.R`
- **Shows:** Each patient's Shannon index, sorted and colored by risk group.
- **Outputs:** `Shannon_diversity_lollipop_28_samples_FINAL.png/.pdf` + Excel summary.

### 4.4 Beta diversity (Bray-Curtis PCoA)
- **Script:** `script_PCoA_Genus_BrayCurtis_28_samples_FINAL.R`
- **Shows:** Bray-Curtis PCoA (one point per patient, 95% ellipse per group, PERMANOVA `p`-value).
- **Outputs:** `PCoA_Genus_BrayCurtis_28_samples_FINAL.png/.pdf` + Excel summary.

### 4.5 Differential abundance volcano plot (ANCOM-BC2)
Run **both scripts in the same R session** in this order:
1. `script_Species_Differential_Abundance_ANCOMBC2.R` (runs ANCOM-BC2, high vs. low risk, and creates `p_volcano_final`).
2. `script_Species_Differential_Abundance_Volcano_Plot_FINAL.R` (restyles `p_volcano_final` into the publication figure).
- **Outputs:** `ANCOMBC2_species_results.xlsx` (means, `log2FC`, `p`, and `q` values) and `Species_Differential_Abundance_Volcano_Plot_FINAL.png/.pdf`.
- **Check:** ANCOM-BC2 expects read counts. If the sheet contains proportions (`0–1`), the script converts them with a warning; using raw Emu read counts is preferred.

### 4.6 Species co-occurrence heatmaps
- **Script:** `script_Species_Cooccurrence_by_Caries_Risk.R`
- **Shows:** Correlation heatmaps of the 15 most abundant species, split by low vs. high caries risk.
- **Outputs:** `Species_Cooccurrence_Low_Risk_FINAL` and `Species_Cooccurrence_High_Risk_FINAL` (`.png/.pdf`) + Excel table.

### 4.7 Gene-species associations (Circos chord diagram)
Run in order:
1. `script_Gene_Species_Spearman_Correlations.R` (computes Spearman correlations between qPCR gene copies and *Streptococcus* species; saves significant pairs to `circos_data.csv`).
2. `script_Circos_Gene_Species_Associations.R` (draws the chord diagram).
- **Additional input:** Absolute qPCR gene copies per patient (see [Absolute qPCR of Resistance Genes](/protocols/absolute-qpcr-resistance-genes/)). Set `qpcr_path` and `genes` at the top of the correlation script.
- **Outputs:** `Gene_Species_Spearman_ALL.xlsx`, `circos_data.csv`, and `Circos_Gene_Species_Associations.png`.
- **Check:** In the Circos script, replace the hardcoded `circos_data <- data.frame(...)` block with `circos_data <- read.csv("circos_data.csv")`, and update the `png(filename = ...)` output path.

## References & Links
- Dias LM, Gonzalez KE, Patel A, Wallet SM, McLellan LK, & Shields RC (2026). *Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms.* bioRxiv. [https://doi.org/10.64898/2026.11.30.770414](https://doi.org/10.64898/2026.11.30.770414)
- Raw sequencing reads: [NCBI BioProject `PRJNA1566061`](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1566061)
- Analysis scripts: [github.com/theshieldslab/oralmicrobiomeresistome](https://github.com/theshieldslab/oralmicrobiomeresistome)
