Differential expression using Deseq2
# Method
I have used a manual to run the differential expression analysis (1).

# Results and discussion
MA plot of foldchange over the mean of normalized counts.
![2022 05 03foldchange counts](https://user-images.githubusercontent.com/98015150/166466021-08343827-9294-4f32-ab85-98ee32a300ba.jpg)

Plot count
![2022 05 02 plotscount](https://user-images.githubusercontent.com/98015150/166466502-0ed67189-8c8d-4052-8129-627df4303d84.jpg)

## Questions
If your expression results differ from those in the published article, why could it be?  

How do the different samples and replicates cluster together? 

What effect and implications has the p-value selection in the expression results? 

What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant? 

Do you need a normalization step? What would you normalize against? Does DESeq do it? 

What would you do to increase the statistical power of you expression analysis? 


***
# References
(1) Bioconducter, htseq-count input, Website http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html, fetched 2022-05-03