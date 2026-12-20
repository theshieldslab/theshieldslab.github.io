---
title: "BACTH (Bacterial Adenylate Cyclase Two-Hybrid) System"
category: "Genetics & Cloning"
updated: 2026-12-20
summary: "Clone genes into pUT18C/pKT25, co-transform E. coli BTH101, and screen for protein–protein interactions on M9-gluc X-gal plates."
---

There are several stages to this protocol: cloning genes of interest into the two adenylate cyclase plasmids (**pUT18C** and **pKT25**), preparation of competent *E. coli* BTH101, and screening for β-galactosidase activity after co-transformation in *E. coli* BTH101. All core steps follow the protocol provided by Euromedex.

## Reagents

- **LB-X-gal agar:** 10 g/L Tryptone, 5 g/L Yeast Extract, 5 g/L NaCl, 1.5% agarose — autoclave, cool to 50°C, and add amp, km (if needed), and **40 µg/mL X-gal**.
- **LB Broth:** 10 g/L Tryptone, 5 g/L Yeast Extract, 5 g/L NaCl.
- **M9-gluc agar:** *(see separate protocol)* — supplement with amp, km, and **40 µg/mL X-gal**.

## Primers (Example)

| Primer | Sequence (5' → 3') | Notes |
|---|---|---|
| `B2H-mreC-FW` | `ATGCTCTAGAGATGAGATTGTCACGTTTTA` | `TCTAGA` = XbaI; `G` spacer for in-frame cloning |
| `B2H-mreC-RV` | `ATGCGGTACCCGATCACCTACTAAAGTTACA` | `GGTACC` = KpnI; `CG` spacer for in-frame cloning |

## Procedure

### I. Cloning into pUT18C and pKT25

Cloning is relatively straightforward, as the same forward and reverse primers can be used when cloning into either vector.

- **Forward primer:** Take roughly 20 bp starting from the start codon of the gene of interest and add a **5' `G`** nucleotide (after the restriction site) for in-frame cloning.
- **Reverse primer:** Take roughly 20 bp backwards from the codon adjacent to the stop codon *(do not include the stop codon, as the plasmids already have one downstream of the MCS)*. Reverse-complement the sequence and add **5' `CG`** nucleotides for in-frame cloning.
- Aim for an annealing temperature around **56°C**. Check Tm using the [NEB Tm Calculator](https://tmcalculator.neb.com/#!/main) (optimized for Q5 PCR).
- **XbaI** and **KpnI** work for ~90% of genes — verify neither cuts inside your gene using [NEBcutter](http://nc2.neb.com/NEBcutter2/).
- Once synthesized, follow standard procedures for cloning into *E. coli* 10-beta *(a lacI over-expressing strain may work better in certain cases)*. Sequence plasmids to confirm no errors and in-frame cloning.

<div class="callout-note"><p><strong>Tip:</strong> Put time into the primer design upfront — it saves headaches down the road.</p></div>

### II. Cloning into BTH101

**Preparation of competent BTH101**
1. Streak BTH101 onto LB-X-gal agar.
2. Make an overnight culture of BTH101, making sure to pick a **white colony** (BTH101 can spontaneously become Lac⁺).
3. Follow the *Making Electrocompetent E. coli* protocol — plan how many aliquots you need and scale accordingly.

**Electroporation of competent BTH101**
1. Follow the *Electroporation of Electrocompetent E. coli cells* protocol.
2. Plate cells neat, **10⁻¹**, and **10⁻²** onto LB-amp-km-X-gal agar and incubate overnight at **37°C**.
   - Diluting to single colonies lets you see which colonies turn blue and monitor the level of Lac⁺ reversion.

### III. Screening on Indicator Plates

1. Culture overnights of co-plasmid strains in **LB-amp-km at 37°C** with **250 RPM shaking**. Pick **3–6 colonies** from the transformation plate to obtain a representative population of BTH101.
2. Wash cells **at least 3 times in sterile water** to remove all traces of rich medium.
3. Place **200 µL** of each culture into wells of a 96-well plate to make spotting easier.
4. Spot **5 µL** of each strain onto **M9-gluc-amp-km-X-gal agar** (use a multi-channel pipette and a large rectangular plate such as a Nunc™ OmniTray™).
   - Allow spots to dry completely.
   - IPTG was not needed to see interactions in our hands, hence why it is omitted.
5. Incubate plates in a humid, static, aerobic environment at **30°C for 24 h**.
   - Strong interactions appear after only a few hours; **20–30 h** is the sweet spot for minimizing false positives/negatives.
6. Photograph colonies.
7. Reproduce this assay **at least 3 times**.
