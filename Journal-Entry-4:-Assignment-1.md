## Objective
To complete Assignment 1 by downloading my GEO dataset, cleaning it, mapping Ensembl IDs to HUGO symbols, and normalizing.

Time estimated: 12 h

Time taken: 15 h

Date started: 01/02/2020

Date completed: 03/02/2020

## Progress
* To start, I read over the requirements for [Assignment 1](https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%231) one more time, to get a better understanding of what I need to do
* I also went through [Lecture 3](https://risserlin.github.io/BCB420-lectures-public/lecture3_expression_analysis.html#1) and [Lecture 4](https://risserlin.github.io/BCB420-lectures-public/lecture4_data_exploration_and_normalization.html) again, since these give an overview of the pipeline I neeed to implement
* Since I need to hand in this assignment as an R Notebook, I read over [this tutorial of R Notebooks](https://bookdown.org/yihui/rmarkdown/notebook.html), since I had never used them before. I've used R Markdown documents before, so a lot of this was familiar to me
* Before I figured out how to download my dataset, I went to the [GEO page for it](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE125066) to see how everything is structured. There are 6 experimental groups (including the control) done at 3 replicates each, for a total of 18 different samples. I then downloaded the supplementar CSV file and looked at it, to see how this dataset is structured
* This CSV file has 389 different columns and 57,773 rows (1 for each gene). Each of the 18 replicates has a bunch of columns with a lot of different stats, and among these columns are the raw expression counts for each replicate - these are the columns with "Total exon reads" in their names. Each gene also has a name and an Ensembl ID. This dataset should be good to use for this assignment.
* Before starting the assingnment, I decided which of these 6 experimental groups I wanted to compare (since for differential expression I only need 1 control condition and 1 test condition). I'm interested in how regular *T. gondii* affects gene expression, so I decided to compare the uninfected human cells to the wild-type *T. gondii*-infected cells (since there's also an infection treatment with mutant *T. gondii*), both without any additional IFN-B treatment. So, I would only be comparing 6 different replicates for differential-expression. However, for the purposes of this assignment, I decided to clean and normalize the data from all 18 replicates.
* I then made an R Notebook using RStudio and started implementing my pipeline into the notebook. I won't go through all of the details here (since everything I wrote is given and explained in the R Notebook, as part of the assignment), but I can give a general overview of what code I wrote
* I first wrote code to check if the packages I needed for the pipeline were installed, and to install them if they weren't already. I added to this to check for more packages as I added more packages to my pipeline - by the end, I had it check and install 5 packages (BiocManager, GEOquery, edgeR, biomaRt, and ggplot2).
* Next, based off of some code shown in Lecture 3, I downloaded my dataset off of GEO using GEOquery, but only after checking to see if I had downloaded it already (downloading it automatically puts it in a directory called "GSE125066" that I can check the existence of). To save time, I didn't download the data if it was already downloaded. 
* After loading this dataset into R as a dataframe, I set the rownames to be the Ensembl ID of the gene in that row, and filtered the dataset to only keep 19 columns (the raw gene expression counts for each replicate, and the name of the gene in each row). I renamed the 18 gene expression columns to match their names on the GEO page (e.g. UI_UT_RepA, RH_IFNB_RepC), since the default names of these columns are long and hard to understand.
* I checked how many rows this dataframe has - there are 57,773 rows (1 for each gene), and each row has a unique name and Ensembl ID. I also checked to make sure that all of these are actual counts (i.e. non-negative integers), and that there were no missing values in my dataset.
* I then cleaned up my dataset by removing all of the rows that had really low expression counts. In Lecture 4, we went over how edgeR advises to get rid of genes without at least 1 count per million in at least n of the samples, where n is the number of replicates in your smallest experimental group. Since all of my experimental groups have 3 replicates, I used edgeR's `cpm` function to convert my raw expression data to counts per million, and then get rid of all the genes without at least 1 count per million in at least 3 different samples. Doing this reduced my number of genes from 57,773 to 14,822, meaning I removed 42,951 genes.
* After filtering out lowly-expressed genes, I used the biomaRt package to map my remaining 14,822 Ensembl IDs onto HUGO symbols. My use of biomaRt's `useEnsembl` and `getBM` functions to query Ensembl was based off of code shown in Lecture 4. Since querying Ensembl was also kind of slow, I saved the resulting mapping as an RData object after running it the first time, and then for subsequent runs of my code I just loaded this RData object to get my mapping. When I tried querying Ensembl initially, I kept getting errors from the server - I resolved this issue by manually specifying the Ensembl "host" to be a different location, based on [this post](https://support.bioconductor.org/p/122843/#122887) from the Bionconductor support forum.
* One Ensembl ID (ENSG00000230417) mapped onto 2 different HUGO symbols - since this Ensembl ID came with a HUGO symbol in the initial GEO dataset, I just used the HUGO symbol already in the dataset and discarded the other one.
* For the 1007 Ensembl IDs that didn't map onto any HUGO symbol, I also just gave these genes the HUGO symbol already associated with them in the GEO dataset.
* After this, there were 9 pairs of Ensembl IDs where both IDs in the pair mapped onto the same HUGO symbol. To resolve these conflicts, I added together the raw counts for all pairs of Ensembl IDs with the same HUGO symbol, leaving just 1 row in my dataframe with a single set of expression values and 1 HUGO symbol.
* I cleaned up my dataset by setting the rownames to be HUGO symbols, and removing all columns except the 18 giving raw gene expression values. After doing this I'm left with a dataframe with 18 columns (1 for each replicate) and 14,813 rows (1 for each gene).
* I then normalized my expression data to log2-CPM (Counts per Million) values, using the Trimmed Mean of M-values (TMM) method. This was done using the edgeR package, based on code shown in Lecture 4. For comparison purposes, I also tried doing log2-CPM normalization without any TMM normalization, to see the effect of TMM.
* I compared the distributions of my data with and without TMM normalization (but still with log2-CPM normalization) using boxplots and density graphs (the latter of which I made using ggplot2). 
* I also looked at how my 18 replicates clustered together by making an MDS plot before any normalization, with log2-CPM normalization but no TMM, and with both log2-CPM and TMM normalization. Additionally, I looked at the distribution of dispersion for all of my genes before and after TMM normalization.
* After finishing up my notebook and testing that it compiled to HTML properly, I knitted the R notebook to HTML, submitted the HTML file on Quercus, and pushed both the R notebook and the HTML file to my GitHub repository.

## Conclusion
* All of the plots I made can be found in my Assignment 1 submission - the HTML file can be viewed [here](https://bcb420-2020.github.io/student_fuscada2/420_Assignment_1.html), and the code for the R notebook can be viewed [here](https://github.com/bcb420-2020/student_fuscada2/blob/master/420_Assignment_1.Rmd). 




## Outlook

