# Quick start

This is the tl,dr page. It shows you how to use reper with a plant data set via docker.

## Installation
1) download reper
```
git clone https://github.com/nterhoeven/reper.git
```
2) get the docker container
```
cd reper
docker build .
# or 
docker pull nterhoeven/reper
```
## prepare the run

1) edit `reper.conf` to include the following info:
```
READS1='reads.fastq'  # the paired end sequencing reads
READS2='mates.fastq'
COVERAGE='10'         # the genomic coverage sequenced
READLENGTH=100        # the average read length

MAXTHREADS=20         # the maximum CPU threads allowed
MAXMEMORY='20G'       # the maximum memory allowed
```
2) prepare the databases (since we are working on a plant data set here, we can use the defaults)
```
docker run --rm nterhoeven/reper configure-refseq
docker run --rm nterhoeven/reper configure-REdat
```

## run reper
Now it is time to start the reper pipeline:
```
docker run --rm -v $(pwd):/data nterhoeven/reper kmerCount
```

## results
The resulting repeat landscape is summarized in the three `repeat-landscape*` files. 
You can use the R script `plot-landscape.R` (needs ggplot2) to create two plots of the results.