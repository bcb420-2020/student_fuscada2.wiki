## Objective
To complete the assigned initial course setup, which involves creating a repository, setting up my journal, and installing Docker.

Time estimated: 4 h

Time taken: 5 h

Date started: 08/01/2020

Date completed: 09/01/2020

## Progress
### Plagiarism Unit
* Like BCB410, first journal entry should include Dr. Steipe's plagiarism unit
* Read through the section of the course notes about plagiarism found here: https://bcb420-2020.github.io/General_course_prep/plagiarism.html
* Already familiar with this material since it was the subject of my first journal entry for BCB410
* Conclusion: properly attribute all ideas that aren't my own, including code snippets taken from the Internet

### Setting up course repository

### Docker setup
* Tried installing Docker for Windows using the provided link (https://www.docker.com/products/docker-desktop), but couldn't get installation to work since Docker isn't compatible with my version of Windows 10
* After doing some searching, I found Docker Toolbox on Windows (https://docs.docker.com/toolbox/toolbox_install_windows/), which I managed to install using the supplied settings
* To figure out some of the basics of using Docker and creating images and containers, I followed along with the beginning of the tutorial here: https://docker-curriculum.com/
* Downloaded the Dockerfile from the course repository (https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile) and put it in a directory on my laptop called "BCB420 Docker File"
* Navigated to this directory using the Docker command line and built the image using the command `docker build -t bcb420 .`
* After all the packages installed, checked that the image was successfully created using `docker images`
* I now have an image called "bioconductor/release_core2". I tested making a container with this image with the command 
`docker run -it bioconductor/release_core2:R3.6.0_Bioc3.9 R` (based on a command from the Docker tutorial I've been following). This allowed me to run an interactive R session, so the image appears to be working.


## Conclusion and outlook
