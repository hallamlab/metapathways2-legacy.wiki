# MetaPathways v2.0 Installation

This document details the installation of MetaPathways v2.0

## Obtaining MetaPathways

MetaPathways v2.0 is distributed in two fairly independent parts which can be obtained from the links below:

1. **Python Code** - latest release can be found on the version pages used to perform the pipeline stages.
2. **Graphical User Interface (GUI)** - used to configure and drive pipeline runs, and visualize results.
   - [MetaPathways2.dmg]() (Mac OSX)

## Installing Files

The Python code folder contains all the libraries and reference resources for the pipeline for function properties, and can be install in any directory. In this guide we will default to the user's home directory (~) on typical systems. Reference protein or RNA databases **are not** included in this download due to their *ever growing size*, but advice and details on obtaining databases for this pipeline can be found at [this guide]().

The GUI Code on most OSX distributions can be installed by simply double-clicking on the `MetaPathways.dmg` file and dragging the `MetaPathways.app` application file to the `Applications` directory. 

TODO Unix instructions 

## Configuration

To begin configuration, click on the `MetaPathways.app` application file. The GUI should launch and show a few warning messages about the configuration not being setup. Here you will have to provide the locations of a few resources on your system in order for MetaPathways to function properly:

* Python (>v2.5) (e.g., `/usr/bin/python`)
* Perl (v5) (e.g., `/usr/bin/perl`)
* Location of the MetaPathways Python code (e.g., `/Users/[myusername]/MetaPathways_Python`)
* Location of the BLAST/LAST database directory (e.g., `/Users/[myusername]/sequenceDB`)
* Pathway Tools Executable (e.g., `/Users/[myusername]/pathway-tools/pathway-tools`)

### Tips and Tricks

* On most systems the locations of `python` and `perl` are locatable in the `$PATH` variable. The command `which` can be used on most systems to locate them:
```{bash}
$ which python
/usr/local/bin/python
$ which perl
/usr/bin/perl
```
* If you are looking for the `Terminal` app on OSX, is it usually found in : Applications > Utilities > Terminal.app.
* You should create a folder to store your reference protein databases. In this tutorial we'll use `~/sequenceDB` See the section on Obtaining Reference Sequence Databases for more information.
* The [Pathway Tools software](http://bioinformatics.ai.sri.com/ptools/) by default installs itself in `~/pathway-tools/`, and by default the executable to launch the program is `/Users/[myusername]/pathway-tools/pathway-tools`.

## Pathway Tools Installation

Pathway Tools provides an environment