# Method
RNA mapping to assembly using BWA was performed to retreive bam files which were to be used for the differential expression analysis. The tool which counts how many reads that map back against the reference needed the bam files as input.

The mapping package I am using is called BWA and works well with genomes that does not contain exon intron structure (1). In practice the tool maps the RNA reads that are prerocessed onto the genome assembly made from the PacBio reads. 

The reads that I am using has a length of approximately 126 bp. I have chosen to use bwa mem accordingly. The command mem uses seeding alignments and extends these using a smith waterman algorithm which is supposed to be a better option for reads between 70 and 1Mbp than other algorithms in the bwa package which is better with shorter reads. (2)

For the mapping I used the pre trimmed RNA reads provided in the folder of rawdata. Hence, not the reads that I got using trimmomatic myself. Instead of saving sam files as output I recieve the output files as bam format. 

I constructed two scripts to perform the mapping. The first was a script for constructing index files which bwa needs for constructing the mapping process mem itself. This was simply done by running index as the file containing the contigs, the annotation. Furtheron, another script constructed the mapping by taking the trimmed RNA reads and the index files as input and the output was five bam files which contains the RNA mapped onto the DNA.

Samtools flagstat was used to see how large percentage of the reads that mapped back to the contigs. 

# Results and discussion
The resulting files were index files which bwa itself used for futher mapping and produced 5 files in bam format containing aligments for the reads back to the contigs respectivly. The bam files are compressed sam files which take yp less space than the sam files. The percentage of reads that map to the contigs were 99.53%, 99.56% and 99.73% for the continuous culture and 69.62% and 71.96% for the mineral culture (dicussed in Questions below). The results produced are further analysed when the reads for each gene is counted, this is done in analysis 08 read counting.
 

## Questions
What percentage of your reads map back to your contigs? Why do you think that is?
I have 5 different files, 2 of them represent the cultures with mineral condition and 3 represent the cultures with continious condition. The continious culture files have reads that map back well to the contigs. The percentage is 99.53%, 99.56% and 99.73%. The percentage of reads from the mineral culturing mapping back to the contigs are 69.62% and 71.96%. A reason for the difference in percentage that map back could have to do with the quality of the reads. In other words, the mineral culture RNA reads is of poorer quality then those of the continious culture. The reason could have to do with the way they were cultured and prepared before sequencing.

What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 
The reason could be that there are isoforms and spliced alignment makes it difficult to get a good alignment. The alignment can also be affected if the coverage is higher at the 3' end of the sample. Hence, the coverage is not even. (3)

How many reads do not map to genes? What does it mean that reads don't map back to genes? How does that relate to the type of sequencing data you are mapping? 

Of the continious replicates 0.47%, 0.44% and 0.27% of the different replicates do not map to the genome. For the mineral replicates the amount that don't map back is 30.38% and 28.04% respectivly. There is a clear difference between the two cultures. The reason could be that the RNA reads from the mineral culture is of poorer quality as a result of the laboratory work and the way they were cultured. If both of the culture groups had trouble with mapping I would expect that the problem would be due to the reference, for example low quality regions, complex regions and repetetive sequences. Sequencing errors as well as mutation can cause reads to map back to the wrong position of the reference or not map back at all. (4, 5)  

What do you interpret from your read coverage differences across the genome? 

The reason that the read coverage can differ across the genome is due to the variation in it including regions with repeats, non coding DNA etc. which complicates the task of mapping the reads to the correct positions on the reference. There are several possibilities for what can cause poor read coverage such as the quality of the RNA samples, homologous regions, regions with low complexity, regions of hypervariability and fincally gc content. (4) For this project I would expect repetetive sequences to be a larger problem than GC content for example since the later has been investigated to be okey.

Do you see big differences between replicates? 
The differences observed is that a larger percentage of the continious culture map back to the reference. As discussed earlier this can be a consequence of having reads with less quality for the mineral samples as compared to the continious samples. 

***
# References
(1) Student manual, 2022, Genome Analysis project

(2) ”bwa.1”. Recieve date 19 april 2022. http://bio-bwa.sourceforge.net/bwa.shtml#2.

(3) Lecture RNA-seqMapping_DEanalysis_El.2022, Elina Immonen 2022-04-28

(4) ”Sequencing Coverage and Throughput - SE”. Åtkomstdatum 18 maj 2022. //www.thermofisher.com/uk/en/home/life-science/sequencing/sequencing-learning-center/next-generation-sequencing-information/ngs-basics/importance-coverage-throughput.html.

(5) Li, Heng, Jue Ruan, och Richard Durbin. ”Mapping short DNA sequencing reads and calling variants using mapping quality scores”. Genome Research 18, nr 11 (november 2008): 1851–58. https://doi.org/10.1101/gr.078212.108.



