---
title: "Gene Replacement by Allelic Exchange"
category: "Genetics & Cloning"
updated: 2026-12-20
summary: "Create polar or in-frame gene deletions in Streptococcus mutans by replacing the target gene with an antibiotic resistance cassette."
---

<div class="callout-important"><p><strong>Strain Caution:</strong> Lab stocks of <em>S. mutans</em> UA159 accumulate spontaneous SNPs and deletions (e.g., <code>perR</code>, <code>gtfBC</code>, <code>TnSmu1</code>/<code>TnSmu2</code>, <code>aroG</code>). Verify mutants by WGS and/or complementation — see <a href="/resources/ua159-strain-notes/">UA159 Lab Strain Notes</a>.</p></div>

## Primers

### Primer Design

1. Design primers carefully — time spent here saves headaches later. Use [Primer3Plus](https://www.primer3plus.com/) to pick optimal primers (`18–21 nt`, balanced Tm, GC content, minimal self-annealing).
2. In **General Settings**, set Product Size Ranges to **500–700 bp** upstream (**AB**) and downstream (**CD**) of the gene you wish to replace. Ideally, primers amplify **~50–150 bp inside** the gene so the antibiotic resistance gene is controlled by the native promoter upon replacement.
3. Add the restriction enzyme recognition sequence to the 5' ends of primers **B** and **C** (plus a `5' ATGC` overhang before the restriction site to help enzyme digestion).
4. Verify the amplified genomic sequence does **not** contain the restriction site using [NEBcutter](https://nc3.neb.com/NEBcutter/).
5. Also design flanking primers **E** and **F** outside regions AB and CD for Sanger sequencing to check for errors introduced during homologous recombination.
6. Order primers from IDT (desalted, 25 nmole).

### Example Primers (kanamycin deletion)

| Primer | Sequence (5' → 3') | Notes |
|---|---|---|
| `SMu.2152cA` | `gagcactatcagcaatggtatga` | Upstream outer primer (A) |
| `SMu.2152cBKm` | `ATGCGGATCCTTTTTCAATACGAGCATCACG` | `GGATCC` = BamHI (B) |
| `SMu.2152cCKm` | `ATGCGGATCCCGATCAATGGTCAAAAGGTG` | `GGATCC` = BamHI (C) |
| `SMu.2152cD` | `aaattcaaaatggcaaagcaa` | Downstream outer primer (D) |
| `SMu.2152cE` | `ctccaacgagttcaatgcaa` | Verification sequencing primer (E) |
| `SMu.2152cF` | `aagaaagccagctcctttga` | Verification sequencing primer (F) |

## Procedure

1. Amplify regions **AB** and **CD** by PCR. Confirm fragment sizes on an agarose gel and clean up using [PCR Purification (QIAquick Kit)](/protocols/pcr-purification/).
2. Perform a restriction digest on fragments **AB**, **CD**, and the antibiotic marker plasmid.
3. Clean up fragments AB and CD using [PCR Purification (QIAquick Kit)](/protocols/pcr-purification/). For the antibiotic marker, run the digest on an agarose gel and recover the marker band using [QIAquick Gel Extraction](/protocols/gel-extraction/).
4. Combine AB, CD, and the marker in a ligation reaction. **Room temperature for 30–60 min** works well (no need for an overnight incubation).
5. Transform the ligation reaction directly into competent *S. mutans*: for ease, add **10 µL ligation reaction** directly to **200 µL BHI** containing **4 µL** of an *S. mutans* overnight culture and **2 µL of 100 µM CSP** (**1 µM final**). Incubate for **5 h**.
6. Plate **100 µL** of the transformation on BHI agar containing the appropriate antibiotic.
7. Incubate for **2 days**.
   - Typically yields **10–30 colonies**.
   - If you get very few colonies or abnormal morphology (e.g., very small, mucoid instead of rough), suppressor mutations may have occurred — do not assume any colony is a clean deletion.
8. Patch plate **3–6 clones** onto fresh selective plates and grow for **2 days** to confirm antibiotic resistance.
9. Perform PCR with primers **E** and **F**, compare amplicon size to wild-type, clean up with [PCR Purification (QIAquick Kit)](/protocols/pcr-purification/), and send for Sanger sequencing (e.g., Eurofins).
10. Once confirmed, save **three clones** of each mutant in **-80°C glycerol stocks** (backups in case one vial becomes contaminated; see [Maintenance of Bacterial Strains](/protocols/maintenance-bacterial-strains/)).
