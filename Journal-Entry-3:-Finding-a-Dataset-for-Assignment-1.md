## Objective
To find a gene expression dataset on GEO that meets the criteria given in Assignment 1.

Time estimated: 4 h

Time taken: 4 h

Date started: 28/01/2020

Date completed: 29/01/2020

## Progress
* [Assignment 1](https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%231) requires me to find a gene expression dataset on GEO
* Dataset needs to: have healthy human cells for one of the experimental conditions, published within the last 5 years, have at least 3 replicates per experimental condition, and have data for as many genes in the human genome as possible
* Ideally dataset should have raw count data instead of only normalized counts like RPKM
* Dataset can be from either microarrays or batch RNA-seq, but I want to use an RNA-seq dataset since I've analyzed RNA-seq data before, and RNA-seq is probably more relevant nowadays than microarray experiments
* Since I've done research on the parasite _Toxoplasma gondii_ in the past, I think it would be interesting if the experimental treatment used for my dataset involved infection of human cells with _T. gondii_
* To find a suitable dataset, I went to the GEO website (https://www.ncbi.nlm.nih.gov/geo/) and searched "Toxoplasma gondii"
* I then filtered the results so that the species was "Homo sapiens" and the study type was "expression profiling by high throughput sequencing"
* Doing so narrowed down the results to 13 different datasets. I went through these datasets, looking for an experiment that interested me and that appeared to meet all of the criteria for Assignment 1 (e.g. published within the last 5 years, at least 3 replicates per experimental condition)
* Eventually I settled on this dataset from 2019: [Effect of Toxoplasma gondii efector TgIST on global transcriptome of human foreskin fibroblasts (HFFs) upon type I IFN activation](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE125066). The identifier for this dataset is GSE125066.
* I then edited the [Student Wiki](https://github.com/bcb420-2020/Student_Wiki/wiki) to add my name and the above dataset to the Assignment 1 signup table
* The dataset I chose is associated with the paper found here: https://www.pnas.org/content/116/35/17480. So, I read through this paper in order to get a better idea of the experimental design that generated my dataset.

## Conclusion
* [My dataset](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE125066) comes from human foreskin fibroblast (HFF) cells. There are 6 different experimental treatments: there's expression data from uninfected cells, cells infected with wild-type _T. gondii_, and cells infected with genetically-modified _T. gondii_ that are missing a protein normally secreted during infection. For each of these 3 conditions there's one treatment where the HFF cells are treated with IFN-B (a signalling molecule for activating host defenses), and another treatment without any IFN-B. Each of these 6 treatments has 3 replicates, for a total of 18 different samples
* For my project, I think I only want to focus on comparing the uninfected, untreated HFF cells with the wild-type infected, untreated HFF cells. This comparison would tell me how gene expression normally changes in HFF cells upon _T. gondii_ infection. 
* Each of the 18 samples has 2 supplementary files: a "GE" dataset that counts expression for 57,773 human genes, and a "TE" dataset that has count data for 173,446 human transcripts (counting genes with different transcripts multiple times). For my project, I probably want to go with the GE datasets
* Each GE dataset comes with gene name, gene location, raw counts, normalized counts in both TPM and RPKM, and an Ensembl ID for each gene
* For my project, I can get just the raw counts for each gene, and then map the Ensembl IDs onto HUGO symbols


## Outlook
* Now that I have a dataset, need to proceed with Assignment 1 by cleaning up the dataset (normalizing and looking for any outliers) and mapping gene identifiers onto HUGO symbols
* Should go over the lecture slides from this week (https://risserlin.github.io/BCB420-lectures-public/lecture4_data_exploration_and_normalization.html#1) since that gives an overview of what I should be doing
* Need to set up an R Notebook since that's how this assignment will be handed in
