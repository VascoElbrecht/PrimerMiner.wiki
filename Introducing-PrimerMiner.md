## What can PrimerMiner do for you?

PrimerMiner is an R package that batch downloads and processes DNA barcoding sequences from [NCBI](https://www.ncbi.nlm.nih.gov/nuccore/) and [BOLD](https://www.boldsystems.org/) for specified orders or families. It also has powerful visualisation and primer evaluation tools (good alternative to [ecoPCR](http://metabarcoding.org/obitools/doc/scripts/ecoPCR.html)) to test developed primers and existing prime from the literature _in silico_. 

## How PrimerMiner works!

* Downloads sequences of a specific marker from NCBI and BOLD using `batch_download()`.
* Extracts marker sequences from partial and complete mitochondrial genomes
* Several Orders and / or target Families can be specified
* For each group, the downloaded data is clustered to OTUs using [Vsearch](https://github.com/torognes/vsearch) and the consensus sequences saved.
* OTUs have to be aligned or mapped to reference sequence (i.e. mitochondrial COI consensus), and all gaps in the alignment removed. We recommend using [Geneious](http://www.geneious.com/) for this.
* The aligned sequences can be visualised for several groups using `plot_alignments()`
* Using a alignment of sequences, primers can be `evaluate_primer()` based on missmatches (Not jet implemented!)

## System Requirements and limitations
* PrimerMiner uses [Vsearch](https://github.com/torognes/vsearch) for sequence clustering and thus only works with linux based systems. The package comes bundled with Vsearch and was tested on MacOSX (should also work on linux based systems, but this was not tested).
* Does not work on Windows based operating systems!
* Requires an (fast) internet connection and installation of R
* PrimerMiner might not download data for groups higher than Family level, as i.e. Genus names can match several groups and thus PrimeMiner does not know which to download.

## Citing PrimerMiner

A preprint will be available end of May on PeerJ PrePrint!