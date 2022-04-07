# Quality assessment using Quast
## Quality results
![quast_table](https://user-images.githubusercontent.com/98015150/161512732-a9f9ba78-0781-4937-8930-b66ab5d8fb7d.jpg)
![quast_GC_content](https://user-images.githubusercontent.com/98015150/161512735-779936c8-d8f5-45c8-81fd-f74bbbc9f986.jpg)
![quast_length_contigs](https://user-images.githubusercontent.com/98015150/161512737-a6b3a261-2d5d-4615-9bbe-687d54b0d3ef.jpg)

## Questions
What do measure like N50, N90 etc mean? How can they help to evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig..)? 

Values as N50 and N90 calculate an average length of contigs included. One look at the average of the slightly longer contigs by ordering them based on this. The N50/90 value is the length of the average contig once the percentage has been reached (50 or 90 in this case). We want to look on the length because we want fewer contigs and a high continuousness. The value (N50) determines the length a contig must be to cover at least the specified percentage of an assembly (50 or 90 for example). 

Generally what is a good assembly depends on its purpose. N50 is a good measure of quality of the assembly. However, one can use several measures to get an even better understanding of how good the quality is. (lecture genome assembly) 

How does your assembly compare with the reference assembly? What can have caused the differences? 

The reference and the assembly correlates well. When looking at GC content it varies a bit at the peak. When looking cumulative length of the assembly it correlates well with that of the reference. The genome fraction is above 97% so the contigs cover a large fraction of the reference also only one contig is needed to cover above half of the reference which is a good indication (LGA50 = 1). 

Why do you think your assembly is better/worse than the public one? 

In the study the assembly was given at a sequencing facility using HGAP3 and consensus correction. HGAP3 is a PacBio assembly pipeline which performs shogun metagenomics methods to then make assemblies of sequences. In the method DNA methylation is incorpreted which increase the accuracy of the method (https://www.pacb.com/auto_tags/hgap3/). Other then using another method which could influence the results, they use consensus correction using another tool. The different methods will influence the results and the extent of their analysis will most certainly increase the quality of their results compared to the methods I’ve chosen.   

When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genome. Is this expected? Does that mean your assembly is bad? Why? 