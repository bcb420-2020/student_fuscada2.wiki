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


## Outlook


