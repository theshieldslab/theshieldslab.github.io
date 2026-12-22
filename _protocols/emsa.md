---
title: "EMSA (Electrophoretic Mobility Shift Assay)"
category: "Blotting & Protein Assays"
updated: 2026-12-22
summary: "Electrophoretic mobility shift assay (EMSA) for detecting protein-DNA interactions using biotin-labeled probes, precast or hand-cast native gels, semi-dry transfer, and chemiluminescent detection."
---

<div class="callout-note"><p><strong>Contributors:</strong> Merged protocol incorporating updates from Indumini Balasuriya (Shields Lab), alongside published parameters adapted from Fontaine et al. (2013).</p></div>

## Reagents & Consumables

- **Biotin-labeled DNA probe:** Amplify your target DNA region (~`200–600 bp`) with a 5'-biotinylated reverse (or forward) primer *(preferred)*, or label PCR products using the **Biotin DecaLabel DNA Labeling Kit (`#K0651`)** (~90 min). Keep probes protected from light and store at -20 °C.
- **10× TBE (1 L):** 108 g Tris base (890 mM; 89 mM at 1×), 55 g boric acid (890 mM; 89 mM at 1×), 40 mL 0.5 M EDTA (pH 8.0) (20 mM; 2 mM at 1×).
- **0.5× TBE running/transfer buffer (500 mL):** 25 mL 10× TBE + 475 mL dH₂O.
- **Binding buffer (1× final, prepared from a 5× stock):**
  - *General transcription-factor buffer (with non-specific competitor):* 20 mM Tris-HCl, 50 mM KCl, 5 mM MgCl₂, 10% glycerol, 0.01% Triton X-100, and 0.5 µg/µL poly(dI-dC) *(can be included in the 5× stock or added separately per reaction)*.
  - *Alternative buffer (e.g., published His-ComR example, 50 mL):* 20 mM Tris-HCl (pH 8.0, 0.1576 g), 150 mM NaCl (0.4383 g), 1 mM EDTA (100 µL of 0.5 M stock, pH 8.0), 1 mM DTT (50 µL of 1 M stock), 10% glycerol (5 mL), and 1 mg/mL BSA (50 mg).
- **Gel options:**
  - *Precast:* **4–20% Mini-PROTEAN TGX Precast Protein Gels** (Bio-Rad).
  - *Hand-cast:* Non-denaturing TBE polyacrylamide gel (see recipe table below).
- **Transfer consumables:** Positively charged nylon membrane (Whatman `#800575`, cut to 7 × 10 cm), extra-thick blotting paper (Bio-Rad `#1703965`).
- **Detection kit:** Chemiluminescent Nucleic Acid Detection Module Kit (`#89880`).

## Procedure

### I. Prepare Binding Reactions (20 µL total)

Prepare a 2-fold serial dilution series of your purified target protein (example below gives **75% final concentration** in a 20 µL reaction when poly(dI-dC) is included in the 5× buffer):

| Component | Working Concentration | Volume per Reaction | Final |
| :--- | :--- | :---: | :--- |
| Biotin-labeled DNA probe | 0.5 ng/µL *(adjust up to 30 ng if needed)* | 1 µL | 0.5 ng *(or optimize)* |
| Target protein | Serial dilution stock | 15 µL | 75% of working stock |
| 5× binding buffer *(with poly(dI-dC))* | 5× | 4 µL | 1× |
| **Total** | | **20 µL** | |

<div class="callout-note"><p><strong>Tip:</strong> If adding <strong>poly(dI-dC)</strong> separately (1 µL of 0.5 µg/µL stock) instead of inside the 5× buffer, reduce the protein volume from <strong>15 µL to 14 µL</strong> so the total reaction stays at <strong>20 µL</strong> (70% final protein concentration).</p></div>

Example 2-fold protein titration (15 µL protein in 20 µL total = 75% final):

| Tube | Working Stock (nM) | Final in EMSA (nM) |
| :---: | :---: | :---: |
| 1 | 1,600 | 1,200 |
| 2 | 800 | 600 |
| 3 | 400 | 300 |
| 4 | 200 | 150 |
| 5 | 100 | 75 |
| 6 | 50 | 37.5 |
| 7 | 25 | 18.75 |
| 8 | 12.5 | 9.4 |
| 9 | 6.25 | 4.7 |
| 10 | 3.125 | 2.34 |
| 11 | 1.56 | 1.17 |
| 12 | 0 *(probe-only control)* | 0 |

