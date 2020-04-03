## Objective
To complete Assignment 3 by performing non-thresholded gene set enrichment analysis on my ranked list of genes, and by visualzing the results in Cytoscape using the EnrichmentMap pipeline.

Time estimated: 12 h

Time taken: 13 h

Date started: 29/03/2020

Date completed: 02/04/2020

## Progress
* My goal here is to complete Assignment 3, which involves taking my differential expression results from Assignment 2, performing non-thresholded gene set enrichment analysis on the entire set of genes, and viewing the results in Cytoscape. The full description of this assignment can be found [here](https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%233). 
* To start, I reviewed the lecture notes for [Lecture 7](https://risserlin.github.io/BCB420-lectures-public/lecture7_review_intro_to_GSEA.html#1) and [Lecture 10](https://risserlin.github.io/BCB420-lectures-public/lecture10.html#1), as these contain details about running GSEA and parts of the EnrichmentMap pipeline. I also went over [these slides](https://cytoscape.org/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/) about the entire EnrichmentMap pipeline, along with the accompanying [paper](https://www.nature.com/articles/s41596-018-0103-9) describing the EnrichmentMap pipeline. To refresh my memory on how to run GSEA, I re-read my [journal entry](https://github.com/bcb420-2020/student_fuscada2/wiki/Journal-Entry-8:-GSEA-Homework) where I ran GSEA as part of a previous homework assignment.
* I made a new R notebook to contain all of my code for Assignment 3. I used my notebook from Assignment 2 as a template, so my A3 notebook also has a table of contents and headers for each section. I also copied my .bib file from Assignment 2 and renamed it to "A3_DanielFusca.bib". I put all of the citations from my A3 notebook into this file, and cited them within the text using @ followed by the name of the citation. 
* I need my A3 notebook to have access to the differential expression results from A2, so I had my A3 notebook compile my A2 notebook. I wanted to avoid what I did with A2, where compiling my notebook from A1 caused all of the text from A1 to be knit to the A2 HTML file. I managed to compile A2 without knitting all of its text to my A3 HTML by compiling it with knitr's `knit_child` function, specifying this code block as `r include=FALSE, eval=TRUE`.
* To start my A3 notebook, I copied over my introduction section from Assignment 2, but I updated it by adding a paragraph at the end summarizing what I did in Assignment 2. 
* Before I ran my non-thresholded gene set enrichment analysis, I used my differential expression results from A2 to calculate a rank for all of my 14,813. The rank for each gene is calculated as the sign of the log fold-change times the -log10 of the adjusted p-value for its differential expression. So, genes with more positive ranks (top of the list) are more upregulated in infected cells, and genes with more negative ranks (bottom of the list) are more downregulated in infected cells. 
* Along with this ranked gene list, I downloaded [this GMT file of genesets from the Bader lab](http://download.baderlab.org/EM_Genesets/March_01_2020/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2020_symbol.gmt). This is similar to the GMT I used for the previous GSEA homework that I did (pathway and GO BP data but no IEA terms), except the one I'm using here is for the March 2020 release instead of the February 2020. 
* Using this ranked gene list and this GMT file, I ran a pre-ranked gene set enrichment analysis using GSEA. I ran it with 1000 permutations, using a maximum geneset size of 500 and a minimum geneset size of 15.
* After running GSEA, I installed the full EnrichmentMap app pipeline on my version of Cytoscape, and then used EnrichmentMap to load in my GSEA results into Cytoscape as a network, where each node is an upregulated or downregulated geneset. I set the FDR q-value cutoff to 0.05 and left all other parameters as default. 
* I then used AutoAnnotate to cluster my network, and to automatically annotate these clusters. I used the default parameters for running clusterMaker and WordCloud, and did clustering without making singleton clusters. 
* After this clustering and annotation, I made a publication

## Conclusion
* My HTML rendered R notebook can be viewed [here](https://bcb420-2020.github.io/student_fuscada2/A3_DanielFusca.html), and the code for my R notebook can be viewed [here](https://github.com/bcb420-2020/student_fuscada2/blob/master/A3_DanielFusca.Rmd).
* I double-checked that the top 10 and bottom 10 genes in my ranked gene list match the 10 most significantly upregulated and 10 most significantly downregulated genes I manually extracted in Assignment 2. They do match, so I'm pretty confident that I made the ranked list correctly.
* Using GSEA, I found 589 genesets that were enriched for upregulated genes at an FDR <= 0.05, and 246 genesets enriched for downregulated genes at an FDR <= 0.05. The 20 upregulated genesets with the highest positive Normalized Enrichment Score (NES) included many genesets related to DNA replication and the cell cycle. The 20 downregulated genesets with the lowest negative NES included many genesets related to vesicle transport and the cytoskeleton.
* Loading my GSEA results into Cytoscape created a network with 830 nodes and 7272 edges. 586 nodes had a positive NES, and 244 had a negative NES.

* In general, the major upregulated themes I detected (DNA replication, DNA repair, and the cell cycle) are similar to the upregulated themes from Assignment 2, but the major downregulated themes here (vesicle transport and organization, and the cytoskeleton) are fairly different from what I saw in Assignment 2 (in A2, the dominant downregulated themes involved cell adhesion, the extracellular matrix, and the cytoskeleton).
* Unlike Assignment 2, I did find that a couple of clusters of immune system-related genesets that were upregulated (ones involving lymphocytes and interleukin signalling). I don't think this contradicts the findings from the original paper where I got my data from (that *T. gondii* suppresses the upregulation of host immune system signalling), since that study was focused on interferon signalling pathways, which I'm pretty sure aren't upregulated in the data here.

## Outlook