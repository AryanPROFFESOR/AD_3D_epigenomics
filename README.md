# Epilepsy genes, Alzheimer's disease and 3D chromatin

An independent statistical re-analysis of public human brain data. It asks whether genes linked to epilepsy are especially affected in Alzheimer's disease (AD), and whether looking at 3D genome contacts changes which genes are implicated.

**Author:** Aryan · **Contact for code:** aryan.academic01@gmail.com
**Status:** analysis complete; code is not published (see [Code availability](#code-availability)).
This is an independent analysis of public data. It is not affiliated with, or endorsed by, the authors of the original studies.

---

## Summary

- Many genes that look "enriched" for AD changes in the raw comparison stop looking special once epilepsy genes are compared with random genes of similar length, expression level and neuron content.
- In the brain-tissue RNA data, most AD-vs-control differences track the estimated share of neurons in the sample. After adjusting for it, the list of changed genes drops from 1,767 to 224.
- Using two public contact maps (excitatory neurons and microglia), epilepsy genes are linked to AD-specific histone-change regions more often than chance in the **neuron** map (3 of 6 comparisons) and in **none** of the 6 microglia comparisons. This is a hint, not a proof, for reasons listed in [Limitations](#limitations).
- The 12 AD donors do not separate into clear subgroups. With 12 donors, the test used here has very little power, so this does not rule subgroups out.
- Chromatin features did not help predict which genes change in AD. The estimated neuron content did.

## Contents

1. [Background and problem](#1-background-and-problem)
2. [Questions](#2-questions)
3. [Data](#3-data)
4. [What we did](#4-what-we-did)
5. [Results](#5-results)
6. [Limitations](#limitations)
7. [Repository layout](#repository-layout)
8. [Code availability](#code-availability)
9. [Short glossary](#short-glossary)

---

## 1. Background and problem

Seizures occur in a sizeable minority of people with AD (published estimates are roughly 10 to 22%). The temporal lobe, where AD starts early, is also a region where nerve cells can become over-excitable. This raised a simple question: are genes that cause epilepsy particularly affected in the AD brain?

The data to ask this exist. A research group (Nativio et al., *Nature Genetics* 2020 and a 2024 bioRxiv preprint) measured gene activity (RNA-seq) and chemical marks on the DNA packaging proteins (histone acetylation) in the temporal lobe of AD, healthy older and healthy younger donors. But two difficulties make a direct answer unreliable:

1. **Bulk tissue mixes cell types.** AD brains lose neurons. A gene that looks "down in AD" may simply belong to neurons, which are fewer in the sample. The authors of the 2024 preprint say themselves that bulk tissue cannot separate neuron effects from glia effects.
2. **Regions are assigned to genes by distance.** In the 2020 paper, a changed DNA region was assigned to genes within 100 kb. DNA is folded in 3D, so a region can act on a gene that is not its nearest neighbour.

On top of this, epilepsy genes are not average genes. They tend to be long, highly expressed and neuron-specific. Each of these alone can create apparent enrichment.

## 2. Questions

1. Are epilepsy genes more often affected by AD-specific histone changes, or by AD gene-expression changes, than similar genes that are not linked to epilepsy?
2. If changed DNA regions are linked to genes through 3D contact maps from neurons and from microglia, do different or additional genes appear compared with the nearest-gene rule?
3. Among the 12 AD donors, are there distinct subgroups, for example a group with stronger changes in epilepsy genes?
4. Can histone or 3D features predict which genes change in AD, once cell composition is taken into account?

## 3. Data

All inputs are public. Raw files are not stored here; see [`data/README.md`](data/README.md) for sources.

| Data | File or accession | Contents |
|---|---|---|
| RNA-seq counts | GSE153873 (STAR counts) | 27,135 genes in 30 donors: 12 AD, 10 older controls, 8 younger controls |
| Spike-in counts | GSE153873 (ERCC) | 92 synthetic control RNAs, used to check for a global change in RNA amount |
| Published changed genes | GSE153873 AD vs Old table | 421 up and 434 down genes reported in the 2020 paper |
| Histone marks | GSE130746 summary table | H3K27ac, H3K9ac, H3K122ac; about 114,000, 132,000 and 74,000 regions. **Group averages and group-level P-values only** |
| Epilepsy gene panel | `EpilepsyGenes_v2026-09.tsv` | 1,096 curated epilepsy genes |
| 3D contacts, neurons | 4DN `4DNFI25ME9G9.hic` | Human prefrontal-cortex excitatory neurons, hg38, 10 kb bins |
| 3D contacts, microglia | 4DN `4DNFIGZKTUQV.mcool` | Human visual-cortex (BA17) microglia, promoter-focused HiChIP, hg38, 10 kb bins |

Important consequences of what the files contain:

- The histone table has no per-donor values, so **donor-level histone analysis is not possible** and was not attempted.
- The measured neuron fractions from the original study are not included. Neuron content was **estimated from RNA** using marker genes.
- The contact maps come from **non-AD brain** and other brain regions. They describe typical wiring, not AD-specific wiring.

## 4. What we did

![Workflow](figures/workflow.png)

In plain terms:

1. **Checked and repaired the data.** For example, Excel had turned 177 gene names such as `MARCH2` and `SEPT*` into dates; these were restored. Epilepsy gene symbols were matched to the older symbols used in the GEO tables (1,087 of 1,096 matched; 9 non-coding or mitochondrial genes were left out).
2. **Redid the RNA analysis** in five ways (plain, plus neuron score, plus the unexplained T/A sample tag, plus a spike-in factor, plus library size) to see how stable the list of changed genes is.
3. **Reproduced numbers from the paper** (the changed-gene list and the 18 histone class counts) to confirm the starting point is right.
4. **Measured how much of the histone data beats chance.** With about 10 samples per group and over 100,000 regions tested, many small P-values arise by chance alone.
5. **Compared epilepsy genes with look-alike random genes.** For each epilepsy gene, we picked random genes with similar expression, neuron content, length and number of nearby regions. We repeated this 10,000 times to see how often chance alone gives a result as large as the real one. A plain Fisher test, which ignores these differences, was run alongside for comparison.
6. **Tested the method itself.** Gene sets unrelated to epilepsy were pushed through the same procedure. A sound method should find "significant" results about 5% of the time at the 5% level.
7. **Linked changed regions to genes using 3D contact maps** from neurons and microglia (coordinates converted from hg19 to hg38). The loop-finding step was first checked on artificial data with known loops.
8. **Looked for donor subgroups** using per-donor scores from RNA only.
9. **Tried to predict changed genes** with chromatin features, holding out one whole chromosome at a time so that nearby genes cannot leak between training and test data.
10. **Kept a check list** of every control and its outcome.

More detail on each step is in [`docs/METHODS.md`](docs/METHODS.md).

## 5. Results

### 5.1 Data checks

- Library sizes differ by group (mean reads: younger 16.2 M, older 14.5 M, AD 12.9 M; P = 0.002).
- The sample names carry an undocumented `T` or `A` tag. It is not significantly linked to AD status (P = 0.26) but it does follow one of the main axes of variation (third principal component, P = 0.002), so it is treated as a possible batch effect.
- The RNA-based neuron score is lower in AD than in older controls (P = 0.013). The original study reported no neuron-fraction difference by two direct measurements (P = 0.30 and 0.37). The two do not necessarily conflict (one is an RNA estimate, the other a count of nuclei), but the difference matters for everything below.

![PCA of the 30 donors](figures/fig01_rna_pca.png)

### 5.2 Changed genes (RNA-seq, AD vs older controls)

| Model | Changed genes (q < 0.05) | Up | Down |
|---|---:|---:|---:|
| Group only | 1,767 | 851 | 916 |
| + neuron score | 224 | 83 | 141 |
| + T/A tag | 1,823 | 816 | 1,007 |
| + spike-in factor | 2,446 | n/a | n/a |
| + library size | 630 | 284 | 346 |

- Of 770 genes from the published list that pass our expression filter, 639 (83%) are found again, 99% in the same direction (rank correlation of fold changes 0.96). We find about twice as many changed genes overall; filtering and normalisation differ from the original.
- Adding the neuron score removes most of the list (1,767 to 224). Part of this is genuine neuron loss, which is a real feature of AD, so this adjustment may remove real signal as well as artefact. Both versions are reported throughout.
- Older vs younger controls: 98 changed genes without adjustment, 3 with it.
- The spike-in fraction does not differ significantly between AD and older controls (P = 0.12). However, the estimated spike-in shift is positive and its interval narrowly excludes zero (0.02 to 1.12 on a log2 scale), so a small global change cannot be ruled out. This check also assumes the count table and spike-in table come from the same libraries, which the files do not state.

![Reproduction of published changes](figures/fig02_de_reproduction.png)

### 5.3 Histone data: how much is above chance?

The 18 class counts in Figure 3 of the 2020 paper were reproduced. When all regions are tested, the share with P < 0.05 should be about 4.3% by chance alone for these sample sizes (calculated exactly).

| Mark | AD vs Old: share with P < 0.05 | Expected by chance | Regions with q < 0.20 |
|---|---:|---:|---:|
| H3K27ac | 6.5% | 4.3% | 0 |
| H3K9ac | 4.3% | 4.3% | 0 |
| H3K122ac | 10.6% | 4.3% | 0 |

No single region passes a standard false-discovery threshold. H3K9ac shows no excess over chance at all. For this reason, later gene-set tests use the original paper's class labels as fixed definitions, and lists of individual regions are treated as hypotheses, not findings.

![P-value histograms](figures/fig03_chip_pvalue_hist.png)

### 5.4 Are epilepsy genes enriched? (fair comparison with look-alike genes)

Epilepsy genes (n = 1,047 in the expressed set) differ from other genes: they are more highly expressed (standardised difference 0.89), longer (0.43) and more neuron-correlated (0.32). After matching, these differences fall to 0.04, 0.01 and 0.00.

| Test | Epilepsy genes with the property | Expected from matched random genes | Ratio | Plain Fisher P | Matched P (adjusted) |
|---|---:|---:|---:|---:|---:|
| H3K27ac loss, AD-specific | 7.1% | 6.2% | 1.16 | 0.031 | 0.53 |
| H3K9ac loss, AD-specific | 4.5% | 4.1% | 1.12 | 0.014 | 0.61 |
| H3K122ac gain, AD-specific | 3.3% | 2.4% | 1.40 | 0.24 | 0.53 |
| Down in AD (RNA, no adjustment) | 7.7% | 7.3% | 1.07 | < 0.0001 | 0.62 |
| Down in AD (RNA, with neuron score) | 0.2% | 0.8% | 0.25 | 0.018 | 0.09 |

(The full table of 10 primary tests is in [`results/tables/`](results/tables/).)

- All 6 histone tests and the 4 expression tests are non-significant after matching and multiple-testing correction.
- The plain test would have called several of them significant. The apparent enrichment of epilepsy genes among down-regulated genes (P < 0.0001) disappears once neuron content, expression level and length are taken into account.
- With the neuron score in the model, epilepsy genes are somewhat *under*-represented among changed genes (ratio 0.18 to 0.25), but this does not pass the corrected threshold (q = 0.09).

![Primary enrichment tests](figures/fig04_primary_enrichment.png)

**Does the method itself behave?** On 200 random gene sets, the matched test gave false positives at the expected rate (4 to 5.5% at the 5% level). On gene sets deliberately chosen from highly neuron-correlated genes, the plain test failed badly (100% false positives for expression changes), while the matched test did not give excess false positives.

![Calibration](figures/fig05_calibration.png)

Controls:

- *Housekeeping genes* (n = 283): none of 42 tests significant after correction.
- *Age-related histone classes*: none of 12 tests significant.
- *Respiratory-chain (OXPHOS) genes* were used as a positive control because they are known to fall in AD. The expected downward shift was seen but did not reach P < 0.05 in the final run (P = 0.11). **This check is recorded as failed** in the check list.

### 5.5 3D contact maps

20,445 of 20,480 labelled histone regions (99.8%) were converted to hg38. The loop-finding method found all strong loops in artificial test data (12 of 12; 25 of 32 overall) and called no false loops on a map with none. On the real maps it found 8,522 significant region-to-promoter links in the neuron map and 7,242 in the microglia map.

Epilepsy genes linked to AD-specific regions, compared with matched random genes:

| Map | H3K27ac gain | H3K27ac loss | H3K9ac gain | H3K9ac loss | H3K122ac gain | H3K122ac loss |
|---|---:|---:|---:|---:|---:|---:|
| Neuron, ratio (q) | 1.25 (0.18) | **1.48 (0.011)** | 1.19 (0.24) | 1.35 (0.18) | **2.02 (0.005)** | **1.28 (0.042)** |
| Microglia, ratio (q) | 1.33 (0.09) | 1.08 (0.74) | 1.21 (0.18) | 1.18 (0.59) | 1.81 (0.09) | 1.09 (0.56) |

![3D enrichment](figures/fig09_3d_enrichment.png)

- In the neuron map, 3 of 6 comparisons pass q < 0.05. In the microglia map, none do. Housekeeping genes (18 tests) gave no significant result.
- Several microglia ratios (1.33, 1.81) point the same way as the neuron ones but fall short of the threshold. A difference between "significant" and "not significant" is not itself evidence that the two cell types differ. The two maps also come from different assays and amounts of data, so they are not directly comparable. **The data do not establish that the signal is specific to neurons.**
- For epilepsy genes, 189 genes receive an AD-specific region only through the neuron map (not through the 100 kb nearest-gene rule), and 404 of 458 neuron links skip over the nearest gene. These counts were not compared against random genes, and one region can link to several promoters, so a large number is expected. They show that the two assignment rules disagree, not that the 3D rule is more correct.
- The maps are from non-AD brain, so they cannot show AD-induced changes in looping.

Top 20 linked regions (ranked by contact strength, size of the histone change and its P-value; full list in [`results/tables/top20_prioritised_loops.csv`](results/tables/top20_prioritised_loops.csv)). These are suggestions for lab testing, not confirmed enhancers, because the histone P-values are nominal:

| Cell | Gene | Mark | Region (hg19) | Direction | Histone change (log2) | Contact strength | Reads | Link q | Epilepsy type |
|---|---|---|---|---|---:|---:|---:|---:|---|
| Microglia | RMND1 | H3K9ac | chr6:151706437-151706643 | loss | -2.74 | 2.12 | 18 | 0.021 | DEE |
| Neuron | CTNNA2 | H3K27ac | chr2:80371673-80373209 | loss | -1.70 | 2.80 | 46 | 0.000 | DEE, MCD |
| Neuron | AFDN | H3K122ac | chr6:167696888-167697058 | gain | 2.71 | 2.83 | 19 | 0.001 | MCD |
| Neuron | HEXB | H3K122ac | chr5:73622424-73622891 | gain | 2.05 | 2.82 | 27 | 0.001 | DEE |
| Neuron | BCAS3 | H3K9ac | chr17:58148530-58148903 | gain | 3.16 | 2.30 | 20 | 0.029 | DEE |
| Neuron | PAH | H3K27ac | chr12:103894217-103895345 | loss | -1.62 | 3.50 | 20 | 0.000 | DEE |
| Neuron | KCNQ3 | H3K27ac | chr8:133160008-133161129 | loss | -1.91 | 2.20 | 14 | 0.026 | Focal, DEE |
| Microglia | CLTC | H3K9ac | chr17:58148530-58148903 | gain | 3.16 | 2.03 | 11 | 0.005 | DEE |
| Neuron | NBEA | H3K27ac | chr13:34730121-34732038 | loss | -1.52 | 2.40 | 15 | 0.000 | DEE |
| Neuron | CNNM2 | H3K9ac | chr10:105088558-105088921 | gain | 1.89 | 2.37 | 21 | 0.002 | DEE |
| Neuron | KCNQ3 | H3K9ac | chr8:133626470-133626882 | loss | -1.96 | 2.58 | 25 | 0.004 | Focal, DEE |
| Microglia | NEDD4L | H3K122ac | chr18:55642111-55642315 | loss | -3.19 | 2.51 | 19 | 0.000 | MCD |
| Neuron | STAG1 | H3K9ac | chr3:135864238-135864446 | gain | 2.21 | 2.02 | 10 | 0.039 | DEE |
| Neuron | MED13L | H3K9ac | chr12:117125720-117126093 | gain | 1.89 | 2.30 | 16 | 0.032 | DEE |
| Neuron | POLG2 | H3K9ac | chr17:61825208-61826141 | loss | -1.18 | 2.79 | 29 | 0.001 | DEE |
| Neuron | MYT1L | H3K27ac | chr2:2676210-2676494 | gain | 2.10 | 2.72 | 26 | 0.001 | DEE |
| Neuron | CELF2 | H3K27ac | chr10:10959136-10959651 | loss | -1.60 | 2.51 | 11 | 0.007 | DEE |
| Neuron | LRRC7 | H3K27ac | chr1:69380501-69381032 | loss | -2.42 | 2.72 | 17 | 0.003 | DEE |
| Neuron | HEXB | H3K122ac | chr5:73422973-73424708 | loss | -1.17 | 3.12 | 28 | 0.000 | DEE |
| Neuron | CUX2 | H3K27ac | chr12:111688369-111690934 | loss | -1.83 | 2.27 | 19 | 0.045 | GGE, DEE |

(DEE: developmental and epileptic encephalopathy; MCD: malformation of cortical development; GGE: genetic generalised epilepsy; Focal: focal epilepsy.) In the neuron map, KCNQ3 and HEXB each appear twice in this top 20 (two separate regions each).

### 5.6 Donor subgroups (RNA only)

- Over all epilepsy genes, AD donors do not differ from older controls once compared with matched random gene sets (P = 0.25).
- A smaller set of ion-channel and synapse genes (95 genes) is lower in AD (P = 0.004). This could reflect neuron loss and is not adjusted for it here.
- The 12 AD donors split into two clusters of 2 and 10. This is not more distinct than what a smooth, single-group data set with the same gene-to-gene correlation would give (silhouette P = 0.14, stability P = 0.07), and the clusters lean towards the neuron score (P = 0.06).
- The dip test for two groups has almost no power with 12 donors (8% power even when two groups are 3 standard deviations apart). A negative result here means "cannot tell", not "no subgroups".

![Per-donor scores](figures/fig06_donor_ssgsea.png)

![Subgroup test](figures/fig07_ad_subtyping.png)

### 5.7 Predicting which genes change in AD

14,800 autosomal genes were used, 1,432 of them changed in AD (9.7%). A model that predicts at random has AUROC 0.50.

| Feature set | Logistic regression | Random forest |
|---|---:|---:|
| Baseline (expression, gene length, region count) | 0.542 | 0.538 |
| + neuron correlation | 0.538 | **0.712** |
| + histone features | 0.538 | 0.535 |
| + histone + neuron correlation | 0.540 | 0.704 |
| + histone + 3D features | 0.539 | 0.530 |

- Histone features add nothing (change in AUROC -0.008, q = 0.84). 3D features add nothing either (-0.002, q = 1.0).
- Gene-level neuron correlation lifts the random forest to 0.71 on all 22 chromosomes. This number should be read with care: the neuron correlation is calculated from all 30 donors, including the AD ones, so it is not an independent predictor. It mostly shows that the changed genes are the ones that follow neuron content.
- Adding histone features to the neuron-aware random forest slightly lowers performance (-0.010, q = 0.015).

![Prediction results](figures/fig08_ml.png)

### 5.8 Check list

| Area | Check | Outcome |
|---|---|---|
| Data | Group sizes match the paper | Pass |
| Data | Excel date corruption repaired | Pass (177 cells) |
| RNA | Published changed genes reproduced | Pass (83% found, 99% same direction) |
| Histone | All 18 paper class counts reproduced | Pass |
| Statistics | Method gives expected false-positive rate | Pass |
| Statistics | Housekeeping control | Pass |
| Statistics | OXPHOS positive control | **Fail** (P = 0.11) |
| Statistics | Covariate balance after matching | **Warning** (77% of 396 tests within the 0.10 limit; the main epilepsy-gene tests are within 0.04) |
| Statistics | Regression cross-check agrees in direction | Pass (6 of 6) |
| 3D | Loop finder on artificial data | Pass |
| 3D | Real maps analysed | Pass |
| Prediction | Beats label-shuffled data | Pass for logistic regression (0.538 vs 0.499, P = 0.0099); not significant for random forest with 10 shuffles (P = 0.09) |

## Limitations

1. **Reference maps, not AD maps.** The 3D contact maps come from non-AD brain (prefrontal cortex neurons, visual-cortex microglia), while the histone data come from lateral temporal lobe in AD.
2. **Nominal histone P-values.** No single region passes a false-discovery threshold, so region-level results are hypotheses.
3. **Neuron fraction is estimated.** It comes from RNA markers, differs from the original direct measurements, and adjusting for it may remove real neuron-loss biology.
4. **No seizure information.** The donor data contain no clinical seizure or EEG records, so nothing here links gene changes to seizures.
5. **Small number of donors.** Twelve AD donors give little power to detect subgroups.
6. **Two controls are imperfect.** The OXPHOS positive control failed, and covariate balance is below the target in some secondary comparisons.
7. **Unverified assumptions.** The spike-in analysis assumes the two RNA tables come from the same libraries. The meaning of the `T`/`A` sample tag is unknown.
8. **Not a clinical result.** Nothing here supports a diagnosis or treatment claim.

## Repository layout

```
AD_3D_epigenomics/
├── README.md                  this file
├── requirements.txt           Python packages used
├── .gitignore
├── data/README.md             where each input comes from
├── docs/METHODS.md            each step explained in plain language
├── src/README.md              pipeline stages (code not published)
├── notebooks/                 results-only notebook (outputs, no code)
├── figures/                   PNG figures (PDF versions in figures/pdf)
└── results/tables/            result tables as CSV
```

## Code availability

The analysis code is not published in this repository. The notebook in `notebooks/` shows every output but its code cells are removed.

To request the code, please contact the author: **Aryan, aryan.academic01@gmail.com**. Please say who you are and what you plan to use it for.

## Short glossary

- **AD:** Alzheimer's disease.
- **RNA-seq:** measures how active each gene is.
- **Histone acetylation (H3K27ac, H3K9ac, H3K122ac):** chemical tags on the proteins that package DNA. They usually mark active regions.
- **ChIP-seq:** finds where along the DNA a given tag is located.
- **Enhancer / promoter:** a promoter is the start of a gene; an enhancer is a distant stretch of DNA that can switch a gene on.
- **HiChIP / Hi-C / contact map:** methods that show which parts of the genome touch each other in 3D.
- **DEG (changed gene):** a gene whose activity differs between groups.
- **q-value:** a P-value corrected for the many tests run. Smaller is stronger; 0.05 is the usual cut-off.
- **Matched random genes:** random genes chosen to resemble the epilepsy genes in expression, length, neuron content and nearby region count.
- **Odds ratio / ratio:** how many times larger the observed value is than the matched random expectation. 1 means no difference.
- **AUROC:** how well a model ranks changed genes above unchanged ones. 0.5 is random; 1.0 is perfect.
- **hg19 / hg38:** two versions of the human genome map; coordinates must be converted between them.
