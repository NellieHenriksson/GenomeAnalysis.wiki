# Aim of project 
The aim of the project is to reproduce the findings of the study “Multi-omics Reveals the Lifestyle of the Acidophilic, MineralOxidizing Model Species Leptospirillum ferriphilumT” (1). The aim of the study was to obtain a high-quality reference of a complete genome of the Leptospirillum ferriphilum species. The interest of obtaining the whole circular genome of the species was to enable further analysis of the metabolic properties and evolutionary relationships of Leptospirillum ferriphilum with other Leptospirilli species and acidophiles.
Leptospirillum ferriphilum is part of the Leptospirillum genus, as is two other groups and they are all gram-negative bacteria. Leptospirillum ferriphilum gain energy via oxidation of ferrous iron and is thereby obligate aerobe.
With a complete closed genome one hope to reveal answers to questions about Leptospirillum ferriphilum metabolic properties and evolutionary relationship. Here follows some examples. What is the mechanism for nitrogen fixation and what mechanisms does Leptospirillum ferriphilum have which enables it to survive at low pH? What are the chemical and biological metal resistance strategies and how are they implemented? How does Leptospirillum ferriphilum handle the consequences of the oxidative stress that they perform? The full genome will hopefully enable understanding of how cell attachment to metal surface is possible on a genetic stage. As this is of interest to optimize bioleaching operations. 

# Analysis to be performed 
### Stepwise outlook of analysis
1) For genome assembly (input:DNA) - Canu software (does the quality and preprocessing as well). 11.5 h. 
2) Assembly quality assessment (input:DNA) - Quast
3) Quality control before (input:RNA) - FastQc
4) Reads pre-processing on the RNA - trimmomatic (Output: trimmed RNA)
5) Quality control after (input:RNA) - FastQc
6) For annotation (input:DNA) - Prokka (used in study too)
7) Synteny comparison (input: DNA from several species) - BLAST
8) Mapping - aligner - (input: RNA on annotated DNA) - BWA (5h)
9) Counting RNA seq reads (input: assembled genome DNA and trimmed RNA) - Htseq (Output: data that will be used for differential expression)
10) Analysing differential expression (input: variables from mapping and counting RNA seq reads) - Deseq2 (R library)

In figure 1 below the input and output is specified for the different tasks of the project. 

![2022 04 21_GA_flow](https://user-images.githubusercontent.com/98015150/164389561-a4eff6d4-dada-4927-8e38-4087b8fc0a49.jpg)



Figure 1. Workflow of input and output data

### Time bottlenecks
One example of a time-consuming analysis is the genome assembly which is evaluated to take 11.5 hours, and it will therefore be conducted early in the process. Another time-consuming analysis is the mapping performed using BWA which takes about 5 hours. The mapping and counting of RNA sequence reads that is need for the differential expression takes about 8 hours using Htseq and this is considered in the time plan.

### Input and output data in general
Input: PacBio genome data for DNA and Illumina for RNA
Output: Genome assembly and data for and after differential expression. Graphics.

### What happens in each step?
Details on what happens in each step will be specified in the folder for each method. Here is an overview.
 
Genome assembly is where the PacBio DNA data is assembled using canu software. By using Canu, correction, trimming and assembly  will be performed in the same tool (2)
The quality of the assembly will then be evaluated to make sure it meets the requirements. This will be performed using quast. The output from quast will allow comparsion with the study to evaluate if the results are similar at this point. For the Illumina RNA data the raw reads will have to be evlauated prior to and after the pre processing of the reads. To evaluate the quality I will use FastQc and for the pre processing trimmomatic will be used to cut the bases which doesn't meet the quality requirements. The DNA will be annotated using prokka to look for features in the genome, followed by a synteny comparsion using Blast to validate which organisms the now annotated genome matches to. When the annotation of the DNA and the processing of RNA reads is completed, RNA will be aligned to the DNA reference (given of annotation) in the step called mapping. BWA will be used and will so since the bacterial genome is prokaryotic. To validate how these reads map to the genes on the annotation I will use the Htseq software which will provide me with the material for the latter differential expression analysis. The differential analysis is the final part of the procedure and is carried out to compare the expression of genes between samples so that hopefully functions can be related to a organism. 

# Time frame 
The projectplan specifies the event from the 29th of march til the 18th of may, which is the last day of the project. Changes to the current plan may occur at a later state.
Schedules of project plan is available.
![2022 04 07_GA_flow](https://user-images.githubusercontent.com/98015150/162195738-c76b3b3a-09b5-4e7d-a5f9-71a1a3b64e5c.jpg)

Table 1. Tasks to be performed with time-consuming tasks specified.

![2022 03 29_GA_week](https://user-images.githubusercontent.com/98015150/160580091-85dce11d-c730-4046-8faf-887b9e2345c1.jpg)

Table 2. Weekly planer for the project.
# Data
I will be storing large amounts of data both DNA and RNA type and for several Leptospirillum ferriphilum species. My aim is to store it as csv files and fasta format to have common grounds of the data that I am using, also FASTQC is a handy text format when checking quality and using the software that I have decided to use. This may take up a large storage space and therefor I use Uppmax, linux to store the data and perform my analysis.
SRA accession number is NZ_JPGK00000000.1

## Data organization

In Uppmax the different data types are stored in different folders for raw DNA, reference, raw RNA and trimmed RNA data. All are is fasta.qz format and fastq exept for thhe reference genom which is in fasta format. The fastq has quality measures in the files. The reference genome is a nucleotide sequence of L ferrilium and i linear DNA with the Genbank ID: OBMB01000001.1

In folder DNA_raw_data there are six files
In folder reference there are one file containing the reference genome.
In folder RNA_raw_data there are ten files , 5 times 2 of each identifier called *_1 and *_2.
In folder RNA_trimmed there are 40 files which are preprocessed already.

Further, in Uppmax there is a folder correspongding to each method: 
Genome assembly, quality of assembly, quality control of reads, pre processing, quality control of trimmed reads, annotation, synteny, mapping, counting reads and differential expression. In each folder, respectivly, there is a readme file which explains the different objects in that directory. Each folder contains a script (ending with .sh) which is the code used for that specific analysis. The scripts are numbered in the same way as they are here in the wiki. So that the script for the 01 Genome assembly is marked with 01, 02 Quality assesment is marked with 02 etc. in the scriptnames. This number also corresponds to the order of which the analysis was carried out. The input and output for each analysis will be stored in differenct directories within that analysis main folder to clarify which files are output (results of analysis) and which files that were input (used for the analysis). 

In github there will be a directory where one can acess the code used for the whole procedure, there will also be a directory storing plots and graphs which was recieved. 

# Further analysis
In the time frame I have put aside some time for further analysis which are not required to pass the course. Further analysis would include:
Assembly refinement and using other softwares for comparsion, annotation refinement, analysing function and metabloic capabilities, comparative genomics (from synteny further analyse a common gene), identification of other sequences in the genome and possibly deepend analysis of differential expression output.


***
### References
(1) Christel, Stephan, Malte Herold, Sören Bellenberg, Mohamed El Hajjami, Antoine Buetti-Dinh, Igor V. Pivkin, Wolfgang Sand, Paul Wilmes, Ansgar Poetsch, och Mark Dopson. ”Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT”. Applied and Environmental Microbiology 84, nr 3 (17 januari 2018): e02091-17. https://doi.org/10.1128/AEM.02091-17.

(2) ”Canu Quick Start — canu 2.2 documentation”. Åtkomstdatum 07 april 2022. https://canu.readthedocs.io/en/latest/quick-start.html.
