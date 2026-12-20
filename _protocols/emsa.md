---
title: "EMSA (Electrophoretic Mobility Shift Assay)"
category: "Blotting & Protein Assays"
updated: 2026-12-20
summary: "Non-denaturing PAGE gel shift assay with biotin-labeled DNA probes, semi-dry nylon transfer, UV cross-linking, and chemiluminescent detection."
---

Electrophoretic mobility shift assay (EMSA) for detecting protein–DNA interactions using biotin-labeled probes and chemiluminescent detection (example parameters shown for **His-ComR** + *PcomS* with XIP, adapted from Fontaine et al., 2013).

## Reagents

- **Biotin-labeled probe:** Synthesize with 5' or 3' biotin primers *(preferred)*, or label PCR products using the **Biotin DecaLabel DNA Labeling Kit (`#K0651`)** (~90 min).
- **10× TBE (1 L):** `108 g` Tris base (`890 mM`; `89 mM` at 1×), `55 g` boric acid (`890 mM`; `89 mM` at 1×), `40 mL` `0.5 M EDTA (pH 8.0)` (`20 mM`; `2 mM` at 1×).
- **0.5× TBE running buffer (500 mL):** `25 mL` `10× TBE` + `475 mL` dH₂O.
- **Binding buffer (50 mL, His-ComR example):**
  - `20 mM` Tris-HCl, pH 8.0 (`0.1576 g` / 50 mL)
  - `150 mM` NaCl (`0.4383 g` / 50 mL)
  - `1 mM` EDTA (`100 µL` of `0.5 M EDTA`, pH 8.0)
  - `1 mM` DTT (`50 µL` of `1 M` stock)
  - `10%` glycerol (`5 mL` / 50 mL)
  - `1 mg/mL` BSA (`50 mg` / 50 mL)
- **Transfer consumables:** Positively charged nylon membrane (Whatman `#800575`, cut to `7 × 10 cm`), extra-thick blotting paper (Bio-Rad `#1703965`).
- **Detection kit:** Chemiluminescent Nucleic Acid Detection Module Kit (`#89880`).

## Procedure

### I. Non-Denaturing PAGE Gel (~40 mL total)

Cast the gel before preparing binding reactions (`1–1.5 mm` gels are easier to handle; `0.75 mm` transfers more efficiently).

| Stock Solution | 3.5% | 5% | 6% |
|---|---:|---:|---:|
| **40% Acrylamide/Bis (29:1)** | 3.5 mL | 5 mL | 6 mL |
| **10× TBE** *(0.5× final)* | 2 mL | 2 mL | 2 mL |
| **30% APS** | 100 µL | 100 µL | 100 µL |
| **TEMED** | 35 µL | 35 µL | 35 µL |
| **dH₂O** | 34.5 mL | 33 mL | 32 mL |

1. **Pre-run** the gel in `0.5× TBE` until the current stabilizes (clears residual APS).
2. Prepare **20 µL binding reactions** containing binding buffer, protein (e.g., `His-ComR`), ligand if needed (e.g., `400 nM XIP`), and **30 ng biotin-labeled probe**.
3. Incubate binding reactions at **37°C for 10 min**.
4. Load samples (put plain **DNA loading buffer in Lane 1** to track free-probe migration).
5. Run the gel *(for His-ComR + 600 bp *PcomS*: **5% TBE gel, 1 h at 80 V**)* — stop when the dye front is **~3 cm from the bottom**.

### II. Semi-Dry Transfer & UV Cross-Linking

1. Once the gel finishes running, soak the nylon membrane (`7 × 10 cm`) and blotting paper in **`0.5× TBE` for 15 min**.
2. Assemble the stack (blotting paper / nylon membrane / gel / blotting paper) in a Bio-Rad semi-dry transfer apparatus and transfer at a constant **25 V for 15–25 min**.
3. Place the membrane on an absorbent towel and UV cross-link using the **auto cross-link** setting **twice**.

### III. Chemiluminescent Detection (Kit `#89880`)

<div class="callout-note"><p><strong>Tip:</strong> Pre-warm the <strong>4× wash solution</strong> and <strong>blocking solution</strong> at <strong>42°C</strong> to dissolve any precipitate.</p></div>

1. Move membrane immediately to a clean tray with **16 mL blocking solution**. Block **15 min** with gentle shaking.
2. Prepare conjugate buffer (**16 mL blocking solution + 50 µL streptavidin-HRP conjugate**). Replace blocking buffer and incubate **15 min** with gentle shaking.
3. Prepare `1×` wash buffer (**40 mL `4×` wash + 120 mL dH₂O**).
4. Move membrane to a new container and rinse briefly with **20 mL `1×` wash solution**.
5. Wash **4 × 5 min** in **20 mL `1×` wash solution** with gentle shaking.
6. Transfer membrane to a new container with **30 mL substrate equilibration buffer**; incubate **5 min** with gentle shaking.
7. Prepare substrate working solution (**6 mL luminol/enhancer + 6 mL stable peroxide solution**).
8. Blot membrane dry, transfer to a clean container, pour substrate over the membrane, and incubate **5 min** with gentle shaking.
9. Remove excess buffer, wrap in plastic wrap, and image/develop.
