Downloading public data from the NCBI & ENA databases has never been easier! See our [download fastq](https://github.com/vanheeringen-lab/snakemake-workflows/tree/master/workflows/download_fastq) workflow.

### Best practices
#### Filetype extensions and paired-end suffix
People and tools have different preferences for storing their data. One of these differences is how to name the fastq.gz files. Some people/tools prefer `fastq.gz`, while others prefer `fq.gz`. The pipeline by default names files with the fastq.gz extension. However if you prefer to change this you can set the variable *fqsuffx* accordingly in the config.yaml, or on the command line.

The same goes for paired-end suffix conventions. Some people prefer for instance `sample_pass_1`, whilst others prefer `sample_R1`. The default is with `pass_1`, however you can change this by setting variables *fqext1* and *fqext2* in the config.yaml, on on the command line.

`snakemake --config fsuffix=fastq fqext1=pass_1 fqext2=pass_2  # default settings`

`snakemake --config fsuffix=fq fqext1=R1 fqext2=R2             # custom settings`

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
