# MetaPathways v2.0 Wiki

![MetaPathways Logo](http://i.imgur.com/VnHb4Vy.jpg)

## Table of Contents

##### [Overview](#a-overview)

## <a name="a-overview"></a>[Overview](#a-overview)


**MetaPathways v2.0** is a genomic analysis pipeline for the annotation and analysis for environmental sequence information. Version 2.0 has a number of improvements over our previous pipeline, including:
* a **graphical user interface (GUI)** for easier setup and process monitoring
* interactive data **visualization and sub-setting** via a **custom Knowledge Engine data** structure
* a **master-worker model** is implemented task management allowing users to scavenge computational results from a number of worker grids in an ad hoc, asynchronous, distributed network
* **refinements and bug fixes** to the underlying Python code

Technical details of the master-worker algorithm and Knowledge Engine data structures can be found in its associated publication: 
* [Hanson _et al._, _MetaPathways v2.0: A master-worker model for environmental Pathway/Genome Database construction on grids and clouds_, Proceedings of the 2014 IEEE Conference on Computational Intelligence in Bioinformatics and Computational Biology (CIBCB 2014), Honolulu, HI, USA, May 21-24, 2014.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6845516)

## [[Installation]]

MetaPathways v2.0 is distributed as two parts:

1. the [underlying python pipeline code]()
2. the Graphical User Interface (GUI) binaries: [Mac OSX (64-bit)](), [Linux (64-bit)]()

More detailed instructions can be found on the [installation page]().

## Tutorials and Use Cases

Here we will be putting some MetaPathways v2.0 cases and tutorials. These will focus on:
* Obtaining different protein sequence databases
* Setting up multiple grids
* Using the Knowledge Engine data structure for annotation query
* Data Export
* Downstream Analysis
Stay Tuned! In the meantime you may want to check out the repository [mp_tutorial](https://github.com/nielshanson/mp_tutorial/wiki), which contains lots of great information, tutorials, analysis scripts for downstream analysis, and information about environmental sequencing in general.

