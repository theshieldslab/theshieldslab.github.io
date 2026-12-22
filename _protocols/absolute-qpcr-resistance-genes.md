---
title: "Absolute qPCR of Resistance Genes"
category: "DNA & Molecular Biology"
updated: 2026-12-22
summary: "Measure antimicrobial resistance genes as absolute copies per reaction using SYBR Green qPCR, a linearized multi-target plasmid standard curve, and R analysis scripts."
---

<div class="callout-note"><p><strong>Author:</strong> Contributed by <a href="https://scholar.google.com/citations?user=-vpzeKAAAAAJ&amp;hl=pt-BR" target="_blank" rel="noopener">Luana Dias</a> (Shields Lab). Adapted from <a href="https://doi.org/10.64898/2026.11.30.770414" target="_blank" rel="noopener">Dias et al. (2026)</a>, <em>Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms</em>. R scripts: <a href="https://github.com/theshieldslab/oralmicrobiomeresistome" target="_blank" rel="noopener">theshieldslab/oralmicrobiomeresistome</a>.</p></div>

## 1. Primers

1. Resuspend each lyophilized primer to a **100 µM stock** in nuclease-free water or low-EDTA TE (`10 mM Tris, 0.1 mM EDTA`).
2. Prepare a **10 µM working solution**: `10 µL` stock + `90 µL` nuclease-free water.
3. Store stocks at **-20 °C**; keep working solutions in small single-use aliquots.

## 2. Plasmid Standard Curve

A single synthetic plasmid carries the amplicons of all target genes, so one dilution series calibrates every assay (see [Designing a Multi-Target Positive Control Vector in Geneious](/protocols/multi-target-positive-control-vector/)).

> **Important:** Linearize the plasmid before quantifying. Supercoiled plasmid amplifies with different efficiency than linear template and yields inaccurate copy numbers.

1. Measure the purified, linearized plasmid by fluorometric assay (e.g., Qubit, `ng/µL`).
2. Convert concentration to **copies/µL**, where **`L`** is the total plasmid length in bp (**vector + insert**):

   `copies/µL = (concentration [ng/µL] × 6.022 × 10²³) / (L × 660 × 10⁹)`

3. Dilute to **`10⁸ copies/µL`** in `100 µL` (**point 8**).
4. Make a 10-fold serial dilution down to **`10¹ copies/µL`** (points 7 down to 1): `10 µL` of the previous tube + `90 µL` nuclease-free water, mixing well between transfers.
5. Split each point into `4 × 20 µL` aliquots and freeze at **-20 °C**. Use a fresh aliquot for every plate.

<div class="callout-note"><p><strong>Worked example:</strong> Plasmid 2 at <code>2.367 ng/µL</code>, length <code>3,810 bp</code> = <code>5.7 × 10⁸ copies/µL</code>. Point 8 (<code>10⁸ copies/µL</code> in <code>100 µL</code>) = <code>17.6 µL</code> plasmid + <code>82.4 µL</code> nuclease-free water.</p></div>

## 3. Reaction Mix (10 µL per well)

As used in Dias et al. (2026): **1× iTaq Universal SYBR Green**, **300 nM** of each primer, and **10 ng template DNA** in `1 µL`. Prepare master mix for the total number of wells **+ 10%** (e.g., make 11× for 10 wells).

| Component | 1 well (µL) | 11 wells (µL) |
| :--- | :---: | :---: |
| iTaq Universal SYBR Green 2× | 5.0 | 55.0 |
| Forward primer (10 µM) | 0.3 | 3.3 |
| Reverse primer (10 µM) | 0.3 | 3.3 |
| Nuclease-free water | 3.4 | 37.4 |
| **Master mix per well** | **9.0** | **99.0** |
| Template DNA (`10 ng/µL`) or standard | 1.0 | *added per well* |

Pipette `9 µL` master mix into each well, then add `1 µL` template DNA or standard. For the **NTC**, add `1 µL` nuclease-free water instead of DNA.

## 4. Plate Layout

Run **one plate per gene**, with all reactions in **technical triplicate**:
- **Patient samples:** 3 wells each
- **Standards:** points 8 to 1 (`10⁸` to `10¹` copies/µL), 3 wells each
- **NTC (water):** 3 wells
- **Positive control:** plaque DNA or bacterial genomic DNA known to carry the gene

## 5. Run on Bio-Rad CFX96

1. **Initial denaturation:** `95 °C` for `3 min`
2. **40 cycles:** `95 °C` denaturation (`10–15 s`), then `60 °C` annealing/extension (`30 s`) with plate read *(adjust hold times to match your primer pair and iTaq reagent manual)*
3. **Melt curve:** `65 °C` to `95 °C` in `0.5 °C` increments

In **CFX Maestro**, assign well types:
- Standard wells: **Standard** (with known copy number)
- Patient wells: **Unknown**
- Water wells: **NTC**

The software reports each well's **`SQ` (starting quantity)** = copies per reaction.

## 6. Quality Check Before Using Numbers

