# Method

I performed a differential expression gene analysis to detect differentaly expressed genes in the two culture types which I refer to as mineral and continious. Continious being the L. ferriphilium grown in an environment where ferrous iron was present. Mineral being the cells that were grown in an environment containing chalcopyrite. 

I have used a manual to run the differential expression analysis (1). Deseq2 was used for the analysis and the coding was made using R scripting. As input deseq2 needed the samplefiles which was the output from the analysis in Htseq. These files contain two columns; one with the gene id's and one with the number of reads asociated with that gene (read counts). In total five text files were available. Three of the files representing the continious condition and two for the mineral condition. WHich file that corresponded to each culture condition was specified in the R script. 

The information about readcounts was put into a sample table containing all of the five files informations combined in one table before deseq2 could be run. 
Pre filtering was performed to filter away genes that had a low read count in the Htseq analysis. 

Deseq2 calculated log2fold changes and p values of not adjusted and adjusted sort. When the log fold change is positive this indicates that the L.ferriphilum grown in the mineral environment has a higher expression of that specific gene. Where as, if the log fold change is negative it is the other way around, the coninious culture has higher gene expression.

To visualize the results I have used MAplot. It's a function available ind DEseq2 which visualizes the log2 fold changes over the mean of normalized read counts. I have also made a plot counts analysis where the results from the gene with the smallest p value has been visualized.


# Results and discussion
The table below shows a part of the results from the differential expression analysis. For each gene id the quantiy of change in gene expression between the two cultures are shown. To the right the pvalue as well as adjusted p value is specified for both. The p values can be used to investigate how statistically significant the result is.

Table 1

