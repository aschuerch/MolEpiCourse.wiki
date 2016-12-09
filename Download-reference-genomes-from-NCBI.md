# Download reference genomes from NCBI

+ Reference sequences (incl. many pathogen genomes) are available at [NCBI's refseq database] (https://www.ncbi.nlm.nih.gov/refseq/)
+ Programmatically down-loadable with `ftp` (file transfer protocol)
+ `wc [filename]` gives information on size
+ `grep pattern [filename]` selects lines in files that match patterns


### Exercise:
Download the M.tuberculosis reference genome with:

`ftp ftp.ncbi.nlm.nih.gov`

After the prompt for user (`anonymous`) and password (your email address), type

`cd /genomes/refseq/bacteria/Mycobacterium_tuberculosis/reference/GCF_000195955.2_ASM19595v2`

`get GCF_000195955.2_ASM19595v2_genomic.fna.gz`

To close the program, type

`bye`

Extract the file by typing

`gunzip GCF_000195955.2_ASM19595v2_genomic.fna.gz`

Find out how big the genome is.
