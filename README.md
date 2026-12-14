# Hamza Ahmed

**Cancer genomics · Single-cell transcriptomics · Pharmacogenomics**  
Houston, Texas · [LinkedIn](https://www.linkedin.com/in/hamza-ahmed-bio/) · [Email](mailto:hamzasobhey1@gmail.com)

I work in molecular diagnostics in Houston. At the bench, I investigate specimen quality and troubleshoot multiplex qRT-PCR assays. My computational work asks how much gene expression tells us about drug response, tumor biology, and survival.

I’m interested in research assistant positions and collaborations in computational biology, precision oncology, and drug discovery.

## Selected research

| Study | Main finding | Evidence |
| --- | --- | --- |
| [Erlotinib response prediction](https://github.com/HamzaAhmed-bio/erlotinib-drug-response-prediction) | On 141 held-out cancer cell lines, a random forest using gene expression reduced RMSE by **16%** versus tissue-only ridge regression (0.0419 vs. 0.0499, R² = 0.404 for the random forest). | [Model comparison](https://github.com/HamzaAhmed-bio/erlotinib-drug-response-prediction/blob/main/results/figures/03_test_error.png) · [Notebook](https://github.com/HamzaAhmed-bio/erlotinib-drug-response-prediction/blob/main/Erlotinib_Response_Study.ipynb) |
| [Single-cell lung cancer analysis](https://github.com/HamzaAhmed-bio/single-cell-lung-cancer) | Across 10 donors, T cells averaged **52.1%** of captured immune cells in tumors versus **31.3%** in matched non-tumor lung (FDR = 0.016). | [Paired comparisons](https://github.com/HamzaAhmed-bio/single-cell-lung-cancer/blob/main/figures/03_paired_immune.png) · [Validation](https://github.com/HamzaAhmed-bio/single-cell-lung-cancer/blob/main/validation_notes.md) |
| [Lung adenocarcinoma and survival](https://github.com/HamzaAhmed-bio/tcga-luad-expression-survival) | All **10 genes** showed the same direction of expression change in an independent cohort. None met the survival significance threshold after multiple-testing correction. | [Study summary](https://github.com/HamzaAhmed-bio/tcga-luad-expression-survival/blob/main/Research_Summary.md) · [Survival estimates](https://github.com/HamzaAhmed-bio/tcga-luad-expression-survival/blob/main/results/figures/05_survival_forest.png) |

These exploratory studies use public data and AI-assisted code, analysis, and documentation. Each repository includes methods, results, and limitations. The studies have no clinical validation.

## Open-source contributions

[**Scanpy #4404**](https://github.com/scverse/scanpy/pull/4404) · Merged November 2026  
Fixed a numerical error in Pearson residual normalization for zero-count genes and cells. All 99 new regression cases failed before the fix and passed afterward.

[**AnnData #2689**](https://github.com/scverse/anndata/pull/2689) · Closed without merge  
Proposed a fix for NumPy scalar results and in-place operations on array views, with 28 regression tests.

## A closer look at the lung cancer study

<a href="https://github.com/HamzaAhmed-bio/single-cell-lung-cancer/blob/main/Research_Summary.md"><img src="https://raw.githubusercontent.com/HamzaAhmed-bio/single-cell-lung-cancer/main/figures/08_umap_labels.png" width="620" alt="Seurat UMAP of 30,000 lung cells colored by the original study’s eight broad cell labels"></a>

The map shows a balanced subset of 30,000 cells from GSE131907, colored by the original authors’ annotations. The composition analysis used all 80,576 retained cells. I compared tumor and non-tumor tissue within each donor. In the [myeloid analysis](https://github.com/HamzaAhmed-bio/single-cell-lung-cancer/blob/main/results/leave_one_donor_out.csv), gene effect estimates stayed consistent when I omitted one donor at a time (Spearman ρ = 0.984–0.994).

## Technical skills

- **Python** · pandas, NumPy, scikit-learn, PyDESeq2, Biopython
- **R** · Seurat, edgeR, Bioconductor, tidyverse, ggplot2
- **Computing** · SQL, Git, Unix shell, Jupyter
- **Additional work** · [FASTQ quality control](https://github.com/HamzaAhmed-bio/fastq-qc-toolkit) · [RNA-seq differential expression](https://github.com/HamzaAhmed-bio/rnaseq-differential-expression)
- **Laboratory** · DNA and RNA extraction, multiplex qRT-PCR, automated analyzers, clinical and pharmaceutical quality control

## Education

**UTHealth Houston, McWilliams School of Biomedical Informatics**  
M.S. in Biomedical Informatics, Research Track · Admitted for Summer 2027 (May start) · Expected graduation in 2028

**Ain Shams University, Cairo**  
B.Sc. in Biotechnology · 2025
