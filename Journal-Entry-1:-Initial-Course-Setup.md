## Objective
To complete the assigned initial course setup, which involves creating a repository, setting up my journal, and installing Docker.

Time estimated: 3 h

Time taken: 4 h

Date started: 07/01/2020

Date completed: 09/01/2020

## Progress
### Plagiarism Unit
* Like BCB410, first journal entry should include Dr. Steipe's plagiarism unit
* Read through the section of the course notes about plagiarism found here: https://bcb420-2020.github.io/General_course_prep/plagiarism.html
* Already familiar with this material since it was the subject of my first journal entry for BCB410
* Conclusion: properly attribute all ideas that aren't my own, including code snippets taken from the Internet

### Setting up course repository
* First assignment of the course involves setting up my repository on the course GitHub, according to the instructions here: https://github.com/bcb420-2020/General_Course_Info/wiki#initial-set-up
* Posted an issue on the Student Wiki with my GitHub username so that Ruth could create a repository for me
* Repository can be found at https://github.com/bcb420-2020/student_fuscada2
* Didn't have permission to write to this repository at first, but after I told Ruth about it she re-sent the email that added me to the bcb420-2020 organization, so I can edit it now
* Created the initial wiki page according to this template: https://github.com/bcb420-2020/ExampleStudent/wiki
* My wiki can be found at https://github.com/bcb420-2020/student_fuscada2/wiki
* Edited the README file on my repository to link back to this README, and then pushed the change to master branch
* Edited the Student Wiki (https://github.com/bcb420-2020/Student_Wiki/wiki) to contain links to my repository and wiki
* Created a new page for this journal entry, added a link to my wiki that links to this journal entry, and then started writing this journal entry, based off of the guidelines in the course notes (https://bcb420-2020.github.io/General_course_prep/journal.html) and the provided template (https://github.com/bcb420-2020/ExampleStudent/wiki/ExampleStudent_SampleJournalEntry)

### Docker setup
* Tried installing Docker for Windows using the provided link (https://www.docker.com/products/docker-desktop), but couldn't get installation to work since Docker isn't compatible with my version of Windows 10
* After doing some searching, I found Docker Toolbox on Windows (https://docs.docker.com/toolbox/toolbox_install_windows/), which I managed to install using the supplied instructions
* To figure out some of the basics of using Docker and creating images and containers, I followed along with the beginning of the Docker tutorial here: https://docker-curriculum.com/
* Downloaded the Dockerfile from the course repository (https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile) and put it in a directory on my laptop called "BCB420 Docker File"
* To run Docker, open the Kitematic application and go to "Docker CLI" (bottom-left corner of screen)
* Navigated to Dockerfile directory using the Docker command line and built the image using the command `docker build -t bcb420 .`
* After all the packages installed, checked that the image was successfully created using `docker images`
* I now have an image called "bioconductor/release_core2". I tested making a container with this image with the command 
`docker run -it bioconductor/release_core2:R3.6.0_Bioc3.9 R` (based on a command from the Docker tutorial I've been following). This allowed me to run an interactive R session, so the image appears to be working.
* Kitematic maintains a list of containers I've opened, which also allows me to close them


## Conclusion and outlook
* My repo is up and I'm able to push changes to it, along with edit the wiki
* Docker it set up, so I can start using it when I work through future course material
* Now know how to create and format journal entries
* Next steps: go through the course material on the main course page (Basic course prep, R basics, and Bioinformatics basics), and start looking for a GEO dataset to use for this course
