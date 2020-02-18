## Objective
To complete the assigned homework about using g:Profiler to analyze a set of genes.

Time estimated: 3 h

Time taken: 2 h

Date started: 17/02/2020

Date completed: 17/02/2020

## Progress
* Over reading week, an assignment was posted on the [Student Wiki](https://github.com/bcb420-2020/Student_Wiki/wiki#homework-assignment---due-february-25-2020) to perform enrichment analysis on a set of genes using the [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) program
* So, I took the [given list of genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) and uploaded it to g:Profiler
* On g:Profiler, I set the "significance threshold" option to Benjamini-Hochberg FDR, and left the threshold as 0.05
* The only data sources I used for my run of g:Profiler were GO biological process, Reactome, and WikiPathways
* There were 3 genes that mapped onto 2 different Ensembl IDs - as shown in class, I used the option to select the Ensembl IDs with the most GO annotations
* g:Profiler then produced a set of enriched terms among the given list of genes, which I navigated to by going to the bottom of the page and clicking the "Detailed Results" tab
* To get the number of genes within each category (overall and also within my queried list), I clicked on the double arrow in the "Detailed Results" tab and looked and the displayed count data
* I used the information here to answer the given 6 homework questions below

## Answers to homework questions
1. **What is the top term returned in each data source?**
   * Using Benjamini-Hochberg FDR with a cutoff value of 0.05, the top term for GO biological process is "immune response" (adjusted p-value of 5.878×10^-147), the top term for Reactome is "Immune System" (adjusted p-value of 2.436×10^-76), and the top term for WikiPathways is "Allograft Rejection" (adjusted p-value of 7.960×10^-21).
2. **How many genes are in each of the above genesets returned?**
   * There are 2286 genes labelled as "immune response", 2146 genes labelled as "Immune System", and 88 genes labelled as "Allograft Rejection".
3. **How many genes from our query are found in the above genesets?**
   * This query contains 283 genes labelled as "immune response", 221 genes labelled as "Immune System", and 32 genes labelled as "Allograft Rejection" (the query contains 485 genes in total).
4. **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
   * After limiting the returned genesets to those with 5-200 genes only, the results do indeed change. The top term for GO biological process is now "response to interferon-gamma" (adjusted p-value of 3.038×10^-35; 50 of the 196 genes with this label are in our query), the top term for Reactome is now "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell" (adjusted p-value of 1.278×10^-28; 47 of the 181 genes with this label are in our query), and the top term for WikiPathways is still "Allograft Rejection" (same adjusted p-value and gene counts as before).
   * Limiting the returned genesets based on size reduces the number of returned genesets - for example, without any size cutoff, there are 1360 significant GO BP genesets, but with the size cutoff there are only 882 significant GO BP genesets.
5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
   * Since the most significant terms enriched among this query list have to do with immune system responses (e.g. "Immune System", "immune response", "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell"), I think the queried list of genes represents those from the **Immunoreactive** expression subtype.
6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?**
   * If we limit the returned genesets to those with between 5 and 200 genes, then none of the returned genesets (either GO BP, Reactome, or WikiPathway) contain TFEC (I determined this using the "Detailed Results" tab, where for each significant geneset there's a row of squares filled in to denote which queried genes are in that geneset). However, if we don't limit the size of the returned genesets, then there are some large GO biological process genesets that contain TFEC - for example, "response to stimulus", "response to stress", and "cellular response to stimulus" all contain TFEC (there are still no returned Reactome or WikiPathway pathways that contain TFEC).
   * To determine which terms TFEC is associated with in g:Profiler, I downloaded the "ENSG.gmt" zip file that g:Profiler provides in its section for Data sources. I unzipped this folder and looked at the files for all 3 types of GO term (biological process, molecular function, and cellular component), as well as the files for Reactome and WikiPathway. Each row in these files is a different term/pathway, followed by the genes in that term/pathway. The genes here are given as Ensembl IDs, so I searched these files for TFEC's Ensembl ID ("ENSG00000105967") and counted how many terms/pathways contained TFEC. There are 87 GO biological process genesets that contain TFEC (e.g. "RNA metabolic process", "regulation of gene expression", "response to heat"), 26 GO molecular function genesets (e.g. "double-stranded DNA binding", "organic cyclic compound binding", "transcription coactivator activity"), and 26 GO cellular component genesets (e.g. "nuclear chromatin", "chromosome", "nucleoplasm"). However, there were no Reactome or WikiPathway genesets that contained TFEC. This explains why none of the significant Reactome or WikiPathway genesets among our query list contained TFEC - neither of these data sources have any annotations for TFEC.

## Outlook
Now that this homework assignment is done, my only task is to work on Assignment 2. My first approach there should be to figure out how to conduct differential gene expression (probably using edgeR), and then looking for differentially-expressed genes.

