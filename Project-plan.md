## Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species
## Leptospirillum ferriphilumT

## The main analyses included in this study are:
● De novo assembly of long reads obtained using PacBio sequencing.
● Transcriptomics and differential expression analyses of L. ferriphilum grown in
continuous cultures with ferrous iron and in bioleaching cultures containing
chalcopyrite, an abundant ferric mineral found in biomining environments.

# Anaysis to do
● Genome assembly of PacBio reads.
● Assembly quality assessment.
● Structural and functional annotation.
● Synteny comparison with a closely related genome
● Reads preprocessing: trimming + quality check (before and after)
● Mapping and counting RNA-seq reads, and analysing differential expression.

# Software for analysis

For genome assembly - Canu software (does the quality and preprocessing as well). 11.5 h 
Assembly quality assessment - MUMerplot (becuase less timeconsuming then Quast)
Quality control before - FastQc
Read pre processing on the RNA - trimmomatic
Quality control after - FastQc
For annotation - Prokka (used in study too)
Synteny comparsion - aligner - BWA (takes 5 h)
Mapping and counting RNA seq reads -  Htseq
Analysing differential expression - Deseq2 (R library)



What softwares would you use?
In what order?
What is input and output data?
What happens in each step?