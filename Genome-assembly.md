# Method
The genome assembly is performed using Uppmax.
The script assembly.sh was used. 
The data used for the analysis was raw PacBio DNA reads. It consisted of 6 files in compressed fasta file format. 
Canu2.2 was used as an assembly method and the job was submitted as a batch job in snowy (uppmax). 

What canu does is that it loads the reads that I spcifed 8the DNA raw reads) and computes k-mers to do the overlap computation. Canu then uses another database to load the overlaps. Canu replace noicy sequences with concensus sequences and trim reads by using these overlapping regions. From this a unitig (unique contig) is given which is given by consistent sets of overlaps.

# Results
The output from the assembly is contigs. The quality assessment of these will be performed using MUMerplot. For further information about quality turn to Quality assessment.

# Discussion
