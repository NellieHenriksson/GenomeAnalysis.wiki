# Method
This step was performed to recieve the data needed for the differential expression, in other words in this step counting of reads was performed. To do this Htseq count was used. It calculates how many reads that map to a certain feature. Htseq tool considers a gene to be such a feature and is an example of what will be detected using the method. (1)

Htseq count was run using the output from the mapping (bwa), five of these files came in bam format and was run together with a feature file (.gff). The feature file had first been edited by removing all of the nucleotide sequence that it contained.

I sepcified the format to bam (-f), that the reads should be overlaped to features even though it is on the opposit strand (-s), the feature type to be cds (-t) and and attribute to be provided for each feautre ID (-i).  

# Results and discussion
The output from each run is a texfile containing the id's of each gene/sequence investigated together with a number representing how many reads were identified on that gene. The number of reads for the genes varies a lot, some genes has no reads and some has over 200. The number of reads per gene doesn't neccesariy say that much about converage because the length is not specified, neither do one at this point know if there is dupplication of reads causing it to be accounted for several times insted of just once. Neither can one say if the number of read is due to expression level. In the event of a gene having 0 reads, I would argue this would be due to it not expressing anyhting. 

Below I present the gene id's with highest count and the description associated to the particulare gene as indicated by prokka analysis.

### Continious culture
3 read count files  represents the continious culture. 

`ANGAOLMJ_00144 - COG1032 Bacteriochlorophyllide d C-12(1)-methyltransferase`
`ANGAOLMJ_00302 - succinyl coa synthease`
`ANGAOLMJ_00304 - aconitate hydratase`
`ANGAOLMJ_00369 - aconitate hydratase`
`ANGAOLMJ_00658 - Tyrosine recombinase XerC`
`ANGAOLMJ_00661 - COG0542 Negative regulator of genetic competence ClpC/MecB`
`ANGAOLMJ_01263 - cbb3 typ cytochrome oxidase, subunit c`
`ANGAOLMJ_01603 - cbb3 tyoe chromosome type oxidase to expressed`
`ANGAOLMJ_01848 - cythochrome c class 1`
`ANGAOLMJ_02412 - Threonine-tRNA ligase`

### Mineral culture
2 read count files represents the mineral culture.

`ANGAOLMJ_02328  SsrA-binding protein `
`ANGAOLMJ_02319  3D-(3,5/4)-trihydroxycyclohexane-1,2-dione hydrolase`
`ANGAOLMJ_02318  Ketol-acid reductoisomerase (NADP(+)) `
`ANGAOLMJ_02228  Pyruvate ferredoxin oxidoreductase `
`ANGAOLMJ_02156  ResB protein required for cytochrome c biosynthesis `
`ANGAOLMJ_01848  Cytochrome c class I`
`ANGAOLMJ_00698  Isocitrate dehydrogenase (NAD+)`
`ANGAOLMJ_00584  Chaperonin GroEL`
`ANGAOLMJ_02328  SsrA-binding protein`
`ANGAOLMJ_02319  3D-(3,5/4)-trihydroxycyclohexane-1,2-dione hydrolase`

To further investigate how gene expression varies between samples the expression analysis in Deseq must be performed. The results above can to some extent indicate which genes are more highly expressed in the specific culture but to compare between the mineral and continious culture futher analysis must be done. 

## Questions
What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed? 

The distribution varies a lot, some has 0 counts and some has several thousands. Most genes are expressed judging from the fact that most genes has at least a few gene counts. The number of replicates should be at least 3 but preferably over 6 which together with a good sequence depth increase the strength of the differential expression analysis (2).

***
# References
(1) ”HTSeq: Analysing high-throughput sequencing data with Python — HTSeq 0.9.1 documentation”. Åtkomstdatum 27 april 2022. https://htseq.readthedocs.io/en/release_0.9.1/index.html.

(2) Lecture "RNA sequence mapping DE analysis 2022", Elina Immonen, April 28th 2022

