## Objective
To go through all of the provided preparatory material on the course website, in order to prepare for the quiz on January 21.

Time estimated: 12 h

Time taken: 13 h

Date started: 19/01/2020

Date completed: 20/01/2020

## Progress
* Quiz on Tuesday will test knowledge of the preparatory material found on the course website
* Three main sections: Basic course prep (https://bcb420-2020.github.io/General_course_prep/), R basics (https://bcb420-2020.github.io/R_basics/), and Bioinformatics basics (https://bcb420-2020.github.io/Bioinfo_Basics/)
* I read through all of the notes in each of these sections, except for the chapters of Bioinformatics basics that were marked as not being on the quiz
* Already had R and RStudio installed, so didn't need to download it to get set up
* Followed along with the code by also running it in my own RStudio session
* Also went through all of the designated tasks in each section
* To access some of the scripts mentioned in some of the tasks, I made a new RStudio project and cloned from the GitHub directory https://github.com/hyginn/R_Exercise-BasicSetup to get some of the scripts (such as subsettingPractice.R for examples on how to subset R objects)
* For some of the chapters in the Bioinformatics basics section, I read through the lecture slides that were linked to in the Tasks (e.g. the slides about abstractions in bioinformatics). The link for the "Storing Data" notes didn't seem to work, but I managed to find it on Boris Steipe's wiki here: http://steipe.biochemistry.utoronto.ca/abc/assets/BIN-Storing_data.pdf
* Also went through the pictures I took of my marked practice quiz to go over the mistakes I made

## Conclusion
* I already knew basic R and introductory bioinformatics, so a lot of this was review for me
* I refreshed my memory on how to make and operate on matrices, since this is one of the topics I had difficulty with on the practice quiz - format to subset matrices (and dataframes) is [rows, columns], and when matrices are made from a vector, first column 1 is entirely filled with the first (nrows) objects, then column 2 with the next (nrows) objects, and so on
* Also focused on subsetting in general since there was a lot of this on the practice quiz - this included stuff I wasn't familiar with like using negative indices to exclude items, and accessing rows/columns using vectors of Boolean values or strings for row/column names
* Learned about some useful functions that were completely new to me, like `ifelse()`, `all()`, `any()`, and `grep()`
* Reviewed the difference between &/| and &&/|| since I was confused about this on the practice quiz - &/| are vectorized and what you normally want to use when subsetting and filtering R objects; &&/|| short-circuit and are what you normally want to use for conditionals in things like `if()` or `while()` statements
* Should now be ready to write the quiz on Tuesday

## Outlook
* Obvious next task is to write the quiz on Tuesday
* After that, need to start working on [Assignment 1](https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%231) since that's due in two weeks. First task there is to find a GEO dataset that interests me and conforms to the assignment guidelines
