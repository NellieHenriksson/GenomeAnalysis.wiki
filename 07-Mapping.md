# Method
RNA mapping to assembly using BWA

The reads that I am using has a length of approximately 126 bp. I have chosen to used bwa mem accordingly. The command mem uses seeding alignments and extends these using a smith waterman algorithm which is supposed to be a better option for reads between 70 and 1Mbp than other algorithms in the bwa package which is better with shorter reads. (1)

For the mapping I used the pre trimmed RNA reads provided in the folder of rawdata. Hence, not the reads that I got using trimmomatic myself. Instead of saving sam files as output I recieve the output files as bam format. 

I constructed two scripts to perform the mapping. The first was a script for constructing index files which bwa needs for constructing the mapping process mem itself. This was simply done by running index as the file containing the contigs, the annotation. Furtheron, another script constructed the mapping by taking the trimmed RNA reads and the index files as input and the output was five bam files which contains the RNA mapped onto the DNA.

# Results and discussion

## Questions
What percentage of your reads map back to your contigs? Why do you think that is? 
I should look at files given from bwa, maybee index

What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 

What percentage of reads map to genes? 

How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping? 

What do you interpret from your read coverage differences across the genome? 

Do you see big differences between replicates? 


***
# References

(1) ”bwa.1”. Recieve date 19 april 2022. http://bio-bwa.sourceforge.net/bwa.shtml#2.

