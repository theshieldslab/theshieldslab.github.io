---
title: "NanoDrop DNA & RNA Quantification"
category: "DNA & Molecular Biology"
updated: 2026-12-20
summary: "Measure DNA or RNA concentration and check sample purity (A260/A280 and A260/A230 ratios) on a NanoDrop spectrophotometer."
---

Quick bench guide for quantifying **double-stranded DNA (dsDNA)** or **RNA** and assessing sample purity using a **NanoDrop** microvolume spectrophotometer.

## Materials

- **NanoDrop spectrophotometer** (e.g., NanoDrop One / 2000)
- **Nuclease-free water** (for cleaning pedestals)
- **Elution / resuspension buffer** for blanking *(must match your sample exactly — e.g., Buffer EB, TE buffer, or water)*
- **Lint-free wipes** (Kimwipes)

## Procedure

1. Open the NanoDrop software and choose the appropriate nucleic acid mode (**`dsDNA`** for plasmids, PCR products, and genomic DNA; **`RNA`** for total RNA).
2. **Clean the pedestals:** Lift the arm, pipette **`2 µL` nuclease-free water** onto the lower pedestal, lower the arm briefly, lift, and gently wipe **both upper and lower pedestals** dry with a clean Kimwipe.
3. **Blank the instrument:**
   - Pipette **`1–2 µL`** of the exact buffer your samples are eluted/resuspended in (e.g., `Buffer EB`, `TE`, or water) onto the lower pedestal *(avoid bubbles!)*.
   - Lower the arm and click **`Blank`**.
   - Lift the arm and wipe both pedestals dry with a clean Kimwipe.
   - *Optional sanity check:* Pipette `1–2 µL` of the same blank buffer again and click **`Measure`** — it should read **`~0 ng/µL`** (typically within `±1–2 ng/µL`) with a flat baseline.
4. **Measure each sample:**
   - Mix sample gently (flick/spin down briefly).
   - Pipette **`1–2 µL`** onto the lower pedestal *(avoid bubbles)*.
   - Lower the arm and click **`Measure`**.
   - Record **concentration (`ng/µL`)**, **`A260/A280`**, and **`A260/A230`**.
   - Lift the arm and wipe **both pedestals** cleanly with a Kimwipe between every sample.
5. **Clean up when finished:** Pipette `2 µL` nuclease-free water onto the lower pedestal, wipe both pedestals dry, lower the arm, and export/save your data file.

## Interpreting Purity Ratios

| Sample Type | Target `A260/A280` | Target `A260/A230` | Common Causes of Low Ratios |
|---|---:|---:|---|
| **Pure dsDNA** | **~1.8** (`1.7–2.0`) | **2.0–2.2** | **Low `260/280`:** protein or phenol contamination; very low DNA concentration |
| **Pure RNA** | **~2.0** (`1.9–2.1`) | **2.0–2.2** | **Low `260/230`:** ethanol, guanidine salts (Buffer PB/QG/RLT), EDTA, or carbohydrate carryover |

### Troubleshooting Notes

- **Bubble or broken column:** If a reading looks wildly off or drops to zero, wipe both pedestals, re-pipette **`1.5–2 µL`** carefully, and re-measure.
- **Very high concentration (`>1000 ng/µL`):** Dilute `1:5` or `1:10` in the same elution buffer and multiply back.
- **Very low concentration (`<10 ng/µL`):** NanoDrop becomes less accurate — verify with a **fluorometric assay (e.g., Qubit)** if accuracy matters (e.g., WGS, RNA-seq, or Tn-seq library prep).
- **RNA samples:** Keep samples on ice and work quickly with clean tips and RNase-free water.
- **Wrong blank buffer:** Blanking with water for a sample in `TE` or `Buffer EB` can skew `A260/A230` and low-concentration readings.

<div class="callout-note"><p><strong>Tip:</strong> Always check the <strong>absorbance spectrum curve</strong>, not just the number — clean DNA/RNA shows a smooth single peak at <strong>260 nm</strong> dropping cleanly near 230 nm and flat at 320–340 nm.</p></div>
