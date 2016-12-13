#Pangenome analysis

+ The microbial pangenome is the union of genes shared by genomes of interest
+ Roary is a pipeline to determine genes of the pangenome
+ An excellent step-by-step tutorial can be found [here](https://github.com/microgenomics/tutorials/blob/master/pangenome.md)

###Exercise
Extract genes recB, rubA and dnaA from two genomes.

For this, we need to find gene names in the annotation files with grep:
http://swcarpentry.github.io/shell-novice/07-find/

Align them pairwise at http://www.ebi.ac.uk/Tools/psa

If they match, mark them as present (1) in goo.gl/VTaHkI, else mark the gene that differs or is absent as 0.

###Exercise
Open phandango in Chrome, [http://jameshadfield.github.io/phandango/](http://jameshadfield.github.io/phandango/)

Drop file `accessory_binary_genes.fa.newick` and then file `gene_absence_presence.csv`