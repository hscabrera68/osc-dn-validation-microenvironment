# OSC-DN: Validation and Microenvironment Layers for Garlic Organosulfur Compound Targets in Diabetic Nephropathy

Executable analysis notebook accompanying the manuscript *"Garlic Organosulfur Compound Targets in
Diabetic Nephropathy: A Sulfur-Chemistry-Informed Systems Pharmacology Study with Cross-Cohort
Validation and Microenvironment Mapping"* (Cuizon & Cabrera, submitted to *Biointerface Research in
Applied Chemistry*).

## What this notebook does

The notebook reproduces, end to end, the two evidence layers added on top of the discovery
pipeline:

1. **Cross-cohort validation** — all 52 OSC–DN candidate targets are re-tested in five independent
   GEO cohorts (161 human samples; 88 DKD/DN, 73 controls) using standardized effect sizes and
   random-effects meta-analysis (Hedges' g), with leave-one-cohort-out and null-benchmark
   robustness analyses.
2. **Cell-type microenvironment mapping** — nine marker-defined renal cell populations are scored
   in every cohort from a single-nucleus marker dictionary, and candidate expression is related to
   microenvironment structure (e.g., CCR2, CTSS, and BTK anchor to macrophages; MMP2 to
   fibroblasts).

Section 8 additionally documents the robustness and provenance analyses: verification of the
GSE142025 deposit (36 profiles; 21 advanced-DN, 6 early-DN, 9 control), re-derivation of the
discovery universe (2,331 upregulated genes at FDR < 0.05 and log2FC > 0.5; 51/52 candidates
confirmed), marker/candidate overlap checks, and target-measurability provenance for the
marker dictionary.

## Data sources (all public)

| Purpose | accession |
|---|---|
| Discovery transcriptome | GSE142025 |
| Validation cohorts | GSE30528, GSE30529, GSE47185, GSE99339, GSE96804 |

Expression tables are downloaded or read from cached GEO archives; no credentials are required.

## Running

Open `OSC_DN_validation_microenvironment_layers.ipynb` in
[Google Colab](https://colab.research.google.com) (or Jupyter with Python ≥ 3.10) and run all
cells top to bottom. The executed copy in this repository was run with Python 3.14 and completes
with zero errors; every number reported in the manuscript and supplementary tables is regenerated
by the final deliverables cell.

## Repository contents

- `OSC_DN_validation_microenvironment_layers.ipynb` — executed notebook (32 cells)
- `graphical_abstract.png` — study graphical abstract

## Citation

Cuizon, R.J.V.; Cabrera, H.S. *Garlic Organosulfur Compound Targets in Diabetic Nephropathy:
A Sulfur-Chemistry-Informed Systems Pharmacology Study with Cross-Cohort Validation and
Microenvironment Mapping.* Biointerface Res. Appl. Chem. (submitted).
