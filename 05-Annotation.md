# Method
For the annotation I have used prokka. The annotation is done to identify functions (1).
Prokka uses two steps; identification of protein coding regions and the functionality of these proteins. This is done using Prodigal as well as comparing the coding region with other proteins.(2)
Prokka took use of the assembly constructed in contigs (see 01_GenomeAssembly) as an input file and the output was feature files. I specified the specie, genus and that the organism is gramnegative to get as specific results as possible. I also specified --addgenes which is a command to recieve gene features for the CDS features that I recieve in the results.

# Results and discussion
The reults were 12 files. gff and gbk file which contained the features but in different formats. A summary was presented as a file and gave the following results.
* organism: Leptosirillum ferriphilum strain
* contigs: 3
* bases: 2622286
* CDS: 2624
* CRISPR: 1
* gene: 2679
* rRNA: 6
* tRNA: 48
* tmRNA: 1

The results found are similar to what was presented in the article. My results show slightly more genes and CDS. In the study the RNA reads were prepared by removing rRNA reads before they were sequenced .It can be seen in the results above that the number of rRNA is very low which is a indication that the removal of these prior to sequencing worked well. Prokka found one CRISPR, the same as in the study.

The faa file contained the protein sequence which were present in the annotation and an ffn file containing the nucleotide sequences of the annotation was also provided. The tsv filed contained gene id's and CDS with corresponding description. Many of the descriptions stated "hypotheical protein".

A selection from the features found follows
* CDS on position 843:2048 is an L-methionine gamma-lyase which was found by prodigal in prokka. It was found to be similar to a sequence in UniprotKB called P13254.
* A nitrogen regulatory protein P-II 1 was revield on the gene glnB_1 position 6111:6449 which is an example of what can be of interest in metabolic studies as the study by Christel et al. 2017 when one is interested in the environment adaption of a prokaryote. 


# Annotation refinement using prokka with reference
## Method
To run the analysis the script ran for the annotation above has been modified. The option --proteins has been added which sends with a reference proteome to be used by the software in the analysis. I have used a proteome from Uniptrot proteome database named Leptospirillum ferriphilum (strain ML-04). (3)
## Results and discussion
Several of the genes that were asigned hypothetical proteins has now been detected. Several of the hypothetical proteins is instead detected. Many are still descrived as "putative" but at least there is more information of what the gene probably does. More iron and sulfur clusters has been detected as well. The output was found in the outputfile of the run (.tsv) and compared with that of the prior annotation without a reference.  

# Annotation using EggNOG-mapper
## Method
An online version of EggNOG-mapper has been used for functional annotation. It was runned specifying genomic data and sending in the feature file (output of annotation in prokka), the rest was ran using default values. EggNOG mapper used orthology data to perform the predictions, sequences are found using Diamond and gene prediction is performed using Prodigal. (3, 4, 5, 6)

## Results and discussion
The output is stored as a csv file in code chapter. 
The results gave a lot of information about the function of each gene. Description as well as COG categories was provided for all. As compared to the prokka annotation without a reference there are less hypothetical proteins detected and more detceted functions. My thought is that this could be because EggNOGmapper uses the output of prokka as input. 

EggNOG-mapper found 1878 genes. This was fewer than prokka found but similar to the results of the study. The outputflies from EggNOG-mapper can be found in "code" under annotation/EggNOG-mapper. The files contain the COG values for the geneprediction as well as a feature file and further information about which orthologs were used for the annotation. 

## Questions
What types of features are detected by the software? Which ones are more reliable a priori?  

Prokka detects CDS, tRNA, tmRNA, rRNA and CRISPR as seen in the results above. It’s probably more reliable for rRNA and tRNA because these regions are highly conserved. 

How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? 

I detected 1 CRISPR repeat as did they in the study. I detected 2624 coding sequences and in the study they detected 1 846 coding sequences with a function, EGGnog-mapper got 1878 hits which is closer to the study. The number of genes detected using prokka was 2679 as compared with the study that detected 2 541 it is a few more but similar. Prokka identified the same nr of rRNA, tRNA and tmRNA as the study; 6/48/1.

Why is it more difficult to do the functional annotation in eukaryotic genomes? 

The annotation process of eukaryotic genomes is more complicated because they genome contains repetitive sequences (8). In eukaryotes genes are not as often occurring along the genome (they are fewer) and also there are introns appearing. This together makes it more difficult to annotate eukaryotic genome.(9) 

How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? 

