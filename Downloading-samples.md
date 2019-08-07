Downloading public data from the NCBI & ENA databases has never been easier! See our [download fastq](https://github.com/vanheeringen-lab/snakemake-workflows/tree/master/workflows/download_fastq) workflow.

### Best practices
#### Parallel downloads
Whether you are downloading 1 or 100 samples, downloading will (generally) be bottle-necked by your provider's download speed, not by your computing power. After a download is successful, the file (a SRA), will need to be dumped. This dumping is a compute intensive process. Therefore we generally want to reserve only one thread for downloading, and the rest for the dumping process. We defined a snakemake resource *parallel_downloads*, which controls the amount of parallel downloads at one time, e.g.;

`snakemake --cores 25 --resources parallel_downloads=1`

#### Downloading with ascp
ascp is a downloading protocol that allows for (sometimes much) faster speeds. If you have ascp installed you can make the workflow download through this protocol. You can specify the path to the binary in the config.yaml by key ascp_path and the ascp key in the config by key ascp_key. Or you could simply append the config on the command line, e.g.;

`snakemake --config ascp_key=$HOME/.aspera/connect/etc/asperaweb_id_dsa.openssh ascp_path=$HOME/.aspera/connect/bin/ascp`

See this [gist](https://gist.github.com/mfansler/71f09c8b6c9a95ec4e759a8ffc488be3) for easy installation of ascp.

#### Downloading many samples
Before the pipeline starts downloading it will first determine whether the samples are paired-end or single-end. This is done by doing two requests per sample with the ncbi tools. Unregistered accounts can only make 3 requests per second. This means that initialization takes +/- 0.66s per sample. If you are an extremely impatient person like me, you can up these numbers a with a [ncbi api key](https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/) (their default one allows 10 request p/s). You can set the variables *ncbi_key* and *ncbi_requests* accordingly in the config.yaml, or on the command line, e.g.;

`snakemake --config ncbi_key=123456789 ncbi_requests=10`
