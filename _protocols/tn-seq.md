---
title: "Tn-seq Protocol"
category: "Genetics & Cloning"
updated: 2026-12-20
summary: "End-to-end mariner (magellan6) transposon sequencing workflow in S. mutans: MarC9 purification, transposition, transformation, selection, and library prep."
---

There are several stages to this protocol: purifying the mariner transposase **MarC9**, generating transposon library DNA, transforming into *S. mutans*, performing library selection, and preparing samples for Illumina Tn-seq. Confirm single insertions with [Southern Blot](/protocols/southern-blot/) and map insertions with [Arbitrary PCR](/protocols/arbitrary-pcr/).

Adapted slightly for *S. mutans* from van Opijnen and Camilli (2010) and van Opijnen et al. (2009).

<div class="callout-important"><p><strong>Strain Caution:</strong> Transposon library construction increases recombination at <code>gtfBC</code> and excision of <code>TnSmu1</code>. Verify hits by WGS and/or complementation — see <a href="/resources/ua159-strain-notes/">UA159 Lab Strain Notes</a>.</p></div>

<nav class="protocol-toc no-print" aria-label="On this page">
  <span class="protocol-toc__label">Jump to:</span>
  <a href="#marc9">I. MarC9</a>
  <a href="#transposition">II. Transposition</a>
  <a href="#transformation">III. Transformation</a>
  <a href="#selection">IV. Selection</a>
  <a href="#sequencing">V. Sequencing</a>
  <a href="#references">References</a>
</nav>

## Procedure

