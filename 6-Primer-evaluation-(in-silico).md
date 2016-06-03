Primers can be evaluated on any sequence alignment using the function `evaluate_primer()`. Unlike other _in silico_ primer evaluation software (e.g. ecoPCR), PrimerMiner considers:
* **Position** of mismatches (give higher penalties for 3' mismatches, a scoring table hast to be provided in `mm_position`, see folder `primer_scoring` for examples).
* **Type** of mismatch (optional, provide scoring table 'mm_type')
* If two mismatches that are directly **adjacent** each other, their penalties scores are doubled (considering that 2 adjacent mismatches will lead to higher instability, `adjacent = 2`. Set `adjacent = 1` to deactivate this option!). Penalty will increase exponentially with number of adjacent mismatches!
* **N** and **gaps (-)** in the sequence will be considered as missing data by default and no primer penalty score will be calculated. To give penalty scores for gaps & N instead, set `gaps_NA = F` and `N_NA = F` (this will take scores from  `primer_scoring`, as no information over mismatch type is available).

For mismatches / gaps of each sequence to the tested primer a penalty score is given, based on the specified parameters above. The scores for each position as well as the cumulative penalty score for each evaluated sequence are saved in a csv file. These csv files can be imported into R and all primers above a certain threshold (e.g. penalty of above 100) can be considered "not working" or the individual penalty scores can be used for a more detailed statistical analysis.
Notice that primer evaluation is always done for a single primer, not a primer pair. To evaluate how well a primer pair will be working, evaluate the forward and reverse primer individually and add up the penalty scores form both primers.

## How to use evaluate_primer()





