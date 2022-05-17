# Notes on methods in study
Methods as in the study (I will not perform the first parts of culturing)
DNA extraction: 
Leptospirillum ferriphilum was grown with iron as electron donor and the DNA for sequencing was isolated using and extraction kit called Qiagen.
RNA and protein isolation:
continuous cultivation of Leptospirillum ferriphilum was followed by Leptospirillum ferriphilum  being cultured in bioleaching flask. 
DNA sequencing and genomic analyses:
Genomic DNA was sequences using PacBio SMRT cells. In my methods I will be using Canu for genome assembly. An assembly was performed and the larger contig was investigated. The quality of the assembly will be assessed using MUMerplot. Prokka is used for genome annotating for investigating sequences which are protein encoding. Functional annotation using related genomes. Again used prokka to search for the best hits wth an E value over 10^9. Used annotation tools for functionalities.
RNA seq and transcript analysis:
Illumina was applied for library preparation and HiSeq2500 was used for pair end sequencing and resulted in 5 samples of Leptospirillum ferriphilum. Raw reads of RNA is the input for timmomatic where they are being preprocessed. Quality of the raw reads of RNA will be investigated both prior to and after proprocessing of reads, this will be performed using FastQC. These preprosecced reads are then to be mapped (I will be using HtSeq). After these have been mapped, analysis of differential expression was performed using Deseq2 which is a library in R and gave raw counts. 
Proteomics and protein identification:
Mass spectrometry was performed and recorded using a software called Xcalibur and then proteins were identified using Andromeda and LFQ algorithm. Fasta protein was the output here.


# References
(1) Christel, Stephan, Malte Herold, Sören Bellenberg, Mohamed El Hajjami, Antoine Buetti-Dinh, Igor V. Pivkin, Wolfgang Sand, Paul Wilmes, Ansgar Poetsch, och Mark Dopson. ”Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT”. Applied and Environmental Microbiology 84, nr 3 (17 januari 2018): e02091-17. https://doi.org/10.1128/AEM.02091-17.