---
title: "DNase I Footprinting Assay (Capillary Electrophoresis)"
category: "Blotting & Protein Assays"
updated: 2026-12-22
summary: "Map exact protein-binding sites on fluorescently labeled DNA fragments (300-600 bp) using RQ1 DNase I partial digestion and capillary fragment analysis."
---

<div class="callout-note"><p><strong>Author:</strong> Contributed by Indumini Balasuriya (Shields Lab).</p></div>

## 1. Preparation of Fluorescent DNA Probes

1. PCR-amplify your target promoter or intergenic region using:
   - **Forward primer:** 5' **6-FAM** label (6-carboxyfluorescein)
   - **Reverse primer:** 5' **HEX** label (6-carboxy-2',4,4',5',7,7'-hexachlorofluorescein)
   - *(Optional)* A 5' **biotin**-labeled reverse primer can be prepared in parallel to confirm binding by [EMSA](/protocols/emsa/).

<div class="callout-note"><p><strong>Fragment size note:</strong> PCR fragments between <strong>300–600 bp</strong> work best (capillary sequencers resolve fragments cleanly up to ~900 bp). Because the two strands carry distinct fluorophores (6-FAM and HEX), both strands are analyzed simultaneously in the same run.</p></div>

2. Purify PCR products using a spin-column cleanup kit (see [PCR Purification Protocol](/protocols/pcr-purification/)).
3. Quantify purified DNA using a **Qubit BR** assay kit.
4. Store labeled probes protected from light at **-20 °C**.

## 2. DNA-Protein Binding Reactions

Prepare binding reactions (`100 µL` total shown below; can be scaled proportionally to `50 µL` containing ~`100 fmol` labeled DNA):

| Component | Volume (µL) |
| :--- | :---: |
| Nuclease-free water | 50 |
| 5× binding buffer | 20 |
| Poly(dI-dC) (500 ng/µL) | 10 |
| Labeled DNA probe (20 ng/µL) | 10 |
| Target protein *(titrate based on affinity)* | 10 |
| **Total** | **100** |

**1× binding buffer** (prepared from 5× stock):
- 20 mM Tris-HCl (pH 7.5)
- 50 mM KCl
- 5 mM MgCl₂
- 10% glycerol
- 0.01% Triton X-100

**Starting protein amount guidelines** (adjust by known or estimated affinity):
- High affinity (*K*d ≤ 1–30 nM): **0.25–1.0 µg** protein
- Medium affinity (*K*d ≈ 30–200 nM): **1.0–5.0 µg** protein
- Low affinity (*K*d > 200 nM): **5.0–15 µg** protein

Incubate binding reactions at **37 °C for 1 h**. *(Tip: Run a small **2–5 µL** aliquot on an [EMSA](/protocols/emsa/) to confirm protein-DNA complex formation before digesting.)*

## 3. Partial DNase I Digestion

Use the **RQ1 RNase-free DNase I** system (Promega `#M6101`):

1. Prepare an intermediate **0.1 U** DNase I dilution, then dilute further to yield **0.006 U**, **0.003 U**, and **0.001 U** per reaction *(standardize without protein first to identify the concentration producing even peak heights across the full fragment)*.
2. Dispense **10 µL** of diluted DNase I onto the **inside lid** of each reaction tube.
3. Briefly spin down, vortex quickly, and spin down again so all digestion reactions start simultaneously.
4. Immediately incubate for **4 min 45 s to 5 min at 26 °C**.

## 4. Reaction Termination

1. Immediately add **12.5 µL** of **stop solution** (kit `20 mM EGTA`, pH 8.0) using the same lid-dispense/spin approach so all tubes stop simultaneously.
2. Incubate at **65 °C for 10 min** to heat-inactivate DNase I.

## 5. DNA Cleanup & Resuspension

1. Purify digested DNA fragments using a **Centri-Sep** column (follow the manufacturer's manual).
2. Dry samples in a **vacuum centrifuge (no heating)**.
3. Resuspend each dried pellet in **10 µL Hi-Di formamide**.

## 6. Fragment Analysis (High-Resolution Detection)

Submit resuspended samples for high-resolution capillary electrophoresis under a **Sanger Sequencing / Fragment Analysis** service (e.g., [GENEWIZ/Azenta Fragment Analysis](https://clims4.genewiz.com/MBForm/Fragment?lobId=10&serviceId=1009)), and analyze/visualize the resulting electropherograms in **RStudio**.
