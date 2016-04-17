**Youtube video tutorial:** [Making alignments with Geneious](https://www.youtube.com/watch?v=EcdTxGmcsEM)

PrimerMiner has batch downloaded and processed sequence data, now its time to take the OTU consensus sequences and make an alignment. This is required for visualisation and primer evaluation with PrimerMiner as R does not hold powerful DNA alignment tools and manual editing of data is often required.
The visualizations generated with PrimerMiner can be used to manually find the best primers (we don't believe that this can be solved well with software, you know exactly what you want and software is to inflexible). You can also use the consensus sequences for primer design with other programs like primer3 etc. but we recommend a manual approach.

There are different possibilities / and software to generate alignments. We recommend using Geneious with a map to reference approach to a mitochondrial reference consensus sequence generated with the downloaded mitochondrial genomes.

## Mapping reads to reference with Geneious

From each Group folder, import the OTU consensus files (`Group_name_all_cons_cluster_Majority.fasta`) and mitochondrial reads (Group_name_mito.fasta) into Geneious. We recommend using the [MAFFT plugin](http://www.geneious.com/plugins/mafft-plugin) to make an alignment of the mitochondrial COI sequences and extract the consensus sequence from that alignment with a 25% threshold.

The reads can then be mapped against the mitochondrial reads using `Map to reference` with `High Sensitivity / Medium` and 0-3 fine tuning. You might have to try out a few settings for your dataset, to get an alignment as accurate as possible. 
Identify your region of interest by searching for the primer binds (Fror example LCO / HCO) and extract the complete regoin (without the consensus sequence).

Additionally you want to remove any gaps in the extraction by manual editing or `Tools` -> `Strip Alignment Columns...` with `Strip Alignment Columns with: at least 95-99% gaps`. However be careful to not remove flanking regions from your alignment! Should flanking regions still be removed with a 99% threshold, you might have to divide your alignment into several parts and stitch them together afterwards (e.g. with mapping all of them again to the reference consensus or copy pasting them in the fasta file). 

Once you have a gap free alignment of all sequences, you can save it as a fasta file with `File` -> `Export` -> `Selected Documents...` -> `FASTA (.*fasta)`. Make sure to export missing ends as gaps (-) and do not wrap sequences! Repeat this process for all groups and make sure that sequences between groups are aligned / the same region was extracted. Otherwise the visualisation will not work and sequences between groups are not comparable.