In the  summary output there is no information about how many hypothetical proteins there is. However, when looking in other outputfiles such as the .faa it is seen that there are many hypothetical proteins detected. When prokka does not find any matches when comparing the sequence with sequences on the searched databases it will label the sequence as a hypothetical protein (10). When searching for hits in databases a default e value is given (10), maybe one way to tackle the problem could be to change the default e value when searching to get matches.
One could also use comparative genomics. As an example, let us say that there is one unknown hypothetical protein in a cluster of known proteins and we compare this to sequences where all proteins are known and is similar to the cluster we are interested in. Then we can assume that the hypothetical protein of interest is the same as the one that the other sequences have on the corresponding position. (11)

How can you evaluate the quality of the obtained functional annotation? 

One can evaluate the annotation based on quality metrics. BUSCO scores could be used to acess the completeness score which indicates quality. If the annotation has low coverage, many genes that are only partialy coding or frameshifts are detected this is an indication of poor quality. (12)

The results of the annotation that I have performed will be further investigated using blast to see what genomes the annotation matches with. Also, it could be evaluated using studies of synteny, by comparing the genome with other genomes and looking at conserved regions. From this conlusions can be made upon duplication or speciation events to validate on a common ancestor and see if functions have been conserved. (12)

How comparable are the results obtained from two different structural annotation softwares? 
If comparing the two that I used (EggNOG-mapper and prokka) there are some differences when analysing the output. For starters the output from EggNOG-mapper comes in COG categories where as prokka gives a short description for each. Over all my experience is that eggnog-mapper gives more information about function, it allows you to redirect in the online tool and you can see which family the protein belongs to and redirects you to pfam where you can read more about a certain protein etcetera. Using prokka the results are shown with locus tags which is different from Egg-NOG-mapper and this makes it difficult to compare the results to eachother.

***
# References
(1) 220419_Annotation_Lisa lecture in Genome Analysis, Uppsala University 2022.

(2) ”Galaxy Training: Genome Annotation with Prokka”. Åtkomstdatum 21 april 2022. https://training.galaxyproject.org/training-material/topics/genome-annotation/tutorials/annotation-with-prokka/tutorial.html.

(3) Mi, Shuang, Jian Song, Jianqun Lin, Yuanyuan Che, Huajun Zheng, och Jianqiang Lin. ”Complete Genome of Leptospirillum Ferriphilum ML-04 Provides Insight into Its Physiology and Environmental Adaptation”. The Journal of Microbiology 49, nr 6 (december 2011): 890–901. https://doi.org/10.1007/s12275-011-1099-9.

(4) eggNOG-mapper v2: functional annotation, orthology assignments, and domain 
      prediction at the metagenomic scale. Carlos P. Cantalapiedra, 
      Ana Hernandez-Plaza, Ivica Letunic, Peer Bork, Jaime Huerta-Cepas. 2021.
      Molecular Biology and Evolution, msab293, https://doi.org/10.1093/molbev/msab293

(5) eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated
      orthology resource based on 5090 organisms and 2502 viruses. Jaime
      Huerta-Cepas, Damian Szklarczyk, Davide Heller, Ana Hernandez-Plaza,
      Sofia K Forslund, Helen Cook, Daniel R Mende, Ivica Letunic, Thomas
      Rattei, Lars J Jensen, Christian von Mering and Peer Bork. Nucleic Acids
      Research, Volume 47, Issue D1, 8 January 2019, Pages D309-D314,
      https://doi.org/10.1093/nar/gky1085 

(6) Sensitive protein alignments at tree-of-life scale using DIAMOND.
       Buchfink B, Reuter K, Drost HG. 2021.
       Nature Methods 18, 366–368 (2021). https://doi.org/10.1038/s41592-021-01101-x

(7) Prodigal: prokaryotic gene recognition and translation initiation site identification.
       Hyatt et al. 2010. BMC Bioinformatics 11, 119. https://doi.org/10.1186/1471-2105-11-119.

(8) Humann, Jodi L., Taein Lee, Stephen Ficklin, och Dorrie Main. ”Structural and Functional Annotation of Eukaryotic Genomes with GenSAS”. I Gene Prediction: Methods and Protocols, redigerad av Martin Kollmar, 29–51. Methods in Molecular Biology. New York, NY: Springer, 2019. https://doi.org/10.1007/978-1-4939-9173-0_3.

(9) ”Next-generation genome annotation: we still struggle to get it right | Genome Biology | Full Text”. Åtkomstdatum 07 april 2022. https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1715-2.

(10) Seemann, Torsten. ”Prokka: rapid prokaryotic genome annotation”. Bioinformatics 30, nr 14 (15 juli 2014): 2068–69. https://doi.org/10.1093/bioinformatics/btu153.

(11) Lecture "Comparative genomics in microbes", Lionel Guy, 2022-05-10.

(12) Lecture "220420_Annotation_Lisa", Lisa Klasson, 2022-04-20.


