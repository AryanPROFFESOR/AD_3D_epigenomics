# Methods, in plain language

This document explains each step of the analysis: what was done, why, and how it was checked. Code is not published (see the main README).

## 1. Input checks

- **Sample table.** 30 donors: 12 AD, 10 older controls, 8 younger controls. The group sizes match the 2020 paper.
- **Two count tables, different column order.** The RNA count table and the spike-in table list samples in different orders. They were aligned by sample name before use.
- **Gene names turned into dates.** Excel had converted names such as `MARCH2` and `SEPT*` into dates in the histone table (177 cells). They were restored to the original symbols and each restored symbol was confirmed to exist in the RNA table.
- **Epilepsy gene symbols.** The epilepsy panel uses current gene symbols; the GEO tables use older ones (for example `AARS1` vs `AARS`). A rename list was applied and each mapped symbol had to exist in the data. Nine genes could not be matched (non-coding or mitochondrial) and were left out.
- **What the histone file contains.** Group averages and group-level P-values only. It has no per-donor values. Because of this, nothing was done at the donor level for histone data.

## 2. Estimating neuron content

The original study measured the share of neurons in each sample directly. Those numbers are not in the public files. As a stand-in, a score was built for each cell type (neurons, microglia, astrocytes, oligodendrocytes, endothelial cells): for a short list of well-known marker genes, each gene's activity is converted to a standard score across donors and the scores are averaged.

For every gene we also calculated how closely its activity follows the neuron score across the 30 donors. This is used to make comparison groups fair (section 5).

## 3. Differential expression

Genes with at least 10 reads in at least 8 donors were kept (18,569 genes). AD was compared with older controls (and older with younger) using PyDESeq2, a Python version of the standard DESeq2 method. Five versions of the model were run to see how stable the results are: plain; plus neuron score; plus the T/A sample tag; plus a spike-in factor; plus library size.

The result was compared with the changed-gene list in the 2020 paper (how many are found again, in which direction, and how well the fold changes agree).

## 4. Spike-in check

Synthetic RNAs (ERCC) were added to the samples in the original study. If AD brains made much less or more RNA per cell, the spike-in share would shift. The share of spike-in reads was compared between groups, and a factor describing unwanted variation was taken from the spike-ins (an approach called RUVg). The analysis assumes the spike-in table and the count table come from the same libraries; the files do not state this.

## 5. Histone tables

- **Class labels.** The table labels each region as age-regulated, age-dysregulated or disease-specific (gain or loss). We worked out which labels these are and confirmed the counts against Figure 3 of the 2020 paper (all 18 matched).
- **P-values.** For regions tested in groups of about 10, small P-values arise by chance. We calculated exactly how many P < 0.05 chance alone should give for these group sizes (4.3%), compared it with the observed share, and counted regions that pass a false-discovery threshold.
- **Region to gene.** Each region was assigned to its nearest gene within 100 kb, as in the 2020 paper. A region was also called "near" (within 5 kb of the start of a gene) or "distant" (5 to 100 kb).

## 6. Fair comparison with look-alike genes

**Problem.** Epilepsy genes are not average. They are longer, more highly expressed and more neuron-related. A plain test comparing them with all other genes would be misleading.

**Approach.** For every epilepsy gene we made a pool of the 30 non-epilepsy genes that most resemble it in: activity in older brains, how closely it follows the neuron score, gene length, and (for histone tests) how many histone regions lie near it. We then built 10,000 random comparison sets by taking one gene from each pool. The share of epilepsy genes with a property (for example, "has an AD-specific H3K27ac loss nearby") is compared with the distribution of that share in the random sets. A two-sided P-value is the fraction of random sets that are at least as extreme. Results are adjusted for multiple tests within each family of tests.

**Checks.**
- How well matching worked was measured with standardised mean differences between epilepsy genes and their matches (target below 0.10).
- A plain Fisher test was run next to each matched test to show how much matching changes the answer.
- A regression model with smooth terms for the same properties was used as a second, independent estimate.
- The whole procedure was run on gene sets unrelated to epilepsy (200 random sets, 200 sets chosen from highly neuron-correlated genes) to confirm it does not create false positives.
- Controls: housekeeping genes (should show nothing), age-related histone classes (should show nothing), respiratory-chain genes (a known AD change, should show a downward shift).

## 7. 3D contact maps

- **Coordinates.** The histone regions are in hg19; the contact maps are in hg38. Regions were converted and 99.8% survived.
- **Contact strength.** For each pair of 10 kb bins within 20 kb to 1 Mb, the raw read count is divided by the coverage of the two bins (so heavily sequenced bins do not look better connected), then compared with how many contacts are normally seen at that distance. A contact counts as a link if it is at least twice the distance-based expectation, has at least 5 reads, and is significant after correction for the number of pairs tested.
- **Why no pre-computed weights.** The microglia file has no usable balancing weights, so the same weight-free method was applied to both maps.
- **Which pairs.** A link means: a gene's start (within 5 kb) contacts a histone region that is more than 5 kb away from it.
- **Check on artificial data.** Before using the real maps, the loop finder was tested on artificial contact maps with 32 planted loops (12 strong), 150 decoys, and a second map with no loops. It found all 12 strong loops, 25 of 32 overall, called none of the decoys, and found no links on the empty map.
- **Enrichment.** The same look-alike-gene comparison was used, with two extra matching properties: how many regions could have linked to the gene, and how many strong contacts the gene's start has.
- **Neuron vs microglia.** Each map is only compared with its own random expectation. The maps differ in assay and depth, so link counts should not be compared directly.

## 8. Donor-level scores and subgroups

- A score per donor was calculated for each gene set (single-sample GSEA, a standard way to score a gene set in one sample) from RNA only.
- The AD scores were compared with the older controls and with matched random gene sets.
- To look for subgroups, the 12 AD donors were clustered into two groups. The result was compared with data sets that have the same gene-to-gene correlation but only one group (500 simulated data sets), and stability was judged by resampling donors 1,000 times.
- A second method (non-negative matrix factorisation) and a dip test for two groups were also run. The dip test was shown by simulation to have almost no power for 12 donors.

## 9. Prediction

- **Goal.** Predict whether a gene is changed in AD (q < 0.05), using 14,800 genes on the 22 autosomes.
- **No leakage.** In each round one whole chromosome is held out and the models are trained on the other 21. Settings were chosen only within the training chromosomes.
- **Feature sets.** Baseline (expression, gene length, region count); plus neuron correlation; plus histone features (for each mark, average change in the promoter zone and in the distant zone); plus both; plus 3D features.
- **Models.** Logistic regression and random forest.
- **Evidence.** AUROC with a confidence range obtained by resampling chromosomes; per-chromosome paired comparisons between feature sets; and runs on label-shuffled data (100 for logistic regression, 10 for random forest).

## 10. Check list

Every control and its outcome was written into a single table (README section 5.8), including the two that did not meet their target.
