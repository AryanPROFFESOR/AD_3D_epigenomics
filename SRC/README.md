# Source code (not published)

The analysis code is not included in this repository.

**To request it, please contact the author: Aryan, aryan.academic01@gmail.com.**
Please say who you are and what you plan to use it for.

The analysis was run as one notebook on Kaggle (CPU only). It had eleven stages, in this order:

| Stage | What it does | Main outputs |
|---:|---|---|
| 0 | Set up the environment and find the input files | none |
| 1 | Check the RNA data, estimate neuron content, match gene symbols | PCA figure, neuron scores |
| 2 | Differential expression, five model variants, comparison with the paper | `de_models_summary.csv` |
| 3 | Spike-in (ERCC) check | spike-in summary |
| 4 | Histone tables: reproduce paper counts, audit P-values | P-value histograms |
| 5 | Build gene sets and look-alike comparison pools | balance table |
| 6 | Enrichment tests (histone and RNA) with 10,000 random draws | `linear_chip_primary_tests.csv`, `rna_primary_tests.csv` |
| 7 | Check the method on unrelated gene sets | calibration figure |
| 8 | 3D contact maps: conversion, loop calling, enrichment, linked regions | `3d_primary_tests.csv`, `top20_prioritised_loops.csv`, `linear_vs_3d_assignment.csv` |
| 9 | Donor scores and subgroup tests | donor figures |
| 10 | Chromosome-held-out prediction | `ml_loco_performance.csv`, `ml_paired_comparisons.csv` |
| 11 | Check list and summary | check-list table |

The notebook in `../notebooks/` shows the output of each stage with the code removed.
