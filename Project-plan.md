# Aim of project 
The aim of the project is to reproduce the findings of the study “Multi-omics Reveals the Lifestyle of the Acidophilic, MineralOxidizing Model Species Leptospirillum ferriphilumT” ( Stephan Christel,a  Malte Herold,b Sören Bellenberg,c Mohamed El Hajjami,d  Antoine Buetti-Dinh,e,f Igor V. Pivkin,e,f Wolfgang Sand,c,g,h Paul Wilmes,b Ansgar Poetsch,d,i  Mark Dopsona, 2017). The aim of the study was to obtain a high-quality reference of a complete genome of the Leptospirillum ferriphilum species. The interest of obtaining the whole circular genome of the species was to enable further analysis of the metabolic properties and evolutionary relationships of Leptospirillum ferriphilum with other Leptospirilli species and acidophiles.
Leptospirillum ferriphilum is part of the Leptospirillum genus, as is two other groups and they are all gram-negative bacteria. Leptospirillum ferriphilum gain energy via oxidation of ferrous iron and is thereby obligate aerobe.
With a complete closed genome one hope to reveal answers to questions about Leptospirillum ferriphilum metabolic properties and evolutionary relationship. Here follows some examples. What is the mechanism for nitrogen fixation and what mechanisms does Leptospirillum ferriphilum have which enables it to survive at low pH? What are the chemical and biological metal resistance strategies and how are they implemented? How does Leptospirillum ferriphilum handle the consequences of the oxidative stress that they perform? The full genome will hopefully enable understanding of how cell attachment to metal surface is possible on a genetic stage. As this is of interest to optimize bioleaching operations. 

# Analysis to be performed 
### Stepwise outlook of analysis
1) For genome assembly (input:DNA) - Canu software (does the quality and preprocessing as well). 11.5 h. 
2) Assembly quality assessment (input:DNA) - MUMerplot (becuase less timeconsuming then Quast)
3) Quality control before (input:RNA) - FastQc
4) Reads pre-processing on the RNA - trimmomatic (Output: trimmed RNA)
5) Quality control after (input:RNA) - FastQc
6) For annotation (input:DNA) - Prokka (used in study too)
7) Synteny comparison (input: DNA from several species) - BLAST
8) Mapping - aligner - BWA (5h)
9) Counting RNA seq reads (input: assemble genome DNA and trimmed RNA) - Htseq (Output: data that will be used for differential expression)
10) Analysing differential expression (input: variables from mapping and counting RNA seq reads) - Deseq2 (R library)

In figure 1 below the input and output is specified for the different tasks of the project. 
![2022 04 07_GA_flow](https://user-images.githubusercontent.com/98015150/162140448-2a59b1a9-f05e-407b-8419-a3eafcc4284f.jpg)


Figure 1. Workflow of input and output data

### Time bottlenecks
One example of a time-consuming analysis is the genome assembly which is evaluated to take 11.5 hours, and it will therefore be conducted early in the process. Another time-consuming analysis is the synteny comparsion performed using BWA which takes about 5 hours. The mapping and counting of RNA sequence reads that is need for the differential expression takes about 8 hours using Htseq and this is considered in the time plan.

### Input and output data in general
Input: PacBio genome data for DNA and Illumina for RNA
Output: Genome assembly and data for and after differential expression. Graphics.

### What happens in each step?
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

# Time frame 
The projectplan specifies the event from the 29th of march til the 18th of may, which is the last day of the project. Changes to the current plan may occur at a later state.
Schedules of project plan is available.
![2022 03 29_GA_scheme](https://user-images.githubusercontent.com/98015150/160580051-ce525fbb-8998-4ab9-9c1b-99f9be46dd80.jpg)

Table 1. Tasks to be performed with time-consuming tasks specified.

![2022 03 29_GA_week](https://user-images.githubusercontent.com/98015150/160580091-85dce11d-c730-4046-8faf-887b9e2345c1.jpg)

Table 2. Weekly planer for the project.
# Data
I will be storing large amounts of data both DNA and RNA type and for several Leptospirillum ferriphilum species. My aim is to store it as csv files and fasta format to have common grounds of the data that I am using, also FASTQC is a handy text format when checking quality and using the software that I have decided to use. This may take up a large storage space and therefor I use Uppmax, linux to store the data and perform my analysis.
SRA accession number is NZ_JPGK00000000.1

## Data organization

The different data types are stored in different folders for raw DNA, reference, raw RNA and trimmed RNA data. All are is fasta.qz format and fastq exept for thhe reference genom which is in fasta format. The fastq has quality measures in the files. The reference genome is a nucleotide sequence of L ferrilium and i linear DNA with the Genbank ID: OBMB01000001.1

In folder DNA_raw_data there are six files
In folder reference there are one file containing the reference genome.
In folder RNA_raw_data there are ten files , 5 times 2 of each identifier called *_1 and *_2.
In folder RNA_trimmed there are 40 files which has are preprocessed already.

# Further analysis
In the time frame I have put aside some time for further analysis which are not required to pass the course. Further analysis would include:
Assembly refinement and using other softwares for comparsion, annotation refinement, analysing function and metabloic capabilities, comparative genomics (from synteny further analyse a common gene), identification of other sequences in the genome and possibly deepend analysis of differential expression output.

