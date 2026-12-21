---
title: "Bioscreen Growth Curve Protocol"
category: "Microbiology & Strain Handling"
updated: 2026-12-20
summary: "Automated OD600 growth curve assays in the Bioscreen C (with stress condition stock dilutions and aerobic/anaerobic setup)."
---

<div class="callout-note"><p><strong>Strain Note:</strong> Many UA159 lab stocks harbor a spontaneous <code>perR</code> (<code>furR</code>) truncation that increases H₂O₂ and streptonigrin tolerance — see <a href="/resources/ua159-strain-notes/">UA159 Lab Strain Notes</a> before interpreting oxidative-stress growth curves.</p></div>

## Reagents

Common stress/competence condition examples *(prepare fresh or dilute from frozen stocks)*:
- **2 µM CSP:** Dilute **1:100** from a `200 µM` stock
- **2 µM XIP:** Dilute **1:100** from a `200 µM` stock
- **25 mM Paraquat:** Dilute **1:40** from a **`1 M` stock** (`0.257 g/mL`; MW `257.16 g/mol`) — *note: 1:100 from `1 M` gives `10 mM`; for a 1:100 dilution yielding `25 mM`, prepare a `2.5 M` stock (`0.643 g/mL`)*
- **BHI pH 5.5:** Add HCl to BHI medium until pH reaches **5.5**, autoclave, and verify pH afterward
- **0.003% H₂O₂:** Dilute a `30%` stock **10,000×** (**1:100**, then **1:100** again)

## Procedure

1. Streak the strain onto agar from a `-80°C` frozen stock and grow for **1–2 days** (see [Maintenance of Bacterial Strains](/protocols/maintenance-bacterial-strains/)).
2. Inoculate liquid medium (usually BHI) and grow overnight at **37°C, 5% CO₂**.
3. The following morning, dilute the overnight culture **1:50** into pre-warmed fresh medium and grow until **`OD600 = 0.5`** *(use glass culture tubes if tracking growth on a spectrophotometer such as a Spectronic 200+)*.
4. Dilute the mid-exponential culture **1:100** into **1 mL** of fresh medium (containing any test compound/stress).
5. Dispense **3 replicates of 300 µL** into wells of a Bioscreen honeycomb plate.
6. For **"anaerobic"** growth, overlay each well with **60 µL sterile mineral oil** (~3 drops from a P1000). Omit the oil overlay when testing **oxygen sensitivity**.
7. Load the plate into the Bioscreen holder and run for **24–48 h at 37°C** *(set to **42°C** for heat stress)*, taking **`OD600` readings every 30 min** with **10 s shaking** before each read.
8. Export data to Excel (or R/Python) and plot `OD600` over time.
