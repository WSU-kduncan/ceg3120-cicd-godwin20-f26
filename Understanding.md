# Project 6 - Continuous Integration (CI) Pipeline

#### Goal:
The goal of this section is to have a thorough understanding of `Dockerfile`, GitHub Actions, DockerHub, and Semantic Versioning by providing a detailed breakdown of each file/concept.

## Part 1 - Create a Docker container image

#### What is a `Dockerfile`
A `Dockerfile` contains the instructions for Docker to build images.
#### `Dockerfile` breakdown
- `FROM httpd:2.4`
    - **Explained:** The `FROM` instruction set the base image to 2.4 release of httpd
- `httpd:2.4`
    - **Explained:** This is the official Docker base image for Apache HTTP Server running version 2.4.



- `COPY ./web-content/ /usr/local/apache2/htdocs/`
    - **Explained:** The `COPY` instruction copies the new files or directories from `./web-content/` and adds them to the filesystem of the Docker container at `/usr/local/apache2/htdocs/`.



### Resources
1. [Dockerfile overview](https://docs.docker.com/build/concepts/dockerfile/): Used to further understand and break down what a `Dockerfile` is and what its contents do.


## Part 2 - GitHub Actions and DockerHub

#### What is GitHub Actions?
- **Explained:** It is a continuous integration and continuous delivery platform that allows for the automation of build, test, and deployment pipeline.
#### What is GitHub Actions workflow?
- **Explained:** A workflow can be created that build and test every pull request to your GitHub repository.
#### Why we used GitHub Actions workflow for this project?
- **Explained:** GitHub Actions handles the continuous integration part of the pipeline. This automates the entire build and publish process so my EC2 server does not have to build Docker images itself.
    - **Automated Image Building & Tagging:** When I push a semantic version tag, my workflow automatically builds a Docker image from my `Dockerfile` and `web-content/`, tags it with both version number and `latest`, and pushes it to my DockerHub repository without me having to manually run `docker build` and `docker push`.
### Resources
1. [Docker Build GitHub Actions](https://docs.docker.com/build/ci/github-actions/): Referenced for how GitHub Actions and workflow is used with Docker.
2. [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions): Further explains GitHub Actions and workflow.

## Part 3 - Semantic Versioning

#### What is Semantic Versioning?
- **Explained:** Semantic Versioning is used for version control of software by assigning version number to each software release. The version numbers are ordered by MAJOR.MINOR.PATCH.
#### Why we used Semantic Versioning for this project? 
- **Explained:** Semantic Versioning was used for this project because we are developing an automatic continuous integration for a website with the use of GitHub Actions.
### Resources
1. [Semantic Versioning 2.0.0](https://semver.org/): Referenced for understanding Semantic Versioning.
2. [Automating Releases with Semantic Versioning and GitHub Actions](https://dev.to/arpanaditya/automating-releases-with-semantic-versioning-and-github-actions-2a06): Why Semantic Versioning is important for GitHub Actions

# Project 7 - Continuous Deployment (CD)

#### Goal:
The goal of this section is to have a thorough understanding of `refresh-container.sh`, `webhook.service`, and `hooks.json` by providing a detailed breakdown of each file/concept.

## Part 1 - Script a Refresh

### Breaking down `refresh-container.sh`
```
CONTAINER_NAME="ceg3120-site"
IMAGE_NAME="hayden445/ceg3120-project6:latest"
```
- **Explained:**
    - `CONTAINER_NAME="ceg3120-site"`: Defines a variable named `CONTAINER_NAME` that is storing the value `ceg3120-site` which is assigned to my Docker container. This prevents Docker containers being assigned random/dynamic names, so this script is reliable and consistent.
    - `IMAGE_NAME="hayden445/ceg3120-project6:latest"`: Defines a variable named `IMAGE_NAME` that stores my DockerHub repository name `hayden445/ceg3120-project6` and is tagged with `:latest` so the script always pulls the latest/newest image.

```
echo "Stopping existing container (if running)..."
docker stop $CONTAINER_NAME 2>/dev/null || true
```
- **Explained:**
    - `echo "Stopping existing container (if running)..."`: Prints a status message to standard output which gets captured in `journalctl` logs when `webhook.service` runs the script.
    - `docker stop $CONTAINER_NAME 2>/dev/null || true`: Gracefully stops the currently running `ceg3120-site` container. `2>/dev/null` silences any error message if the container isn't currently running, and `|| true` allows the script to continue instead of failing.

```
echo "Removing existing container (if present)..."
docker rm $CONTAINER_NAME 2>/dev/null || true
```
- **Explained:**
    - `echo "Removing existing container (if present)..."`: Prints a status message to standard output and logs the container removal step.
    - `docker rm $CONTAINER_NAME 2>/dev/null || true`: Deletes the stopped container so the name `ceg3120-site` and host port `80` are freed up for the replacement container. `|| true` allows the script to continue instead of failing.

```
echo "Pulling latest image from DockerHub..."
docker pull $IMAGE_NAME
```
- **Explained:**
    - `echo "Pulling latest image from DockerHub..."`: Prints a status message to standard output and logs the image pull step.
    - `docker pull $IMAGE_NAME`: Connects to DockerHub and downloads the newly built `hayden445/ceg3120-project6:latest` image to my EC2 instance from repository.

```
echo "Starting new detached container with restart policy..."
docker run -d \
    --name $CONTAINER_NAME \
    --restart unless-stopped \
    -p 80:80 \
    $IMAGE_NAME
```
- **Explained:**
    - `echo "Starting new detached container with restart policy..."`: Prints a status message to standard output and logs the container launch step.
    - `docker run -d --name $CONTAINER_NAME --restart unless-stopped -p 80:80 $IMAGE_NAME`: Launches a new container from the newly pulled image.
        - `-d`: Runs the container in detached mode so the when the script finishes and exits, there is not output on the screen.
        - `--name $CONTAINER_NAME`: Names the new container `ceg3120-site` so the script can find and replace it when it runs again.
        - `-restart unless-stopped`: Automatically restarts the Docker container when the EC2 instance reboots or the Docker daemon restarts, unless I manually stop it.
        - `-p 80:80`: Publishes port `80` on my EC2 host to port `80` inside the container so visitors can reach the web server over HTTP.
        - `$IMAGE_NAME`: Specifies the image `hayden445/ceg3120-project6:latest` used to create the container.

```
echo "Container refresh complete!"
```
- **Explained:**
    - `echo "Container refresh complete!"`: Prints a status message to standard output and logs once the new container is up and running.


### Installing Docker on Ubuntu on the EC2 instance

### How to run Docker container from image

### How to verify that the container is successfully serving the web application

### Scripting Container Application Refresh Breakdown 
#### What the bash script does:


### Resources
1. [docker container](https://docs.docker.com/reference/cli/docker/container/): Referenced this website for the container lifecycle commands and restart polices used in `refresh-container.sh`.
2. [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html): Referenced this bash manual for covering standard error redirection and command chaining so the script continues if no existing container is running.

## Part 2 - Listen
### How to install `adnanh's webhook` on EC2 instance

### webhook hook configuration file breakdown
#### What the hook configuration file does:

### `webhook.service` breakdown
#### what `webhook.service` does:


### Resources
[]():

## Part 3 - Send a Payload

### How GitHub webhook work

### Why use GitHub webhook for this project?

### Why we configured our GitHub webhook

### Resources
[]():