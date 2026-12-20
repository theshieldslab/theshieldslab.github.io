---
title: "Arbitrary PCR Protocol"
category: "Genetics & Cloning"
updated: 2026-12-20
summary: "Two-round nested arbitrary-primed PCR for mapping transposon insertion sites and sending amplicons for sequencing."
---

Nested two-round arbitrary PCR protocol for mapping transposon insertion sites.

## Primers

| Primer | Sequence (5' → 3') | Role |
|---|---|---|
| `ARB1A` | `GGCCACGCGTCGACTAGTCANNNNNNNNNNGATAT` | Round 1 degenerate primer A |
| `ARB1B` | `GGCCACGCGTCGACTAGTCANNNNNNNNNNGATCA` | Round 1 degenerate primer B |
| `ARB1C` | `GGCCACGCGTCGACTAGTCANNNNNNNNNNTCCGG` | Round 1 degenerate primer C |
| `ARB1D` | `GGCCACGCGTCGACTAGTCANNNNNNNNNNAGCTG` | Round 1 degenerate primer D |
| `ARB1E` | `GGCCACGCGTCGACTAGTCANNNNNNNNNNTACNG` | Round 1 degenerate primer E |
| `ARB2` | `GGCCACGCGTCGACTAGTCA` | Round 2 anchor primer |
| `mag2F3` | `GGAATCATTTGAAGGTTGGTA` | Round 1 distal transposon-specific primer |
| `mag2F4` | `ACTAGCGACGCCATCTATGTG` | Round 2 proximal transposon-specific primer |

### Primer Design Notes

Design nested outward-pointing transposon-specific primers within **150 bp** of the transposon end (standard primers, **Tm 60–65°C**). Place the more distal primer (`mag2F3`) for PCR #1 and the more proximal primer (`mag2F4`) for PCR #2, spaced **50–100 bp apart**. Pair with degenerate arbitrary primers designed to hybridize promiscuously at low annealing temperatures; running multiple `ARB1` primers in parallel maximizes the chance of getting a clean product.

<details>
<summary>View reference transposon sequence with primer binding sites</summary>

<pre style="white-space: pre-wrap; word-break: break-all; font-size: 0.78em; margin-top: 0.6em;">TAACAGGTTGGATGATAAGTCCCCGGTCTGACACATAGATGGCGTCGCTAGTATTAAATGCATATTATTTTTATATAGTACCAACCTTCAAATGATTCCCGGGCTGCAGGAATTCGATATCAAGCTTATCGATACCGTCGACCTCGAGGGGGGGCCCGGTACCGAGGACGGATCCCCCGTGTTGATTTTTAATGGTAATGTGATAAAATAGGTACTAATCAAAATAGTGAGGAGGATATATTTGAATACATACGAACAAATTAATAAAGTGAAAAAAATACTTCGGAAACATTTAAAAAAATAACCTTATTGGTACTTACATGTTTGGATCAGGAGTTGAGAGTGGACTAAAACCAAATAGTGATCTTGACTTTTTAGTCGTCGTATCTGAACCATTGACAGATCAAAGTAAAGAAATACTTATACAAAAAATTAGACCTATTTCAAAAAATAGGAGATAAAAGCAACTTACGATATATTGAATTAACAATTATTATTCAGCAAGAAATGGTACCGTGGAATCATCCTCCCAAACAAGAATTTATTTATGGAGAATGGTTACAAGAGCTTTATGAACAAGGATACATTCCTCAGAAGGAATTAAATTCAGATTTAACCATAATGCTTTACCAAGCAAAACGAAAAATAAAAGAATATACGGAAATTATGACTTAGAGGAATTACTACCTGATATTCCATTTTCTGATGTGAGAAGAGCCATTATGGATTCGTCAGAGGAATAATAGATATTATCAGGATGATGAAACCAACTCTATATTAACTTTATGCCGTATGATTTTAAACTATGGACACGGGTAAAATCATACCAAAAGATATTGCGGGAAATGCAGTGGCTGAATCTTCTCCATTAGAACATAGGGAGAGAATTTTGTTAGCAGTTCGTAGTTATCTTGGAGAGAATATTGAATGGACTAATGAAAATGTAAATTTAACTATAAACTATTTAAATAACAGATTAAAAAATTATAAAAAAATTGGATCCGCGTCAATTCGAGCTCGGGTATCGCTCTTGAAGGGAACTATGTTGAATAATAAAAACGAAAATTTGACAAAAAAATGTGTTTTTCTTTGTTAGACCGGGGACTTATCATCCAACCTGTTA</pre>

