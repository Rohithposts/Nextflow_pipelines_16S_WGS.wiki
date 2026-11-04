Welcome to the 16S Pipeline page from the Nextflow_pipelines_16S_WGS wiki!

Some important points to be kept in mind when running the 16S Pipeline:

1) The pipeline feeds the most frequently detected primer(s) to qiime cutadapt, which, in some cases, might not be the primer pair in mind. It also created a txt file listing how many detections for all primers were observed. 
The python re.search() function was used for this process.

2) Since the primers are already trimmed off usign qiime cutadapt, all the input numeric values for qiime dada2 are 0.

3) The SILVA Database used for taxonomy classification is the full-length,uniform SILVA_144_SSURef_NR99 classifier from the official SILVA Database.

4) An active internet conenction is required when running the pipeline as the pipeline downloads reference databases and downloads many conda based tools.
