# Method
To recieve a good mapping quality result the RNA reads (Illumina raw reads of RNA) need to meet a certain quality. To evaluate wether they meet the quality required I have validated them using FastQC. FastQC takes the fastq files of Illumina raw reads as input and produce a diagram which visualizes the quality of the bases in each sequence. The tool produce html based reports and produce diagrams that are colourmapped enabling anlaysing of quality. (1)

I ran fastqc specifying -f for format to be in fastq.

# Results and discussion
## Before pre processing
Using FastQC I recieved quality control for the 10 reads. The retirved files all gave a visualization of the quality scores which enabled me to detect that 4 of the ten reads are in clear need of trimming, since they are (the yellow part) visible in the red part of the visualisation, meaning that they do not meet the quality prefered. Never the less, of the remaining reads some still cross the red marker with their standard diviation.
Theese are:
ERR2036629_1_fastqc.html
ERR2036629_1_fastqc.html
ERR2036630_1_fastqc.html
ERR2036633_1_fastqc.html
Here is an example of how it looks like when a read needs to be trimmed. This is ERR2036629
![2022 05 03_fastqcpre](https://user-images.githubusercontent.com/98015150/166432986-c4923452-ff3a-4edc-8368-7568b8297bf9.jpg)

Figure 1. Quality assesment of raw reads using FastQC

The quality of these reads are important for the quality of the whole analysis. Poor quality of reads can affect hw well the reads map to the DNA assembly and based on this also how good/much results the differetial expression analysis can give. It is therefor important to preprocess the reads. However, we don't want to lose more information then needed and there is a trade off between removing noise and keeping information in the data. (2)

To imporve the quality of these reads I will discard positions in the reads where the quality is less than Q20. This will be performed using trimmomatic. 

## After pre processing
After the trimming event I ran the quality assessment of the reads again using the same method. Overall the results were better than before. From the per base sequence quality table it is seen that the tails of the reads have improved and fit the requirements better. However, some leads of the reads still cross the red mark indicating that they do not still  have the best quality at this point. This includes only a few bases and I have therefor not trimmed them further. As for the quality of the read shown in figure 1 it still has one position where the quality is low at the lead of the read however it is still considered a good read by fastqc. The quality of read ERR2036629 after trimming is shown below. The quality is seen to be better since the yellow boxes no longer cover the red area at the tail of the read. 
![2022 05 03fastqcpro](https://user-images.githubusercontent.com/98015150/166433025-b482e6c4-aeec-4b59-8dd3-ebb9fc05a29b.jpg)

Figure 2. Quality of ERR2036629 after trimming

## Questions

What is the structure of a FASTQ file? 

The text file which stores sequences and the quality scores of them. The quality scores are stored as ASCII characters. It has an identifier at the top and this is followed by the sequence itself. After this the quality scores appear. There can be several sequences in one FASTQ file. 

How is the quality of the data stored in the FASTQ files? How are paired reads identified? 

The quality is stored after the sequence itself. The row after the +. It is stored as ASCII characters. Each ASCII is a specific code which corresponds to a Q-score. The ASCII code can for example appear as a letter in the FASTQ file. (3) 

Paired reads can be identified if the same ID appears in the files, one being the forward reads and one the reversed read (read 2). 

How is the quality of your data? 

The raw RNA reads need trimming because they have positions which don’t meet the quality criteria. This was analysed using FastQC where some positions overlapped the red area. However, after being trimmed using trimmomatic the quality of the reads is good. Over all the GC content of the reads is good according to the fastqc reports, at least after trimming. 

What can generate the issues you observe in your data? Can these cause any problems during subsequent analysis? 

One reason that the quality drop at the end of the read, as visible in the FASTQC produced diagram is due to phasing. This is a problem especially for Illumina. Illumina processes the high quality reads first and incorporate one cell at a time. Over time some molecules may be sequenced at the same time which causes these to be out of sync, resulting in a reduced signal as well as quality score. In other words, the molecules sequenced are out of phase. (4)


***
# References
(1) ”Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data”. Åtkomstdatum 07 april 2022. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/.

(2) Lecture RNA-seq Mapping DE analysis, Elina Immonen 2022-04-28

(3) ”FASTQ files explained”. Åtkomstdatum 17 maj 2022. https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html.

(4) Lecture 220330_Assembly2_Lisa-3, Lisa Klasson, 2022-03-30
