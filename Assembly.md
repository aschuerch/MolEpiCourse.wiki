# Assembly

+ There are different algorithms for sequence assembly with different characteristics:
    + **greedy**
    + **OLC**
    + **de Bruijn graph**
+ Quality of genome assembly can be assessed with specialized programs (e.g. QUAST) with or without reference genomes
+ Given a set of contigs, each with its own length, the **N50** length is defined as the shortest sequence length at 50% of the genome
+ **L50** is defined as the smallest number of contigs whose length sum produces N50
+ **Total length** of all contigs must be close to expected genome size