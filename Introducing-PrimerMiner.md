## What can PrimerMiner do for you?

PrimerMiner is an R package that batch downloads and processes DNA barcoding sequences from [NCBI](https://www.ncbi.nlm.nih.gov/nuccore/) and [BOLD](https://www.boldsystems.org/) for specified orders or families. It also has powerful visualisation and primer evaluation tools (good alternative to [ecoPCR](http://metabarcoding.org/obitools/doc/scripts/ecoPCR.html)) to test developed primers and existing prime from the literature _in silico_. 

## What PrimerMiner does!

* Downloads sequences of a specific marker from NCBI and BOLD.
* Extracts marker sequences from partial and complete mitochondrial genomes
* Several Orders and / or target Families can be specified
* For each group, the downloaded data is clustered to OTUs using [Vsearch](https://github.com/torognes/vsearch) and the consensus sequences saved.
* OTUs have to be aligned or mapped to reference sequence (i.e. mitochondrial COI consensus), and all gaps in the alignment removed. We recommend using [Geneious](http://www.geneious.com/) for this.
* The aligned sequences can be visualised for several groups using 


## System Requirements and limitations


## Citing PrimerMiner

A preprint will be available end of May on PeerJ PrePrint!