| Check | Good | Problem |
| :--- | :--- | :--- |
| **Amplification curves** | Replicates overlap; clear exponential phase | Replicates spread apart; flat or late curves |
| **Melt curve** | Single sharp peak | Two peaks, broad peak, or low-temperature peak (primer dimers) |
| **Technical replicates** | Cq within a few tenths of a cycle (e.g., `0.08`) | More than `~0.5` cycles apart: repeat that sample |
| **NTC** | No amplification | Amplification with same melt peak as target: contamination |
| **Standard curve** | Efficiency `90–110%`, `R² ≥ 0.98` | Outside range: remake standard dilutions |

A sample with a Cq later than your lowest standard (`10¹` copies) is **below the limit of quantification**. Report it as below the limit rather than an extrapolated number.

## 7. Export Data for R

1. In CFX Maestro, export **Quantification Data** to Excel.
2. Build one Excel workbook with **one sheet per gene**, named exactly as the gene (`tetM`, `ermB`, `vanA`, etc.). *(In Dias et al. 2026: `qPCR_normalized_by_16S_NEW_updated.xlsx`.)*
3. Format each sheet with one row per patient:

| Sample | Rep1 | Rep2 | Rep3 |
| :--- | :---: | :---: | :---: |
| P1 | SQ of well 1 | SQ of well 2 | SQ of well 3 |
| P2 | ... | ... | ... |

Values are **copies per reaction** (from `10 ng` DNA). Patient IDs must follow the **`P` + number** format because the R scripts parse the number after `P`.

## 8. Analyze in R

Install required packages once in the RStudio Console:

```r
install.packages(c("tidyverse", "readxl", "openxlsx", "ggtext"))
```

Download scripts from [theshieldslab/oralmicrobiomeresistome](https://github.com/theshieldslab/oralmicrobiomeresistome). In each script, update the paths at the top to your local folder, then click **Source**.

### 8.1 Copies per patient (one gene at a time)
- **Script:** `MASTER_TEMPLATE_FINAL_CORRECTED.R`
- **Edit:** `GENE_NAME`, `SHEET_NAME`, `FILE_PATH`, and `OUTPUT_FOLDER`
- **Plot:** Copies per patient on a log scale, individual replicates as points, mean with 95% CI, sorted low to high.
- **Outputs:** `<gene>_relative_abundance_plot_<date>.png/.pdf` and `<gene>_qPCR_analysis_<date>.xlsx` (mean, SD, CV% per patient, top/bottom 25%).
- Ready-made single-gene copies exist (`script_qPCR_eriCF1_analysis.R`, `script_qPCR_ermF_analysis.R`, `script_qPCR_mfE_analysis.R`, `script_qPCR_int_xis_analysis_FROM_TEMPLATE.R`, `script_qPCR_rep_analysis_FROM_TEMPLATE.R`). For any other gene, use `MASTER_TEMPLATE_FINAL_CORRECTED.R`.

<div class="callout-note"><p><strong>Script version note:</strong> <code>script_qPCR_ermB_analysis.R</code> is an older version that reads <code>qPCR_first7_.xlsx</code> and expresses <em>ermB</em> as % of 16S rather than absolute copies. For <em>ermB</em>, use <code>MASTER_TEMPLATE_FINAL_CORRECTED.R</code> with <code>GENE_NAME &lt;- "ermB"</code>. Likewise, use <code>MASTER_TEMPLATE_FINAL_CORRECTED.R</code> rather than the earlier <code>MASTER_TEMPLATE_qPCR_Gene_Analysis_FINAL.R</code>.</p></div>

### 8.2 Genotype vs. phenotype (genes predicting antimicrobial tolerance)
- **Script:** `ARG_BIC_Genotype_Phenotype_Analysis_12GENES_UPDATED.R`
- **Input:** `merged_BIC_qPCR_dataset_WITH_ermF.xlsx` (sheet `Merged_BIC_qPCR`), with one row per patient containing mean gene copies and BIC values (`Tetracycline_BIC`, `Erythromycin_BIC`, `Vancomycin_BIC`, `CHX_BIC`, `NaF_BIC`) from the [BIC and CFU protocol](/protocols/bic-cfu-assay/).
- **Outputs:** Forest plot PNG/PDF and Excel table of Spearman `rho` and BH-adjusted `p`-values in `genotype_phenotype_analysis_11genes/`.

<div class="callout-important"><p><strong>Check censoring rule:</strong> In the current script, BIC values written as <code>&gt;1024</code> are converted to <code>1024</code> (so they tie with true <code>1024</code> values), whereas comments mention <code>2048</code>. Confirm which convention you want and update either the code or notes so they match.</p></div>

### 8.3 Gene-species correlations
See **Section 4.7** of [Full-Length 16S rRNA Analysis in R](/protocols/full-length-16s-rrna-analysis-r/) (`script_Gene_Species_Spearman_Correlations.R` followed by `script_Circos_Gene_Species_Associations.R`).

## References & Links
- Dias LM, Gonzalez KE, Patel A, Wallet SM, McLellan LK, & Shields RC (2026). *Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms.* bioRxiv. [https://doi.org/10.64898/2026.11.30.770414](https://doi.org/10.64898/2026.11.30.770414)
- Analysis scripts: [github.com/theshieldslab/oralmicrobiomeresistome](https://github.com/theshieldslab/oralmicrobiomeresistome)
