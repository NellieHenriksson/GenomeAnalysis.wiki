# Method
The genome assembly is performed using Uppmax.
The script assembly.sh was used. 
The data used for the analysis was raw PacBio DNA reads. It consisted of 6 files in compressed fasta file format. 
Canu2.2 was used as an assembly method and the job was submitted as a batch job in snowy (uppmax). 

What canu does is that it loads the reads that I spcifed (the DNA raw reads from PacBio) and computes k-mers to do the overlap computation. Canu then uses another database to load the overlaps. Canu replace noicy sequences with concensus sequences and trim reads by using these overlapping regions. From this a unitig (unique contig) is given which is given by consistent sets of overlaps. (1)

# Results and discussion
The output from the assembly is contigs. In total 3 contigs were produced with length and nr of reads as follows:
> tig00000002 len=45038 reads=23

> tig00000003 len=2561111 reads=3532. 

> tig00000004 len=16137 reads=1 - this one is suggested to be a repeat by the software.

In the paper (2) 2 contigs were found with a similare length to the tig02 and tig03, the tig04 is therefor likely a repeat as canu specified.
 
The quality assessment of these will be performed using quast. For further information about quality turn to Quality assessment.


## Questions
What information can you get from the plots and reports given by the assembler? 

What intermediate steps generate informative output about the assembly? 

Canu performs three steps. These are correction, trimming and assembly. From correction we get information about the accuracy of the reads. Canu also performs trimming which cuts the bases which doesn’t meet the quality requirements. This gives us information about the trimmings performed. The later step is the assembly itself and the user get information such as a consensus sequence as well as it is possible to retrieve graphs of the output (1). 

How many contigs do you expect? How many do you obtain? 

In the study they obtained two contigs when polished. They were of the length 2 569 357 bases (contig 1) and 41 141 bases (contig 2). I expected to have a similar outcome. I obtained 3 contigs, the largest contig was 2 561 111 bases, similar to contig 1 in the study. The total length of the assembly was 2 622 286 bases. 

What is the difference between contig and unitig? 

Contigs are continuous sequences without gaps in them. They can consist of several unitigs. A unitig is a subset of fragments which overlap in a unique way (3).  

What is the difference between contig and scaffold? 

Contigs are made in to scaffolds and scaffolds are thereby longer stretches of DNA where the contigs has been ordered. 

What are the k-mers? What k-mers whould you use? Wht are the problems and benefits of choosing a small k-mer? And a big k-mer? 

K-mers are substring of a length (k) in the sequence data. The K-mers are used to match between reads so that unitigs can be given. The K specifies the length of the k-mer and is to be chosen with regard to what assembly one is doing. For example If the K-mer short it allows detection of overlaps with a higher chance because it is more likely to match at more places. However, this benefit can also be problematic because it may not be specific enough and thus match at more places than intended. If there are many repeats in the sequence it may match several times. In contrast to the short k-mer, a long k-mer may not identify the overlaps that are actually valid as a consequence of the k-mer being too specific. However, the benefit here is that the k-mer will only detect overlaps of interest and not match just by chance.   

Some assemblers can include a read correction step before doing the assembly. What is this step doing? 

The correction step in this analysis is performed using Canu. In canu tutorial it is explained that the correction is carried out to replace noisy reads with consensus sequences. The correction is calculated from the overlapping reads and will replace the sequences which are unwanted. (1)

How different do different assemblers perform for the same data? 

Can you see any letter apart from ACTG in your assembly? If so, what are those? 
No


***
### Refererences
(1) ”Canu Quick Start — canu 2.2 documentation”. Acess date 07 april 2022. https://canu.readthedocs.io/en/latest/quick-start.html.

(2) Christel, Stephan, Malte Herold, Sören Bellenberg, Mohamed El Hajjami, Antoine Buetti-Dinh, Igor V. Pivkin, Wolfgang Sand, Paul Wilmes, Ansgar Poetsch, och Mark Dopson. ”Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT”. Applied and Environmental Microbiology 84, nr 3 (17 januari 2018): e02091-17. https://doi.org/10.1128/AEM.02091-17.

(3) [PacBio_Hybrid_Assembly_Practical.pdf](https://github.com/NellieHenriksson/GenomeAnalysis/files/8443189/PacBio_Hybrid_Assembly_Practical.pdf)

