# Tutorial 
This is a tutorial which leads through the process of analyzing the repeat content of the sugar beet *Beta vulgaris*. 

## Setting up
First, we need to get reper and the test data. 
```
git clone #####
docker pull #####
```
Move to the tutorial directory
```
cd reper/tutorial/
```
Here we find a prepared reper config file (`reper.conf`). We now have to  download the sequencing data from sra.
The easiest way to do this is using `fastq-dump` from the `sratools` package:
```
fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files SRR952972
```
With the settings specified in the config file, the analysis requires ### threads and ### memory and runs about ### hours.

## start reper
With everything set up we can now start reper:
```
docker run --rm ##### kmerCount
```
Now it is time to grab a coffee and let reper do the work.

## analyzing the results
When reper finished successfully, you will find the following important files:
- repeat-landscape-by-*
  These files contain an overview of the repeats found, their assigned class and estimated part of the genome size.
- Trinity.fasta
  This file contains all repeat sequences found
- Trinity.fasta.exemplars.classified
  This file contains the representative exemplar sequences for each cluster along with the classification

With the R script (`plot-landscape.R`) provided in the `scripts` subdirectory of reper, you can generate nice visualizations of the repeat landscape. Note, that this uses the library ggplot.

