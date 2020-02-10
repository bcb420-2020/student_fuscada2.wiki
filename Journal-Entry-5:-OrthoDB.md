## Objective
To complete the annotation dataset homework described at the end of Lecture 5.

Time estimated: 2 h

Time taken: 3 h

Date started: 09/02/2020

Date completed: 09/02/2020

## Progress
* At the end of this week's lecture, we were given a homework assignment to find an annotation dataset for human genes and record details about this dataset in our journal.
* First, I looked for an appropriate dataset. Since I'm interested in evolutionary biology, I looked around for datasets that annotated human genes with their orthologs (genes in other species that descend from the same gene in their common ancestor). 
* After some looking around, I found the [OrthoDB](https://www.orthodb.org/) database. To get a better understanding of this annotation dataset, I read the most recent [paper](https://academic.oup.com/nar/article/47/D1/D807/5160989) associated with this dataset, went through some of the database's [documentation](https://www.orthodb.org/orthodb_userguide.html), and looked up some example human genes in the database to get a sense for what the results look like.
* I then went to the [Student Wiki](https://github.com/bcb420-2020/Student_Wiki/wiki) and edited the page with my name, the name of the annotation dataset I selected, and a link to this journal entry.
* I answered the 6 questions associated with this homework assignment in the section below.

## Answers to homework questions
After looking through the [OrthoDB](https://www.orthodb.org/) database, its [associated publication](https://academic.oup.com/nar/article/47/D1/D807/5160989), and its [documentation](https://www.orthodb.org/orthodb_userguide.html), here's some of the information I gathered:
1. **What sort of data is it? What sort of information does it offer us?**
   * OrthoDB organizes over 37 million genes from almost 14,000 different species into groups of orthologs (genes from different species that descended from a common ancestor gene through speciation). Currently, there are over 8.5 million different groups of orthologous genes. For each gene, there are orthogroups encompassing different major clades - for example, a human gene would be in a set of orthologs from primate species, a broader set of orthologs from mammal species, an even broader set of orthologs from vertebrate species, and so on. So, users can look up a gene in one species and find a list of orthologs that includes the gene of interest.
    * Each group of orthologous genes also has a list of other functional annotations for the genes found in that group, including KEGG, GO, and InterPro domain annotations, along with how many genes in the orthogroup carry each annotation.
    * Groups of orthologs also have evolutionary descriptions of the genes contained within, such as how many copies of the gene exist in each species, how fast or slow the genes are evolving based on sequence divergence, and how much the genes vary in sequence length and exon structure.
2. **When and where was it published? Was it published?**
   * OrthoDB was originally published in the 2007 paper [OrthoDB: the hierarchical catalog of eukaryotic
orthologs](https://academic.oup.com/nar/article/36/suppl_1/D271/2507124) in Nucleic Acids Research. The most recent publication for OrthoDB, associated with Version 10 of the database, is the 2018 paper [OrthoDB v10: sampling the diversity of animal, plant, fungal, protist, bacterial and viral genomes for evolutionary and functional annotations of orthologs](https://academic.oup.com/nar/article/47/D1/D807/5160989) in Nucleic Acids Research. 
3. **Is this annotation set updated regularly or is it a static source?**
   * OrthoDB is updated regularly, with major new versions being released every couple of years. The most recent version (Version 10) was released in [2018](https://academic.oup.com/nar/article/47/D1/D807/5160989), with Version 9.1 coming out in [2016](https://academic.oup.com/nar/article/45/D1/D744/2605742) and Version 8 releasing in [2014](https://academic.oup.com/nar/article/43/D1/D250/2439459).
4. **Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**
   * The main web interface for OrthoDB can be found [here](https://www.orthodb.org/). A number of different files used to make this dataset, such as a FASTA file of all amino acid sequences in the database, or the taxonomy groupings used to group orthologues, can be downloaded from [this page](https://www.orthodb.org/?page=filelist). Data can also be downloaded through OrthoDB's API. 
5. **How is the data formatted and released? Does it exist in some sort of standard file format?**
    * Data for each orthologous group of genes is presented as a webpage, but the OrthoDB API can be queried to return annotation details in JSON format. Protein sequences for a group of genes can also be obtained in either FASTA or tab-delimited format. FASTA and tab-delimited files for the entire database can also be downloaded [here](https://www.orthodb.org/?page=filelist). NCBI and UniProt pages for genes also contain links to the respective OrthoDB entry.
6. **What identifiers are associated with these annotations?**
    * Every group of orthologous genes comes with its own accession number within the OrthoDB database. For example, the set of mammalian genes orthologous to the human gene ACBD6 is [162369at40674](https://www.orthodb.org/?query=162369at40674). Every gene within an orthogroup (e.g. the human version of ACBD6) comes with commonly used sequence identifiers such as UniProt, Ensembl, and RefSeq identifiers, where available.


## Outlook
My next major task for this course is now going to be to complete Assignment 2, where I use my cleaned and normalized dataset from Assignment 1 to detect differentially-expressed genes between my control and test conditions. Since Assigment 2 hasn't been posted yet, there's not much I can do at the moment besides familiarize myself with some useful packages like edgeR.
