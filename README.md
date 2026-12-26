# Transcriptional Responses to Dexamethasone and Albuterol in Airway Smooth Muscle Cells

## About the project

This project explores how airway smooth muscle cells respond to two commonly studied treatments: dexamethasone and albuterol.

Using publicly available RNA-seq data from the NCBI Gene Expression Omnibus (GEO), dataset **GSE52778**, I conducted a transcriptomic reanalysis to investigate the individual effects of each treatment, identify shared and distinct gene expression responses, and explore whether their combination produces an interaction beyond their individual effects.

The main goal is to better understand the molecular responses associated with these treatments and identify potential areas of transcriptional and functional convergence.

## What does this project include?

The analysis covers several stages of a bioinformatics workflow:

- Data retrieval and metadata reconstruction from GEO.
- Quality control and exploratory data analysis.
- Differential gene expression analysis using DESeq2.
- Comparison of dexamethasone and albuterol responses.
- Identification of shared, concordant and discordant genes.
- Functional enrichment analysis (GO, KEGG and GSEA).
- Protein–protein interaction network analysis.
- Transcription factor activity and regulatory motif analysis.
- Statistical assessment of treatment interactions.

## Dataset

- **GEO accession:** GSE52778
- **Organism:** *Homo sapiens*
- **Samples:** 16
- **Experimental design:** 4 donors across 4 conditions:
  - Untreated
  - Dexamethasone
  - Albuterol
  - Dexamethasone + Albuterol

## Tools and packages

The analysis is performed in R, using packages including:

`DESeq2`, `GEOquery`, `tidyverse`, `clusterProfiler`, `msigdbr`, `STRINGdb`, `igraph` and `decoupleR`.

## Why this project?

Beyond identifying differentially expressed genes, I wanted to go further and investigate whether two treatments with different mechanisms of action share transcriptional responses or influence each other's effects.

This project is also part of my ongoing development in bioinformatics and computational biology, with a particular interest in transcriptomics, gene regulation and systems-level approaches to understanding biological processes.

## Reproducibility

The R Markdown file contains the analysis workflow, including data retrieval, processing, statistical analysis and visualisation.

To reproduce the analysis, open the `.Rmd` file in RStudio, install the required packages and run the workflow.

---

**Author:** Luis Jose Charanga

**Field:** Bioinformatics | Computational Biology | Transcriptomics

**Data source:** [NCBI GEO – GSE52778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE52778)
