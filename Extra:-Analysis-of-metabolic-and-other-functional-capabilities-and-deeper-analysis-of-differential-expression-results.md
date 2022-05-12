
# Method
I have analysing the read counts from the Htseq output files for the two cultures, mineral and continuous and documented which gene id's that has a remarkably high gene expression compared to the rest. 
The reason of doing so is to compare my findings with what was found in the study. I am interested in finding out if the counts in Htseq show the same results as the differential expression analysis does and if the findings are similar to that of the study.

Htseq gave 5 output file containing two columns. The fist was the identified gene id and the second was the nr of reads that mapped to that gene. I have manually looked through the output and noted done genes that I will investigate further.

# Results and discussion

## Read counts
Below I present the gene id's with highest count and the description associated to the particulare gene as indicated by prokka.
### Continious culture
3 read count files  represents the continious culture. 

`ANGAOLMJ_00144 - COG1032 Bacteriochlorophyllide d C-12(1)-methyltransferase`
`ANGAOLMJ_00302 - succinyl coa synthease`
`ANGAOLMJ_00304 - aconitate hydratase`
`ANGAOLMJ_00369 - aconitate hydratase`
`ANGAOLMJ_00658 - Tyrosine recombinase XerC`
`ANGAOLMJ_00661 - COG0542 Negative regulator of genetic competence ClpC/MecB`
`ANGAOLMJ_01263 -  cbb3 typ cytochrome oxidase, subunit c`
`ANGAOLMJ_01603  15113 - cbb3 tyoe chromosome type oxidase to expressed`
`ANGAOLMJ_01848  10432 - cythochrome c class 1`
`ANGAOLMJ_02412  - Threonine-tRNA ligase`

Higher expression of the locus tag ending with above (expression found in HTSeq result). Description was found in annotation prokka with reference proteome. Example 1263 was highly expressed in ERR2036629 continious sample and the function of this gene is to reduce electron acceptor oxygen (christel et al).

### Mineral culture

`ANGAOLMJ_02328  SsrA-binding protein `
`ANGAOLMJ_02319  46464 - 3D-(3,5/4)-trihydroxycyclohexane-1,2-dione hydrolase`
`ANGAOLMJ_02318  12360 - Ketol-acid reductoisomerase (NADP(+)) `
`ANGAOLMJ_02228  60866 - Pyruvate ferredoxin oxidoreductase `
`ANGAOLMJ_02156  18187 - ResB protein required for cytochrome c biosynthesis `
`ANGAOLMJ_01848  126150 - Cytochrome c class I`
`ANGAOLMJ_00698  26300 - Isocitrate dehydrogenase (NAD+)`
`ANGAOLMJ_00584  177355 - Chaperonin GroEL`
`ANGAOLMJ_02328  16716 - SsrA-binding protein`
`ANGAOLMJ_02319  46464 - 3D-(3,5/4)-trihydroxycyclohexane-1,2-dione hydrolase`






in study they find higher gene expressson for oxidative stree respons genes. As did i find cbb3 in coninuous culture increased.