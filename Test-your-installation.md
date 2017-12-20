# Test your installation

After you [installed](https://github.com/nterhoeven/reper/wiki/Installation) reper, you can test the functionality using the provided testdata:

- `cd` to the reper directory
- `cd` to the `test/` subdirectory
- unzip the testdata: `gunzip testdata.gz`
- create reference databases: `docker run --rm nterhoeven/reper configure-refseq` and `docker run --rm nterhoeven/reper configure-REdat`
- start reper: `docker run --rm -v $(pwd):/data nterhoeven/reper kmerCount`.
- grab a coffee. The pipeline will now run for about #### minutes (you can speed this up by increasing the CPU and memory limits in `reper.conf`). 
- At the end, you should get three landscape files (`repeat-landscape_by-*`).
- Check `reper.log` for errors, if you did not get the three result files