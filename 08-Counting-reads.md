# Method
This step was performed to recieve the data needed for the differential expression, in other words in this step counting of reads was performed. To do this Htseq count was used. It calculates how many reads that map to a certain feature. Htseq tool considers a gene to be such a feature and is an example of what will be detected using the method. (1)

Htseq count was run using the output from the mapping (bwa), five of these files came in bam format and was run together with a feature file (.gff). The feature file had first been edited by removing all of the nucleotide sequence that it contained.

I sepcified the format to bam (-f), that the reads should be overlaped to features even though it is on the opposit strand (-s), the feature type to be cds (-t) and and attribute to be provided for each feautre ID (-i).  

## Questions
What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed? 


***
## References
(1) ”HTSeq: Analysing high-throughput sequencing data with Python — HTSeq 0.9.1 documentation”. Åtkomstdatum 27 april 2022. https://htseq.readthedocs.io/en/release_0.9.1/index.html.
