# SKC17646 *De Novo* Binder Design Pilot (In Silico Proof-of-Concept)

[![DOI](https://zenodo.org/badge/DOI/YOUR_DOI_HERE.svg)](https://doi.org/YOUR_DOI_HERE)

A reproducible computational proof-of-concept pipeline designing and filtering *de novo* miniprotein binders (60–80 aa) against the *Pseudomonas putida* transcriptional regulator **SKC17646** using **RFdiffusion**, **ProteinMPNN**, and **ColabFold (AlphaFold2)**.

> **Scope & Honesty Note:** This repository is a rapid, 5-day *in silico* proof-of-concept demonstrating end-to-end protein design workflow engineering and quantitative self-consistency filtering. All designs are computational predictions pending experimental validation (e.g., expression, folding, and binding assays).

## Pipeline Overview
1. **Target Preparation:** Cropped SKC17646 structural model targeting hotspot residues `[Chain X: res1, res2, res3]`.
2. **Backbone Generation (`RFdiffusion`):** Generated `[N]` candidate binder backbones (length 60–80 aa) conditioned on target hotspots.
3. **Sequence Design (`ProteinMPNN`):** Designed `[M]` sequences per backbone (`T = 0.1`).
4. **Structure Prediction & Filtering (`ColabFold`):** Evaluated complexes using `pLDDT`, `ipTM`, `iPAE`, and backbone self-consistency RMSD (`scRMSD`).

## Key Summary Metrics
| Design ID | Length (aa) | pLDDT | ipTM | iPAE (Å) | scRMSD (Å) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `design_01` | [XX] | [XX.X] | [0.XX] | [X.X] | [X.XX] |
| `design_02` | [XX] | [XX.X] | [0.XX] | [X.X] | [X.XX] |

![Summary Figure](figures/summary.png)

## Reproducibility
All notebooks used to generate backbones, sequences, and validation metrics are included in `/notebooks/`. Full metric logs are provided in `data/metrics.csv`.
