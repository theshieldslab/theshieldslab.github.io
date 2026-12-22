---
title: "Biofilm Inhibitory Concentration (BIC) and CFU Assay"
category: "Microbiology & Strain Handling"
updated: 2026-12-22
summary: "Determine biofilm inhibitory concentration (BIC) of patient-derived dental plaque biofilms by crystal violet staining, quantify surviving cells by CFU, and analyze in R."
---

<div class="callout-note"><p><strong>Author:</strong> Contributed by <a href="https://scholar.google.com/citations?user=-vpzeKAAAAAJ&amp;hl=pt-BR" target="_blank" rel="noopener">Luana Dias</a> (Shields Lab). Adapted from <a href="https://doi.org/10.64898/2026.11.30.770414" target="_blank" rel="noopener">Dias et al. (2026)</a>, <em>Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms</em>. R scripts: <a href="https://github.com/theshieldslab/oralmicrobiomeresistome" target="_blank" rel="noopener">theshieldslab/oralmicrobiomeresistome</a>.</p></div>

## 1. Grow the Inoculum

Process each patient sample individually (one biofilm series per patient):
1. Thaw the plaque sample on ice and homogenize gently.
2. Inoculate **`50 µL`** into supplemented BHI (**sBHI**: BHI + `0.0001% w/v` mucin, `0.0005% w/v` hemin, `0.00005% w/v` vitamin K).
3. Incubate **`16 h`** at **`37 °C`, `5% CO₂`**.
4. Dilute **1:20** in fresh sBHI to approximately `10⁷ CFU/mL` (`OD₆₀₀ ≈ 0.6`). This is your inoculum.

## 2. Coat Plates with Saliva

Coat 96-well flat-bottom plates with clarified human saliva (`IRB #201600877`; obtain appropriate institutional IRB approval at your site) for **`2 h`** to allow pellicle formation. Remove saliva completely before adding media or drug.

## 3. Antimicrobial Serial Dilutions

Each plate holds **one antimicrobial** and **two patients**. Final volume per well is **`200 µL`** (`100 µL` antimicrobial + `100 µL` inoculum), so prepare drugs at **2× final concentration**.

1. Add **`100 µL` sBHI** to **wells 4 to 12**.
2. Add **`200 µL` of 2× top drug concentration (`2,048 µg/mL`)** to **well 3**.
3. Serially transfer **`100 µL`** from well 3 down the row through well 12, mixing thoroughly at each step, and discard **`100 µL`** from well 12. *(This gives a 10-point, 2-fold series from `1,024` down to `2 µg/mL` after adding inoculum. Verify exact well numbering if using an 11-point series.)*
4. Add **`100 µL` inoculum** to every sample well.

### Starting 2× dilutions (`1.5 mL` total of `2,048 µg/mL` in sBHI)

| Antimicrobial | Stock concentration | Volume of stock | sBHI volume | Total |
| :--- | :---: | :---: | :---: | :---: |
| Erythromycin | `100 mg/mL` | `30.7 µL` | `1,469.3 µL` | `1,500 µL` |
| Tetracycline | `10 mg/mL` | `307 µL` | `1,193 µL` | `1,500 µL` |
| NaF | `100 mg/mL` | `30.7 µL` | `1,469.3 µL` | `1,500 µL` |
| CHX | `10 mg/mL` | `307 µL` | `1,193 µL` | `1,500 µL` |
| Vancomycin | `15 mg/mL` | `205 µL` | `1,295 µL` | `1,500 µL` |

<div class="callout-important"><p><strong>Volume correction:</strong> For Vancomycin (<code>15 mg/mL</code> stock) to yield <code>1.5 mL</code> of <code>2,048 µg/mL</code>, use <strong><code>205 µL</code> stock + <code>1,295 µL</code> sBHI</strong> (not <code>795 µL</code> sBHI, which only sums to <code>1.0 mL</code> and gives <code>3,075 µg/mL</code>).</p></div>

## 4. Controls and Plate Layout

Include three technical replicates per patient (`36 wells` per patient, `2 patients` per plate):
- **CT (untreated control):** inoculum + sBHI, no drug (100% biomass reference).
- **VC (vehicle control):** `0.1% DMSO` (when applicable).
- **Negative control (blank):** sBHI only, no inoculum.

