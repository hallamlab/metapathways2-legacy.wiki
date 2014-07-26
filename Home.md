# MetaPathways v2.0 Wiki

![MetaPathways Logo](http://i.imgur.com/VnHb4Vy.jpg)

## Table of Contents
###### [Overview](#overview-1)
###### [Setup, Installation, and Maintenance](#setup-installation-and-maintenance-1)
###### [Running MetaPathways](#running-metapathways-1)
###### [Examples](#examples-1)
###### [Known Issues and Support](#known-issues-and-support-1)
###### [Releases](#releases-1)
###### [References](#references-1)

## Overview

[MetaPathways Technical Overview](#metapathways-technical-overview)

**MetaPathways v2.0** is a genomic analysis pipeline for the annotation and analysis for environmental sequence information. Version 2.0 has a number of improvements over our previous pipeline, including:
* a **graphical user interface (GUI)** for easier setup and process monitoring
* interactive data **visualization and sub-setting** via a **custom Knowledge Engine data** structure
* a **master-worker model** is implemented task management allowing users to scavenge computational results from a number of worker grids in an ad hoc, asynchronous, distributed network
* **refinements and bug fixes** to the underlying Python code

Technical details of the master-worker algorithm and Knowledge Engine data structures can be found in its associated publication: 
* [Hanson _et al._, _MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds_, Proceedings of the 2014 IEEE Conference on Computational Intelligence in Bioinformatics and Computational Biology (CIBCB 2014), Honolulu, HI, USA, May 21-24, 2014.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6845516)

#### MetaPathways Technical Overview

###### [QC and ORF Prediction](#qc-and-orf-prediction)
###### [Functional and Taxonomic Annotation](#functional-and-taxonomic-annotation)
###### [Analysis](#analysis)
###### [ePGDB Creation](#epgdb-creation)
###### [Export Pathways](#export-pathways)

![MP_image](http://i.imgur.com/V3t51jn.jpg)

The MetaPathways pipeline consists of five operational stages including (1) Quality control (QC) and open reading frame (ORF) prediction (2) ORF annotation, (3) Modular analysis (4) ePGDB construction, and (5) Pathway Export. Inputs and executables are depicted on the left with corresponding output directories and exported files on the right.

##### *QC and ORF Prediction* 

##### *Functional and Taxonomic Annotation* 

##### *Analysis* 

##### *ePGDB Creation* 

##### *Export Pathways* 

## Setup, Installation, and Maintenance
###### [Installing Files](#installing-files-1)
###### [Configuration](#configuration-1)
###### [Upgrading](#upgrading)
###### [Reference Databases](#reference-databases-1)
###### [Tips and Tricks](#tips-and-tricks-1)

#### Installing Files
MetaPathways v2.0 is distributed in two fairly independent parts which can be obtained from the links below:

1. **Python Code** - the latest release can be found on the version pages used to perform the pipeline stages.
2. **Graphical User Interface (GUI)** - used to configure and drive pipeline runs, and visualize results.
The Python code folder contains all the libraries and reference resources for the pipeline for function properties, and can be installed in any directory. In this guide we will default to the user's home directory (~) on Linux and Mac OSX systems. Reference protein or RNA databases **are not** included in the MetaPathways  download due to their ever growing size, however advice and details for obtaining databases for MetaPathways can be found [here](#reference-databases-1). The GUI installation guides for Mac OSX, Linux-based and Windows-based distributions can be found [here](#for-mac-osx), [here](#for-linux-based-systems) and [here](#for-windows-based-systems) respectively.

#### Configuration
All versions require [Python 2.7](https://www.python.org/download/releases/2.7/), and the latest version of [Pathway Tools](http://biocyc.org/download.shtml) to be installed on the system in order for MetaPathways to function as intended.
To begin configuration, click on the `MetaPathways.app` application file. The GUI should launch and show a few warning messages about the configuration not being setup. Here you will have to provide the locations of a few resources on your system in order for MetaPathways to function properly:
* Python (>v2.5) (e.g., `/usr/bin/python`)
* MetaPathways Python code location (e.g., `/Users/[myusername]/MetaPathways_Python`)
* (B)LAST database directory location (e.g., `/Users/[myusername]/sequenceDB`)
which should be setup in [this](#reference-databases-1) format.
* Pathway Tools Executable (e.g., `/Users/[myusername]/pathway-tools/pathway-tools`)

#####  *For Mac OS/X*
1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/mac/mac.zip).
2. Mount the MetaPathways2.dmg file and drag and drop the MetaPathways2 app to your Applications to install it. 
3. Move the contents of the extracted archive, which contains the Python codebase, to a location of your choice (eg. ~/MetaPathways2)
4. Launch the MetaPathways2 application through finder to begin. 
- [MetaPathways2.dmg]() (Mac OSX)

##### *For Linux-based systems*
1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/linux/linux_v1.1.tar)
2. Decompress to a location of choice.
3. Run ./MetaPathways2.sh to begin. The libraries required for MetaPathways2 will not load if you attempt to launch via the executable 'MetaPathways2' directly. The bash script is required.

##### *For Windows-based systems* 
*NOTE* : There is a bug on the Windows version of the executable which does not allow the GUI start runs with the pipeline. However, results can still be visualized using the GUI. Therefore, the pipeline must be run through the command line, and results can be subsequently viewed with the GUI. Aforementioned methods are discussed in [Running MetaPathways By Hand](##running-metapathways-by-hand), and [Visualization of Results](#visualization-of-results-1).

1. Download the Python codebase found [here](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/win/win_v2.rar)
2. Unzip to a folder of your choosing and execute `MetaPathways2.exe` to begin using.

#### Upgrading
If you have previously ran MetaPathways2 on your system, you must purge your settings to start fresh on the first time the program is executed for an updated installation. You can do so by running MetaPathways from the command line with the additional parameter of "purge". On linux, this looks like `./MetaPathways2 purge`, and on MacOSX, you will have to navigate to `/Applications/MetaPathways2/MetaPathways2.app/Contents/MacOS/` and then similarly, execute `./MetaPathways2 purge`. On Windows, you will have to do so through the command prompt, simply navigate to the folder with MetaPathways2.exe, and execute `MetaPathways2.exe purge`. You do not have to repeat this step after the initial upgrade.

#### Reference Databases

MetaPathways primarily uses COG, KEGG, MetaCyc and RefSeq databases, which can be found [here](http://www.ncbi.nlm.nih.gov/COG/), [here](http://www.genome.jp/kegg/pathway.html), [here](http://www.metacyc.org/) and [here](http://www.ncbi.nlm.nih.gov/refseq/) respectively. MetaPathways provides full support to these four databases for metagenomic analysis as well as table creation. MetaPathways also uses the LSU and SSU databases for GREENGENES, the Silva database for ARB and CAZY database. These databases can be found [here](http://greengenes.lbl.gov/cgi-bin/nph-index.cgi), [here](http://www.arb-silva.de/) and [here](http://www.cazy.org/) respectively.

There is a folder named 'blastDB' within the top level of the Python codebase. It should be set up with the following example structure :

![Imgur](http://i.imgur.com/o31yQ4R.png)

To use a database for ORF Annotation, it must be placed within the `functional` folder. If it is unformatted, MetaPathways2 will automatically format the database and place the formatted database files into the `functional/formatted` folder. (So, if you have already formatted database files, you simply have to place the formatted files into the `functional/formatted` folder, and ensure that the original database file sits within the `functional` folder for MetaPathways2 to pick it up and begin using it immediately without formatting it again).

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

## Running MetaPathways

###### [Visualization of Results](#visualization-of-results-1)
###### [Functional and Taxonomic Annotation Table](#functional-and-taxonomic-annotation-table-1)
###### [KEGG, COG, METACYC, and SEED Tables](#kegg-cog-metacyc-and-seed-tables-1)
###### [Comparative Analysis](#comparative-analysis-1)

#### Running MetaPathways By Hand
MetaPathways does not explicitly require the GUI to run the underlying code. You may run the pipeline directly by configuring your template_config.txt and template_param.txt files with desired parameters, and then issue the following commands at the folder where MetaPathways.py sits : 

`python MetaPathways.py -c template_config.txt -p template_param.txt -i /path/to/input/folder -o /path/to/output/folder -v -r overlay/overwrite`

Veterans of MetaPathways may be familiar with this format, as it hasn't changed at all. If this all seems rather abstract, please visit [this document](https://github.com/hallamlab/MetaPathways/wiki/MetaPathways-v1.0-Installation#wiki-5-configuring-the-template_configtxt).

#### Running MetaPathways with a GUI

![Initial Startup (with a less messy desktop)](http://i.imgur.com/Wt3NFMz.png?1)

On your first time using the application, you will be prompted to provide the paths to the binaries of Python, Perl, and Pathway Tools. On most unix-based systems, the locations of these executables can be discovered by typing `which python`, and `which perl` into your terminal. The results of these commands can be pasted directly into the relevant fields. 

MetaPathways also needs to know where the Python driver code sits, and will complain if it cannot detect the presence of the file `MetaPathways.py` within the location you've specified.

Hint: You can use the `which` command on the terminal to find the locations of `python` and `perl`:
```
$ which perl
/usr/bin/perl
$ which python
/usr/bin/python
```
![Imgur](http://i.imgur.com/D5i2z6b.png?1)

It also requires that the location of the reference database folder `blastDB` is specified correctly and setup, otherwise there will be no databases listed within the settings tab. See section [reference databases.](#wiki-reference-databases)

Once these have been specified, you may proceed to the next stage, which includes parameter setup. These parameters essentially reflect what is contained within the `template_param.txt` file.

![Imgur](http://i.imgur.com/hgDIO2i.png?1)

Then come input and output folder specifications. Click on `Stages` at the top to proceed.

![Imgur](http://i.imgur.com/Q9eKI61.png)

You can simply place all the samples you wish to process into one folder, and select this folder as input. MetaPathways will automatically determine which samples to run based on the sample type you specify additionally (default fasta). Output will be placed in different folders for each sample in the output folder you've specified.

Then, pipeline stages can be specified with either a `run`, `redo`, or `skip` option. To purge existing data, click the checkbox below. Grids can also be setup through the `Grid Setup` window.

![Imgur](http://i.imgur.com/ArfaGFm.png?1)

When you have determined your parameters and specifications for the pipeline are correct, click on`Run`.

![Imgur](http://i.imgur.com/v7kHCAY.png?1)

Note that there is a drop down menu at the top right - this allows you to switch between samples to inspect their status. The left table below the progress bar denotes which stages of the pipeline have already run, and the right table denotes the steps taken from the log file of that sample. The bottom denotes the pipeline raw output (what is usually given to `stdout`).

Once all pipeline stages have finished to desired to completion, you may proceed to the `Results` page.

#### Visualization of Results
Note : Samples which already have their data pre-computed, either by hand, or by the GUI in a previous run can directly be visualized. You do not need to specify anything except the `file input` and `file output` directories as shown below.

![Imgur](http://i.imgur.com/Q9eKI61.png)

If you have just completed a run, you can also proceed to the `Results` page. Click on `Load Results`, which will prompt the GUI to load the sample names within the drop down menu. From here, you can then select which sample to visualize, which will refresh the data view.

![Imgur](http://i.imgur.com/CqnwOnU.png?1)

Once a sample has been selected, there will be five tables presented - `KEGG`, `COG`, `METACYC`, `SEED`, and `FUNCTIONAL AND TAXONOMIC`. We'll begin by examining the `FUNCTIONAL AND TAXONOMIC` table.

#### Functional and Taxonomic Annotation Table
![Imgur](http://i.imgur.com/FC1Zfzc.png?1)

This table displays all the functional and taxonomic annotations that were made for this sample. Note that all columns can be sorted in any particular order. 

This table can be exported to a file format of your choice by clicking `Export` on the bottom right. You can even specify the order of the columns of the exported file by ticking off desired columns in that order. File formats can be chosen as desired.

![Imgur](http://i.imgur.com/jcqgSYF.png)

Clicking the `contig_name` for any given sample will bring up the reads that are associated. Further, clicking "Show ORFs" will actually give a graphical representation of the contig with all its ORFS. Hovering over each strip will give information about that ORF.

![Imgur](http://i.imgur.com/PZ9ctH7.png)
![Imgur](http://i.imgur.com/qDZRYG0.png)

#### KEGG, COG, METACYC, and SEED Tables

These tables all display results by their respective `function`, `categories`, and `pathways/reactions`. You can browse the subsections by double clicking any cell on a particular row. 

![Imgur](http://i.imgur.com/WVMsopd.png?1)

And you can navigate through different levels of results, to dive into more specific functions, categories, or pathway/reactions with each database.

![Imgur](http://i.imgur.com/WVMsopd.png?1)

Alternatively, you can simply manipulate the `level` ticker on the bottom to display different data hierarchies without having to open up a new window.

![Imgur](http://i.imgur.com/8YUoKTp.png)

#### Comparative Analysis

But we didn't just stop there. The real slick thing about this GUI is the 'comparative' part. Remember everything that was mentioned in [KEGG, COG, METACYC, and SEED Tables]([Imgur](http://i.imgur.com/8YUoKTp.png))?

That can now be done with multiple samples. To begin, tick off `Comparative Mode` on the top left of the `Results` page, and then press the `Select Samples` button.

![Imgur](http://i.imgur.com/Aqm32j4.png)

In this dialog, tick off the samples you want to view. SHAZZAM! 

![Imgur](http://i.imgur.com/lAcA45V.png?1)

You now have a way to visualize KEGG, COG, and METACYC results in both a hierarchal view within one window, or by a level-by-level, window-by-window basis.

![Imgur](http://i.imgur.com/KbKeo6m.png?1)
![Imgur](http://i.imgur.com/7nSaWaK.png?1)

Furthermore, all functionality that exists for one table still exists for multiple tables - you can still export, and search on these tables.

This essentially enables the user to delve as deep as they wish into the information that each reference database can provide - on a sample-by-sample, or level-by-level basis.

These features described concludes a basic description of some of the abilities of this pipeline. Many features, such as a MEGAN-like tree viewer are currently still being ironed out and tested, and may make their way into future releases.

An example of installation, startup and usage of MetaPathways using this GUI can be found [here](#metapathways-gui-example).

## Examples
###### [Sample Input/Output](#sample-inputoutput)
###### [Tutorials, Use Cases and Demonstrations](#tutorials-and-use-cases-1)

#### Sample Input/Output
You may find sample input and output files at [here](https://www.dropbox.com/home/Public/MetaPathways2/demo).

#### Tutorials and Use Cases
Here we will be putting some MetaPathways v2.0 cases and tutorials. These will focus on:
##### Obtaining different protein sequence databases
##### Setting up multiple grids
##### Using the Knowledge Engine data structure for annotation query
##### Data Export
##### Downstream Analysis
##### MetaPathways GUI example

In this example we will walk a MacOSX user from the setup of MetaPathways to a single full pass of the pipeline. We shall be using a Regression Test, the input files for which can be found [here](https://github.com/kishori82/metapathways2/tree/master/regtests).

1. Setting up MetaPathways


Given a completely fresh install of MetaPathways, MetaPathways will prompt user to provide any resources MetaPathways lacks for a complete run.
![MP_SETUP](http://i.imgur.com/szfDVvL.png)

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

## Known Issues and Support
* If there are spaces in paths, the GUI and Python code may break. For now, please ensure there are no spaces in your paths.
* The Windows version is unable to drive the Python codebase.
* It is not recommended that the users attempt to use MLTreeMap with this version of MetaPathways released. A better revision is currently in development, and pipeline stages that involve it in this version may be broken.
* Please file bug reports under the [issues](https://github.com/nielshanson/mp_tutorial/issues) section of the github page.

## Releases

* MetaPathways v1.0
* MetaPathways v2.0

## References

* Hanson, N. W., Konwar, K. M., Hawley, A. K., Altman, T., Karp, P. D., & Hallam, S. J. (2014). Metabolic pathways for the whole community. BMC Genomics, 15(1), 619. 

* Konwar, K. M., Hanson, N. W., Pagé, A. P., & Hallam, S. J. (2013). MetaPathways: a modular pipeline for constructing pathway/genome databases from environmental sequence information. BMC Bioinformatics, 14, 202. 

* Hanson, N. W., & Hallam, S. J. (n.d.). MetaPathways v2 . 0 : A master-worker model for environmental Pathway / Genome Database construction on grids and clouds, (5).

* Pruitt, K. D., Tatusova, T., & Maglott, D. R. (2005). NCBI Reference Sequence (RefSeq): a curated non-redundant sequence database of genomes, transcripts and proteins. Nucleic Acids Research, 33(Database issue), D501–4. 

* Karp, P. D., Paley, S., & Romero, P. (2002). The Pathway Tools software. Bioinformatics (Oxford, England), 18 Suppl 1, S225–32. 

* Stark, M., Berger, S. a, Stamatakis, A., & von Mering, C. (2010). MLTreeMap--accurate Maximum Likelihood placement of environmental DNA sequences into taxonomic and functional reference phylogenies. BMC Genomics, 11, 461. 

* D. Hyatt, G.-L. Chen, P. F. Locascio, M. L. Land, F. W. Larimer, and L. J. Hauser, “Prodigal: prokaryotic gene recognition and translation initiation site identification.” BMC Bioinformatics, vol. 11, p. 119, 2010.