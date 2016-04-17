Youtube video tutorial: [Downloading and installing PrimerMiner!](https://www.youtube.com/watch?v=bpFMJbu-18Q) 2:16

## Download Primer Miner

Download the latest PrimerMiner version from the [releases](https://github.com/VascoElbrecht/PrimerMiner/releases)! PrimerMiner is an R package, the R software can be [download here](https://www.r-project.org/).

## Installing required packages and PrimerMiner

From within R, you can first install the packages PrimerMiner is depended on: `install.packages(c("bold", "XML", "rentrez", "seqinr", "devtools"), dependencies=T)`

To install PrimerMiner, run `install.packages("path_to_file", repos = NULL, type="source")`

Load the package with `library("PrimerMiner")`.

You find al the commands and an executable example in the folder Sample_Data in the package data! Give it a try to familiarize you with the software and verify that it download data and works well.