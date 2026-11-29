# Data sources

Raw data files are not stored in this repository. All inputs are public, except the epilepsy gene panel, which is a curated list supplied by the author.

| Input | Where to get it | Notes |
|---|---|---|
| RNA-seq counts (STAR) and spike-in counts (ERCC) | NCBI GEO, accession **GSE153873** | 30 donors. The two tables list samples in different orders. |
| Published AD vs Old changed genes | GEO GSE153873 supplementary table | 421 up, 434 down |
| Histone summary table (H3K27ac, H3K9ac, H3K122ac) | NCBI GEO, **GSE130746** summary table (related series GSE153875) | hg19. Group means and group-level P-values only. Excel converted some gene names to dates; these must be repaired. |
| Epilepsy gene panel | `EpilepsyGenes_v2026-09.tsv` (1,096 genes) | Available from the author on request |
| Neuron contact map | 4D Nucleome data portal, file **4DNFI25ME9G9** (`.hic`) | hg38, 10 kb bins |
| Microglia contact map | 4D Nucleome data portal, file **4DNFIGZKTUQV** (`.mcool`) | hg38, 10 kb bins; no usable balancing weights |
| Coordinate conversion | UCSC `hg19ToHg38.over.chain.gz` | For converting histone regions to hg38 |
| Gene annotation | UCSC `refGene` tables for hg19 and hg38 | Gene lengths and promoter positions |

Original studies:

- Nativio R. et al. (2020). An integrated multi-omics approach identifies epigenetic alterations associated with Alzheimer's disease. *Nature Genetics* 52(10): 1024-1035.
- Nativio R. et al. (2024). The chromatin conformation landscape of Alzheimer's disease. bioRxiv, doi:10.1101/2024.04.09.588722.

Please follow the terms of use of each data source.
