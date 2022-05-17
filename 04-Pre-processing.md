# Method
Trimmomatic was the software that I used for processing of the RNA reads (1). The software allowed trimming of the reads with regards to the command that I specified. In the command I specified LEADING:3 TRAILING:3 SLIDINGWINDOW:1:3 MINLEN:36. I chose these based on a manual and had to try a few combinations to fit the needs of the RNA reads that was in need of trimming (2). Once the preprocessing had been preformed their quality was acessed using fastqc as in the previous step and it was validated wehter more trimming was needed and if the leading, trailing, slidingwindow and minlen option had to be changed.    

# Result and discussion
The results was better quality of the reads were the tails of the reads improved the most after trimming. If I had more time I would consider trimming a bit more of the lead of some reads. However, as mentioned in the discussion of the quality assessment to much trimming can cause further analysis to be less informative because when reads are trimmed information will be lost (3). 
The output from trimmomatic was 20 fasta.gz files, 2 for each input file. The files were named uo or po for unpaired respectivly paired output and marked with 1 or 2 where 1 refered to what input was given. 

## Questions

How can this affect your future analysis and results? 

When trimming the raw reads to receive higher quality of the reads, some reads will of course be lost. This can cause that the library of reads doesn’t fully represent the gene expressions. Some reads which aren’t highly expressed will not be represented in the data and can be discarded in the believe that they were caused by noise. Discarding reads can cause that the differential expression doesn’t represent the reality. This since the counts will not represent the true values but rather the reads with quality over the specified threshold (Q20). The good things about trimming is that the quality is improved and this will be beneficial when mapping because low quality reads may map incorrectly and bias the result. (3)  

How is the quality of your data after trimming? 

The quality after trimming is good because the positions with low quality has been discarded. In FastQC analysis the reads appear within the green area/yellow meaning that they meet the quality requirements. 

What do the LEADING, TRAILING and SLIDINGWINDOW options do? 

These options are used to specify how the trimming should be carried out. Specifying leading as an option will cut bases from the start of the read, assuming that they are below the quality threshold that is specified subsequent to leading. Trailing will do the same but from the opposite direction, meaning that trimming will start from the end of the read instead. The slidingwindow option will be caried out from the 5’ end and trim the read once the average quality of the reads covered no longer exceeds the quality threshold.(1)


***
# References
(1) [TrimmomaticManual_V0.32.pdf](https://github.com/NellieHenriksson/GenomeAnalysis/files/8632465/TrimmomaticManual_V0.32.pdf)


(2) ”USADELLAB.org - Trimmomatic: A flexible read trimming tool for Illumina NGS data”. Åtkomstdatum 03 maj 2022. http://www.usadellab.org/cms/?page=trimmomatic.

(3) Lecture RNA-seq Mapping DE analysis, Elina Immonen 2022-04-28
(3) Lecture RNA-seq_Mapping_DEanalysis_El-2022 Genome Analysis, Elina Immonen, 2022-04-28


