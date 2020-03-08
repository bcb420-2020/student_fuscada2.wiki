## Objective
To complete the assigned homework about using GSEA to detect genesets enriched among a list of ranked genes.

Time estimated: 3 h

Time taken: 2 h

Date started: 07/03/2020

Date completed: 07/03/2020

## Progress
* For next week's class, I need to do the latest homework posted on the Student Wiki, which can be found [here](https://github.com/bcb420-2020/Student_Wiki/wiki#homework-assignment---due-march-102020).
* Since this homework involves using GSEA, I read over the paper by Subramaniana et al. describing GSEA, ["Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles"](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/). This paper talks about the motivation behind GSEA (to detect genesets correlated with phenotypes while considering data for all genes, instead of just a subset of significant genes) and some of the methodology behind how GSEA works (e.g. calculating an enrichment score for each geneset based on a running sum, and determining the significance of this enrichment score using permutations). We talked about GSEA in [Lecture 7](https://risserlin.github.io/BCB420-lectures-public/lecture7_review_intro_to_GSEA.html#1), so this was mostly just a review.
* To start, I downloaded the ranked list of genes from [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk). Genes with positive scores are more expressed in the mesenchymal subtype, and genes with negative scores are more expressed in the immunoreactive subtype. 
* I also downloaded [this GMT file](http://download.baderlab.org/EM_Genesets/February_01_2020/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_February_01_2020_symbol.gmt) of gene annotations from the Bader lab. This geneset is the version from February 1 2020, and contains GO biological process and pathway annotations, but no GO IEA genesets (ones that are determined computationally). 
* After downloading these files, I downloaded and installed GSEA using [GSEA's website](https://www.gsea-msigdb.org/gsea/downloads.jsp).
* I ran GSEA using the mesenchymal-immunoreactive list as my list of ranked genes, and the Bader lab GMT file as my list of gene sets. I kept the number of permutations at 1000, and set the maximum gene set size to 200 (I left the minimum size as 15). I set "Collapse/Remap to gene symbols" to "No_collapse", since this ranked list already contains the symbol for each gene. I left all other parameters as default.
* After GSEA finished running, I went to the directory where the output was stored and opened the "index.html" file. From here, I looked at the enrichment results for both the positive end of the list (mesenchymal genes) and the negative end of the list (immunoreactive genes), by clicking on the "Detailed enrichment results in html format" link under the "Enrichment in phenotype" headings. From each of these results files, I clicked on the "Details ..." link for the gene at the top of each list, which lead to pages with more information about that geneset.

## Answers to homework questions
1. **Explain the reasons for using each of the above parameters.**
   * The ranked mesenchymal-immunoreactive file is the input data for GSEA - using this ranked list, GSEA attempts to find genesets that are enriched at either end of the list. 
   * The Bader lab list is the list of genesets that GSEA uses to detect significantly-enriched genesets among the ranked list. For each set of genes on this list, GSEA calculates an enrichment score and a corrected significance value (for both the positive and the negative end of the list), which allows me to detect the most significant genesets at either end. We use the GO BP and pathway genesets because these give us the best idea of the overall biological processes that may be significant, rather than specific details like biochemical function or cellular localization. IEA annotations are excluded since these are determined electronically and not curated manually, so we are less confident in these annotations compared to other GO annotations.
   * We limit the size of the geneset to a maximum of 200 (a minimum of 15 is the default for GSEA) in order to exclude really general processes or pathways that contain a very large number of genes, since these genesets can be so broad that they're not very informative. Also, limiting the number of genesets that GSEA uses speeds up the runtime so that it finishes faster.
   * Geneset permutation is used in order to calculate significance values for the enrichment scores of each geneset. By performing geneset permutation (in this case, 1000 times for each geneset), GSEA creates a null distribution of enrichment scores. By comparing the observed enrichment score to this null distribution, GSEA can calculate how significant the observed enrichment score is.
2. **What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype?**
   * The top geneset returned for the mesenchymal subtype is "HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION". This geneset has a p-value of 0.0, an ES of 0.86477077, an NES of 2.6241999, and an FDR of 0.0. There are 110 genes in the leading edge of this geneset (those genes that appear in the ranked list before the maximum enrichment score is reached). The top gene in this geneset (the one with the highest rank in the ranked list) is FBN1, which appears 5th on the ranked list with a rank of 32.3996814983324.
   * The top geneset returned for the immunoreactive subtype is "HALLMARK_INTERFERON_ALPHA_RESPONSE". This geneset has a p-value of 0.0, an ES of -0.8591561, an NES of -3.0553286, and an FDR of 0.0 There are 68 genes in the leading edge of this geneset. The top gene in this geneset (the one with the lowest rank in the ranked list) is PSMB9, which appears last on the ranked list with a rank of -18.3590574351204. 
 
## Outlook
Now that I'm done with this homework assignment and I have a better grasp on how to use GSEA, my next task is to complete Assignment 3. This assignment hasn't been posted yet, so there's not much I can do until the assignment is released. In the meantime though, I can start reviewing how to use Cytoscape (I've used it before, but it's been a while), since Assignment 3 will involve using Cytoscape.

