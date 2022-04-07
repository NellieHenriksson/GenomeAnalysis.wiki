## Questions
How relevant is the output format that you choose? 

As long as it is in fasta format blast will be able to use the data for a homology search. Since the next step in my procedure is mapping it is important that the outfile from the annotation is of a type that BWA likes, this could be fasta. Since the homology search will be used for some sort of evaluation the format is not very relevant as long as it provides the matches. 

How do the resulting hits vary when you change the minimum e-value? 

The e-value changes how many hits that are expected merely by chance. So if the minimum e value is changed the number of hits will change to be either more specific or less resulting in fewer or a wider range of hits. 

How is the alignment score calculated? 

In an alignment calculation the pairs of sequences are aligned so that they are coupled together. Each pair in the alignment is given one value and the alignmentscore is then the sum of these values divided by the length of the paired sequences. (1) 

How important is the number of threads when you blast against a database or against a particular sequence? 

Number of threads is important if one wants to avoid the search taking to much time. For larger dataset where seeral queries is needed to be carried out at the same time this is of greater importance (2). So for a particular sequence it may not be as important however for a whole database it should definitely be considered. 


***
### References
(1) Wheeler, David, och Medha Bhagwat. BLAST QuickStart. Comparative Genomics: Volumes 1 and 2. Humana Press, 2007. https://www.ncbi.nlm.nih.gov/books/NBK1734/.

(2) Madden, Tom. Threading By Query. BLAST® Command Line Applications User Manual [Internet]. National Center for Biotechnology Information (US), 2021. https://www.ncbi.nlm.nih.gov/books/NBK571452/.
