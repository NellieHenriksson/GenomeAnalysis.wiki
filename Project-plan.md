# Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species
# Leptospirillum ferriphilumT

The main analyses included in this study are:
● De novo assembly of long reads obtained using PacBio sequencing.
● Transcriptomics and differential expression analyses of L. ferriphilum grown in
continuous cultures with ferrous iron and in bioleaching cultures containing
chalcopyrite, an abundant ferric mineral found in biomining environments.

### Anaysis to do
● Genome assembly of PacBio reads.
● Assembly quality assessment.
● Structural and functional annotation.
● Synteny comparison with a closely related genome
● Reads preprocessing: trimming + quality check (before and after)
● Mapping and counting RNA-seq reads, and analysing differential expression.

### Software for analysis

1) For genome assembly (input:DNA) - Canu software (does the quality and preprocessing as well). 11.5 h. 
2) Assembly quality assessment (input:DNA) - MUMerplot (becuase less timeconsuming then Quast)
3) Quality control before (input:RNA) - FastQc
4) Reads pre processing on the RNA - trimmomatic (Output: trimmed RNA)
5) Quality control after (input:RNA) - FastQc
6) For annotation (input:DNA) - Prokka (used in study too)
7) Synteny comparsion (input: DNA from several species) - aligner - BWA (takes 5 h)
8) Mapping and counting RNA seq reads (input: assemble genome DNA and trimmed RNA) -  Htseq (Output: data that will be used for differential expression)
9) Analysing differential expression (input: variables from mapping and counting RNA seq reads) - Deseq2 (R library)

### Input and output data in general
Input: PacBio genome data for DNA and Illumina for RNA
Output: Genome assembly, + data for differential expression. Graphics.

### What happens in each step?
Add more specific data input/output info ex. preprocessed DNA data
