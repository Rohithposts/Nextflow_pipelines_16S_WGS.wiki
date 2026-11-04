Welcome to the WGS Pipeline page from the Nextflow_pipelines_16S_WGS wiki!

Some important points to be kept in mind when running the 16S Pipeline:

1) Metaphlan3, a slightly older version is used in this pipeline. This was done as it requires a relatively smaller sized database, as opposed to a 40 GB dataabse for metaphlan4. This was more feasible for more devices of different storage spaces.

2) In the given pipeline, for all the FASTQ Files, Metaphlan analysis is done at the species level.

3) An active internet conenction is required when running the pipeline as the pipeline downloads reference databases and downloads many conda based tools.