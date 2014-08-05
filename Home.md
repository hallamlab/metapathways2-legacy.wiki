# MetaPathways v2.0 Wiki

![MetaPathways Logo](http://i.imgur.com/knn8bBb.png)

**The following wiki is also available as a pdf [here](https://github.com/dongjaek/MetaPathwaysWiki/blob/master/pdf-test.pdf).**

## Table of Contents
###### [Overview](#overview-1)
###### [Setup, Installation, Configuration and Maintenance](#setup-installation-configuration-and-maintenance-1)
###### [Running MetaPathways with the GUI](#running-metapathways-with-a-gui)
###### [Running MetaPathways with a Shell](#running-metapathways-with-a-shell-1)
###### [Examples Tutorials and Walkthroughs](#examples-tutorials-and-walkthroughs-1)
###### [Known Issues and Support](#known-issues-and-support-1)
###### [References](#references-1)

## Overview

[MetaPathways Technical Overview](#metapathways-technical-overview)

**MetaPathways v2.0** is a genomic analysis pipeline for the annotation and analysis for environmental sequence information. Version 2.0 has a number of improvements over our previous pipeline, including:
* a **graphical user interface (GUI)** for easier setup and process monitoring
* interactive data **visualization and sub-setting** via a **custom Knowledge Engine data** structure
* a **master-worker model** is implemented task management allowing users to scavenge computational results from a number of worker grids in an ad hoc, asynchronous, distributed network
* **refinements and bug fixes** to the underlying Python code

Technical details of the master-worker algorithm and Knowledge Engine data structures can be found in its [associated publication](): 

**MetaPathways v1.0** is available on the [HallamLab GitHub](https://github.com/hallamlab/MetaPathways) with the associated wiki found [here](https://github.com/hallamlab/MetaPathways/wiki).

Details regarding MetaPathways v1.0 can be found in it's [associated publication]():

#### MetaPathways Technical Overview

###### [QC and ORF Prediction](#qc-and-orf-prediction-1)
###### [Functional and Taxonomic Annotation](#functional-and-taxonomic-annotation-1)
###### [Analysis](#analysis-1)
###### [ePGDB Creation](#epgdb-creation-1)
###### [Export Pathways](#export-pathways-1)

![MP_image](http://i.imgur.com/vRn0jsf.png)

##### *QC and ORF Prediction* 
MetaPathways is capable of conducting intelligent QC and ORF prediction using GeneMark, Prodigal and carefully written and highly optimized scripts for quality control. The following MetaPathways stages are included in this step: ***PREPROCESS INPUT***, ***ORF PREDICTION***, ***ORF TO AMINO*** and ***FILTER AMINOS***.

##### *Functional and Taxonomic Annotation* 
Using BLAST and LAST, MetaPathways can be used to conduct sequence homology searches. Backed by Functional and Taxonomic databases listed [here](#reference-databases) ORF and sequence annotation is done. The following MetaPathways stages are included in this step: ***COMPUTE REFSCORES***, ***FUNC SEARCH***, ***PARSE FUNC SEARCH***, ***SCAN rRNA***, ***SCAN tRNA*** and ***ANNOTATE ORFS***.

##### *Analysis* 
The following MetaPathways stages are included in this step: ***PATHOLOGIC INPUT***, ***CREATE GENBANK FILE***, ***CREATE ANNOT REPORTS***, ***MLTREEMAP CALCULATION***, ***BUILD ePGDB*** and ***COMPUTE RPKM***

LCA (Create Reports)
Lowest Common Ancestor (LCA) is an algorithm which identifies to most recent point of speciation divergence between two species using a tree of phylogenies, an example being NCBI's tree of life.

ML-TreeMap 
Maximum Likelihood TreeMaps are a way to identify the most likely phylogenies of sequences using trees. The paper regarding ML-TreeMap can be found [here]() and the project home page is at [http://mltreemap.org/](http://mltreemap.org/).

tRNA Scan

RPKM (Reads per Kilobase Map)

"a transcript of 1 RPKM corresponds to approximately one transcript per cell"

![RPKM1](http://i.imgur.com/WeNAGuD.png)

![RPKM2](http://i.imgur.com/YUJ3PJl.png)

![RPKM3](http://i.imgur.com/BYh60qK.png)

![RPKM](http://i.imgur.com/rK2S8cM.png)

RPKM is a validity check because if we just gave ORF numbers, we don't know how reliable these ORF predictions are. If we had really lucky reads then we can produce good ORFs but if our reads are terrible our ORFs would also be not as great. So lots of reads mitigates the the chance and is a sign of good sequencing.

##### *ePGDB Creation* 
The MetaPathways pipeline consists of five operational stages including (1) Quality control (QC) and open reading frame (ORF) prediction (2) ORF annotation, (3) Modular analysis (4) ePGDB construction, and (5) Pathway Export. Inputs and executables are depicted on the left with corresponding output directories and exported files on the right.

##### *Export Pathways* 

> What exactly does this mean?

Inspired by Pathway Tools, MetaPathways generates ePGDBs as a final product which enclose genetic, phylogenetic and metabolic information into a standardized format. Unfortunately the full ePGDB is not available for export, a breakdown of what can and cannot be exported can be found [here]().  

## Setup, Installation, Configuration and Maintenance
###### [Installing Files](#installing-files-1)
###### [Configuration](#configuration-1)
###### [Upgrading](#upgrading)
###### [Reference Databases](#reference-databases-1)
###### [Tips and Tricks](#tips-and-tricks-1)

#### Installing Files
MetaPathways v2.0 is distributed in two independent parts which can be obtained from the links below:

1. **Python Code** - the latest release can be found on the [HallamLab GitHub](https://github.com/kishori82/metapathways2/).
2. **Graphical User Interface (GUI)** - used to configure and drive pipeline runs, and visualize results.
The Python code folder contains all the libraries and reference resources for the pipeline for function properties, and can be installed in any directory. In this guide we will default to the user's home directory (~) on Linux and Mac OS X systems. The GUI installation guides for Mac OS X, Linux-based and Windows-based distributions can be found [here](#for-mac-osx), [here](#for-linux-based-systems) and [here](#for-windows-based-systems) respectively.

**Note.** Reference protein or RNA databases **are not** included in the MetaPathways  download due to their ever growing size, however advice and details for obtaining databases for MetaPathways can be found [here](#obtaining-different-protein-sequence-databases-1).

MetaPathways also requires a variety of executables in order to run. A list of the executables required and where they can be found can be found below in Configurations.

#### Configuration
MetaPathways requires [Python 2.7](https://www.python.org/download/releases/2.7/), and the latest version of [Pathway Tools](http://biocyc.org/download.shtml) to be installed on the system in order for MetaPathways to function as intended.
To begin configuration, click on the `MetaPathways.app` application file. The GUI should launch and show a few warning messages about the configuration not being setup. Here you will have to provide the locations of a few resources on your system in order for MetaPathways to function properly:
* Python (>v2.5) (e.g., `/usr/bin/python`)
* MetaPathways Python code location (e.g., `/Users/[myusername]/MetaPathways_Python`)
* (B)LAST database directory location (e.g., `/Users/[myusername]/sequenceDB`)
which should be setup in [this](#reference-databases-1) format.
* Pathway Tools Executable (e.g., `/Users/[myusername]/pathway-tools/pathway-tools`)

* BLAST: blastp blastn makeblastdb
* LAST: lastal lastdb
* Prodigal: prodigal
* GeneWise??? 

MetaPathways requires a machine specific configuration file to inform itself of where the executables to use are. This configuration found must be set before MetaPathways is run or failures will occurs. Generally the path to the configuration file will be /MetaPathwaysPath/MetaPathways_Python/config/ which will include a file named template_config.txt. This file must be updated with the correct executable paths for MetaPathways to run. The default configuration after Setup is completed is shown below.

![EXCONFIG](http://imgur.com/SWBb0gA.png)

#####  *For Mac OS X*
1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/mac/mac.zip) and the MetaPathways2.dmg file which is found [here]().
2. Mount the MetaPathways2.dmg file and drag and drop the MetaPathways2 application to your Applications directory to install it. 
3. Move the contents of the extracted archive, which contains the Python codebase, to a location of your choice (eg. ~/MetaPathways2)
4. Launch the MetaPathways2 application through Finder to begin. 

##### *For Linux-based systems*
1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/linux/linux_v1.1.tar)
2. Decompress to a location of choice.
3. Run ./MetaPathways2.sh to begin. The libraries required for MetaPathways2 will not load if you attempt to launch via the executable 'MetaPathways2' directly. The bash script is required to install and configure the MetaPathways application.

##### *For Windows-based systems* 
*NOTE* : The Windows version of MetaPathways currently does not support running the pipeline with the GUI. However, results can still be visualized using the GUI. Therefore in Windows, the pipeline must be run through the command line, and results can be subsequently viewed with the GUI. Aforementioned methods are discussed in [Running MetaPathways By Hand](##running-metapathways-by-hand), and [Visualization of Results](#visualization-of-results-1).

1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/win/win_v2.rar)
2. Unzip to a folder of your choosing and execute `MetaPathways2.exe` to begin using.

#### Upgrading
If you have previously ran MetaPathways2 on your system, you must purge your settings to start fresh on the first time the program is executed for an updated installation. You can do so by running MetaPathways from the command line with the additional parameter of "purge". On Linux, this command is `./MetaPathways2 purge`, and on Mac OS X, you will have to navigate to `/Applications/MetaPathways2/MetaPathways2.app/Contents/MacOS/` and then similarly, execute `./MetaPathways2 purge`. On Windows, you will have to do so through the command prompt. Simply navigate to the folder with MetaPathways2.exe, and execute `MetaPathways2.exe purge`. You do not have to repeat this step after the initial upgrade.

#### Reference Databases

MetaPathways primarily uses COG, KEGG, MetaCyc and RefSeq databases for ORF and RNA annotation. MetaPathways provides full support to these four databases for metagenomic analysis as well as table creation. MetaPathways also uses the LSU and SSU databases of GREENGENES, and the Silva database. A tutorial on obtaining these databases can be found in [Obtaining Different Protein Sequence Databases](#obtaining-different-protein-sequence-databases-1).

To configure the reference databases, the following example structure should be adhered to.
![Imgur](http://i.imgur.com/o31yQ4R.png)

To use a database for ORF Annotation, said database must be placed within the `functional` folder. If it is unformatted, MetaPathways2 will automatically format the database and place the formatted database files into the `functional/formatted` folder. (So, if you have already formatted database files, you simply have to place the formatted files into the `functional/formatted` folder, and ensure that the original database file sits within the `functional` folder for MetaPathways2 to pick it up and begin using it immediately without formatting it again).

To use a database for rRNA Annotation, it must be placed within the `taxonomic` folder. If it is unformatted, MetaPathways2 will automatically format the database and place the formatted database files into the `taxonomic/formatted` folder. (So, if you have already formatted database files, you simply have to place the formatted files into the `taxonomic/formatted` folder, and ensure that the original database file sits within the `taxonomic` folder for MetaPathways2 to pick it up and begin using it immediately without formatting it again).

*Note:* This `blastDB` folder does not have to sit with the Python code, as long as you've specified a folder for the setup , it will happily work (in case you like to keep your databases in one particular hard drive and the like).

#### Tips and Tricks
* On most systems the location of `Python` is locatable by the `$PATH` variable. The command `which` can be used on most systems to locate them:
```{bash}
$ which python
/usr/local/bin/python
```
* If you are looking for the `Terminal` app on OSX, is it usually found in : Applications > Utilities > Terminal.app.
* You should create a folder to store your reference protein databases. In this tutorial we'll use `~/sequenceDB` See the section on Obtaining Reference Sequence Databases for more information.
* The [Pathway Tools software](http://bioinformatics.ai.sri.com/ptools/) by default installs itself in `~/pathway-tools/`, and by default the executable to launch the program is `/Users/[myusername]/pathway-tools/pathway-tools`.

## Running MetaPathways with a GUI

The MetaPathways GUI is a Python based application written using the QT framework. It consists of 5 tabs from which to navigate MetaPathways. The 5 tabs, their options and effects are discussed below.
An walkthrough on the installation, startup and usage of MetaPathways via the GUI can be found [here](#metapathways-gui-example).

###### [Setup](#setup-1)
###### [Parameters](#parameters-1)
###### [Stages](#stages-1)
###### [Run](#run-1)
###### [Results](#results-1)

#### Setup

![SETUP](http://i.imgur.com/UUIm5Xj.png)

1. MetaPathways wants to know where the Python executable is installed on the computer. For Linux and Mac OS X machines this is generally /usr/bin/python
2. The path to the pgdb folder is required by MetaPathways. This path is found inside the Pathway Tools directory and is generally ~/ptools/ptools-local/pgdbs/user
3. This field requires the root directory of the MetaPathways Python installation. This is generally ~/MetaPathways_Python
4. This path corresponds to the databases required by MetaPathways for BLAST and LAST. The root directory of the database directory is required while the directories themselves should be formatted according to [this](#reference-databases-1). The path should generally take the form of ~/blastDB
5. This path is to the Pathway Tools executable which is generally ~/pathway-tools/pathway-tools

#### Parameters

![PARAMETERS](http://i.imgur.com/jTPR1iW.png)

1. Based on the **Minimum Length** value, MetaPathways will filter the sequences in the files chosen in [Stages](#stages-1) based on a length. All sequences below the Minimum Length value will not be used in subsequent MetaPathways computation.
2. If **Delete Replicates** is selected to be "yes", then MetaPathways will delete duplicate sequences on a per sample pool basis. In other words MetaPathways will stitch together all the input files then delete duplicates found in the total pool.
3. **ORF Prediction** in MetaPathways can be done for both eukaryotic and prokaryotic organisms with [GeneMark](http://exon.gatech.edu/GeneMark/) and [Prodigal](http://prodigal.ornl.gov/) executables respectively.
4. MetaPathways will filter sequences for ORF prediction based on a specified Minimum Length. Sequences below this threshold will not be used for Prodigal/GeneMark ORF predictions.
5. Of the databases provided in Setup part 4, MetaPathways can conduct a sequence homology search using the algorithm chosen in Section 6. For ORF Annotation BLAST and LAST can use databases from both functional and taxonomic sections of the database directory. This step may be computationally intensive so it is suggested that if grid resources are available, they are used to speed up the homology search as discussed in Stages Section 7
6. BLAST or LAST can be chosen as the executable for sequence homology search. Subsequent sections (7,8,9,10,11) refer to the parameters fed to the BLAST or LAST executables.
7. Depending on the **Maximum Hits** parameters BLAST or LAST will return the top specified number of sequences.
8. The **[BitScoreRatio]()** (BSR) is a normalized score for sequence homology comparison. 
9. Depending on the **Minimum Length** value, BLAST or LAST will filter the hypothetical ORFs from Prodigal output. All ORFs below the specific value will not be used for the sequence homology search. 
10. **Minimum BLAST/LAST Score** to be considered as a hit, filtered out in MetaPathways
11. The **Maximum EValue** allows the user to set the evalue to use as a parameter for BLAST.
12. BLAST or LAST can also do rRNA sequence homology searches. Databases which are filed under the taxonomic section of the database directory for MetaPathways will be available for this task. 
13. **Minimum Identity** is the minimum similarity to be further processed in MetaPathways
14. **Minimum Bitscore** BitScore Ratio, filter for further steps to be considered a biut
15. Same as 11.
16. If this flag is on while building the ePGDB in Pathway Tools it will apply Taxonomic Pruning to prune out the pathways in MetaCyc that are seemingly from unrelated organism. For example a pathway a PGDB probably would not allow on the same ePGDB pathways from distantly related organisms. However we are dealing with metagenomic samples this feature is always turned off, instead the WTTD algorithm [cite]() is applied to see such hazards.

#### Stages

![STAGES](http://i.imgur.com/mK2BdIX.png)

1. This path corresponds to the directory which holds the inputs for the a MetaPathways run. Only the root directory is required, therefore the path should generally look like this ~/filesDirectory
2. The output directory path should be here. The directory must be pre-existing for MetaPathways to generate outputs. The form of the path is generally ~/output
3. Using this button it is possible to narrow the number of inputs based on file extensions. MetaPathways accepts three general file extensions in a case insensitive format: fasta, gbk-annotated and gbk-unannotated. 
 * fasta: fasta, fna, faa and fsa file extensions are all available under the fasta file extension in MetaPathways.
 * gbk-annotated: gbk
 * gbk-unannotated: gbk 
4. If **Run** is selected for a MetaPathways stage, MetaPathways will only compute the stage if the stage had not already been computed. Therefore if MetaPathways had already been given this stage to compute at an earlier time, then the same stage would not be computed again for optimization reasons.
5. If **Skip** is selected for a MetaPathways stage, MetaPathways will not compute the stage.
6. If **Redo** is selected for a MetaPathways stage, MetaPathways will compute the stage, regardless of any prior computational work that may have been done on behalf of a particular stage.
7. Due to the complexity of the BLAST algorithm, BLAST can become an enormous bottleneck in computational calculations. To remedy this, MetaPathways offers the ability to configure grid computing resources to speed up BLAST homology searches. A tutorial on how MetaPathways offers this feature can be found [here](#setting-up-multiple-grids-1).

In MetaPathways Stages, each stage will display a tooltip detailing information regarding the stage when hovered over. The tooltips are as follows:

***PREPROCESS INPUT***
Process step filters out the contigs based on the minimum length, presence of abmiguous nucelotide positions.
The resulting filtered sequences are made available into the folder "preprocessed"

***ORF PREDICTION***
The filtered nucleotide sequences are used as input to a gene prediction algorithm, currently prodigal, to detect the gene coding regions.
The output of the prodigal run is a set of untranslated and translated (into amino acid sequences). The resulting files are available in the "orf_prediction" folder. 

***ORF TO AMINO***
The resulting GFF files produced by the gene prediction algorithm in the ORF Prediction step are used to translate into the amino acid sequences.
The resulting file is in the orf_prediction folder with the extension .faa

***FILTER AMINOS***
The amino acid sequences in the folder orf_prediction produced by the GFF to Amino step are filtered by length. Unless the user changes, the default minimum length is 60 amino acid sequences.

The resulting sequences are put in the folder orf_prediction in a file names "samplename".qced.faa

***COMPUTER REFSCORES***
The amino acid sequences in the orf_prediction folder are used to do a self blast, which will be used to compute the bit score ratio for the hits.

The resulting files are in the blast_results folder in a file named with a .refscore.algorithm (where algorith is LAST/BLAST depending on the algoirthm) extension 

***FUNC SEARCH***
The filtered sequences "samplename".qced.faa, in the folder orf_prediction, are used to BLAST/LAST against the functional reference database sequences, such as, MetaCyc, RefSeq, COG, KEGG, SEED, etc.

This step of the computation can be done using multiple girds (to use batch processing system)

The results are put in a tabular form in the folder blast_results, with individual files for each of the databases. The files are named as "samplename.dbname.algorithmout"

***PARSE FUNC SEARCH***
The BLAST/LAST results in the tabular form dropped in the folder blast_results folder are parsed to find out the BLAST/LAST hits for individual ORF with the minimum bit score ratio or e-value specified.

The parsed results are put in the blast_results folder, with individual files for each of the databases. The files are named as "samplename.dbname.algorithmout.parse.dtxt"

***SCAN rRNA***
The nuceoltide sequences in the "preprocessed" folder in the step Preprocess FASTA are blasted against the selected rRNA databases such as silva, lsu and greengene. The hits with high bit scores are flagged as rRNA and the resulting taxonomy from the databases are assigned.
The results from this step are put in the results/rRNA folder, with one tsv file for each rRNA database;

***SCAN tRNA***
The filtered nucleotide sequences, in the preprocessed folder produced in the Preprocess FASTA step are scanned with tRNA-Scan to find the tRNAs

The results are put in the results/tRNA folder

***ANNOTATE ORFS***
Based on the annotations created, for the ORFs, in the Annote step the input for Pathologic (the pathway prediction algorithm in the Pathway Tools software) are computed.

The resulting input files for the Pathologic are in the ptools folder (4 files)

***PATHOLOGIC INPUT***
The functional and taxonomic annotations created for the individual ORFs are used to create genbank files for each of the samples.

The outputs are dropped in the genbank folder in files with .gbk extension.

***CREATE GENBANK FILE***
The functional and taxonomic annotations created for the individual ORFs are used to create genbank files for each of the samples.

The outputs are dropped in the genbank folder in files with .gbk extension.

***CREATE ANNOT REPORTS***
Report tables summarizing and listing the functional and taxonomic annotation for all the ORFs in a sample are computed.
The results are dropped in the folder results/annotation_table

***MLTREEMAP CALCULATION***
 MLTreeMap step searches for a set of 40 universally present COGs as marker genes and taxonomically identifies some sequences as coming from some taxons in the Tree of Life.

***BUILD ePGDB***
The pathway prediction algorithm, Pathologic in the Pathway Tools software, is run with the folder ptools as the input. The result of this step is an ePGDB (environmental pathway genome database).
The resulting ePGDB is in the ~/ptools-local/pgdbs/user folder. They can be viewed using the Pathway Tools software.

***COMPUTE RPKM***
Based on the avialability of the sam files, in the folder results/rpkm resutling from the bwa run to recrut the short reads into the contigs the read per kilobase per milliion (RPKM) value for each orf is computed.

The results are dropped in the results/rpkm folder are used by the tool for reporting RPKM values values. 

#### Run

![RUN](http://i.imgur.com/x9b3ytc.png)

1. MetaPathways will report the total percentage of the run's completion as a bar.
2. Purges all the previous results, which is equivalent to putting redo on all the stages in Stages.
3. Monitor progress of a certain sample in MetaPathways. 
4. MetaPathways is built on a variety of executables and programming languages therefore will have many interesting interactions "under the hood". Enable Verbose Run Log to see the outputs of these interactions.
5. The Execution Summary portion of Run details the in progress components of MetaPathways.
6. Shows Errors in sequential and cleaned up format in a new window.
7. Log file is the log file.
8. MetaPathway stages are display here alongside their current statuses. Symbol explanations can be found below by hovering over the corresponding symbol to view it's tooltip.
9. The command log  displays all MetaPathways output from it's executables and their interactions.

#### Results

![RESULTS](http://i.imgur.com/lVeIbgJ.png)

1. MetaPathways uses the Knowledge Engine data structure to drive multi sample comparisons on KEGG, COG, MetaCyc and Seed taxonomies. Enabling Comparative Mode will allow the user to view these comparisons in real time. A tutorial on Comparative Mode can be found [here](#comparative-mode-1)
2. The user can select the samples for usage in Comparative Mode using this button.
3. This bar is for selecting a sample in the non-comparative mode.
4. Simplify a way of indexing the fasta files for faster access. Is done automatically. Should not be turned on by default.
5. View results of a certain sample.
6. The output display.

Depending on the selections carried out in [Stages](#stages-1), the MetaPathways Results section could include ML-TreeMap, tRNA Scan output, rRNA Scan output, LCA output and RPKM values.

1. ML-TreeMap

2. (t/r)RNA Scan

3. LCA

4. RPKM

5. ePGDB Export 

> detail what can and cannot be exported in MetaPathways

Unfortunately not all of MetaPathways output can be exported, a tutorial on exporting output from Results can be found [here](#data-export).

## Running MetaPathways With a Shell
A tutorial on how to take advantage of MetaPathway's features via the command line is available [here]().
MetaPathways does not explicitly require the GUI to run the underlying code. You may run the pipeline directly by configuring your template_config.txt and template_param.txt files with desired parameters, and then issue the following commands at the folder where MetaPathways.py sits : 

`python MetaPathways.py -c template_config.txt -p template_param.txt -i /path/to/input/folder -o /path/to/output/folder -v -r overlay/overwrite`

Veterans of MetaPathways may be familiar with this format, as it hasn't changed at all. If this all seems rather abstract, please visit [this document](https://github.com/hallamlab/MetaPathways/wiki/MetaPathways-v1.0-Installation#wiki-5-configuring-the-template_configtxt).

## Examples Tutorials and Walkthroughs
###### [Sample Input/Output](#sample-inputoutput)
###### [Tutorials, Use Cases and Demonstrations](#tutorials-and-use-cases-1)

#### Sample Input/Output
You may find sample input and output files at [here](https://www.dropbox.com/home/Public/MetaPathways2/demo).

#### Tutorials and Use Cases
Here we will be putting some MetaPathways v2.0 cases and tutorials. These will focus on:

###### [Obtaining Different Protein Sequence Databases](#obtaining-different-protein-sequence-databases)
###### [Setting Up Multiple Grids](#setting-up-multiple-grids-1)
###### [Data Export](#data-export)
###### [Downstream Analysis](#downstream-analysis)
###### [MetaPathways GUI Walkthrough](#metapathways-gui-example)
###### [MetaPathways Command Line Example](#metapathways-command-line-example-1)
###### [Comparative Mode](#comparative-mode-1)

##### Obtaining different protein sequence databases
BLAST and LAST sequence homology searches require curated taxonomic or functional reference databases to conduct ORF Annotation or rRNA Annotation. In this tutorial we will help the user get started on obtaining the reference databases used in MetaPathways.

RefSeq is a curated non-redundant set of genes from cultivated species maintained by the NCBI. RefSeq is available for free from [ftp://ftp.ncbi.nlm.nih.gov/refseq/](ftp://ftp.ncbi.nlm.nih.gov/refseq). Further information can be found at [http://www.ncbi.nlm.nih.gov/refseq/](http://www.ncbi.nlm.nih.gov/refseq/).

The COG database is used for homology searches amongst orthologs and is available free from [ftp://ftp.ncbi.nih.gov/pub/wolf/COGs/COG0303](ftp://ftp.ncbi.nih.gov/pub/wolf/COGs/COG0303). Further information can be found at [http://www.ncbi.nlm.nih.gov/COG/](http://www.ncbi.nlm.nih.gov/COG/).
 
MetaCyc is a collection of metabolic pathways, genes and proteins and is part of the BioCyc collection. MetaCyc can be obtained for free from [http://metacyc.org/](http://metacyc.org/).

KEGG (Kyoto Encyclopedia of Genes and Genomes) is available through the KEGG api, but is otherwise not available in the database form (??? paywall ??? Cant find it)

GreenGenes is an RNA database for ARB and can be downloaded for free from [http://greengenes.lbl.gov/Download/](http://greengenes.lbl.gov/Download/). Further information can be found at [http://greengenes.lbl.gov/cgi-bin/nph-index.cgi](http://greengenes.lbl.gov/cgi-bin/nph-index.cgi).

Silva is another rRNA database for ARB which can be downloaded for free. The LSU (large sub unit) rRNA database and the SSU (small sub unit) database both be found from [http://www.arb-silva.de/download/arb-files/](http://www.arb-silva.de/download/arb-files/). Further information regarding the Silva database is found on [http://www.arb-silva.de/](http://www.arb-silva.de/).

The SEED database, popularized in the MG-RAST online sequencing service, is available from [ftp://ftp.theseed.org/](ftp://ftp.theseed.org/). With information regarding the database found on their website [http://www.theseed.org/wiki/Main_Page](http://www.theseed.org/wiki/Main_Page).

##### Setting up multiple grids

Due to the computational demands of sequence homology searches, MetaPathways allows the option to configure grids of computational resources to assist in BLAST and LAST jobs. To compute with grid resources check the "Compute BLAST with grids" box found in [Stages](#stages-1) and then configure the grid resources available to you. Full explanation and disclosure the grid resource management mechanisms can be found in the [MetaPathways v2.0 paper](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6845516).

![GRIDS](http://i.imgur.com/MBoAu53.png)

1. This option allows the creation and deletion of configured grids using the + and - buttons with selection of a grid resource using the bar.
2. If Enable Grid Service is checked, then the configured grid resource will always be used for all BLAST/LAST jobs, regardless of which MetaPathway job the BLAST/LAST computation is from.
3. This setting specifies the number of jobs allowed by the head node of the grid resource.
4. The Username is the account name for access to the grid resource.
5. The Server Address corresponds to the public ip address of the head node of the grid resource.
6. SSH key file should be a path to the file which contains the SSH key for the head node of the grid resource. This is to allow SSH to the head-node without the burden of security checks each login. The path should take the form /path/to/ssh/key.
7. The Option String is the string of configuration keys for the head node prior to launching a BLAST/LAST job. An example of an Option String would be ??????????????????????
8. The operation system (OS) of the specified grid resources' computers. The currently supported options are Linux and MacOSX
9. The bit type (32 bit or 64 bit) of the specified grid resources' computers.

##### Data Export

In MetaPathways it is possible to export the tables from Results in column/table format. 

> Include pictures
> Include numbers, explain the numbers as I go.

##### Downstream Analysis

> Ask Niels for Downstream Analysis scripts later, add them into a special GitHub repository on HallamLab and then write a bunch of tutorials for them later

##### MetaPathways GUI example

In this example we will walk a MacOSX user from the setup of MetaPathways to a single full pass of the pipeline. We shall be using a Regression Test, the input files for which can be found [here](https://github.com/kishori82/metapathways2/tree/master/regtests).

1. Setting up MetaPathways

Given a completely fresh install of MetaPathways, MetaPathways will prompt user to provide any resources MetaPathways lacks for a complete run.
![MP_SETUP](http://i.imgur.com/szfDVvL.png)

After Setup, MetaPathways also requires the configuration file to be filled out. Fill out the configuration file as specified in [Configurations](#configuration-1).
2. MetaPathways Parameter Selection

In order to setup MetaPathways for a run of tasks, a series of task specific inputs must be provided beforehand. For our example, we chose to do a full run of the pipeline using the COG database for annotation alongside the prodigal executable for ORF prediction.
![SetupParameters](http://i.imgur.com/R1ZcZcH.png)
3. MetaPathways Input and Output Selection

When selecting input for a MetaPathways run, the input folder must be selected, however the output folder can be generated given a path. The input usage is dependent of the file extensions. The file extensions are as follows: for fasta files, all files ending with .fasta .fna .faa ???? regardless of case will be available under fasta files. annotated gbk and unannotated gbk.
4. MetaPathways Stage Selection 

When selecting the stages, there are three options available: Run, Skip and Redo. When Run is selected, MetaPathways will compute the stage only if the stage had not previously been computed by MetaPathways for the task at hand. This is an optimization reason. If skip is selected MetaPathways will not compute the selected stage. If Redo is selected MetaPathways will compute the stage selected even if it had previously been computed by the task.
![InputParameters](http://i.imgur.com/X866v5Q.png)
5. Running MetaPathways 

![RunSpecifications](http://i.imgur.com/3kCQDAh.png)

Stay Tuned! In the meantime you may want to check out the repository [mp_tutorial](https://github.com/nielshanson/mp_tutorial/wiki), which contains lots of great information, tutorials, analysis scripts for downstream analysis, and information about environmental sequencing in general.

##### MetaPathways Command Line example

> Ask Niels and Kishori to go over this part of MetaPathways for me. I don't know the commands.

## Known Issues and Support
* If there are spaces in paths, the GUI and Python code may break. For now, please ensure there are no spaces in your paths.
* The Windows version is unable to drive the Python codebase.
* It is not recommended that the users attempt to use MLTreeMap with this version of MetaPathways released. A better revision is currently in development, and pipeline stages that involve it in this version may be broken.
* Please file bug reports under the [issues](https://github.com/nielshanson/mp_tutorial/issues) section of the GitHub page.

##### Comparative Mode

In Comparative Mode ...

## References

* [Hanson, N. W., Konwar, K. M., Hawley, A. K., Altman, T., Karp, P. D., & Hallam, S. J. (2014). Metabolic pathways for the whole community. BMC Genomics, 15(1), 619.](http://www.biomedcentral.com/1471-2164/15/619/abstract)

* [Konwar, K. M., Hanson, N. W., Pagé, A. P., & Hallam, S. J. (2013). MetaPathways: a modular pipeline for constructing pathway/genome databases from environmental sequence information. BMC Bioinformatics, 14, 202.](http://www.biomedcentral.com/1471-2105/14/202) 

* [Hanson _et al._, _MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds_, Proceedings of the 2014 IEEE Conference on Computational Intelligence in Bioinformatics and Computational Biology (CIBCB 2014), Honolulu, HI, USA, May 21-24, 2014.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6845516)

* [Pruitt, K. D., Tatusova, T., & Maglott, D. R. (2005). NCBI Reference Sequence (RefSeq): a curated non-redundant sequence database of genomes, transcripts and proteins. Nucleic Acids Research, 33(Database issue), D501–4.](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1716718/) 

* [Karp, P. D., Paley, S., & Romero, P. (2002). The Pathway Tools software. Bioinformatics (Oxford, England), 18 Suppl 1, S225–32.](http://www.ncbi.nlm.nih.gov/pubmed/12169551) 

* [Stark, M., Berger, S. a, Stamatakis, A., & von Mering, C. (2010). MLTreeMap--accurate Maximum Likelihood placement of environmental DNA sequences into taxonomic and functional reference phylogenies. BMC Genomics, 11, 461.](http://www.biomedcentral.com/1471-2164/11/461) 

* [D. Hyatt, G.-L. Chen, P. F. Locascio, M. L. Land, F. W. Larimer, and L. J. Hauser, “Prodigal: prokaryotic gene recognition and translation initiation site identification.” BMC Bioinformatics, vol. 11, p. 119, 2010.](http://www.biomedcentral.com/1471-2105/11/119)

* [GENEMARK](http://nar.oxfordjournals.org/content/29/12/2607.long)

* [citation required](http://www.biomedcentral.com/content/pdf/1471-2105-14-202.pdf)