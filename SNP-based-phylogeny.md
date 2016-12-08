# SNP-based phylogenies

+ Single nucleotide polymorphisms can be identified by mapping reads to a reference genome
+ Parameters for the analysis have to be selected based on expected outcomes for this organism
+ Concatenation of SNPs helps to reduce analysis volume

+ Phylogenetic trees can be annotated with a bracket syntax in [Newick format](https://en.wikipedia.org/wiki/Newick_format)


### Exercise: 
Go to `https://cge.cbs.dtu.dk/services/CSIPhylogeny/`

Upload the reference genome and all read files

Use the following input parameters:
+ Minimum depth at SNP positions: 0
+ Relative depth at SNP positions: 10
+ Minimum distance between SNPs (prune): 1000
+ Minimum SNP quality: 30
+ Minimum read mapping quality: 25
+ Minimum Z-score: 3.29

Put your e-mail address in the respective field

**After the end of the analysis, download the newick file and save it to your work folder**

You can view the phylogeny by opening it in Dendroscope.
What kind of transmission patterns are supported by the SNP tree?
