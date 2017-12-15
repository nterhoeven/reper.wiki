# System requirements

## computational resources

reper was developed and tested on Ubuntu 16.04 64bit. 
Using Docker or Singularity it should also be possible to run
reper on various host systems. 

The intended use-case of reper is the analysis of large and complex
(plant) genomes. Since these data sets are quite large, we recommend 
to use an HPC environment or other high CPU and high memory computers.
As orientation: The *Beta vulgaris* data set used in the [Tutorial](https://github.com/nterhoeven/reper/wiki/Tutorial) consists of 23 million
read pairs (a 6x coverage). The whole pipeline runs about ### hours with ### Threads and ### memory.

## dependencies
reper has a few dependencies listed below. Most of them are common bioinformatics tools and 
probably already installed on your system. If you do not want to deal with the setup of the dependencies,
you can use Docker or Singularity.

Requirements for running reper:

| Tool | version | license | citation |
| --- | --- | --- | --- |
| Jellyfish  | 2.2.6 | GPl-3.0 | [1] |
| Trinity | 2.4.0 | BSD 3-clause | [2] |
| cd-hit | 4.6.7 | GPL-2.0 | [3], [4] |
| Bowtie | 2.3.2 | Artistic | [5] |
| samtools | 1.4.1 | MIT | [6] |
| blast+ | 2.2.28 | Public Domain | [7], [8] |
| kmer-filter| 0.03 | MIT | |
| perl5lib-sam | | | |
| perl | | |

Additional dependencies used in the tutorial:

| Tool | version | license | citation |
| --- | --- | --- | --- |
| fastq-dump | | |
| R | | |
| ggplot | | |