![2022 05 12_table](https://user-images.githubusercontent.com/98015150/168078443-7cd78bcf-d205-4f6c-84d6-030dec6136f3.jpg)

In the table below the log fold change (LFC) show that the quantiy of gene expression for the mineral group compared to the continous group is upregulated for 15% (385) of the genes, as is it downregulated for 15% (378) of the genes too. It is shown that for 50 genes the read counts were too low. There are no outliers. There were 763 adjusted p values less than 0.1. 

Table 2

![2022 05 12_pvalue0 1](https://user-images.githubusercontent.com/98015150/168078241-d58c3b8e-bc18-421c-8c6b-2418f8313c68.jpg)

From the above, one can conclude that there are for sure differences in gene expression between L.ferriphilium exposed to ferrous iron compared to chalcopyrite in their surroundings.

In figure 1 all genes are visible as dots. The blue dots above the middle line (positive log fold change) show upregulation in differential expression and the blue ones below the line show downregulation in differential gene expression. The triangles in blue means that the value is higher than what could be shown inside the frame of the diagram (log2foldhcange is above 2). (2) for intepretation of plot. The logfold2change above 0, above the middle line refers to the case where gene expression is higher in the mineral culture compared to the coninious culture. Negative log2foldchange values indicate that gene expression is higher in the continious culture. To conclude, it is here shown that the mineral culture has a over all higher gene expression as compared to the coninious cultures. 

![2022 05 03foldchange counts](https://user-images.githubusercontent.com/98015150/166466021-08343827-9294-4f32-ab85-98ee32a300ba.jpg)
Figure 1. MA plot of foldchange over the mean of normalized counts.

In figure 2 it is presented that continious group of 3 genes are highly expressed where as for the mineral group the two genes are low expressed ones. This result is shown for the gene with the lowest adjusted pvalue, as indicated in the plot. This gene is described to be Adenylylsulfate reductase subunit alpha ccording to the annotation made using prokka. The mineral culture is more prone to stress and therfor express less of this gene so it makes sense that it is higher expressed in the continious group.

![2022 05 02 plotscount](https://user-images.githubusercontent.com/98015150/166466502-0ed67189-8c8d-4052-8129-627df4303d84.jpg)
Figure 2. Plot count

## Comparing with genes found in study

### Biofilm formation
![c-di-gmp](https://user-images.githubusercontent.com/98015150/168297392-2e1b2cfd-aaa9-4339-87f0-5e197621a72f.jpg)

Figure 3

In the study it is described that biofilm formation on surfaces is crucial for biomining and thus is it expected that aspecially the mineral culture possesses such characterisations. c-di-GMP is a gene responsible for formation (involving chemotaxis and mobility) of the biofilm through signaling from this gene (3). My results indicate that the gene is highly expressed in the genome of the mineral culture judgning from figure 3. This can be ovserved since the two dots representing the gene expression of the mineral culture is remarkably higher then that of the continious culture. 

### nitrate transporter
![nasa](https://user-images.githubusercontent.com/98015150/168297416-2bde486d-f825-422f-96a6-14231f15fed4.jpg)

Figure 4.

naSA is a nitrite and nitrate transporter present which was investigated in the study (3). In the study they found a small number of counts for this and that is confimred in figure 4 where the number of reads is less than 35 for both cultures.

### ferric uptake regulation protein

![fur](https://user-images.githubusercontent.com/98015150/168297434-2d017786-c98f-45b6-89e6-c2388b6b7b2a.jpg)

Figure 5.

Fur is a family of transcriptional regulators which affect the oxidative stress response. The oxidative stress respones is of importance when it comes to metal homeostasis and it has been foud that fur genes are highly expressed in cultures grown in an evironment rich in iron (3). As the continious group is exposed to iron one could therefor expect the continious culture to have a higher expression of such genes, and that seems to be the case judging from figure 5. In the study the genes related to oxidative stress response is shown to be more expressed than those in the mineral culture (3). Hence, the result I recieved agrees well with the overall results on this topic (oxidative stress response) in the study.

### Mobility flim gene
![mobility](https://user-images.githubusercontent.com/98015150/168297457-2c994969-36ed-4b5e-97a4-03f91c9a3044.jpg)

Figure 6.

The results obtained regarding the gene expression of the flim gene is somewhat diverse for the continious group. Figure 6 shows that one of the files representing the continious group has over 200 reads mapping back to it, similar to the results for the mineral culture. The two remaining dots representing the continious group is remarkably different and the count of reads is less than 150. In the study the flim gene was not found together with the rest of the genes involved in flagellar motility system, instead it was detected at a different region on the chromosome (3). 

# Summary 
I found the over all log2fold change to be higher for the mineral replicates compared to the continious ones. Meaning that genexpression was more upregulated for L. ferriphilium grown in a environment wich in chalcopyrite as compared to the continuous condition of ferrous iron. Of the few genes that I investigated more closely using plot count I found the biofilm formation and ferric uptake regulation protein to show the best results. The gene c-di-GMP associated with biofilm formation, chemotaxis and mobility was higher expressed for the mineral replicates. I found fur to be higher expressed in the continuous replicates which agrees well with what was revealed in the study about the continuous group showing higher expression of oxidative stress respons. 

## Questions
How do the different samples and replicates cluster together? 

I didn't make a PCA plot. However, I would expect the replicates to cluster together by culture. So that the two replicates of the mineral culture would be clustered together and that the replicates from the continious culture would be clustered together. I expect this because the gene expression depend on the environment of which they are cultured. For example it could be seen that gene expression was more upregulated for mineral culture as compared to continious and this would probably seperate continious- from mineral- culture replicates in a PCA plot.

What effect and implications has the p-value selection in the expression results? 

The p-value determines the false positive rate (4). If I lower the p-value I increase how significant the expression of genes has to differentiate between the continious culture and the mineral culture. In other words I allow fewer false positives. Therfor when the pvalue decrease the number of hits will to decrease. 

What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant? 

The q-value is a natural Bayesian analogue to the p-value and serves as a way of error testing a result, also described as a value which measures the strength of an observation as compared to the p value (5). I would use the p-value to determine the statistical significance since it either confirms or reject the nullhypothesis.
 
Do you need a normalization step? What would you normalize against? Does DESeq do it? 

Deseq uses a normalization step. The raw counts from htseq needs to be normalized so that the gene expression estimates can be interpreted/analysed in a good way. Deseq normalizes the raw count to enable comparsion of different expression levels between the different cultures; mineral and continious (in this case). The normalization is made against a pseudoreference wich is caluculated based on mean values of the different samples on the gene. (6) 

What would you do to increase the statistical power of you expression analysis? 

A lower p value increase the significance of the result. 


***
# References
(1) Bioconducter, htseq-count input, Website http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html, fetched 2022-05-03

(2) ”DESeq2”. Åtkomstdatum 12 maj 2022. https://bioconductor.org/packages/devel/bioc/vignettes/Glimma/inst/doc/DESeq2.html.

(3) Christel, Stephan, Malte Herold, Sören Bellenberg, Mohamed El Hajjami, Antoine Buetti-Dinh, Igor V. Pivkin, Wolfgang Sand, Paul Wilmes, Ansgar Poetsch, och Mark Dopson. ”Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT”. Applied and Environmental Microbiology 84, nr 3 (17 januari 2018): e02091-17. https://doi.org/10.1128/AEM.02091-17.

(4)Jafari, Mohieddin, och Naser Ansari-Pour. ”Why, When and How to Adjust Your P Values?” Cell Journal 20, nr 4 (januari 2019): 604–7. https://doi.org/10.22074/cellj.2019.5992.

(5) Storey, John D. ”The positive false discovery rate: a Bayesian interpretation and the q-value”. The Annals of Statistics 31, nr 6 (december 2003): 2013–35. https://doi.org/10.1214/aos/1074290335.

(6) Piper, Meeta Mistry, Radhika Khetani, Mary. ”Count Normalization with DESeq2”. Introduction to DGE - ARCHIVED, 26 april 2017. https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html.



