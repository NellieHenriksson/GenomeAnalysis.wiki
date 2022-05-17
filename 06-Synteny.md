## Method
A homology search was carried out to investigate how similar the annotated genome of Leptospirillum ferriphilum was to the reference genome of Leptospirillum ferriphilum. To investigate the relation I used blastn; a program provided by BLAST, it takes the nucleotide query (annotated genome) and a reference genome and search agianst the nucletotide database (1). In the script I specified which parameters I thought were of interest in my analysis (see figure 1). 

To visulaize synteny I used act. Act is a tool provided by artemis which takes the reference sequence, they annotated sequence (.fsa) and a comparsion file (the blastn output) as inputs. Act was ran in an interactive session in uppmax by importing artmeis and act through bioinfo-tools. 

## Results and discussion

There are several hits which match the query very well. This can be seen on the percentage identity which is close to 100% for many hits. However, it can be detected that there are different organims of which the sequence is present because they start and end at different points. Overall it can be seen that the length of the sequences are the same for a large quanity of the hits given which together with the identity perectage is an indication that the sequences are the same or at least has a common ancestor. All of the hits has the same sequence id. Hence, the query indeed match well with the sequence id OBMB01000001.1. A quick ncbi search confirms the hypothesis that te sequence id belongs to Leptospirillum ferriphilum (2). Figure 1 below shows the top hits provided by the analysis. My result is that the quality of the assembly is good becuase it match the intended sequence.

![2022 04 19_blast](https://user-images.githubusercontent.com/98015150/164028851-724cdae1-048b-40b0-8ed2-aad0a9a43ff9.jpg)
Figure 1

The output of the blastsearch gave information about the homology with the following headlines;"6 qseqid sseqid pident qlen length qstart qend sstart send" 

The figure below, figure 2, was provided using artemis. This was used to analyse the synteny between the reference genome and the annotated genome. The provided reference file of L.ferriphilium and the annotated genome shown as tig00000003. What can be seen here is that the two sequences has preserved formation. Red colour marks when the structure of genes is conseved/the same between the sequences and the blue colour indicate that there is variation between the structure in the two, this variation can be due to transposable elements to mention an example. The reason that the "stripes" are diagonal and not straight longitude is that the ORI is on different places between the two sequences which results in this observation.
![act](https://user-images.githubusercontent.com/98015150/165523234-f93401bc-65c8-40d5-8add-0464f6ecd706.png)
Figure 2

To summarize 

## Questions
How relevant is the output format that you choose? 

As long as it is in fasta format blast will be able to use the data for a homology search. Since the next step in my procedure is mapping it is important that the outfile from the annotation is of a type that BWA likes, this could be fasta. Since the homology search will be used for some sort of evaluation the format is not very relevant as long as it provides the matches. 

How do the resulting hits vary when you change the minimum e-value? 

The e-value changes how many hits that are expected merely by chance. So if the minimum e value is changed the number of hits will change to be either more specific or less resulting in fewer or a wider range of hits. 

How is the alignment score calculated? 

In an alignment calculation the pairs of sequences are aligned so that they are coupled together. Each pair in the alignment is given one value and the alignmentscore is then the sum of these values divided by the length of the paired sequences. (1) 

How important is the number of threads when you blast against a database or against a particular sequence? 

Number of threads is important if one wants to avoid the search taking to much time. For larger dataset where seeral queries is needed to be carried out at the same time this is of greater importance (3). So for a particular sequence it may not be as important however for a whole database it should definitely be considered. 


***
# References

(1) Wheeler, David, och Medha Bhagwat. BLAST QuickStart. Comparative Genomics: Volumes 1 and 2. Humana Press, 2007. https://www.ncbi.nlm.nih.gov/books/NBK1734/.

(2)”Leptospirillum Ferriphilum Isolate Pb_238 Genome Assembly, Contig: Unitig_0_quiver, Whole Genome Shotgun Sequence”, 28 oktober 2017. 1270096774. NCBI Nucleotide Database. http://www.ncbi.nlm.nih.gov/nuccore/OBMB01000001.1.

(3) Madden, Tom. Threading By Query. BLAST® Command Line Applications User Manual [Internet]. National Center for Biotechnology Information (US), 2021. https://www.ncbi.nlm.nih.gov/books/NBK571452/.
