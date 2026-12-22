---
title: "Fluorescence Polarization (FP) DNA-Binding Assay"
category: "Blotting & Protein Assays"
updated: 2026-12-22
summary: "Design 6-FAM-labeled double-stranded DNA probes, anneal oligos, and run fluorescence polarization (FP) binding titrations to measure protein-DNA affinity."
---

<div class="callout-note"><p><strong>Author:</strong> Contributed by Indumini Balasuriya (Shields Lab).</p></div>

## Probe Design Considerations

1. **Mass ratio:** Ideally, the protein (or functional oligomer) should have a **>5× mass ratio** relative to the DNA probe (for example, a ~40 kDa dimer binds well to a ~23–25 bp probe of ~15 kDa). Confirm oligomeric state by SEC or native PAGE if needed.
2. **Fluorophore placement:** Order the forward oligo with a **5' fluorophore** (e.g., `/56-FAM/`).
3. **Purification:** Request **HPLC-purified oligos** so only full-length strands are present.
4. **Controls:** Order matching **scrambled control** (mutated binding motif) and **unlabeled competitor ("cold")** oligo pairs alongside your specific target probe to verify specificity.

## 1. Probe Preparation (Annealing)

Prepare the annealing reaction using a slight excess (**1.15×**) of the unlabeled reverse strand so all labeled forward strand is fully hybridized:

| Component | Volume (µL) | Final |
| :--- | :---: | :--- |
| 100 µM 6-FAM forward strand | 10.0 | 10 µM |
| 100 µM unlabeled reverse strand | 11.5 | 11.5 µM |
| 10× annealing buffer *(100 mM Tris-HCl pH 7.5, 500 mM NaCl, 10 mM EDTA)* | 10.0 | 1× |
| Nuclease-free water | 68.5 | — |
| **Total** | **100.0** | **10 µM duplex** |

### Thermocycler program
1. **95 °C** for **5 min**
2. Ramp down to **25 °C** at **1 °C/min**
3. Hold at **4 °C** *(protect annealed probes from light; store at -20 °C)*

### Intermediate working stock
Dilute the annealed duplex probe to **100 nM** or **20 nM** in 1× binding buffer. The final probe concentration in each FP reaction is **2 nM**.

## 2. Binding Buffer

Prepare a **5× binding buffer** stock so the **1× reaction** contains:
- 20 mM Tris-HCl (pH 7.5)
- 50 mM KCl
- 5 mM MgCl₂
- 10% glycerol

*(Add fresh **DTT** to **1 mM final** at the time of assay setup.)*

## 3. FP Reaction Setup

Prepare reactions in **100 µL** or **200 µL** total volume in black 96-well plates *(note: **200 µL** reactions tend to yield more consistent polarization readings)*:

| Component | Stock | 100 µL Reaction | 200 µL Reaction | Final |
| :--- | :---: | :---: | :---: | :--- |
| Binding buffer | 5× | 20 µL | 40 µL | 1× |
| Target protein | Serial dilution | 10 µL | 20 µL | 1:10 of stock |
| Annealed DNA probe | 20 nM | 10 µL | 20 µL | 2 nM |
| DTT | 20 mM | 5 µL | 10 µL | 1 mM |
| Nuclease-free water | — | 55 µL | 110 µL | — |
| **Total** | | **100 µL** | **200 µL** | |

## 4. Example Protein Serial Dilution (3-fold)

Adding **10 µL** into a 100 µL reaction (or **20 µL** into a 200 µL reaction) dilutes each working stock **1:10**:

| Tube | Working Stock (nM) | Final in Reaction (nM) |
| :---: | :---: | :---: |
| 1 | 30,000 | 3,000 |
| 2 | 10,000 | 1,000 |
| 3 | 3,333.3 | 333.3 |
| 4 | 1,111.1 | 111.1 |
| 5 | 370.4 | 37.0 |
| 6 | 123.5 | 12.4 |
| 7 | 41.2 | 4.12 |
| 8 | 13.7 | 1.37 |
| 9 | 4.57 | 0.457 |
| 10 | 1.52 | 0.152 |

Include a **no-protein (probe-only)** control well to measure baseline polarization of the free DNA duplex. For a quick orthogonal check of complex formation, see [EMSA (Electrophoretic Mobility Shift Assay)](/protocols/emsa/).
