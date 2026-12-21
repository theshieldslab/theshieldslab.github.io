---
title: "Western Blot Protocol"
category: "Blotting & Protein Assays"
updated: 2026-12-20
summary: "Standard protein gel electrophoresis, semi-dry transfer, antibody probing, and chemiluminescent imaging protocol."
---

## Reagents

- **Protein lysates:** prepare using [Bacterial Cell Lysate Preparation](/protocols/cell-lysate-preparation/) or [Small-Scale Cell Fractionation](/protocols/s-mutans-cell-fractionation/)

- **SDS-PAGE Running Buffer (Tris-Glycine):** Dilute 10× stock (`150 g/L glycine`, `30.3 g/L Tris base`, `10 g/L SDS`) to 1×.
- **TBS (10× stock):** `87.5 g NaCl`, `65 g Tris base` in `1 L` water, adjust to **pH 8.0**, filter-sterilize.
- **TBS-T:** **0.1% Tween-20** (`1 mL` in `1000 mL` 1× TBS).
- **Transfer kit:** Bio-Rad Trans-Blot Turbo Mini PVDF Transfer Kit (`#170-4272`).
- **Detection substrate:** SuperSignal West Pico Chemiluminescent Substrate (`#34087`).

## Procedure

### I. SDS-PAGE

1. Pour hand-cast **Tris-Glycine** gels (volumes per 1.5 mm thick gel):

| Reagent | 12% Resolving Gel | 5% Stacking Gel |
|---|---|---|
| H₂O | 4.3 mL | 3 mL |
| 40% Acrylamide | 3 mL | 625 µL |
| Tris-HCl buffer | 2.5 mL (1.5 M, pH 8.8) | 1.25 mL (1 M, pH 6.8) |
| 10% SDS | 100 µL | 50 µL |
| 10% APS | 100 µL | 50 µL |
| TEMED | 10 µL | 5 µL |

2. Alternatively, use Bio-Rad precast gels *(e.g., 10–20% Mini-PROTEAN Tris-Tricine Gel `#456-3114` — note that Tris-Tricine precast gels require **Tris-Tricine running buffer**, not Tris-Glycine)*.
3. After running the gel, rinse it in **dH₂O** to remove excess SDS that may impair protein transfer.

### II. Protein Transfer (Trans-Blot Turbo)

1. Submerge the PVDF membrane (`7 × 8.5 cm`, mini, `0.2 µm` pore size) in **100% methanol** to wet it, then equilibrate in **25 mL Trans-Blot Turbo buffer**.
2. Equilibrate 2 filter paper stacks per gel in **25 mL Trans-Blot Turbo buffer**.
3. Assemble the Trans-Blot Turbo sandwich and submerge in **30 mL Trans-Blot Turbo buffer**.
4. Run the transfer using the program appropriate for your gel thickness, MW range, and buffer.

### III. Antibody Staining

1. Block the membrane for **1 h** in **TBS-T + 5% milk powder**.
2. Rinse the membrane **3 × 10 min in TBS-T**.
3. Transfer membrane to a 50 mL Falcon tube containing **30 mL TBS** *(or TBS-T + milk/BSA depending on your antibody)* plus primary antibody, and rotate **overnight at 4°C**.
   - Primary antibody concentrations typically need to be **optimized per antibody** (consult the supplier datasheet; e.g., `1:1000`–`1:5000` for antisera/polyclonals, or `~10 µg` total for purified tag antibodies).
4. Wash off primary antibody with **4 × 10 min TBS-T washes**.
5. Incubate membrane with secondary antibody (optimize dilution; e.g., **`1:5000`**, `6 µL` in **30 mL TBS-T + 5% milk powder**) for **1 h at RT**.
6. Repeat step 4 (**4 × 10 min TBS-T washes**).

### IV. Image Development

1. Prepare **SuperSignal West Pico Chemiluminescent Substrate (`#34087`)**: combine **1 mL stable peroxide buffer** with **1 mL luminol/enhancer** per membrane.
2. Lay membrane on plastic wrap, add **2 mL SuperSignal**, and incubate **5 min at RT**.
3. Drain off excess SuperSignal.
4. Image with a gel dock *(good starting point: **2 min exposure**)*, or expose to X-ray film if needed.
