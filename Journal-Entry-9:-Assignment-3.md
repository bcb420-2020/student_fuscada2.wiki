## Objective
To complete Assignment 3 by performing non-thresholded gene set enrichment analysis on my ranked list of genes, and by visualzing the results in Cytoscape using the EnrichmentMap pipeline.

Time estimated: 12 h

Time taken: 13 h

Date started: 29/03/2020

Date completed: 02/04/2020

## Progress
* My goal here is to complete Assignment 3, which involves taking my differential expression results from Assignment 2, performing non-thresholded gene set enrichment analysis on the entire set of genes, and viewing the results in Cytoscape. The full description of this assignment can be found [here](https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%233). 
* To start, I reviewed the lecture notes for [Lecture 7](https://risserlin.github.io/BCB420-lectures-public/lecture7_review_intro_to_GSEA.html#1) and [Lecture 10](https://risserlin.github.io/BCB420-lectures-public/lecture10.html#1), as these contain details about running GSEA and parts of the EnrichmentMap pipeline. I also went over [these slides](https://cytoscape.org/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/) about the entire EnrichmentMap pipeline, along with the accompanying [paper](https://www.nature.com/articles/s41596-018-0103-9) describing the EnrichmentMap pipeline. 
* I made a new R notebook to contain all of my code for Assignment 3. I used my notebook from Assignment 2 as a template, so my A3 notebook also has a table of contents and headers for each section. I also copied my .bib file from Assignment 2 and renamed it to "A3_DanielFusca.bib". I put all of the citations from my A3 notebook into this file, and cited them within the text using @ followed by the name of the citation. 
* I need my A3 notebook to have access to the differential expression results from A2, so I had my A3 notebook compile my A2 notebook. I wanted to avoid what I did with A2, where compiling my notebook from A1 caused all of the text from A1 to be knit to the A2 HTML file. I managed to compile A2 without knitting all of its text to my A3 HTML by compiling it with knitr's `knit_child` function, specifying this code block as `r include=FALSE, eval=TRUE`.