## Objective
To complete Assignment 2 by detecting differentially-expressed genes and performing thresholded overrepresentation analysis.

Time estimated: 14 h

Time taken: 11 h

Date started: 28/02/2020

Date completed: 03/03/2020

## Progress
* My goal this week is to finish Assignment 2, which involves taking my dataset of normalized gene expression values from Assignment 1, calling differentially-expressed genes, and then doing thresholded overrepresentation test to look for terms enriched among these genes.
* To start, I read over the description for [Assignment 2](https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%232) again. I also went through the lecture slides for [Lecture 5](https://risserlin.github.io/BCB420-lectures-public/lecture5_differential_expression.html#1) and [Lecture 6](https://risserlin.github.io/BCB420-lectures-public/lecture6_annotation_resources_and_prelim_ORA.html#1), since these contain workflows for differential gene expression analysis and overrepresentation testing.
* I put all of my code for Assignment 2 into a new R notebook. To make this notebook more readable, I added a table of contents by adding "toc: true" and "toc_depth: 1" - this automatically makes a table of contents using all of the headings in my notebook. 
* Since Assignment 2 requires an object made by the code from Assignment 1 (the dataframe of normalized gene expression values), the first part of my A2 notebook is a code chunk that calls my A1 notebook as a child ("r child='420_Assignment_1.Rmd'"). I included "include=FALSE, eval=TRUE" in this code chunk specification so that all of the code gets run, but none of the code or any of its output gets knit to HTML. All of the plain text gets knit to HTML as part of my A2 document, but I specified which parts were from A1 and not A2 by adding "(Assignment 1)" to the end of these headers.
* As another way of making my code more readable, I added "message=FALSE, warning=FALSE, error=FALSE, results='hide'" to the code chunk that installs all of my R packages, so that I supress any startup messages that make the compiled notebook unreadable.
* I also now have a "References" section at the end of my A2 notebook. To automatically fill in this references section, I made a new .bib file called "420_Assignment_2.bib". I put all of my references for both the papers I cited and the packages I used, in BibTeX format. To cite these references within my text, I just used the names I gave each reference within my .bib file preceded by an @. For example, to cite the paper I got my data from within the text, I just wrote "[@matta2019toxoplasma]", and this automatically gets replaced with "(Matta et al. 2019)" when I compile the notebook. I uploaded this .bib file to my GitHub repository.
* As an introduction to my dataset and the paper I got it from, I added an introduction section to my notebook that went over this paper ([_Toxoplasma gondii_ effector TgIST blocks type I
interferon signaling to promote infection](https://www.pnas.org/content/116/35/17480)), the data they collected, and one of the main results they found.
* I also included one of the figures from this paper to show some comparisons between gene expression datasets they did. This figure is in a directory called "Assignment_2_Figures", which I also uploaded to my GitHub repository.
* To start my actual analyses, I filtered my A1 dataset (14,813 genes and 18 columns, with expression data normalized to log2-CPM using TMM) to only include the 6 replicates I want to examine - the 3 replicates for the uninfected cells that weren't treated with IFN-B, and the 3 replicates for the infected cells that weren't treated with IFN-B. I also made an MDS plot using these 6 gene expression columns to see if my replicates clustered based on experimental condition (which they did). 
* I then applied labels to my 6 replicate names to denote their infection status and sequencing batch (since replicates from different experimental conditions were sequenced in the same batch for each of the 3 replicates), and then used these labels to build a gene expression model using `model.matrix`. 
* I had to make my replicate labels into factors using `factors` and manually specify the order as "Uninfected" first and "Infected" second, since otherwise the model would have the control condition as "Infected" and define upregulated and downregulated genes relative to the infected condition.
* I used this model with my gene expression data to call differentially-expressed genes using limma, and then plotted the distribution of expression values and fold-changes as an MA plot.
* I defined "significant" differentially-expressed genes as those with an adjusted p-value (using Benjamini-Hochberg correction) of at most 0.05, and that also had a log-fold change above 1 or below -1 (i.e. where gene expression at least doubled or halved between infected and uninfected cells). Without specifying this log-fold change filter, a pretty large proportion of my genes (~60%) are called as differentially-expressed, which might make it hard to detect overrepresented gene annotations.
* I used these significant limma results to create a list of upregulated genes and a list of downregulated genes, which I combined to make a list of all differnetially-expressed genes (in either direction).
* I used the ComplexHeatmap to make heatmaps of the gene expression values for these 3 lists of differentially-expressed genes, using my log-CPM normalized expression values from Assignment 1.
* For my thresholded overrepresentation tests, I ran g:Profiler 3 times using its [website](https://biit.cs.ut.ee/gprofiler/gost). I did 1 run using just my upregulated genes, 1 run using just my downregulated genes, and 1 run using all of my differentially-expressed genes together. 
* For all 3 of my g:Profiler runs, I set "Organism" to "Homo sapiens" and used a significance cutoff of 0.05 using Benjamini-Hochberg correction. I used 4 sets of annotations each time: GO biological process, KEGG, Reactome, and WikiPathways. For genes with mulitple Ensembl IDs, I used the ID that had the most GO annotations associated with it.
* For the results from all 3 of my lists, I went to g:Profiler's output and took a screenshot of the 20 most significant terms from each of the 4 annotation datasets. I also saved the plot that g:Profiler makes of the distribution of significance values for all returned terms. I put all of these plots in my "Assignment_2_Figures" directory, and from there put them all in my notebook.
* After finishing my R notebook, I tried checking to make sure that it compiled in the BCB420 Docker enviroment using the Docker command given on the Assignment 2 page (`docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2_DanielFusca.Rmd',output_file='/home/rstudio/projects/A2_DanielFusca.html')" > processing_output_filename)`) but I couldn't get this code to work - I couldn't specify the path to my A2 directory correcting using the -v option since the 

## Conclusion
* After calling differentially-expressed genes using limma, I found 2101 genes that were significantly overexpressed in infected cells, and 1445 significantly underexpressed genes, for a total of 3546 differentially-expressed genes.
* On all of my heatmaps of gene expression data, the 3 replicates within each experimental condition very clearly clustered with each other (and not with replicates in the other condition), as expected based on my MA plots.
* The heatmaps I made with ComplexHeatmap showed that the genes I called "upregulated" indeed had higher expression in infected cells, and the genes I called "downregulated" indeed had lower expression in my infected cells.
* My 2101 significantly upregulated genes were most enriched for gene annotations involving DNA replication, DNA repair, and the cell cycle.
* My 1445 significantly downregulated genes were most enriched for gene annotations involving cell adhesion, the extracellular matrix, and cytoskeletal organization.
* Using all 3546 differentially-expressed genes at the same time with g:Profiler returned these same terms (DNA replication, cell cycle, cell adhesion, and cytoskeletal organization),
* I was a bit surprised that no terms about the immune system or host defenses were enriched among these differentially-expressed genes, but this makes a bit of sense in the context of the Matt et al. (2019) paper that I got this gene expression data from. In this study, the authors found that _T. gondii_ can supress the expression of genes involved in host immune system signaling, so I think the lack of any immune system terms among my top gene annotations makes sense.
* I looked around for papers 


## Outlook
