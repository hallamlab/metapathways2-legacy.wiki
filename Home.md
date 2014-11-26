# MetaPathways v2.5 Wiki 

![MetaPathways Logo](http://i.imgur.com/knn8bBb.png)

Welcome to the MetaPathways v2.5 wiki! Here we have a knowledge base detailing installation, usage, example use cases, known issues, and academic references to learn more details about the methods used.

**Note: If you find any inconsistencies with this document, have questions, or have found additional installation and usage bugs, please [raise an issue] on the GitHub repo.

## Table of Contents
###### [Overview](#overview)
###### [Setup, Installation, and Configuration](#setup-installation-configuration)
###### [Running MetaPathways with the GUI](#running-metapathways-with-a-gui)
###### [Running MetaPathways from the Command Line](#running-metapathways-from-the-command-line-1)
###### [Interacting with Results](#interacting-with-results)
###### [Downstream Analysis](#downstream-analysis)
###### [References](#references)

## Overview

MetaPathways v2.5 is a meta'omic analysis pipeline for the annotation and analysis for environmental sequence information. This release has a number of improvements over [our previous pipeline](https://github.com/hallamlab/metapathways), including:

* a **graphical user interface (GUI)** for easier setup and process monitoring
* **interactive data visualization and data query** via a custom Knowledge Engine data structure
* compute grid tasks **via a master-worker model** of worker grids in an ad hoc, asynchronous, distributed network (available on command line)
* **refinements and bug fixes** to the underlying Python code
* **automated calculation of reads per kilobase per million (RPKM)** for every predicted open reading frame (ORF)

Technical details of the master-worker algorithm and Knowledge Engine data structures can be found in its [associated publication](#references-1). If using MetaPathways for academic work, please cite either:

* [K. M. Konwar, N. W. Hanson, A. P. Pagé, S. J. Hallam, MetaPathways: a modular pipeline for constructing pathway/genome databases from environmental sequence information. BMC Bioinformatics 14, 202 (2013)](http://www.biomedcentral.com/1471-2105/14/202)
* [N. W. Hanson, K. M. Konwar, S.-J. Wu, S. J. Hallam, MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds. Computational Intelligence in Bioinformatics and Computational Biology, 2014 IEEE Conference on, 1–7 (2014)](http://dx.doi.org/10.1109/CIBCB.2014.6845516)

### Pipeline Overview

MetaPathways is composed of five general stages encompassing a number of analytical or data handling steps (Figure 1):

1. **QC and ORF Prediction**: Here MetaPathways performs basic quality control including removing duplicate sequences and sequence trimming. Open Reading Frame (ORF) prediction in then performed on the QC'ed sequences using Prodigal [2](#references-1) or GeneMark [3](#references-1). The final translated ORFs and now also trimmed according to a user-defined. 
    * MetaPathways steps: `PREPROCESS INPUT`, `ORF PREDICTION`,  and `FILTER AMINOS`
2. **Functional and Taxonomic Annotation**: Using (B)LAST [4,5](#references-1), MetaPathways can be used to conduct searches against functional and taxonomic databases specified by the user. 
    * MetaPathways steps: `FUNC SEARCH`, `PARSE FUNC SEARCH`, `SCAN rRNA`, and `ANNOTATE ORFS`
3. **Analyses**: After sequence annotation, MetaPathways performs further taxonomic analyses including LCA, ML-TreeMap, and tRNA Scan, and prepares found annotations for environmental Pathway/Genome database (ePGDB) creation via Pathway Tools.
    * MetaPathways Steps: `PATHOLOGIC INPUT`, `CREATE ANNOT REPORTS`, and `COMPUTE RPKM`.
4. **ePGDB Creation**: MetaPathways then predicts [MetaCyc pathways](http://www.metacyc.com) [6](#references-1) via the [Pathway Tools software](http://brg.ai.sri.com/ptools/) [7](#references-1) and the PathoLogic prediction algorithm [8](#references-1), resulting in the creation of an ePGDB, a integrative data structure of sequences, genes, pathways, and literature annotations for integrative interpretation.
    * MetaPathways Steps: `BUILD ePGDB`
5. **Pathway Export**: Here MetaCyc pathways or reactions are exported in a tabular format for downstream analysis. *As of the v2.5 release, MetaPathways will perform this step automatically.*
    * MetaPathways Steps: `BUILD ePGDB`

![MetaPathways Overview](http://i.imgur.com/HOacG2l.png)

**Figure 1.** *MetaPathways Overview.* The pipeline consists of five general steps: QC & ORF prediction, functional annotation, taxonomic analyses, environmental Pathway/Genome Database creation, and Pathway Export.

## References

1. [N. W. Hanson, K. M. Konwar, S.-J. Wu, S. J. Hallam, MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds. Computational Intelligence in Bioinformatics and Computational Biology, 2014 IEEE Conference on, 1–7 (2014)](http://dx.doi.org/10.1109/CIBCB.2014.6845516)
2. D. Hyatt et al., Prodigal: prokaryotic gene recognition and translation initiation site identification. BMC Bioinformatics 11, 119 (2010).
3. D. Hyatt, P. F. LoCascio, L. J. Hauser, E. C. Uberbacher, Gene and translation initiation site prediction in metagenomic sequences. Bioinformatics 28, 2223–2230 (2012).
4. S. F. Altschul, W. Gish, W. Miller, E. W. Myers, D. J. Lipman, Basic local alignment search tool. J Mol Biol 215, 403–410 (1990).
5. S. M. Kiełbasa, R. Wan, K. Sato, P. Horton, M. C. Frith, Adaptive seeds tame genomic sequence comparison. Genome Res 21, 487–493 (2011).
6. R. Caspi et al., The MetaCyc database of metabolic pathways and enzymes and the BioCyc collection of pathway/genome databases. Nucleic Acids Research 38, D473–D479 (2009).
7. P. D. Karp, S. Paley, P. Romero, The pathway tools software. Bioinformatics 18, S225–S232 (2002).
8. P. D. Karp, M. Latendresse, R. Caspi, The pathway tools pathway prediction algorithm. Stand Genomic Sci 5, 424–429 (2011).