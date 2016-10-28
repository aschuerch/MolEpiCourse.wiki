# FASTQ file format

+ There is no standard file extension for a FASTQ file, but .fq and .fastq are commonly used
+ A FASTQ file normally uses four lines per sequence.
+ Line 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a FASTA title line).
+ Line 2 is the raw sequence letters.
+ Line 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
+ Line 4 encodes the quality values for the sequence in Line 2, and must contain the same number of symbols as letters in the sequence.
+ A FASTQ file can be viewed with `head filename` and `tail filename`
+ Lines can be counted by `wc filename`

### Exercise:
Calculate the theoretical coverage of the _M. tuberculosis_ genome (4.3Mb) of each sample with the formula 

`coverage = (read count * read length ) / total genome size`