### I. Purification of Mariner Transposase (MBP-MarC9)
{: #marc9 }

Purification of Himar1 Mariner MarC9–maltose binding protein (MBP) essentially as described by Lampe et al. (1996, 1999).

**Materials**
- *E. coli* pMalC9 (BL21 background) — plasmid obtained from Andrew Camilli
- LB-ampicillin: LB broth with **100 µg/mL ampicillin**
- IPTG: **1 M stock solution**
- Column buffer: 20 mM Tris-HCl (pH 7.4), 200 mM NaCl, 1 mM EDTA
- Amylose resin (NEB)
- Transposase wash buffer (**TWB**): 20 mM Tris-HCl (pH 7.4), 200 mM NaCl, 1 mM EDTA, 2 mM DTT, 10% glycerol
- Transposase elution buffer (**TEB**): 20 mM Tris-HCl (pH 7.4), 200 mM NaCl, 1 mM EDTA, 2 mM DTT, 10% glycerol, 10 mM maltose

**Prepare cell lysate**
1. Make buffers fresh (add protease inhibitors to all buffers).
2. Grow a **5 mL** overnight culture of *E. coli* pMalC9 in LB/ampicillin at **37°C** with aeration.
3. Inoculate **80 mL** LB/ampicillin with **0.8 mL** overnight culture and grow at **37°C** with aeration to `OD600 = 0.5`.
4. Induce protein production with **0.3 mM IPTG** (final concentration). Incubate at **37°C** with aeration for **4 h**.
5. Harvest cells (**10 min, 3,500 × *g*, 4°C**). Discard supernatant and resuspend pellet in **10 mL cold column buffer**.
6. Lyse cells by any reliable method *(e.g., 4 freeze-thaw cycles at -80°C / 42°C)*.
7. Clarify lysate (**10 min, 8,000 × *g*, 4°C**).
8. Transfer supernatant to a 15 mL Falcon tube on ice; discard insoluble pellet.

**Prepare chromatography resin & purify MBP-transposase**
9. Thoroughly resuspend amylose resin and aliquot **500 µL** into a 1.5 mL tube.
10. Add **1 mL cold TWB**, mix briefly, spin **30 s at 10,000 × *g***, discard supernatant. Repeat for **3 total washes**, then resuspend in **1 mL cold TWB**.
11. Transfer resin to the clarified cell lysate on ice and incubate at **4°C on a rocking platform for 1 h**.
12. Centrifuge **5 min at 4,000 × *g*, 4°C**. Carefully remove and discard supernatant.
13. Resuspend pellet in **2 mL cold TWB** and split into two 1.5 mL tubes.
14. Wash resin **4 times** (as in step 10) using cold TWB. Remove final supernatant from each tube.
15. Elute bound protein by resuspending each resin pellet in **200 µL cold TEB**. Incubate **5 min on ice**, vortexing gently every 1–2 min.
16. Centrifuge **2 min at 10,000 × *g*, 4°C**. Combine supernatants into a single clean 1.5 mL tube.
17. Repeat centrifugation to pellet any residual resin; transfer supernatant to a clean tube on ice.
18. Dispense **10 µL aliquots** into PCR tubes and freeze at **-80°C**. *(Typically yields 100–500 µg/mL; check purity on SDS-PAGE — MW ~83 kDa.)*

<div class="callout-important"><p><strong>Important:</strong> Keep MarC9 in small single-use aliquots — thawing more than once lowers transposition efficiency.</p></div>

### II. *In vitro* Transposition Mutagenesis
{: #transposition }

Introduces the mini-transposon *magellan6* into linear bacterial genomic DNA fragments.

**Materials**
- *S. mutans* genomic DNA and **pMagellan6** DNA (obtained from Andrew Camilli)
- **2× buffer A** *(prepare fresh)*: 5 µL (165 µL) 80% glycerol (v/v), 4 µL (132 µL) 20 mM DTT, 4 µL (132 µL) 10 mg/mL acetylated BSA, 8 µL (264 µL) 5× salt solution
- **5× salt solution** *(prepare fresh)*: 100 µL (300 µL) 125 mM HEPES (pH 7.9), 11.5 µL (34.5 µL) 5 M NaCl, 5.75 µL (17.25 µL) 1 M MgCl₂
- **10× buffer B**: 500 mM Tris-Cl (pH 7.8), 100 mM MgCl₂, 10 mM DTT — store aliquots up to 1 year at -20°C
- MarC9 mariner transposase, 10 mg/mL acetylated BSA, 2 mM dNTPs (NEB), 3 U/µL T4 DNA polymerase (NEB), **0.53 mM nicotinamide adenine dinucleotide (NAD)**, 10 U/µL *E. coli* DNA ligase (NEB)

**Carry out *in vitro* transposition**
1. Combine the following:

| Reagent | 1 reaction | 15 reactions |
|---|---|---|
| *S. mutans* genomic DNA | 1 µg | 15 µg |
| pMagellan6 plasmid | 1 µg | 15 µg |
| 2× buffer A | 10 µL | 150 µL |
| Distilled water | Up to 19.5 µL | Up to 292.5 µL |
| MarC9 | 0.5 µL | 7.5 µL |

2. Add the MarC9 protein **last**.
3. Incubate **1 h at 30°C** in a water bath.
4. Heat-inactivate at **75°C** in a heating block, then transfer to ice for **5 min**.
5. Precipitate DNA with **1/10 volume 3 M sodium acetate (pH 5.2)** (`2 µL` or `30 µL`) and **2 volumes 100% ice-cold ethanol** (`40 µL` or `600 µL`); incubate **20 min at 4°C**.
6. Centrifuge **15 min at max speed, 4°C**, wash pellet with room-temperature **70% ethanol**, and air dry. Dissolve pellet in **`11 µL` or `165 µL` water**. *(Optional: measure DNA concentration.)*

**Repair transposon junctions**
7. Mix the following *(dilute dNTPs 1/5 in distilled water)*:

| Reagent | 1 reaction | 15 reactions |
|---|---|---|
| 10× buffer B | 2 µL | 30 µL |
| 10 mg/mL BSA | 2 µL | 30 µL |
| 2 mM dNTPs | 1 µL | 15 µL |
| Distilled water | 3 µL | 45 µL |
| T4 DNA polymerase | 1 µL | 15 µL |
| DNA | 11 µL | 165 µL |

8. Incubate **20 min at 12°C** in a water bath, then heat-inactivate for **10 min at 75°C**.
9. Add **1 µL (or 15 µL) of 0.53 mM NAD** (~26 µM final concentration) and **1 µL (or 15 µL) *E. coli* DNA ligase**. Incubate **overnight at 16°C** in a water bath.

<div class="callout-note"><p><strong>Note:</strong> Ligation products can be stored up to 1 month at -80°C, though transformation into <em>S. mutans</em> is typically performed the following day.</p></div>

### III. Transformation of *S. mutans* with *magellan6* Library
{: #transformation }

**Materials**
- *S. mutans* strain (e.g., UA159)
- Brain heart infusion (**BHI**) broth
- **Blood agar:** 44 g/L Columbia blood agar base, 15 g/L agar; autoclave, cool to 50°C, add 5% pre-warmed (37°C) horse's blood, and pour
- Competence-stimulating peptide (**CSP**), heat-inactivated horse serum, BHI + 25% (v/v) glycerol

**Prepare *S. mutans* starter cultures**
1. Streak *S. mutans* onto blood agar; incubate overnight at **37°C, 5% CO₂**.
2. Pick a single colony into **250 µL BHI** (1.5 mL tube) and grow **3 h**.
3. Plate **100 µL** on blood agar and incubate overnight at **37°C, 5% CO₂**.
4. Resuspend all colonies from the plate in **3 mL BHI**, transfer to a glass culture tube, bring volume to **7 mL** with BHI, and grow at **37°C, 5% CO₂** to `OD600 = 0.5` (**2–3 h**; dilution may be needed).
5. Centrifuge **8 min at 3,000 × *g*, RT**.
6. Discard supernatant and resuspend pellet in **5 mL BHI + 25% glycerol**.
7. Aliquot into twenty **250 µL** screw-cap tubes; store up to **9 months at -80°C**.

**Carry out transformation**
1. Thaw a starter culture and transfer to **7 mL pre-warmed (37°C) BHI + 5% horse serum (v/v)**.
2. Grow to **`OD600 = 0.1`** (~1–2 h; fast-growing starter cultures increase efficiency).
3. Add **CSP to 2 µM final**; incubate **15 min**.
4. Add transposon library DNA (**20 µL per 200 µL culture volume**).
5. Return to incubator for **2.5 h**.
6. Centrifuge **8 min at 3,000 × *g*, RT**.
7. Discard at least half of the supernatant and resuspend pellet in the remaining liquid to concentrate transformants.
8. Plate **100 µL per plate** on blood agar with **1000 µg/mL spectinomycin** *(typically enough culture for 30–60 plates)*. Incubate **2 days at 37°C, 5% CO₂**.
9. Resuspend colonies from each plate in **2 mL BHI + 1000 µg/mL spectinomycin**; combine in a 50 mL Falcon tube.
10. Outgrow **30–60 min at 37°C, 5% CO₂**.
11. Centrifuge **15 min at 3,500 × *g*, RT**, discard supernatant, and resuspend pellet in **5 mL BHI + 25% glycerol**.
12. Aliquot into twenty **250 µL** screw-cap tubes; store up to **1 year at -80°C**.

### IV. Library Selection (Promoter-*lacZ*)
{: #selection }

Optional blue-white colony screening for promoter defects.

**Materials**
- **TYG agar** (for *PcomX* blue-white screening): 2 g/L glucose, 10 g/L tryptone, 5 g/L yeast extract, 3 g/L K₂HPO₄, 15 g/L agar. Autoclave, cool to 50°C, add **50 µg/mL X-gal**, **1000 µg/mL kanamycin**, and **1000 µg/mL spectinomycin**. Wrap plates in foil while drying at RT (X-gal is light-sensitive).

1. Thaw starter aliquots into **5 mL pre-warmed BHI** and grow to `OD600 = 0.1` (**37°C, 5% CO₂**).
2. Dilute to **10⁻⁵** and plate **100 µL** onto selection agar (e.g., TYG + X-gal).
3. Incubate **2 days at 37°C, 5% CO₂** for blue/white colonies to develop.
4. Pick colonies with high or low promoter activity into **1 mL BHI + antibiotics**; grow overnight (**37°C, 5% CO₂**).
5. Make glycerol stocks (**500 µL culture + 500 µL 50% glycerol**) and store at **-80°C**.

### V. Transposon Sequencing
{: #sequencing }

#### Primers & Adapters (Table 1)

| Primer | Sequence (5' → 3') |
|---|---|
| `TnseqBarcode1A` | `TTCCCTACACGACGCTCTTCCGATCT TATAGCCT NN` |
| `TnseqBarcode1B` | `p-AGGCTATA AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode2A` | `TTCCCTACACGACGCTCTTCCGATCT ATAGAGGC NN` |
| `TnseqBarcode2B` | `p-GCCTCTAT AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode3A` | `TTCCCTACACGACGCTCTTCCGATCT CCTATCCT NN` |
| `TnseqBarcode3B` | `p-AGGATAGG AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode4A` | `TTCCCTACACGACGCTCTTCCGATCT GGCTCTGA NN` |
| `TnseqBarcode4B` | `p-TCAGAGCC AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode5A` | `TTCCCTACACGACGCTCTTCCGATCT AGGCGAAG NN` |
| `TnseqBarcode5B` | `p-CTTCGCCT AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode6A` | `TTCCCTACACGACGCTCTTCCGATCT TAATCTTA NN` |
| `TnseqBarcode6B` | `p-TAAGATTA AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode7A` | `TTCCCTACACGACGCTCTTCCGATCT CAGGACGT NN` |
| `TnseqBarcode7B` | `p-ACGTCCTG AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `TnseqBarcode8A` | `TTCCCTACACGACGCTCTTCCGATCT GTACTGAC NN` |
| `TnseqBarcode8B` | `p-GTCAGTAC AGATCGGAAGAGCGTCGTGTAGGGAAAGAG-p` |
| `P1_M6_MmeI` | `CAAGCAGAAGACGGCATACGA AGACCGGGGACTTATCATCCAACCTGT` |
| `ADPT-Tnseq-PCRPrimer` | `AATGATACGGCGACCACCGAGATCTACACTCTTTCCCTACACGACGCTCTTCCGATCT` |
| `Genomic DNA Seq Primer` | `ACACTCTTTCCCTACACGACGCTCTTCCGATCT` |

*Adapter oligos must be PAGE-purified; spaces highlight the multiplexing barcode (A/B pairs). In `P1_M6_MmeI`, the 3' half is the complement of the Magellan inverted repeat. `Genomic DNA Seq Primer` is identical to the Illumina genomic DNA sequencing primer.*

**Perform library selection**
1. Thaw transposon library starter culture and transfer to **40 mL growth medium** (1:100 dilution; adjust based on library design). Save **~5 mL** starter culture for determining baseline insertions (*t₀*).
2. Enumerate CFUs at *t₀*.
3. Grow selective culture(s) to **`OD600 = 1.0`**, enumerate CFUs, and sub-culture into fresh pre-warmed medium.
4. Centrifuge **`OD600 = 1.0`** culture (**10 min, 4,000 × *g*, 4°C**); discard supernatant and store pellet at **-20°C**.
5. Repeat for **~5 generations** (or until selection is apparent), saving a pellet at each time-point.
6. Isolate genomic DNA from each time-point pellet.

**Prepare adapter**
1. Bring both oligos of a barcode pair (Table 1) to **0.2 mM** in **1 mM Tris-Cl (pH 8.3)**. Mix equal volumes in a PCR tube and heat at **96°C for 2 min**.
2. Move the heating block insert to the bench to cool slowly to RT (**~10–20 min**).
3. Store annealed adapter at **-20°C** (up to 4 years).

**Prepare sample for sequencing**
1. Digest genomic DNA from *t₁* and *t₂* for **>4 h**:

| Reagent | Volume |
|---|---|
| *S. mutans* DNA | 3 µg |
| *MmeI* (2 U/µL, NEB) | 3 µL (6 U) |
| 32 mM SAM *(fresh dilution recommended)* | 0.44 µL *(~70 µM; NEB recommends 50 µM)* |
| CutSmart® buffer (NEB) | 20 µL |
| Water | Up to 200 µL |

2. Add **2 µL CIP** (calf intestinal phosphatase, NEB) and incubate **1 h at 37°C**.
3. Extract DNA with **25:24:1 (v/v/v) phenol/chloroform/isoamyl alcohol**, precipitate with **95% ethanol**, wash pellet with **70% ethanol**, air dry **10 min**, and resuspend in **25 µL distilled water**.
4. Ligate adapters overnight at **16°C** in a water bath:

| Reagent | Volume |
|---|---|
| Extracted DNA | 25 µL |
| Annealed adapter | 1 µL |
| T4 DNA ligase (400 U/µL, NEB) | 1 µL |
| T4 DNA ligase buffer | 3 µL |

5. Prepare PCR mix to amplify the **120-bp target**:

| Reagent | Volume |
|---|---|
| 2× PFU Ultra Master Mix | 25 µL |
| 10 µM `P1_M6_MmeI` | 1 µL |
| 10 µM `ADPT-Tnseq-PCRPrimer` | 1 µL |
| Ligation mix | 1.5 µL |
| Distilled water | 21.5 µL |

6. Run the PCR program *(use as few cycles as possible to stay in the linear range)*:

| Step | Temp | Time | Cycles |
|---|---|---|---|
| Initial denaturation | 95°C | 30 s | 1× |
| Amplification | 95°C / 55°C / 72°C | 10 s / 25 s / 5 s | 15–20× |
| Final extension | 72°C | 10 min | 1× |

7. Run all PCR products on a **1.8% agarose gel** with SYBR Safe stain and a **50-bp DNA ladder** *(see [Agarose Gel Electrophoresis](/protocols/agarose-gel-electrophoresis/))*.
8. Excise the **120-bp band** under low UV light, avoiding primer and primer-dimer bands.
9. Purify using [QIAquick Gel Extraction](/protocols/gel-extraction/) and elute in **50 µL distilled water**.
10. Quantify DNA yield on a [NanoDrop](/protocols/nanodrop-quantification/) (or assess yield/quality on an Agilent Bioanalyzer — expect **~3 ng/µL** with a distinct **120-bp** peak). Samples can be stored up to **1 year at -20°C**.

## References
{: #references }

- **Lampe DJ, Akerley BJ, Rubin EJ, Mekalanos JJ, Robertson HM.** 1999. Hyperactive transposase mutants of the Himar1 mariner transposon. *Proc Natl Acad Sci USA* **96**:11428–11433. doi:10.1073/pnas.96.20.11428
- **Lampe DJ, Churchill ME, Robertson HM.** 1996. A purified mariner transposase is sufficient to mediate transposition *in vitro*. *EMBO J* **15**:5470–5479.
- **van Opijnen T, Bodi KL, Camilli A.** 2009. Tn-seq: high-throughput parallel sequencing for fitness and genetic interaction studies in microorganisms. *Nat Methods* **6**:767–772. doi:10.1038/nmeth.1377
- **van Opijnen T, Camilli A.** 2010. Genome-wide fitness and genetic interactions determined by Tn-seq, a high-throughput massively parallel sequencing method for microorganisms. *Curr Protoc Microbiol* Ch. 1, Unit 1E.3. doi:10.1002/9780471729259.mc01e03s19
