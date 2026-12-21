---
title: "Qubit RNA BR (Broad Range) Assay"
category: "RNA & Gene Expression"
updated: 2026-12-20
summary: "Fluorometric quantification of total RNA samples using the Qubit RNA BR kit and DeNovix QFX Fluorometer."
---

Accurate fluorometric quantification of extracted total RNA (e.g., from [RNA Isolation from *Streptococcus* spp.](/protocols/rna-isolation-streptococcus/)) using the **Qubit RNA BR Assay Kit** on a **DeNovix QFX Fluorometer**. *(For purity ratios, pair with [NanoDrop DNA & RNA Quantification](/protocols/nanodrop-quantification/).)*

## Reagents

- **Extracted total RNA samples** (stored at `-80°C`; keep on ice)
- **Qubit RNA BR Reagent** (`Component A`) — stored at RT
- **Qubit RNA BR Buffer** (`Component B`) — stored at RT
- **Qubit RNA BR Standard #1** (`0 ng/µL`) — stored at `4°C`
- **Qubit RNA BR Standard #2** (`100 ng/µL`) — stored at `4°C`
- **`0.5 mL` clear PCR assay tubes**

## Procedure

1. Set out enough **`0.5 mL` PCR tubes** for the **2 standards** plus all RNA samples.
2. Label the **tube lids** (not the sides, which interfere with fluorescence readings).
3. Prepare **Qubit working solution** by diluting **Component A `1:200` in Component B** in a microcentrifuge tube (`~200 µL` per assay tube).
   - *Example (2 standards + 6 samples → `2 mL` total):* **`10 µL` Component A + `1,990 µL` Component B**.
4. **Standards:** Load **`190 µL` working solution + `10 µL` of each Qubit standard** (`200 µL` final). Vortex `2–3 s`.
5. **Samples:** Load **`198 µL` working solution + `2 µL` RNA sample** (`200 µL` final). Vortex `2–3 s`.
6. Incubate at **room temperature for `2–3 min`** *(mixtures remain stable for `2–3 h`)*.
7. On the **DeNovix QFX Fluorometer**, select **`Fluoro RNA` → `Qubit RNA BR [Red LED]`**.
8. Press **`Generate Standard Curve`**.
9. Insert **Standard #1** and press **Measure** *(expected: **~1,500 RFU**)*.
10. Insert **Standard #2** and press **Measure** *(expected: **~35,000 RFU**)*.
11. Insert each **RNA sample**, enter sample name, verify **`2 µL`** is entered in the **`µL added`** box *(confirm it carries over to subsequent samples)*, and press **Measure**.
12. Repeat Step 11 for all RNA samples.

<div class="callout-note"><p><strong>Range tips:</strong> If a sample reads <strong>too low</strong>, repeat using the <strong>Qubit RNA HS Assay Kit</strong>. If a sample reads <strong>too high</strong>, prepare serial dilutions and re-measure with the RNA BR kit.</p></div>
