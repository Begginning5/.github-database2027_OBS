### Stopped when working on creating a Dockerfile 
<html>https://docs.github.com/en/actions/tutorials/use-containerized-services/create-a-docker-container-action</html>
### Stopped working on a public/private workflow repository
<html>[https://github.com/actions/starter-workflows/tree/main?tab=readme-ov-file](https://github.com/actions/starter-workflows/tree/main)</html>
----------------------------------------------------------------------------
_____________________________________________________________________________
# <ul> Links to the public and private repositories </ul>
> * <html> (https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for--private-repositories) </html>
> * <html> (https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-public-repositories) </html>

# (1) Docker-image.yml workflow
--------------------------------------------------------------------------------
name: Docker Image CI
on:
  push:
    branches: [ $default-branch ]
  pull_request:
    branches: [ $default-branch ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Build the Docker image
      run: docker build . -- file Dockerfile -- tag my-image-name:$(date +%s)
------------------------------------------------------------------------------
# (2) Creating a Docker container action. 
#### the premise of these notes is to create a packaged Docker container action.  The following code uses minimal code to print "Hello World!" 
#### Self-hosted runners must use a Linux operating system and have Docker installed to run Docker container actions.  

#### Setup Requirement:
> create a repository on GitHub and clone it to your workstation.
> If your repository uses Git LFS, you must include the objects in archives of your repository. For more information, see Managing Git LFS objects in archives of your repository.
> (https://docs.github.com/en/enterprise-cloud@latest/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-git-lfs-objects-in-archives-of-your-repository)
> You may find it helpful to have a basic understanding of GitHub Actions, environment variables and the Docker container filesystem. For more information, see Store information in variables and GitHub-hosted runners reference.