Incubate statically for **`24 h` at `37 °C`, `5% CO₂`**.

## 5. Crystal Violet Biomass Assay

> Decide before staining which wells go to crystal violet and which go to CFU recovery. Stained wells cannot be plated. A practical split for triplicates is **2 wells for CV** and **1 well for CFU**.

1. Remove spent medium and wash the attached biofilm **3×** (e.g., PBS or water).
2. Fix with **methanol** for **`10 min`**.
3. Stain with **`0.1%` crystal violet** for **`10–15 min`**.
4. Wash **3×** to remove unbound dye.
5. Solubilize bound dye in **`100%` ethanol**.
6. Read absorbance at **`570–590 nm`**.

## 6. Calculate BIC

For each patient and antimicrobial concentration, normalize to that patient's own untreated control (`CT`):

`Biomass (%) = ((OD_treated − OD_blank) / (OD_CT − OD_blank)) × 100`

The **BIC** is the lowest concentration that reduces biomass by **≥50%** relative to that patient's own `CT` (i.e., `Biomass (%) ≤ 50`). If no tested concentration reaches 50% reduction, record **`>1024`**, not a number.

## 7. CFU Enumeration (Viable Cells vs. Biomass)

Crystal violet stains both live and dead attached biomass. CFU plating measures surviving cells, and the two metrics do not always agree.

1. Once BIC is determined for a patient and agent, run a second plate with three conditions: **untreated baseline**, **BIC**, and **2× BIC**.
2. Scrape or resuspend the biofilm thoroughly from each well.
3. Serially dilute in **PBS** from **`10⁻¹` to `10⁻⁴`**.
4. Plate in **duplicate** on **`5%` blood agar**.
5. Incubate **`24 h` at `37 °C`, `5% CO₂`**.
6. Count colonies and calculate **CFU/mL**.

## 8. Analyze in R

Install packages once in the RStudio Console:

```r
install.packages(c("tidyverse", "readxl", "writexl", "ggrepel"))
```

Download scripts from [theshieldslab/oralmicrobiomeresistome](https://github.com/theshieldslab/oralmicrobiomeresistome). Update the paths at the top (`main_folder`, `output_folder`, `input_file`), then click **Source**.

### 8.1 Dose-response curves (one antimicrobial each)
- **Scripts:** `SCRIPT_CHX_dose_response.R`, `SCRIPT_NaF_dose_response.R`, `SCRIPT_Tetracycline_dose_response.R`, `SCRIPT_Vancomycin_dose_response.R`, `SCRIPT_Erythromycin_dose_response.R`
- **Plot:** Biomass (% of patient's control) vs. concentration, one line per patient, shaped by caries risk.
- **Outputs:** `<Agent>_dose_response_FINAL.png/.pdf` in `output_folder` (`Erythromycin` also outputs `Erythromycin_BIC_interpretation.xlsx`).

### 8.2 Biomass vs. CFU correlation
- **Scripts:** `script_<Agent>_Biomass_vs_CFU_STANDARDIZED.R` (available for CHX, NaF, Tetracycline, Vancomycin, Erythromycin).
- **Plot:** Scatter of biomass vs. CFU with Spearman `rho` and `p`-value; the 5 patients furthest from the trend line are labeled.
- **Outputs:** `<Agent>_Biomass_vs_CFU_STANDARDIZED.png/.pdf` in `Biomass_CFU_results_28_patients/`.

### 8.3 Resistance genes vs. BIC
See **Section 8.2** of [Absolute qPCR of Resistance Genes](/protocols/absolute-qpcr-resistance-genes/) (`ARG_BIC_Genotype_Phenotype_Analysis_12GENES_UPDATED.R`).

## References & Links
- Dias LM, Gonzalez KE, Patel A, Wallet SM, McLellan LK, & Shields RC (2026). *Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms.* bioRxiv. [https://doi.org/10.64898/2026.11.30.770414](https://doi.org/10.64898/2026.11.30.770414)
- Analysis scripts: [github.com/theshieldslab/oralmicrobiomeresistome](https://github.com/theshieldslab/oralmicrobiomeresistome)
