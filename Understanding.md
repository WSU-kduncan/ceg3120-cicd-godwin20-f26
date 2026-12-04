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

### Resources
1. [docker container](https://docs.docker.com/reference/cli/docker/container/): Referenced this website for the container lifecycle commands and restart polices used in `refresh-container.sh`.
2. [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html): Referenced this bash manual for covering standard error redirection and command chaining so the script continues if no existing container is running.

## Part 2 - Listen

### Breaking down `hooks.json`
```
"id": "redeploy-container",
    "execute-command": "/home/ubuntu/scripts/refresh-container.sh",
    "command-working-directory": "/home/ubuntu/scripts",
    "response-message": "Redeploying container...",
```
- **Explained:**
    - `"id": "redeploy-container"`: Defines the URL for this specific hook, which is `http://3.84.105.167:9000/hooks/redeploy-container`
    - `"execute-command": "/home/ubuntu/scripts/refresh-container.sh"`: Specifies the exact executable script `webhook` runs once all trigger rules pass.
    - `"command-working-directory": "/home/ubuntu/scripts"`: Sets the working directory in which `refresh-container.sh` executes.
    - `"response-message": "Redeploying container..."`: The HTTP response body sent back to GitHub (visible under Recent Deliveries on GitHub) when a request satisfies all rules and triggers the script.

```
"trigger-rule": 
      "and": 
```
- **Explained:** 
    - `"trigger-rule":` & `"and":`: Combines three separate validation conditions inside a `AND` block so every rule must be `true` before `refresh-container.sh` is allowed to run

```
"match": {
            "type": "payload-hmac-sha256",
            "secret": "ceg3120fall2026",
            "parameter": {
              "source": "header",
              "name": "X-Hub-Signature-256"
            }
          }
```
- **Explained:**
    - `"type": "payload-hmac-sha256"`: Tells `webhook` to compute an HMAC-SHA256 hash of the raw incoming HTTP request using `"secret": "ceg3120fall2026"`.
    - `"parameter": { "source": "header", "name": "X-Hub-Signature-256" }`: Compares that computed hash against the `X-Hub-Signature-256` header sent by GitHub, blocking any unauthenticated requests.


![Screenshot of hooks.json trigger rule 1 value](Images/trigger_rule_1.png)

*This is a screenshot that was from GitHub Webhooks Recent Deliveries that is showing what value in the `header` is needed this particular trigger rule, which is underlined in red.*

```
"match": {
            "type": "value",
            "value": "completed",
            "parameter": {
              "source": "payload",
              "name": "action"
            }
          }
```
- **Explained:**
    - `"type": "value"` and `"value": "completed"`: Inspects the JSON payload's `"action"` field (`"source": "payload", "name": "action" `) to ensure the script ignores `"requested"` or `"in_progress"` `workflow_run` events and only continues once the workflow has finished.


![Screenshot of hooks.json trigger rule 2 value](Images/trigger_rule_2.png)

*This is a screenshot that was from GitHub Webhooks Recent Deliveries that is showing what value in the `payload` that needs to equal `"completed"` for this particular trigger rule to be true*

```
"match": {
            "type": "value",
            "value": "success",
            "parameter": {
              "source": "payload",
              "name": "workflow_run.conclusion"
            }
          }
```
- **Explained:**
    - `"type": "value"` and `"value": "success"`: Checks the nested `workflow_run.conclusion` field in the JSON payload to confirm that the GitHub Actions workflow completed with a `"success"` status. This is ensuring the updated `latest` image is available on DockerHub before redeploying. Do this ensure the prevention of failed or cancelled builds from triggering a container refresh.


![Screenshot of hooks.json trigger rule 3 value](Images/trigger_rule_3.png)

*This is a screenshot that was from GitHub Webhooks Recent Deliveries that is showing what value in the `payload` that needs to equal `"success"` for this particular trigger rule to be true, which is found in `"workflow_run"` (underlined in red) located at `"conclusion"` (circled in red).*

### Resources

1. [`adnanh/webhook`- Hook Definition Documentation](https://github.com/adnanh/webhook/blob/master/docs/Hook-Definition.md): for top-level hook object properties (`id`, `execute-command`, `command-working-directory`, `response-message`, and `trigger-rule`).
2. [`adnanh/webhook`- Hook Definition Documentation](https://github.com/adnanh/webhook/blob/master/docs/Hook-Rules.md): Reference for combining rules with `and` logic, validating GitHub's `X-Hub-Signature-256` header using `payload-hmac-sha256`, and matching JSON payload fields (`type: "value"`).
3. [`adnanh/webhook`- Hook Examples](https://github.com/adnanh/webhook/blob/master/docs/Hook-Examples.md): Referenced for examples demonstrating incoming GitHub webhooks with `payload-hmac-sha256` signature validation and nested JSON payload parameter extraction.
4. [GitHub Docs — Validating Webhook Deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries): Referenced to understand how X-Hub-Signature-256 HMAC-SHA256 digests are generated from the shared webhook secret and request payload.



### Breaking down `webhook.service` 

```
[Unit]
Description=GitHub Webhook Listener for Container Deployment
After=network.target docker.service
Requires=docker.service
```
- **Explained:**
    - `Description=GitHub Webhook Listener for Container Deployment`:Provides a human readable label displayed when inspecting the service with `systemctl status webhook.service`.
    - `After=network.target docker.service`: Sets a startup order so `systemd` waits until networking and the Docker daemon are initialized before starting the webhook listener.
    - `Requires=docker.service`: Hard dependency on Docker so the listener does not run without the container engine available to execute `refresh-container.sh`.

```
[Service]
Type=simple
User=ubuntu
Group=ubuntu
ExecStart=/usr/bin/webhook -hooks /etc/webhook/hooks.json -verbose
Restart=always
RestartSec=5
```
- **Explained:**
    - `Type=simple`: Tells `systemd` that the command launched by `ExecStart` is the main foreground service process itself.
    - `User=ubuntu` & `Group=ubuntu`: Runs the service under the non-root `ubuntu` user and group (which belong to the docker group), allowing `refresh-container.sh` to run `docker` commands without `sudo` while limiting root exposure.
    - `ExecStart=/usr/bin/webhook -hooks /etc/webhook/hooks.json -verbose`: The command `systemd` runs to start the listener, pointing it to my hook rules in `/etc/webhook/hooks.json` and enabling verbose logging so every incoming request and rule check is recorded in `journalctl`.
    - `Restart=always`: Automatically restarts the `webhook` process if it crashes, exits unexpectedly, or is terminated
    - `RestartSec=5`: Waits 5 seconds before attempting a restart to prevent rapid crash loops.

```
[Install]
WantedBy=multi-user.target
```
- **Explained:**
    - `WantedBy=multi-user.target`: Links the service to Ubuntu's standard multi-user boot target when `systemctl enable webhook.service` is ran. This ensures the listener starts automatically every time the EC2 instance boots.

### Resources
1. [How to create a `systemd` service in Linux](https://linuxhandbook.com/create-systemd-services/): Referenced for structuring `[Unit]`, `[Service]`, and `[Install]` sections and enabling/starting custom services with `systemctl`.
2. [systemd.unit — Unit configuration](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html): Referenced for `[Unit]` dependencies (`After=`, `Requires=`) and `[Install]` boot targets (`WantedBy=multi-user.target`).
3. [systemd.service — Service unit configuration](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html): reference for `[Service]` directives including `Type=simple`, `User=`, `Group=`, `ExecStart=`, `Restart=always`, and `RestartSec=5`.

# AI Use for Project 6 and Project 7

#### Goal:
The goal of this section is for me to further explain how AI was used in the completion of Project 6 and Project 7.

## How AI was used

### Development and Troubleshooting of `hooks.json`
- **Explained:** AI was used in the development and troubleshooting of my `hooks.json` file. I would write a portion of the program and then prompt AI to see if it was correct, then is would reply with the corrected version. I then would use the corrected portion for my program.

### Structuring markdown files
- **Explained:** AI was used in the structuring of `README-CI.md` and `README-CD.md` by me drafting up a brief outline of the description for that portion of documentation and then used AI to elaborate in more detail.

### Finding sources
- **Explained:** AI was to find sources that were used as reference material for the various programs and concepts that were developed for the completion of project 6 and project 7. 

## Drawback of AI Use
- **Explained:** The main drawback that I found with using AI for project 6 and project 7 was that I found myself being unable to demonstrate or explain certain portions of my projects because the concepts that were developed and completed were not concrete in my mind. What I mean by this is when I was asked during my demonstration to do certain commands in the terminal, I found myself struggling to do so because the commands were not instilled in my mind due to the lack of practice. 

### Resources
1. [Google Gemini](gemini.google.com): This was the AI that was used.