1. Assemble binding reactions on ice, adding the **DNA probe** last (add ligand/cofactor if your protein requires one, e.g., peptide or small molecule).
2. Incubate reactions at **37 °C for 10 min**.

### II. Gel Electrophoresis

Choose either a precast gel or a hand-cast native TBE gel:

**Option A: Precast gel (fastest)**
1. Load a **protein ladder in Lane 1** to track migration (note where free probe migrates on your gel).
2. Load your 20 µL binding reactions in Lanes 2–13 (keep Lane 2 as **probe only**).
3. Run a **4–20% Mini-PROTEAN TGX Precast Gel** in 0.5× TBE for **100 min at 80 V** (stop when the marker reaches the bottom mark on the gel).

**Option B: Hand-cast non-denaturing TBE gel (~40 mL total)**

Cast before preparing binding reactions (1–1.5 mm gels are easier to handle; 0.75 mm transfers more efficiently):

| Stock Solution | 3.5% | 5% | 6% |
| :--- | :---: | :---: | :---: |
| **40% Acrylamide/Bis (29:1)** | 3.5 mL | 5 mL | 6 mL |
| **10× TBE** *(0.5× final)* | 2 mL | 2 mL | 2 mL |
| **30% APS** | 100 µL | 100 µL | 100 µL |
| **TEMED** | 35 µL | 35 µL | 35 µL |
| **dH₂O** | 34.5 mL | 33 mL | 32 mL |

1. **Pre-run** the gel in 0.5× TBE until the current stabilizes (clears residual APS).
2. Load plain **DNA loading buffer in Lane 1** to monitor migration, then load samples.
3. Run at **80 V for ~60 min** (stop when the dye front is **~3 cm from the bottom**; optimize voltage/time for your probe size and complex).

### III. Semi-Dry Transfer & UV Cross-Linking

1. Once the gel finishes running, cut a positively charged nylon membrane (Whatman `#800575`) to **7 × 10 cm**.
2. Soak the membrane and extra-thick blotting paper (Bio-Rad `#1703965`) in **0.5× TBE for 15 min**.
3. Assemble the stack in a Bio-Rad semi-dry transfer apparatus: **blotting paper / nylon membrane / gel / blotting paper**.
4. Transfer at a constant **25 V for 15–25 min**.
5. Place the membrane on an absorbent towel and UV cross-link using the **auto cross-link** setting **twice**.

### IV. Chemiluminescent Detection (Kit `#89880`)

<div class="callout-note"><p><strong>Tip:</strong> Pre-warm the <strong>4× wash solution</strong> and <strong>blocking solution</strong> at <strong>42 °C</strong> to dissolve any precipitate before starting.</p></div>

1. Move the membrane immediately to a clean tray with **16 mL blocking solution**. Block for **15 min** with gentle shaking.
2. Prepare conjugate/blocking buffer: **16 mL blocking solution + 50 µL streptavidin-HRP conjugate**. Remove blocking solution, add conjugate buffer, and incubate **15 min** with gentle shaking.
3. Prepare 1× wash buffer: **40 mL 4× wash solution + 120 mL dH₂O**.
4. Transfer the membrane to a new container and rinse briefly with **20 mL 1× wash solution**.
5. Wash **4 × 5 min** in **20 mL 1× wash solution** with gentle shaking.
6. Transfer the membrane to a new container with **30 mL substrate equilibration buffer** and incubate **5 min** with gentle shaking.
7. Prepare chemiluminescent substrate working solution: **6 mL luminol/enhancer solution + 6 mL stable peroxide solution**.
8. Blot the membrane dry, move to a clean container, pour substrate over the membrane, and incubate **5 min** with gentle shaking.
9. Remove excess buffer, wrap in plastic wrap, and expose/image.

## Helpful Literature References
- [Protein Science (2010) — EMSA optimization review](https://onlinelibrary.wiley.com/doi/full/10.1002/pro.70239)
- [Nucleic Acids Research (2019) — DNA-binding analysis](https://academic.oup.com/nar/article/47/21/11403/5584639)
- [The EMBO Journal (2022)](https://link.springer.com/article/10.15252/embj.2022111540)
- [MicrobiologyOpen (2017)](https://onlinelibrary.wiley.com/doi/full/10.1002/mbo3.477)
