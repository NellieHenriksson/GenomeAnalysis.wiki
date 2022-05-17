# Method
The genome assembly was performed using Canu.
The data used for the analysis was raw PacBio DNA reads. It consisted of 6 files in compressed fasta file format. 
Canu2.2 was used as an assembly method and the job was submitted as a batch job in snowy (uppmax). 

What canu does is that it loads the reads that I spcifed (the DNA raw reads from PacBio) and computes k-mers to do the overlap computation. Canu then uses another database to load the overlaps. Canu replace noicy sequences with concensus sequences and trim reads by using these overlapping regions. From this a unitig (unique contig) is given which is given by consistent sets of overlaps. (1)

The script assembly.sh has been used for this part. For the job the genomesize was specified to 2.4 m and usegrid = false was specified to restirct canu to work locally.

# Results and discussion
The output from the assembly is contigs. In total 3 contigs were produced with length and nuber of reads as follows:
> tig00000002 len=45038 reads=23. Coverage = 13.8

> tig00000003 len=2561111 reads=3532. Coverage = 21.46

> tig00000004 len=16137 reads=1 - this one is suggested to be a repeat by the software.

In the paper (2) 2 contigs were found with a similar length to the tig02 and tig03. The tig00000004 is therefor likely a repeat as canu specified. 
Since contigs are sets of overlapping segment it is good that 2 contigs were detected not only because this is similar to what was found in the study. The other reason being that we want the genome to be covered by as few long contigs as possible, an ideal case would be that 1 contig represents the whole chromosome (3). 

The report file contains a lot of information of how the assembly was performed. The k-mers information can be acessed and occurence as well as how unique they were is shown. The numer of reads that had overlaps was 21202 and a larger fraction of reads (194074) did not overlap. For making a good assembly we would prefer the reads to overlap because this increase the security of the prediction in aspecially repetetive regions. Of the reads that didn't overlap 5575 reads were trimmed away by canu trimming tool. From the 5' end 2090 reads were removed and from 3' end 2799 reads were removed after first trimming. There is also an outputfile called tiginfo where the tigs detected are specified. They are marked either as a contig or as unassembled. Here the three 3 contigs are descibed and that one of them is suggested to be a repeat. The coverage (how many time sequences that cover the contig) of the longest contig was 21.46, which compared to the coverage in the study which was closer to 500 seems low. That the coverage in my results are lower is something to take into consideration when interpreting the results because a higher coverage increase the reliability in the basecalls and thereby the results.

The quality assessment of these was performed using quast and mummerplot. For further information about quality turn to Quality assessment.

## Questions
What information can you get from the plots and reports given by the assembler? 
From the reports information of the job performed by canu can be detected. One can acess different steps of the process such as when canu performs correction, when it finds overlaps, k-mers, performs the trimming and finally make the assembly. More specifically one can see the occurence of the k-mers in the sequences analysed as well as the length of contigs, sequences and k-mers. There are other files such as a file containing the tigs identified and wether or not they were assembled and if bubbles were detected in the structure which is the case for one of the contigs. There are also specific output directories for correction, trimming as well as unitigging where one can acess the files containing information about each subprocess.

What intermediate steps generate informative output about the assembly? 

Canu performs three steps. These are correction, trimming and assembly. From correction we get information about the accuracy of the reads. Canu also performs trimming which cuts the bases which doesn’t meet the quality requirements. This gives us information about the trimmings performed. The later step is the assembly itself and the user get information such as a consensus sequence as well as it is possible to retrieve graphs of the output. (1)

How many contigs do you expect? How many do you obtain? 

In the study they obtained two contigs when polished. They were of the length 2 569 357 bases (contig 1) and 41 141 bases (contig 2) (2). I expected to have a similar outcome. I obtained 3 contigs, the largest contig was 2 561 111 bases, similar to contig 1 in the study. The total length of the assembly was 2 622 286 bases. 

What is the difference between contig and unitig? 

Contigs are continuous sequences without gaps in them. They can consist of several unitigs. A unitig is a subset of fragments which overlap in a unique way. (4)  

What is the difference between contig and scaffold? 

Contigs are made into scaffolds and scaffolds are thereby longer stretches of DNA where the contigs has been ordered. (3)

What are the k-mers? What k-mers whould you use? Wht are the problems and benefits of choosing a small k-mer? And a big k-mer? 

K-mers are substring of a length (k) in the sequence data. The K-mers are used for creating overlap graphs. The K specifies the length of the k-mer and is to be chosen with regard to what assembly one is doing. For example If the K-mer is short it allows detection of overlaps with a higher chance because it is more likely to match at more places along the sequence. However, this benefit can also be problematic because it may not be specific enough and thus match at more places than intended. If there are many repeats in the sequence it may match several times. In contrast to the short k-mer, a long k-mer may not identify the overlaps that are actually valid as a consequence of the k-mer being too specific. However, the benefit here is that the k-mer will only detect overlaps of interest and not match just by chance. (3)  

Some assemblers can include a read correction step before doing the assembly. What is this step doing? 

The correction step in this analysis is performed using Canu. In canu tutorial it is explained that the correction is carried out to replace noisy reads with consensus sequences. The correction is calculated from the overlapping reads and will replace the sequences which are unwanted. (1)

How different do different assemblers perform for the same data? 
It can vary a lot is the short answer. Which assembler to use dependss on the data and the questions that one wants to answer (5).
As an example, canu is specialiced on Pacbio and ONT data so if the data is such then this could be a better option than using SOAPdenovo which is specialiced in short reads. The later could be good for producing larger genomes. Another assembler option is spades which can combine long reads and shortread. (6) In conclusion, there are different recomendations for different data and an assembler can preferably be chosen to meet the type of data. 

Can you see any letter apart from ACTG in your assembly? If so, what are those? 
No


***
# Refererences
(1) ”Canu Quick Start — canu 2.2 documentation”. Acess date 07 april 2022. https://canu.readthedocs.io/en/latest/quick-start.html.

(2) Christel, Stephan, Malte Herold, Sören Bellenberg, Mohamed El Hajjami, Antoine Buetti-Dinh, Igor V. Pivkin, Wolfgang Sand, Paul Wilmes, Ansgar Poetsch, och Mark Dopson. ”Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT”. Applied and Environmental Microbiology 84, nr 3 (17 januari 2018): e02091-17. https://doi.org/10.1128/AEM.02091-17.

(3) Lecture 220329_Assembly1_Lisa, Lisa Klasson, 2022-03-29

(4) [PacBio_Hybrid_Assembly_Practical.pdf](https://github.com/NellieHenriksson/GenomeAnalysis/files/8443189/PacBio_Hybrid_Assembly_Practical.pdf)


(5) cooplab. ”Our Paper: Assemblathon 2 and Pizza”. Haldane’s Sieve (blog), 28 januari 2013. https://haldanessieve.org/2013/01/28/our-paper-making-pizzas-and-genome-assemblies/.

(6) Student Manual 2022, Genome Analysis. 2022-05-05

