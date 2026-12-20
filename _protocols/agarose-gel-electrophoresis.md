---
title: "Agarose Gel Electrophoresis (TAE & SYBR Safe)"
category: "DNA & Molecular Biology"
updated: 2026-12-20
summary: "Cast, load, run, and image standard DNA agarose gels using 1× TAE buffer and SYBR Safe DNA Gel Stain."
---

Standard protocol for separating and visualizing double-stranded DNA fragments (PCR products, restriction digests, plasmids, and genomic DNA) using **1× TAE buffer** and **SYBR Safe DNA Gel Stain**.

## Reagents

- **Agarose** (molecular biology grade)
- **50× TAE stock (1 L):** `242 g` Tris base, `57.1 mL` glacial acetic acid, `100 mL` of `0.5 M EDTA (pH 8.0)` — bring to `1 L` with deionized water *(store at RT)*
- **1× TAE running buffer (1 L):** `20 mL` of `50× TAE` + `980 mL` deionized water
- **SYBR Safe DNA Gel Stain** (`10,000×` stock in DMSO — protect from light)
- **6× DNA loading dye**
- **DNA ladder** (e.g., `1 kb` ladder for standard fragments, `50 bp` or `100 bp` ladder for small amplicons)

### Choosing Gel Percentage

| Agarose (%) | Optimal DNA Size Range | Typical Use |
|---:|---|---|
| **0.7–0.8%** | `1–20 kb` | Genomic DNA, large plasmids, arbitrary PCR checks |
| **1.0%** | `0.5–10 kb` | Routine PCR products, colony PCR, digests |
| **1.5–2.0%** | `100 bp – 2 kb` | Small PCR amplicons, `120 bp` Tn-seq bands |

## Procedure

### I. Cast the Gel

1. Assemble a clean casting tray with tape or end gaskets and insert the comb (use deep/wide wells if cutting bands for [QIAquick Gel Extraction](/protocols/gel-extraction/)).
2. Weigh agarose into a microwavable flask and add **`1× TAE`** buffer:
   - *Mini gel (`50 mL` at `1%`):* **`0.5 g` agarose** in `50 mL` `1× TAE`
   - *Medium gel (`100 mL` at `1%`):* **`1.0 g` agarose** in `100 mL` `1× TAE`
3. Microwave in short **20–30 s bursts**, swirling carefully between bursts *(use heat-protective gloves — avoid boiling over)*, until the agarose is **completely dissolved** and the solution is crystal clear with no floating specks.
4. Let cool to **~55–60°C** (warm to the touch, not painfully hot).
5. Add **SYBR Safe (`10,000×` stock)** to **`1×` final concentration** (`5 µL` per `50 mL` gel; `10 µL` per `100 mL` gel). Swirl gently to mix **without introducing bubbles**.
6. Pour slowly into the casting tray; push any small bubbles to the edge with a pipette tip.
7. Let solidify at room temperature (**~20–30 min**) until opaque and firm.

### II. Load & Run the Gel

1. Remove the tray gaskets/tape, place the gel in the electrophoresis chamber with **wells near the negative (black) electrode** *(DNA migrates toward the positive **red** electrode)*.
2. Fill the chamber with **`1× TAE`** until the gel is submerged by **~2–3 mm**.
3. Gently pull the comb straight up to avoid tearing the wells.
4. Mix each DNA sample with **`6×` loading dye** to **`1×` final** *(e.g., `5 µL` sample + `1 µL` `6×` dye — skip if using a PCR master mix that already contains loading dye)*.
5. Load the **DNA ladder** (typically `5 µL`) into lane 1, then load samples carefully into the wells.
6. Close the lid, connect leads (**black-to-black, red-to-red**), and run at **`80–120 V`** *(typical mini gel: **100 V for 30–45 min**; lower voltage for sharper resolution of large digests or Southern blots)*.
7. Stop the run when the **leading dye front is ~2/3–3/4 down the gel** (do not let small bands run off the bottom).

### III. Image the Gel

1. Transfer the gel carefully to the imager tray.
2. Image using a **blue-light transilluminator** *(preferred for SYBR Safe — safer and prevents UV damage if excising bands)* or low-exposure UV transilluminator with the appropriate SYBR Safe filter.
3. Save an image file and record **ladder used, agarose %, voltage/time, and lane order**.

<div class="callout-note"><p><strong>Tip:</strong> For <a href="/protocols/gel-extraction/">QIAquick Gel Extraction</a>, image with <strong>blue light</strong> whenever possible — it visualizes SYBR Safe clearly without nicking or crosslinking DNA like prolonged UV exposure.</p></div>