<p style="font-size: 0.85em; color: #9bb0bc;">Key sites: <code>mag2F4</code> rev-comp = <code>CACATAGATGGCGTCGCTAGT</code>; <code>mag2F3</code> rev-comp = <code>TACCAACCTTCAAATGATTCC</code>.</p>
</details>

## Procedure

### I. Template Preparation

Isolate chromosomal DNA, or add a colony directly to PCR as a template.

### II. PCR #1

1. Use **2.5× `ARB1` primer concentration** since it is a pool of primers due to the randomized region.
2. Prepare the reaction mix:

| Reagent | Volume |
|---|---|
| Genomic DNA (10 ng) | 1 µL |
| Q5 Master Mix | 12.5 µL |
| ARB1 Primer (10 µM) | 1.25 µL |
| mag2F3 Primer (4 µM) | 1.25 µL |
| dH₂O | 9 µL |
| **TOTAL** | **25 µL** |

3. Run the **`ARB1` thermocycler program** on the Bio-Rad machine:

| Step | Temp | Time | Cycles |
|---|---|---|---|
| Initial denaturation | 98°C | 8 min | 1× |
| Low-stringency amplification | 98°C / 30°C / 72°C | 30 s / 30 s / 1.5 min | 6× |
| Main amplification | 98°C / 45°C / 72°C | 30 s / 30 s / 2 min | 30× |
| Final extension | 72°C | 5 min | 1× |

### III. PCR #2

1. No need to clean up PCR #1 beforehand *(although Das et al. suggest doing so)*.
2. Prepare the reaction mix:

| Reagent | Volume |
|---|---|
| PCR #1 product | 1 µL |
| Q5 Master Mix | 25 µL |
| ARB2 Primer (4 µM) | 2.5 µL |
| mag2F4 Primer (4 µM) | 2.5 µL |
| dH₂O | 19 µL |
| **TOTAL** | **50 µL** |

3. Run the **`Q5` thermocycler program** on the Bio-Rad machine (**56°C annealing**):

| Step | Temp | Time | Cycles |
|---|---|---|---|
| Initial denaturation | 98°C | 30 s | 1× |
| Amplification | 98°C / 56°C / 72°C | 10 s / 30 s / 2 min | 30× |
| Final extension | 72°C | 4 min | 1× |

4. Clean up product from PCR #2 using the [PCR Purification (QIAquick Kit)](/protocols/pcr-purification/) protocol.
5. Run **5–10 µL** of both PCRs on a **0.8% agarose gel**.
6. Send for sequencing using the **`TSP2`** primer.

## References

- **O'Toole GA, Kolter R.** 1998. Initiation of biofilm formation in *Pseudomonas fluorescens* WCS365 proceeds via multiple, convergent signalling pathways: a genetic analysis. *Mol Microbiol* **28**:449–461.
- **Li M, Rigby K, Lai Y, Nair V, Peschel A, Schittek B, Otto M.** 2009. *Staphylococcus aureus* mutant screen reveals interaction of the human antimicrobial peptide dermcidin with membrane phospholipids. *Antimicrob Agents Chemother* **53**:4200–4210.
- **Das S, Noe JC, Paik S, Kitten T.** 2005. An improved arbitrary primed PCR method for rapid characterization of transposon insertion sites. *J Microbiol Methods* **63**:89–94.
