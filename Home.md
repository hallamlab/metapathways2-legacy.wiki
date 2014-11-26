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

1. QC and ORF Prediction: Here MetaPathways performs basic quality control including removing duplicate sequences and sequence trimming. Open Reading Frame (ORF) prediction in then performed on the QC'ed sequences using [Prodigal](#references-2) or [GeneMark](#references-3). The final translated ORFs and now also trimmed according to a user-defined. 
    * MetaPathways steps: `PREPROCESS INPUT`, `ORF PREDICTION`,  and `FILTER AMINOS`

## References

1. [N. W. Hanson, K. M. Konwar, S.-J. Wu, S. J. Hallam, MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds. Computational Intelligence in Bioinformatics and Computational Biology, 2014 IEEE Conference on, 1–7 (2014)](http://dx.doi.org/10.1109/CIBCB.2014.6845516)
2. D. Hyatt et al., Prodigal: prokaryotic gene recognition and translation initiation site identification. BMC Bioinformatics 11, 119 (2010).
3. D. Hyatt, P. F. LoCascio, L. J. Hauser, E. C. Uberbacher, Gene and translation initiation site prediction in metagenomic sequences. Bioinformatics 28, 2223–2230 (2012).

**MetaPathways v1.0** is available on the [HallamLab GitHub](https://github.com/hallamlab/MetaPathways) with the associated wiki found [here](https://github.com/hallamlab/MetaPathways/wiki).
Details regarding MetaPathways v1.0 [can be found in it's publication](#references-1):

<img src="https://www.dropbox.com/s/0o563lg54hkz7p3/mp-page-001.jpg?dl=1" />

MetaPathways is composed of 5 general stages which together include all the pipeline steps:

###### [QC and ORF Prediction](#qc-and-orf-prediction-1)
###### [Functional and Taxonomic Annotation](#functional-and-taxonomic-annotation-1)
###### [Analysis](#analysis-1)
###### [ePGDB Creation](#epgdb-creation-1)
###### [Export Pathways](#export-pathways-1)

##### *QC and ORF Prediction* 
MetaPathways performs basic quality control, removing duplicate sequences and performing basic sequence filtering and filtering. Open Reading Frame (ORF) prediction can then be performed using Prodigal [REF] or GeneMark [REF], and the final translated amino acid sequences are then filters sequences based on length. The following MetaPathways steps are included in this stage: PREPROCESS INPUT, ORF PREDICTION, ORF TO AMINO and FILTER AMINOS.

##### *Functional and Taxonomic Annotation* 
Using (B)LAST, MetaPathways can be used to conduct searches against [Functional and Taxonomic databases](#reference-databases). The following MetaPathways stages are included in this step: COMPUTE REFSCORES, FUNC SEARCH, PARSE FUNC SEARCH, SCAN rRNA, SCAN tRNA and ANNOTATE ORFS.

##### *Analysis* 
After sequence annotation, MetaPathways performs further taxonomic and pathway prediction analyses. The following MetaPathways stages are involved in this step: PATHOLOGIC INPUT, CREATE GENBANK FILE, CREATE ANNOT REPORTS, MLTREEMAP CALCULATION, BUILD ePGDB and COMPUTE RPKM.

*LCA*

Lowest Common Ancestor (LCA) algorithm selects the lowest common ancestor of a set of taxa on the NCBI Taxonomy Tree. This is primarily used to provide ORFs with RefSeq annotations a measure of taxonomic origin. Usually the top-5 or top-10 best hits are used in this calculation.

*ML-TreeMap* 

[Maximum Likelihood TreeMaps](#references-1) ([http://mltreemap.org/](http://mltreemap.org/)) are a way to identify the most likely phylogenies of sequences using phylogenetic trees. Sequences are searched for conserved clusters of orthologous genes (COGs), which are then combined into an existing multiple sequence alignment and placed on the tree using Maximum Likelihood. 

*tRNA Scan*

Highly accurate software for the detection of eukaryotic and prokaryotic tRNA genes in the QC'ed nucleotide sequences.
[http://selab.janelia.org/tRNAscan-SE/](http://selab.janelia.org/tRNAscan-SE/)

*RPKM (Reads per Kilobase Mapped)*

Assembly of reads allows for the detection of larger ORFs; however, the process also confuses the quantitative nature of the resulting ORF annotations. Reads per Kilo-base Mapped (RPKM) [REF] is a proportional measure of the number of mapped reads to each ORF region, controlling for the length of the ORF itself. Single-end or Paired-end reads are mapped using the bwa software [REF] if they are provided with the assembled contig file.

![RPKM1](http://i.imgur.com/WeNAGuD.png)

![RPKM2](http://i.imgur.com/YUJ3PJl.png)

*ePGDB Creation* 

The penultimate step of MetaPathways is the prediction of MetaCyc pathways [REF] via the Pathway Tools software [REF]. Annotated ORFs (CDS sequences) prepared the Pathway Tools format and fed into the PathoLogic pathway prediction algorithm [REF], resulting in the creation of an environmental Pathway/Genome Database (ePGDB), a integrative data structure of sequences, genes, pathways, and literature annotations for convenient interpretation. 

*Export Pathways* 

Here MetaCyc pathways or reactions are exported in a tabular format for down-stream analysis. 

## Setup, Installation, and Configuration
###### [Installing Files](#installing-files-1)
###### [Configuration](#configuration-1)
###### [Upgrading](#upgrading)
###### [Reference Databases](#reference-databases-1)

#### Installing Files

In order for MetaPathways to operate, the following dependencies must be installed and correctly configured.

* [Python 2.7](https://www.python.org/download/releases/2.7/) 
* [Pathway Tools](http://biocyc.org/download.shtml) 

MetaPathways v2.0 is distributed in two parts which can be obtained from the links below:

1. **Python Code** - the latest Python source code can be found on the [HallamLab GitHub](https://github.com/kishori82/metapathways2/).
2. **Graphical User Interface (GUI)** - used to configure and drive pipeline runs and visualize results.

The Python code folder contains all the libraries and reference resources for the pipeline to function and can be installed in any directory. In our examples we will default to the user's home directory (~) on Linux and Mac OS X systems. 

#####  *For Mac OS X*
1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/mac/mac.zip) and the MetaPathways2.dmg file which is found [here]().
2. Mount the MetaPathways2.dmg file and drag and drop the MetaPathways2 application to your Applications directory to install it. 
3. Move the contents of the extracted archive, which contains the Python codebase, to a location of your choice (eg. ~/MetaPathways2)
4. Launch the MetaPathways2 application through Finder to begin. 

##### *For Linux-based systems*
1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/linux/linux_v1.1.tar).
2. Decompress to a location of choice.
3. Run `./MetaPathways2.sh` in a shell to begin. The libraries required for MetaPathways2 will not load if you attempt to launch via the executable 'MetaPathways2' directly. A Borne-again shell (bash) shell is required to install and configure the MetaPathways application.

##### *For Windows-based systems* 
**NOTE :** The Windows version of MetaPathways currently does not support running the pipeline with the GUI. However, results can still be visualized using the GUI, therefore in Windows, the pipeline must be run through the command line, and results can be subsequently viewed with the GUI. Aforementioned methods are discussed in [Running MetaPathways By Hand](##running-metapathways-by-hand).

1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/win/win_v2.rar)
2. Unzip to a folder of your choosing and execute `MetaPathways2.exe` to begin using.

**Note :** Reference protein or RNA databases **are not** included in the MetaPathways downloads due to their ever-growing size, however advice and details for obtaining databases for MetaPathways can be found [here](#obtaining-different-protein-sequence-databases-1).

**Note :** MetaPathways also requires a variety of executables in order to run. MetaPathways comes with the executables as part of the Python code download. A list of the executables used in MetaPathways can be found below in Configurations.

**Note :** Aside from these executables MetaPathways also requires that the database directories are [formatted in a specific manner](#reference-databases-1).

#### Configuration

MetaPathways requires a machine-specific configuration file to inform itself of where the executables to use are, and must be set before MetaPathways is run. Generally the path to the configuration file will be `/[MetaPathwaysPath]/MetaPathways_Python/config/` and will be named `template_config.txt`. This file must be updated with the correct executable paths for MetaPathways to run. This configuration file can be created by the GUI on-the-fly, but should be double-checked if errors related to missing files or directories are thrown.

MetaPathways comes packed with the following executables:
* [BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi): blastp blastn makeblastdb 
* [LAST](http://last.cbrc.jp/): lastal lastdb
* [Prodigal](http://prodigal.ornl.gov/): prodigal
* [GeneMark](http://exon.gatech.edu/GeneMark/): genemark
* [tRNA Scan](http://lowelab.ucsc.edu/tRNAscan-SE/): trnascan-1.x

#### Upgrading
If you have previously run MetaPathways2 on your system, you must purge your settings to start fresh the first time the program is executed for an updated installation. You can do so by running MetaPathways from the command line with the additional parameter of "purge". On Linux, this command is `./MetaPathways2 purge`, and on Mac OS X, you will have to navigate to `/Applications/MetaPathways2/MetaPathways2.app/Contents/MacOS/` and then similarly, execute `./MetaPathways2 purge`. On Windows, you will have to do so through the command prompt. Simply navigate to the folder with MetaPathways2.exe, and execute `MetaPathways2.exe purge`. You do not have to repeat this step after the initial upgrade.

#### Reference Databases

MetaPathways is designed around the use of the COG, KEGG, MetaCyc and RefSeq protein databases for ORF annotations. Although other databases can be used, 16S rRNA searches are provided for the GreenGenes and Silva databases. These database are not distributed with the software due to their ever-growing size; however, a tutorial detailing how to obtained them can be found in [Obtaining Different Protein Sequence Databases](#obtaining-different-protein-sequence-databases-1).

The folder for reference databases has the following structure:
![Imgur](http://i.imgur.com/o31yQ4R.png)

To use a protein database for ORF Annotation, raw protein `.fasta` sequence file with annotation headers must be placed within the `functional`. MetaPathways2 will automatically format the database and place the formatted database files into the `functional/formatted` folder. Hypothetically, any collection of `.fasta` sequences could be considered a sequence database and so additional sequences can be placed here.

Similarity rRNA nucleotide databases must be placed within the `taxonomic` folder. If it is unformatted, MetaPathways2 will automatically format the database and place the formatted database files into the `taxonomic/formatted` folder.

*Note :* This `blastDB` directory may be placed anywhere, as long as the path is specified in [Setup](i#setup-1).

## Running MetaPathways with a GUI

The MetaPathways GUI is a Python and C++ based application written using the [QT framework](http://qt.digia.com/). It consists of five tabs from which to navigate MetaPathways:

###### [Setup](#setup-1)
###### [Parameters](#parameters-1)
###### [Stages](#stages-1)
###### [Run](#run-1)
###### [Results](#results-1)

#### Setup

In this menu you can specify the required paths of resources for MetaPathways to run.

<img src="https://www.dropbox.com/s/soas73ws19k96ka/Setup.jpg?dl=1" />

1. MetaPathways needs to know where the Python executable is installed on the computer. For Linux and Mac OS X machines this is generally something like `/usr/bin/python` - this can be confirmed by typing 'which python' into the terminal window
2. The path to the pgdb folder is required by MetaPathways. This path is found inside the Pathway Tools directory and is generally `~/ptools/ptools-local/pgdbs/user`
3. This field requires the root directory of the MetaPathways Python installation. This is generally `~/MetaPathways_Python`
4. This path corresponds to the databases required by MetaPathways for (B)LAST and LAST. The root directory of the database directory is required while the directories themselves should be formatted according to [this structure](#reference-databases-1). The path should generally take the form of `~/blastDB`
5. This path is to the Pathway Tools executable which is generally `~/pathway-tools/pathway-tools`

#### Parameters

Many of the MetaPathways pipeline steps have a number of parameters, thresholds, and databases that need to be set. Intelligent defaults are provided based on our experience and literature, but one should consider these settings in the context of their own research.

<img src="https://www.dropbox.com/s/zs4idtgw4d7o7li/Parameters.jpg?dl=1" />

1. Based on the **Minimum Length** value, MetaPathways will filter nucleotide sequences in the input file [Stages](#stages-1) less than the specified length.
2. If **Delete Replicates** is selected to be "yes", then MetaPathways will delete duplicate sequences on a per-sample basis.
3. **ORF Prediction** in MetaPathways can be done for both eukaryotic and prokaryotic organisms with GeneMark and Prodigal executables. Prodigal is recommend for prokaryotic sequences, while GeneMark is specialized for eukaryotes.
4. **Minimum Length** filters predicted ORFs based on a specified length threshold.
5. **Databases** Lists the current functional and taxonomic databases detected in the functional database folder.  This step may be computationally intensive so it is suggested that if grid resources are available, they can used as discussed in [Stages](#stages-1) Section 7.
6. **Algorithm** specifies the homology search algorithm to use for ORF annotation (e.g., BLAST or LAST). Sections 7, 8, 9, 10, and 11 below refer to parameters to be passed to the search executable.
7. **Maximum Hits** specifies the number of results to return from a (B)LAST search
8. The **Bit-Score Ratio** (BSR) [REF] is a normalized bit-score, the bit-score divided by a perfect score, measuring the quality of the homology hit. Annotations with a BSR below this value will be dropped.
9. **Minimum Length** filters homology search hits by length. All annotations matching the query sequence below the specified length will be dropped
10. **Minimum Score** sets the minimum bit-score required for a reference sequence to be considered as a hit.
11. The **Maximum EValue** allows the user to set the e-value to use as a parameter for BLAST (note that e-value is currently not a relevant parameter for LAST).
12. **Databases** specifies the rRNA sequence databases detected in the `taxonomic` database folder
13. **Minimum Identity** is the minimum sequence identity of rRNA hits.
14. **Minimum BitScore** is the minimum bit-score for rRNA hits.
15. **Maximum EValue** is the maximum e-value for rRNA hits.
16. If this flag is selected while building the ePGDB in Pathway Tools, MetaPathways will apply Taxonomic Pruning to prune out the pathways in MetaCyc that are from organisms which are unrelated from the target organism. For metagenomic samples this feature is generally left off.

#### Stages

This tab specifies which stages of MetaPathways to run. Each step has three settings:

* `Run` - runs the step if no existing output is detected
* `Skip` - skips the step
* `Redo` - runs the step overwriting existing output if present

Note: MetaPathways can pick up where it left off, but users should we wary of incomplete outputs if MetaPathways is stopped in the middle of a run.

<img src="https://www.dropbox.com/s/2k6gu6tmpjnnzcy/Stages.jpg?dl=1" />

1. This path corresponds to the directory which holds the input `.fasta` files (nucleotides) for sequences to run.
2. Specifies the output directory for MetaPathways to generate output. Subdirectories will be created for each sample run. 
3. Specifies the input file extension to be used in MetaPathways, acceptable types are explained in Section 4.
4. Using this button specifies the input filetype. MetaPathways accepts three general file extensions in a case insensitive format: fasta, gbk-annotated and gbk-unannotated. 
 * fasta: fasta, fna, faa and fsa file extensions are all available under the fasta file extension
5. If **Run All** sets all stages to the "Run" mode
6. If **Skip All** sets all stages to the "Skip" mode
7. If **Redo** sets all stages to the "Redo" mode
8. Due to the complexity of the (B)LAST algorithm, (B)LAST can become an enormous computational bottleneck. To remedy this, MetaPathways offers the ability to configure grid computing resources to speed up (B)LAST homology searches. A tutorial on how MetaPathways offers this feature can be found [here](#setting-up-multiple-grids-1).

***PREPROCESS INPUT***
Process step filters the input nucleotide sequences based on the minimum length, presence of ambiguous nucleotide positions, and duplicates if the option was specified in the Parameters tab.

The resulting filtered sequences are made available into the folder `preprocessed`

***ORF PREDICTION***
The filtered nucleotide sequences are used as input to a gene prediction algorithm, currently prodigal, to detect potential gene coding regions.

The output of the prodigal run is a set of untranslated open reading frame sequences. The resulting files are available in the `orf_prediction` folder.

The resulting file is in the `orf_prediction` folder with the extension `.fna` 

***ORF TO AMINO***
The resulting GFF files produced by the gene prediction algorithm in the ORF Prediction step are used to translate into the amino acid sequences.

The resulting file is in the `orf_prediction` folder with the extension `.faa`

***FILTER AMINOS***
The amino acid ORF sequences are then filtered by the specified length parameter.

The resulting sequences are put in the folder `orf_prediction` in a file names `[samplename].qced.faa`

***COMPUTE REFSCORES***
The amino acid sequences in the `orf_prediction` are homology-searched against themselves to obtain a perfect bit-score. This is used in the calculation of the bit-score ratio (BSR) later.

The resulting files are in the blast_results folder in a file named with `.refscore.[algorithm]` (where algorithm is LAST/BLAST) depending on the software used. 

***FUNC SEARCH***
The filtered sequences `[samplename].qced.faa`, in the folder `orf_prediction`, are used to BLAST/LAST against the functional reference database sequences, such as, MetaCyc, RefSeq, COG, KEGG, SEED, etc.

This step of the computation can be done using multiple girds using a compatible batch processing system if configured.

The results are put in a tabular form in the folder blast_results, with individual files for each of the databases. The files are named as `[samplename].[dbname].[algorithm]out`, e.g., `mysample.refseq_2013.BLASTout`.

***PARSE FUNC SEARCH***
Raw Tabular BLAST/LAST results from the `blast_results` folder are parsed and filtered for criteria (e.g., BSR, e-value). The parsed results are put in the blast_results folder, and are named with the following convention: `[samplename].[dbname].[algorithm]out.parsed.txt`, e.g., `mysample.refseq_2013.BLASTout.parsed.txt`.

***SCAN rRNA***
The pre-processed nucleotide sequences in the `preprocessed` folder are (b)lasted against the selected rRNA databases such as Silva and GreenGenes. The hits passing the specified quality thresholds (e.g., e-value, length, identify, bit-score, etc) are put in the `results/rRNA folder`.

***SCAN tRNA***
The filtered nucleotide sequences from the `preprocessed` folder are scanned with tRNA-Scan to find the tRNAs. Results are placed in the `results/tRNA` folder.

***ANNOTATE ORFS***
Annotations found by (B)LAST in the `FUNC SEARCH` step are captures and placed into a `.gbk` file. The annotations in the `.parsed.txt` files are scanned, and for each ORF, all annotations are stored in a`.gff` file in the `orf_prediction` folder. This `.gff` file is used to create downstream reports and inputs in subsequent steps.

***PATHOLOGIC INPUT***
The functional annotations of the ORFs stored in the `.gff` file are reformatted into the pathologic format and placed in the `ptools` directory.

***CREATE GENBANK FILE***
The functional annotations of the ORFs stored in the `.gff` file are reformatted into the GenBank (`.gbk`) format and placed in the `genbank` directory.

***CREATE ANNOT REPORTS***
This is large step that summarizes the ORF annotations on the KEGG, COG, and MetaCyc functional hierarchies, as well as the NCBI Taxonomy Tree via the LCA algorithm. This step can take some time to run, but uses some out-of-core computing techniques to keep memory requirements to a minimum and scale to large samples.

The result files are placed in the folder `results/annotation_table`.

***MLTREEMAP CALCULATION***
MLTreeMap step searches for a set of 40 universally present COGs as marker genes and taxonomically identifies some sequences as coming from some taxons in the Tree of Life.

***BUILD ePGDB***
The pathway prediction algorithm Pathologic in the Pathway Tools software is run with the folder `ptools` as the input. The result of this step is an ePGDB (environmental pathway genome database).
The resulting environmental Pathway Genome Database (ePGDB) is in the `~/ptools-local/pgdbs/user` folder. They can be viewed using the Pathway Tools software.

***COMPUTE RPKM***
Based on the availability of the sam files containg the original sequences sequence reads, MetaPathways will use bwa [REF] to recruit the short reads into the detected ORFs found in the input contigs using reads per kilobase per million mapped (RPKM) statistic.

The bwa results (sam files) are dropped in the `results/rpkm` folder are used by the tool for reporting RPKM values values. 

Note: the name of the sam file must match the name of the input file exactly for MetaPathways to properly detect the appropriate files. 

#### Run

This tab is used to monitor a MetaPathways run in progress.

<img src="https://www.dropbox.com/s/bagtdukvd2vl0x8/Run.jpg?dl=1" />

1. MetaPathways will visualize the total percentage of the run's completion as a progress bar.
2. Run and Cancel buttons execute and cancel the current MetaPathways process given the specified settings in the Parameters and Stages tabs.
3. Drop-down menu of currently running samples. Switching samples will update the entire menu with the selected sample's progress.
4. **Overwrite** will function equivalently to specifying **Redo** for all the Stages specified in [Stages](#stages-1).
5. **Verbose Run Log** provides a more verbose output describing each executed python command in detail. This can be a great way to debug any encountered problems. 
6. **Shows Errors** will display all errors encountered by MetaPathways sequentially in a popup window
7. **Log file** is the real-time log file.
8. MetaPathways stages are displayed here alongside their current statuses. Each stage has the following statuses:
    * checkmark - stage completed successfully
    * ellipses - stage is currently running
    * exclamation mark - results are likely incomplete
    * question mark - unknown status
    * red X - process returned an error
    * A grey background represents a stage that is scheduled to execute in the current MetaPathways run. 
9. The command log displays the standard out of the executables

#### Results

This tab allows you to export, query and interact with the pipeline results.

<img src="https://www.dropbox.com/s/c86he5l48flol84/RESULTS.jpg?dl=1" />

1. MetaPathways uses a custom 'Knowledge Engine' data structure to drive multi-sample comparisons on the KEGG, COG, MetaCyc and Seed hierarchies. Enabling **Comparative Mode** will allow the user to view these comparisons in real-time. The comparative mode has a number of features, a tutorial on its use can be found [here](#comparative-mode-1).
2. Button to select the samples for **Comparative Mode**.
3. Drop-down allows the selection of an individual sample
4. Re-indexes the underlying data structure if it becomes to large, should be done automatically
5. Loads result files from the output folder specified in the Stages tab.
6. Output area to display tables and results.

A number of data products can be exported from MetaPathways, a tutorial on exporting output from the Results tab can be found [here](#data-export).

## Running MetaPathways from the Command Line

###### [MetaPathways Command Line Tutorial](#metapathways-command-line-tutorial-1)
###### [MetaPathways Scripts and Modules](#metapathways-scripts-and-modules-1)
```
$ MetaPathways.py -i input_folder/ -o output_folder/ -c template_config.txt -p tempate_param.txt [-v] [-r overlay] [-s samplename]
```

#### MetaPathways Command Line Tutorial

In this section we instruct the user on how to run the pipeline stages by manually calling MetaPathways code through the command line. 

###### Windows (CMD)
> Calling and running MetaPathways with CMD

###### Mac OS X and Linux (Bash) 
> Calling and running MetaPathways with Bash

#### MetaPathways Scripts and Modules

MetaPathways is built 

> Explanation of what the code does

<img src="https://www.dropbox.com/s/fnmmmbqy63jusrf/code.jpg?dl=1" />

> Possibly a snippet showing the results of the code?

## Examples Tutorials and Walkthroughs

Here we will be putting some MetaPathways v2.0 cases and tutorials. These will focus on:

###### [Obtaining Different Protein Sequence Databases](#obtaining-protein-sequence-databases)
###### [Running the MetaPathways GUI](#running-the-metapathways-gui-1)
###### [Interacting with Results](#interacting-with-results-1)
###### [Data Export](#data-export-1)
###### [Downstream Analysis](#downstream-analysis)
###### [Setting Up Multiple Grids](#setting-up-multiple-grids-1)

##### Obtaining Protein Sequence Databases
BLAST and LAST sequence homology searches require curated taxonomic or functional reference databases to conduct ORF Annotation or rRNA Annotation. In this tutorial we will help the user get started on obtaining the reference databases used in MetaPathways.

* RefSeq is a curated non-redundant set of genes from cultivated species maintained by the NCBI. RefSeq is available for free from [ftp://ftp.ncbi.nlm.nih.gov/refseq/](ftp://ftp.ncbi.nlm.nih.gov/refseq). Further information can be found at [http://www.ncbi.nlm.nih.gov/refseq/](http://www.ncbi.nlm.nih.gov/refseq/).

* The COG database is used for homology searches amongst orthologs and is available free from [ftp://ftp.ncbi.nih.gov/pub/wolf/COGs/COG0303](ftp://ftp.ncbi.nih.gov/pub/wolf/COGs/COG0303). Further information can be found at [http://www.ncbi.nlm.nih.gov/COG/](http://www.ncbi.nlm.nih.gov/COG/).
 
* MetaCyc is a collection of metabolic pathways, genes and proteins and is part of the BioCyc collection. MetaCyc can be obtained for free from [http://metacyc.org/](http://metacyc.org/).

* KEGG (Kyoto Encyclopedia of Genes and Genomes) since 2011 requires a licence to obtain, but is considered one of the primary sequence databases. It can be obtained from [http://www.genome.jp/kegg/pathway.html](http://www.genome.jp/kegg/pathway.html).

* The SEED database, popularized in the MG-RAST online sequencing service, is available from [ftp://ftp.theseed.org/](ftp://ftp.theseed.org/). With information regarding the database found on their website [http://www.theseed.org/wiki/Main_Page](http://www.theseed.org/wiki/Main_Page).

* GreenGenes is an RNA database for ARB and can be downloaded for free from [http://greengenes.lbl.gov/Download/](http://greengenes.lbl.gov/Download/). Further information can be found at [http://greengenes.lbl.gov/cgi-bin/nph-index.cgi](http://greengenes.lbl.gov/cgi-bin/nph-index.cgi).

* Silva is another rRNA database for ARB which can be downloaded for free. The LSU (large sub unit) rRNA database and the SSU (small sub unit) database both be found from [http://www.arb-silva.de/download/arb-files/](http://www.arb-silva.de/download/arb-files/). Further information regarding the Silva database is found on [http://www.arb-silva.de/](http://www.arb-silva.de/).

##### Running the MetaPathways GUI

In this example we will walk a Mac OS X user from the setup of MetaPathways to a single full pass of the pipeline. The input files for the walkthrough are delivered as part of the MetaPathways download as the regtest directory. 

1. Setting up MetaPathways

Given a completely fresh install of MetaPathways, MetaPathways will prompt user to provide any resources MetaPathways lacks for a complete run.
![MP_SETUP](http://i.imgur.com/szfDVvL.png)

After Setup, MetaPathways also requires the configuration file to be filled out. Fill out the configuration file as specified in [Configurations](#configuration-1).
2. MetaPathways Parameter Selection

In order to setup MetaPathways for a run of tasks, a series of task specific inputs must be provided beforehand. For our example, we chose to do a full run of the pipeline using the COG database for annotation alongside the prodigal executable for ORF prediction.
![SetupParameters](http://i.imgur.com/R1ZcZcH.png)
3. MetaPathways Input and Output Selection

When selecting input for a MetaPathways run, the input folder must be selected, however the output folder can be generated given a path. The input usage is dependent of the file extensions. The file extensions are as follows: for fasta files, all files ending with .fasta .fna .faa and.fa will be available for selection. annotated gbk and unannotated gbk files may also be used.
4. MetaPathways Stage Selection 

When selecting the stages, there are three options available: Run, Skip and Redo. When Run is selected, MetaPathways will compute the stage only if the stage had not previously been computed. If Skip is selected MetaPathways will not compute the selected stage. If Redo is selected MetaPathways will compute the stage selected even if it had previously been computed by the task (deleting any previous versions of the generated files).
![InputParameters](http://i.imgur.com/X866v5Q.png)
5. Running MetaPathways 

![RunSpecifications](http://i.imgur.com/3kCQDAh.png)

##### Interacting with Results

The MetaPathways GUI is designed to help users query their output. This can be done in two modes (Individual and Comparative). 

In either mode the following tabs are available and exportable:

RUN STATS  - This window will display (for one or more samples) basic information about your input file(s) such as contains and ORF counts before and after sequence filtering, total (B)LAST hits for each database, and total functional and taxonomic annotations meeting user specified thresholds. 

Functional Databases (E.G.; COG, KEGG, METACYC, SEED, CAZY) - Results for each of these databases (if available to MetaPathways) will be displayed in its own tab. All of these databases have a hierarchal structure, thus results can be viewed at multiple levels. To start, each tab will display the results at the lowest level (most general). The level can be increased using the button located in the lower right hand corner. In Individual mode there is single column, while in Comparative mode each sample is in its own column. By default the results are displayed in ORF counts, however this can be switched to RPKM using the button located on the lower left hand corner. The user can also select 'Hide Zero Rows' or 'Show Hierarchy' depending on preference. Subsets of the data can be explored by double clicking on any functional category or set of ORF/RPKM counts. This will generate a pop-up window containing only the selected results.   

###### Individual Samples

Several additional tabs appear only in Individual mode: 

CONT LEN HIST - This tab displays a contig length histogram

ORF LEN HIST - This tab displays an ORF length histogram

FUNCTIONAL TAXONOMY - This tab displays the annotated taxonomy of each ORF as well as the LCA* taxonomy of each contig.

Taxonomic Databases - for each taxonomic database available to MetaPathways a tab containing the ORFs and corresponding taxonomic annotations is displayed. For each annotation the start, end, sequence similarity, evalue and bit scores for each hit are also given.

tRNA-Scan - This tab details the contig, tRNA type, anticodon, start position, end position and strand (+ -) on which a tRNA was found.   

###### Comparative Mode

By checking the box 'Comparative Mode' and then 'Select Samples' a pop-up window where the user can select any number of samples will appear.  This mode allows the user to create tables comparing multiple samples across any relevant databases. Only the RUN STATS and the functional database tabs are available in this mode.

##### Data Export

In MetaPathways it is possible to export the tables from Results window in column/table format. Results from any Results tab can be exported using the Export button located in the lower right hand corner. Export options include txt (csv, tsv), or MEGAN [REF] compatiable files (containing ORF counts or RPKM) as well as the contigs, orfs or amino acid sequences annotated by a given database where applicable. Histograms are exported as png files. 

##### Downstream Analysis

There are a lot of downstream analysis that can be run, several examples using R can be found here (http://rpubs.com/nielshanson/stamps2014_downstream).

##### Setting Up Multiple Grids

Due to the computational demands of sequence homology searches, MetaPathways allows the option to configure grids of computational resources to assist in BLAST and LAST jobs. To compute with grid resources check the "Compute BLAST with grids" box found in [Stages Section 7](#stages-1) and then configure the grid resources available to you. Full explanation and disclosure the grid resource management mechanisms can be found in the [MetaPathways v2.0 paper](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6845516).

<img src="https://www.dropbox.com/s/7txw4hfxavpxn24/Grids.jpg?dl=1" />

1. This option allows the creation and deletion of configured grids using the + and - buttons with selection of a grid resource using the bar.
2. If **Enable Grid Service** is checked, then the configured grid resource will always be used for all (B)LAST jobs, regardless of which MetaPathway job the (B)LAST computation is from.
3. This setting specifies the number of jobs allowed by the head node of the grid resource.
4. The **Username** is the account name for access to the grid resource.
5. The **Server Address** corresponds to the public ip address of the head node of the grid resource.
6. **SSH key file** should be a path to the file which contains the SSH key for the head node of the grid resource. This is to allow SSH to the head-node without the burden of security checks each login. The path should take the form /path/to/ssh/key.
7. The **Option String** is the string of configuration keys for the head node prior to launching a BLAST/LAST job. An example of an Option String would be ??????????????????????
8. The **Operation System** (OS) of the specified grid resources' computers. The currently supported options are Linux and Mac OS X
9. The **System Bit Type** is wether the grid computers are running 32 bit or 64 bit OSs.

## Known Issues and Support
* If there are spaces in paths, the GUI and Python code may break. For now please ensure there are no spaces in your paths.
* The Windows version is currently unable to drive the Python codebase therefore must be ran through the command line.
* It is not recommended that the users attempt to use MLTreeMap with this version of MetaPathways released. A better revision is currently in development, and pipeline stages that involve it in this version may be broken.
* Please file bug reports under the [issues](https://github.com/nielshanson/mp_tutorial/issues) section of the GitHub page.

## References

* [Hanson, N. W., Konwar, K. M., Hawley, A. K., Altman, T., Karp, P. D., & Hallam, S. J. (2014). Metabolic pathways for the whole community. BMC Genomics, 15(1), 619.](http://www.biomedcentral.com/1471-2164/15/619/abstract)

* [Hanson _et al._, _MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds_, Proceedings of the 2014 IEEE Conference on Computational Intelligence in Bioinformatics and Computational Biology (CIBCB 2014), Honolulu, HI, USA, May 21-24, 2014.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6845516)

* [Konwar et al.: MetaPathways: a modular pipeline for constructing pathway/genome databases from environmental sequence information. BMC Bioinformatics 2013 14:202.](http://www.biomedcentral.com/content/pdf/1471-2105-14-202.pdf)

* [Pruitt, K. D., Tatusova, T., & Maglott, D. R. (2005). NCBI Reference Sequence (RefSeq): a curated non-redundant sequence database of genomes, transcripts and proteins. Nucleic Acids Research, 33(Database issue), D501–4.](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1716718/) 

* [Karp, P. D., Paley, S., & Romero, P. (2002). The Pathway Tools software. Bioinformatics (Oxford, England), 18 Suppl 1, S225–32.](http://www.ncbi.nlm.nih.gov/pubmed/12169551) 

* [Stark, M., Berger, S. a, Stamatakis, A., & von Mering, C. (2010). MLTreeMap--accurate Maximum Likelihood placement of environmental DNA sequences into taxonomic and functional reference phylogenies. BMC Genomics, 11, 461.](http://www.biomedcentral.com/1471-2164/11/461) 

* [D. Hyatt, G.-L. Chen, P. F. Locascio, M. L. Land, F. W. Larimer, and L. J. Hauser, “Prodigal: prokaryotic gene recognition and translation initiation site identification.” BMC Bioinformatics, vol. 11, p. 119, 2010.](http://www.biomedcentral.com/1471-2105/11/119)

* [Besemer, John, and Mark Borodovsky. "GeneMark: web software for gene finding in prokaryotes, eukaryotes and viruses." Nucleic acids research 33.suppl 2 (2005): W451-W454.](http://nar.oxfordjournals.org/content/29/12/2607.long)

* [Caspi, R., Foerster, H., Fulcher, C. a, Hopkinson, R., Ingraham, J., Kaipa, P., … Karp, P. D. (2006). MetaCyc: a multiorganism database of metabolic pathways and enzymes. Nucleic Acids Research, 34(Database issue), D511–6. doi:10.1093/nar/gkj128](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1347490/)

* [Li, H., & Durbin, R. (2009). Fast and accurate short read alignment with Burrows-Wheeler transform. Bioinformatics (Oxford, England), 25(14), 1754–60. doi:10.1093/bioinformatics/btp324](http://www.ncbi.nlm.nih.gov/pubmed/19451168)