---
title: "Southern Blot Protocol"
category: "Blotting & Protein Assays"
updated: 2026-12-20
summary: "Digest genomic DNA, transfer to a nylon membrane, hybridize with a labeled probe, and detect via chemiluminescence (AlkPhos Direct)."
---

Southern blotting protocol for detecting specific DNA fragments (e.g., confirming single transposon insertions in *S. mutans*).

## Reagents

- **Denaturation solution:** 1.5 M NaCl (87.66 g/L), 0.5 M NaOH (20 g/L) — store at RT
- **Neutralization solution:** 1.5 M NaCl, 0.5 M Tris·Cl (60.57 g/L, pH with HCl), pH 7.0 — store at RT
- **20× SSC (sodium chloride/sodium citrate):** 3 M NaCl (175 g/L), 0.3 M Na₃citrate·2H₂O (88 g/L), adjust to pH 7.0 with 1 M HCl
- **AlkPhos hybridization buffer:** Add NaCl to hybridization buffer (20 mL typical) to **0.5 M**. Slowly add blocking reagent to **4% (w/v)** while stirring; continue mixing at RT for 1–2 h on a magnetic stirrer. Use immediately or store aliquots at -20°C.
- **Primary wash buffer (1 L):** Urea 120 g, SDS 1 g, 0.5 M Na phosphate (pH 7.0) 100 mL *(make from NaH₂PO₄ adjusted to pH 7.0 with NaOH)*, NaCl 8.7 g, 1 M MgCl₂ 1 mL, blocking reagent 2 g
- **Secondary wash buffer (20× stock):** Tris base 121 g/L, NaCl 112 g/L; adjust pH to 10.0 and bring to 1 L with distilled water. *Dilute 1:20 before use and add **2 mL/L of 1 M MgCl₂** to the **1× working solution**. Do not store the 1× buffer.*

## Primers (Example Probe)

| Primer | Sequence (5' → 3') | Target |
|---|---|---|
| `Aad9S` | `TGGATCAGGAGTTGAGAGTGG` | Spectinomycin cassette |
| `Aad9AS` | `CTGCATTTCCCGCAATATCT` | Spectinomycin cassette |

## Procedure

### I. Agarose Gel Preparation

1. Isolate genomic DNA using [Genomic DNA Isolation from Gram-Positive Bacteria (MasterPure™ Kit)](/protocols/gram-positive-dna-isolation/).
2. Digest **10 µg of DNA with HindIII** overnight at 37°C. *(EcoRI and SpeI did not digest S. mutans genomic DNA as effectively as HindIII.)*
3. Run digests on a **1% agarose gel at 50 V for 3 h** with appropriate DNA size markers, stained with SYBR Safe. Photograph with a ruler alongside the gel so band positions can be identified later on the membrane.
4. Rinse the gel with distilled water. Add **~10 vol denaturation solution** and shake for **20 min**. Replace with fresh denaturation solution and shake for a further **20 min**. *(Denaturation unzips DNA into single strands.)*
5. Pour off denaturation solution and rinse with distilled water. Add **~10 vol neutralization solution** and shake for **20 min**. Replace with fresh neutralization solution and shake for a further **20 min**.

### II. Transfer to Nylon Membrane

Transfer DNA from the agarose gel to a **positively charged nylon membrane** using standard **overnight capillary transfer in 20× SSC** (or a vacuum blotter / nucleic-acid semi-dry transfer cell).

<div class="callout-important"><p><strong>Equipment Note:</strong> Bio-Rad's <strong>Trans-Blot Turbo</strong> system is designed exclusively for protein (Western) transfers onto PVDF/nitrocellulose and should <strong>not</strong> be used for agarose-gel DNA transfers onto nylon membranes. Use capillary transfer (20× SSC), a vacuum blotter, or a dedicated nucleic-acid semi-dry cell (e.g., Trans-Blot SD).</p></div>

### III. Immobilize the DNA

1. Wrap the membrane in UV-transparent plastic wrap, place **DNA-side-down** on a UV transilluminator, and irradiate using the **auto cross-link** setting twice.

### IV. Probe Design

1. Generate a DNA probe against the spectinomycin cassette in the transposon using primers **`Aad9S`** and **`Aad9AS`** (colony PCR from a transposon mutant).

### V. Probe Labeling (AlkPhos Direct)

1. Dilute **20 µL cross-linker solution** with **80 µL** supplied water *(working solution is stable at 2–8°C for 1 week)*.
2. Dilute probe DNA to **10 ng/µL** with supplied water.
3. Place **10 µL** diluted DNA in a microcentrifuge tube and denature in a vigorously boiling water bath for **5 min**.
4. Cool immediately on ice for **5 min**. Spin briefly to collect contents.
5. Add **10 µL reaction buffer** and mix. Keep on ice.
6. Add **2 µL labeling reagent** and mix.
7. Add **10 µL cross-linker working solution** and mix. Spin briefly to collect contents.
8. Incubate **30 min at 37°C**.
9. Use probe immediately or keep on ice up to 2 h. For long-term storage, store in **50% (v/v) glycerol**.

### VI. Hybridization

1. Preheat AlkPhos Direct hybridization buffer to **55°C** (**0.25 mL/cm²** of membrane, ~10 mL).
2. Place blots in hybridization buffer and prehybridize for **at least 15 min at 55°C** in a hybridization oven.
3. Add labeled probe to the prehybridization buffer (**5–10 ng probe per mL** buffer). *Avoid pipetting probe directly onto the membrane.*
4. Hybridize at **55°C overnight** in a hybridization oven.

### VII. Post-Hybridization Stringency Washes

1. Preheat primary wash buffer to **55°C** (**2–5 mL/cm²** membrane, ~40 mL).
2. Transfer blots and wash **10 min at 55°C** with gentle agitation.
3. Perform a second wash in fresh primary wash buffer at **55°C**.
4. Move blots to a clean container with excess **1× secondary wash buffer** (~100 mL). Wash **5 min at RT** with gentle agitation.
5. Repeat step 4.

### VIII. Signal Generation and Detection

1. Drain excess secondary wash buffer and place blots **sample-side up** on clean plastic wrap. Do not allow blots to dry out.
2. Pipette detection reagent onto the blots (**30–40 µL/cm²**, ~2 mL total) and leave for **2–5 min**. Drain off excess.
3. Wrap blots in plastic wrap without bubbles so film stays dry.
4. Expose blot to autoradiography film for **1 h at RT** *(can be as short as 1 min — test multiple time-points)*.
5. Develop film; expose additional films as needed *(signal lasts several days and peaks a few hours after adding detection reagent)*.

## References

- **Brown T.** 2001. Southern blotting. *Curr Protoc Mol Biol* **Ch. 2**, Unit 2.9A.
