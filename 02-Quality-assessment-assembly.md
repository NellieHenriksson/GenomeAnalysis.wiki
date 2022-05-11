


#  Method
Quast and mummerplot  was used to evaluate the quality of the assembly. To run the analysis I specified a reference genome which quast compared the assembly to (1). In mummerplot the process was similar, however I had to write a second script to produce a plot of the quality. In other words, the softwares validated how well these contigs aligned to the reference. 

### Mummerplot
For mummerplot -b was specified to compute both forward and reverse complement strands. The output was a mums file which contained the information needed to retrieve a plot. The plot was visualized using gnuplot. -mum was also specified to compute unique matches in reference and query. (2)

### Extra: Quast
--gene-finding was specified to predict genes without knowing the annotated positions. -t was specified to restrict maximum number of threads to 2. (1)

# Results and discussion
### Quast
The results showed that 3 contigs aligned to the reference, where as one was evaluated as misasmebled. However, this may rather be due to that the genome assembly doesn't contain an origin of replication as the reference do. Hence, position one for the reference is not the sam as for the assembly. The length of the longest contig was 2 561 111 bases which is similar to the contig 1 in the study by christel et al. 2017. Total length of the contigs was deterimed to 2 622 286 which makes it  clear that the presented contig was by far the longest. Quast result showed that LGA50 was equal to 1 and this means that only one contig is needed to cover over 50% of the genome. The gneome fraction, measure of how well the assembly cover the refernce, was evaluated to 97.6%, see table 1.

Quast also produced two diagrams comparing the reference with the assembled genome of L. ferriphilium. The figures below shows the reference (in black) and the assembly (in red). Where figure 1 shows how the GC content and windows in percentage (k-mers) and the reference and assembly are similar. Figure 2 describes the cumulative length of each contig and it is clear the the reference and the assembly are very similar here, showing that the contigs found has a length as expected.    

Table 1
![quast_table](https://user-images.githubusercontent.com/98015150/161512732-a9f9ba78-0781-4937-8930-b66ab5d8fb7d.jpg)

![quast_GC_content](https://user-images.githubusercontent.com/98015150/161512735-779936c8-d8f5-45c8-81fd-f74bbbc9f986.jpg)
Figure 1

![quast_length_contigs](https://user-images.githubusercontent.com/98015150/161512737-a6b3a261-2d5d-4615-9bbe-687d54b0d3ef.jpg)
Figure 2

### Mummerplot
Mummerplot produced the results shown in figure 3 below. The red lines are the assembly. To start of, a "perfect" result would be a red line from the downleft corner to the upper right corner. However, the red line is split into two parts. The reason for this being that the first position in the reference is actually not the first position in the assembly. Hence, if they had the same strating position it wouldn't be visualised as two different lines but one. With that taken into account, what can be seen is that the completeness of the red lines is full meaning that the assembly cover the whole reference according to my eyemeasure. If compared to the quast result I know however that it was evaluated to 97,6% but the results here are similar. The assembly quality is good because there are no gaps in the two straight red lines meaning that the assembly constructed is evaluated to have good coverage bassed on both quast and mummerplot. 

![2022 04 08_quality_mummerplot](https://user-images.githubusercontent.com/98015150/162456352-c83de2a1-b435-4a50-84e5-e9700acf7c6a.jpg)
Figure 3

## Questions
What do measure like N50, N90 etc mean? How can they help to evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig..)? 

Values as N50 and N90 calculate an average length of contigs included. One look at the average of the slightly longer contigs by ordering them based on this. The N50/90 value is the length of the average contig once the percentage has been reached (50 or 90 in this case). We want to look on the length because we want fewer contigs and a high continuousness. The value (N50) determines the length a contig must be to cover at least the specified percentage of an assembly (50 or 90 for example). (3)

Generally what is a good assembly depends on its purpose. N50 is a good measure of quality of the assembly. However, one can use several measures to get an even better understanding of how good the quality is. (3) 

How does your assembly compare with the reference assembly? What can have caused the differences? 

The reference and the assembly correlates well. When looking at GC content it varies a bit at the peak. When looking cumulative length of the assembly it correlates well with that of the reference. The genome fraction is above 97% so the contigs cover a large fraction of the reference also only one contig is needed to cover above half of the reference which is a good indication (LGA50 = 1). 
The difference shown in figure 3 is that the first position in the assembly is not the same as for the reference. This has caused the red lines to shift sideways and is not due to difference in the sequence but rather where the starting position is put to.

Why do you think your assembly is better/worse than the public one? 

In the study the assembly was given at a sequencing facility using HGAP3 and consensus correction. HGAP3 is a PacBio assembly pipeline which performs shogun metagenomics methods to then make assemblies of sequences. In the method DNA methylation is incorpreted which increase the accuracy of the method (4). Other then using another method which could influence the results, they use consensus correction using another tool. The different methods will influence the results and the extent of their analysis will most certainly increase the quality of their results compared to the methods I’ve chosen.   

When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genome. Is this expected? Does that mean your assembly is bad? Why? 


***
# References
(1) Gurevich, Alexey, Vladislav Saveliev, Nikolay Vyahhi, och Glenn Tesler. ”QUAST: Quality Assessment Tool for Genome Assemblies”. Bioinformatics 29, nr 8 (15 april 2013): 1072–75. https://doi.org/10.1093/bioinformatics/btt086.

(2) ”The MUMmer 3 manual”. Åtkomstdatum 05 maj 2022. http://mummer.sourceforge.net/manual/.

(3) Lecture 220329_Assembly1_Lisa, Lisa Klasson, 2022-05-05

(4) ”HGAP3 Archives - PacBio”. Åtkomstdatum 07 april 2022. https://www.pacb.com/auto_tags/hgap3/.
