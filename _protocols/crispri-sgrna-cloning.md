---
title: "sgRNA Plasmid Cloning and Transformation into S. mutans"
category: "Genetics & Cloning"
updated: 2026-12-20
summary: "Design 20-nt sgRNAs, clone into pPM_sgRNA via Q5 site-directed mutagenesis (5 µL reactions), and transform into S. mutans CRISPRi host strains."
---

Workflow for designing 20-nt single-guide RNAs (sgRNAs), cloning them into **`pPM_sgRNA`** using Q5 site-directed mutagenesis, verifying clones by Sanger sequencing, and transforming into *Streptococcus mutans* for CRISPR interference (CRISPRi).

## Reagents & Strains

- **Q5 Site-Directed Mutagenesis Kit** (NEB, `#Q0554S`)
- **`pPM_sgRNA` plasmid** (`1 ng/µL` template)
- **20 µM CSP** (18-mer: `SGSLSTFFRLFNRSFTQA`) — dilute `1:100` from `2 mM` stock
- **Brain Heart Infusion (BHI) broth** — prepare per Difco instructions
- ***E. coli* 10-beta** chemically competent cells (NEB, `#C3019H`)
- ***S. mutans* `Δcas9 Pxyl-dcas9`** host strain
- **Antibiotics:** see [Making Stock Antibiotics](/protocols/stock-antibiotics/)

## Procedure

### I. sgRNA Sequence Design

1. Select 20-nt sgRNA sequences using the **CRISPy-web** server.
2. Upload the *S. mutans* UA159 GenBank file (**`NC_004350.2`**) and select the target gene.
3. For each candidate, the tool reports predicted off-target matches (`13 bp` upstream of the PAM; `0`, `1`, `2`, or `3 bp` mismatches).
4. To minimize off-target effects, select **only sgRNAs with ≥2 mismatches**, which we have shown significantly diminishes off-target sgRNA activity.
5. Prefer sgRNAs positioned **as close to the start of each gene as possible**.
6. Predict secondary structure (`20-nt` sgRNA + `42-nt` dCas9-binding handle) using **RNAfold (ViennaRNA)**. Select only sgRNAs that retain the **hairpin structure** of the dCas9-binding handle.
7. Design mutagenesis primers using **NEBaseChanger (v2.5.2)**, substituting the `sgRNA_gfp` 20-nt sequence below with your target sgRNA sequence:

   **Example — `sgRNA_gfp`:** `ACAAGTGTCGGCCAAGGAAC`

| Primer | Sequence (5' → 3') |
|---|---|
| `CRISPRi_gfp_F` | `gccaaggaacGTTTTAGAGCTAGAAATAGC` |
| `CRISPRi_gfp_R` | `cgacacttgtACATTTATTGTACAACACG` |

8. Order the oligonucleotides from IDT.

<details>
<summary>View <code>pPM_sgRNA</code> cassette insert sequence (annotated)</summary>

<pre style="white-space: pre-wrap; word-break: break-all; font-size: 0.78em; margin-top: 0.6em;">GAGCTCTAGATCGAATTCCTTATTAACGTTGATATAATTTAAATTTTAT[TTGACA]AAATGGGCTCGTGTTG[TACAAT]AAATGT[ACAAGTGTCGGCCAAGGAAC][GTTTTAGAGCTAGAAATAGCAAGTTAAAATAAGGCTAGTCCGTTATCAACTTGAAAAAGTGGCACCGAGTCGGTGCTTTTTTT]GAAGCTTGGGCCCGAACAAAAACTcatctcagaagaggatctgaatagcgccgtcgaccatcatcatcatcatcattgagtttaaacggtctccagcttggctgttttggcggatgagagaagattttcagcctgatacagattaaatcagaacgcagaagcggtctgataaaacagaatttgcctggcggcagtagcgcggtggtcccacctgaccccatgccgaactcagaagtgaaacgccgtagcgccgatggtagtgtggggtctccccatgcgagagtagggaactgccaggcatcaaataaaacgaaaggctcagtcgaaagactgggcctttcgttttatctgttgtttgtcggtgaactggatccGCATGC</pre>

<p style="font-size: 0.85em; color: #9bb0bc;">Bracketed regions: <code>[TTGACA]</code> / <code>[TACAAT]</code> = <strong>-35/-10 promoter</strong>; <code>[ACAAGTGTCGGCCAAGGAAC]</code> = <strong>sgRNA (replace)</strong>; <code>[GTTTTAGA...TTTTTTT]</code> = <strong>dCas9 handle / terminator</strong>.</p>
</details>

### II. sgRNA Q5 Mutagenesis & Cloning (*E. coli*)

1. Follow the NEB Q5 manufacturer's protocol, **scaled down to a `5 µL` reaction** to reduce reagent cost.
2. Amplify `pPM_sgRNA` with your selected primers using **only `1 ng` of `pPM_sgRNA` template**.
3. Add the PCR product to the **kinase-ligase-*DpnI* (KLD)** mix for **5 min**.
4. Transform the KLD reaction (`5 µL`) into chemically competent *E. coli* 10-beta following the standard transformation protocol.
5. Pick **3 putative plasmid clones** per sgRNA, isolate plasmid DNA (e.g., [Plasmid DNA Isolation](/protocols/plasmid-miniprep/)), and Sanger sequence using **`pRCS1seqR`** (**`AAAACAGCCAAGCTGGAGAC`**). *(Across ~300 sgRNAs, cloning efficiency is **~75%**.)*

### III. *S. mutans* sgRNA Transformation

1. Grow an overnight culture of *S. mutans* `Δcas9 Pxyl-dcas9` in **1 mL BHI-spec** (`1 mg/mL`) at **37°C, 5% CO₂**.
2. Inoculate fresh pre-warmed BHI at **1:50** *(prepare enough volume, e.g., `1–5 mL`, to measure `OD600`)* and grow under the same conditions.
3. Once **`OD600 = 0.1`**, aliquot **`200 µL`** into a pre-warmed tube and add **`200 nM` CSP** (`1:100` of `20 µM` stock — `2 µL` in `200 µL`).
4. Simultaneously add the verified sgRNA plasmid (**`100 ng` per `200 µL`**).
5. Incubate for **`2.5 h`** at **37°C, 5% CO₂**, then plate onto **BHI-spec/kan** (`1 mg/mL` each).
6. Incubate at **37°C, 5% CO₂** for **2 days**.
