# Download reference genomes from NCBI

+ Reference sequences (incl. many pathogen genomes) are available at [NCBI's refseq database] (https://www.ncbi.nlm.nih.gov/refseq/)
+ Programmatically down-loadable with `wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/[Species]/`
+ `wc [filename]` gives information on size
+ `grep pattern [filename]` selects lines in files that match patterns


### Exercise:
Download the M.tuberculosis reference genome with:

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Mycobacterium_tuberculosis/reference/GCF_000195955.2_ASM19595v2/GCF_000195955.2_ASM19595v2_genomic.fna.gz`

From the file, find out how big the genome is.
