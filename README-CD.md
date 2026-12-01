# Continuous Deployment (CD) — Automated Container Delivery

## Project Overview

### Goal

The goal of this project is to build an automated Continuous Deployment (CD) pipeline that keeps a containerized web application running in production on an AWS EC2 instance up to date whenever new release images are published. Building on the Continuous Integration (CI) workflow configured in Project 6 (`ceg3120-cicd-godwin20-f26`), this pipeline eliminates manual SSH logins and manual container restarts by automatically pulling the latest DockerHub image and recreating the running container as soon as a tagged release finishes building.

### Tools and Roles

* **GitHub & GitHub Actions:** Hosts the application source code, `Dockerfile`, and deployment configurations (`hayden445/ceg3120-project6` workflow). Pushing a semantic version tag (`v*.*.*`) triggers the CI workflow to build and push the updated `latest` image to DockerHub.
* **GitHub Webhooks:** Sends an HTTP POST JSON payload containing an HMAC-SHA256 signature (`X-Hub-Signature-256`) to the EC2 server whenever a `workflow_run` event updates.
* **DockerHub:** Serves as the container registry storing `hayden445/ceg3120-project6:latest` between the GitHub Actions build phase and the EC2 deployment pull phase.
* **AWS EC2 (Ubuntu 24.04 LTS with Elastic IP):** Hosts the production runtime environment with a static public IPv4 address and strict Security Group firewall rules.
* **`adnanh/webhook` (configured as a `systemd` service):** Listens on TCP port `9000`, validates incoming GitHub webhook signatures and payload rules (`action == "completed"` and `workflow_run.conclusion == "success"`), and invokes the deployment script.
* **Bash Refresh Script (`refresh-container.sh`) & Docker Engine:** Stops and removes the outdated container, pulls the newly built `latest` image from DockerHub, and starts a detached container (`--restart unless-stopped`) serving HTTP traffic on port `80`.

### Continuous Deployment Architecture Diagram

```mermaid
flowchart LR
    subgraph GitHub ["GitHub (WSU-kduncan/ceg3120-cicd-godwin20-f26)"]
        A[Developer pushes git tag v*.*.*] --> B[GitHub Actions CI Workflow]
        B -->|Builds & pushes :latest| DH[(DockerHub Registry\nhayden445/ceg3120-project6)]
        B -->|Workflow completes| C[GitHub Webhook\nEvent: workflow_run]
    end

    subgraph AWS ["AWS EC2 Instance (Elastic IP)"]
        D[Security Group\nPort 9000: GitHub CIDR\nPort 80: 0.0.0.0/0] --> E[adnanh/webhook\nsystemd Service :9000]
        E -->|1. Verify X-Hub-Signature-256\n2. Check completed & success| F[refresh-container.sh]
        F -->|docker stop & rm| G[Old Container]
        DH -->|docker pull :latest| F
        F -->|docker run -d --restart unless-stopped| H[New Web Container :80]
    end

    C -->|HTTPS/HTTP POST JSON + HMAC| D
    I[End User Browser] -->|HTTP :80| D
```


## Part 1 - Script a Refresh

### EC2 Instance Details

To host the containerized web application reliably, an AWS EC2 instance was provisioned with a static Elastic IP so that automated deployment webhooks always have a consistent target address.

* **AMI Information:** Ubuntu Server 24.04 LTS (64-bit x86) — `ami-0c30b7300f5fb34cd` 
* **Instance Type:** `t2.medium` (2 vCPUs, 4 GB RAM)
* **Volume Size:** 30 GiB `gp3` root EBS volume
* **Elastic IP:** `3.84.105.167`

#### Security Group Configuration

| Type | Protocol | Port Range | Source | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| SSH | TCP | `22` | `130.108.0.0/16` | Administrative SSH access from Wright State University campus network |
| HTTP | TCP | `80` | `0.0.0.0/0` | Public web traffic to the hosted container application |
| Custom TCP | TCP | `9000` | `0.0.0.0/0` | Manual testing of the `webhook` listener endpoint and allows incoming webhook payloads from GitHub|

#### Security Group Justification

The inbound rules follow the principle of least privilege. SSH access (`22`) is restricted exclusively to my home IP address and the Wright State University CIDR block (`130.108.0.0/16`) rather than `0.0.0.0/0` to prevent unauthorized brute-force login attempts. HTTP traffic (`80`) is open to `0.0.0.0/0` so any user can view the live website in a browser. Finally, port `9000` (used by `adnanh/webhook`) is locked down to GitHub's official `hooks` IP ranges—retrieved from the GitHub Meta API—alongside my home IP for local testing, blocking unsolicited external traffic from hitting the deployment listener.

![EC2 Instance and Security Group](Images/ec2-security-group.png)

*This screenshot confirms the `t2.medium` EC2 instance is running with an assigned Elastic IP and shows the configured Security Group inbound rules for ports 22, 80, and 9000.*

---

### Docker Setup on EC2 Instance

#### Installing Docker & Dependencies

On Ubuntu Server, Docker Engine and its required CLI/container runtime dependencies (`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, and `docker-compose-plugin`) were installed using Docker's official convenience script after updating the system package index:

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL [https://get.docker.com](https://get.docker.com) -o get-docker.sh
sudo sh get-docker.sh
```

To allow the default ubuntu user to execute Docker commands without prepending sudo, the user was added to the docker group and the group membership was refreshed:

```
sudo usermod -aG docker ubuntu
newgrp docker
```

#### Confirming Docker Installation
Docker installation and daemon permissions were verified by checking the installed version and listing active containers without sudo:

```
docker --version
docker ps
```
![Docker installed & running](Images/docker-running.png)

*This screenshot proves Docker is installed and that the ubuntu user can run `docker ps` without requiring sudo privileges.*

### Testing on EC2 Instance
#### Pulling and Running the Container Image
Before automating deployments, the application image built in Project 6 was manually pulled from DockerHub and launched on the EC2 instance:

```
docker pull hayden445/ceg3120-project6:latest
docker run -d --name ceg3120-site -p 80:80 hayden445/ceg3120-project6:latest
```

#### `-it` vs. `-d` Flag Comparison
* `-it` **(Interactive + Pseudo-TTY):** Attaches the terminal's standard input and output directly to the container process. This is useful during initial debugging when inspecting live console output or running an interactive shell inside the container, but closing the SSH session or pressing `Ctrl+C`terminates the process.

* `-d` **(Detached Mode):**  Runs the container in the background as a daemon and returns control of the terminal prompt immediately.

* **Recommendation:** Once testing is complete, `-d` **(detached mode)** is strongly recommended because a production web server must continue running persistently in the background after the administrator disconnects from SSH.

#### Verifying the Web Application
After starting the container, `docker ps` was used to confirm the container status (Up) and port mapping (`0.0.0.0:80->80/tcp`). Navigating to `http://3.84.105.167` in a web browser verified that the web application rendered properly.

![Docker Hosting Website](Images/docker-website-running.png)

*This screenshot shows web browser loading the site at the EC2 instance's public Elastic IP.*

### Scripting Container Application Refresh
#### Bash Script Overview
To automate container updates whenever a new image is pushed to DockerHub, a Bash script was created at `~/scripts/refresh-container.sh` on the EC2 instance and saved in this repository at `deployment/refresh-container.sh`.

When executed, the script performs four sequential actions:

1. **Stop existing container:** Runs `docker stop ceg3120-site 2>/dev/null || true` to gracefully halt the active container without throwing a fatal error if no container is currently running.

2. **Remove old container:** Runs `docker rm ceg3120-site 2>/dev/null || true` to free up the container name and port binding.

3. **Pull updated image:** Runs `docker pull hayden445/ceg3120-project6:latest` to download the newest `latest` image tag from DockerHub.

4. **Launch updated container:** Runs 
`docker run -d --name ceg3120-site --restart unless-stopped -p 80:80 hayden445/ceg3120-project6:latest`
to start the updated container in detached mode with a restart policy that automatically brings the site back online if the Docker service or EC2 instance reboots.

### Testing & Verifying the Refresh Script
The script was made executable (`chmod +x ~/scripts/refresh-container.sh`) and verified in two stages:

1. Container Replacement Test: `docker ps` was run before and after executing `./refresh-container.sh` to confirm the old container was replaced by a brand-new `CONTAINER ID` running the `latest` image.

2. Reboot Persistence Test: The restart policy was inspected with `docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' ceg3120-site` (returning `unless-stopped`), followed by `sudo reboot`. After reconnecting, `uptime` and `docker ps` confirmed the container restarted automatically on boot.

![Docker refresh-container.sh working](Images/docker-script-running.png)

*This screenshot shows `docker ps` before and after running `refresh-container.sh`, proving the script stops the old container and launches a new container ID with the latest image.*

![Reboot persistence](Images/docker-reboot-persistence.png)

*This screenshot confirms the container's restart policy is set to `unless-stopped` and shows `uptime` alongside `docker ps` after a system reboot, proving the container restarts automatically.*

## Part 2 - Listen

### Configuring a `webhook` Listener on EC2 Instance

#### Installing and Verifying `adnanh/webhook`

To enable the EC2 instance to listen for incoming deployment notifications from GitHub, `adnanh/webhook` was installed from Ubuntu's package repository:

```bash
sudo apt update
sudo apt install -y webhook
```

Successful installation was confirmed by checking the installed binary version(`2.8.0`)

```
webhook --version
```

#### Hook Definition File Summary
A hook configuration file was created at `/etc/webhook/hooks.json` on the EC2 instance and committed to this repository at `deployment/hooks.json`.

This file defines a single hook (`id: "redeploy-container"`) exposed at the endpoint `http://3.84.105.167:9000/hooks/redeploy-container` and performs the following:

* **Command Execution:** Runs `/home/ubuntu/scripts/refresh-container.sh` inside the `/home/ubuntu/scripts` working directory when triggered.

* **Trigger Rules (`and` logic):** All three conditions must evaluate to `true` before the script executes:

1. HMAC Signature Validation (`payload-hmac-sha256`): Validates the `X-Hub-Signature-256` HTTP header against the shared secret configured in GitHub, ensuring only authentic payloads signed by GitHub are accepted.

2. Action Status (`action == "completed"`): Ensures the hook ignores `requested` or `in_progress` workflow events and only evaluates finished workflow runs.

3. Workflow Conclusion (`workflow_run.conclusion == "success"`): Ensures the container is only refreshed after the GitHub Actions CI pipeline has succeeded and pushed the updated `latest` image to DockerHub.

#### Verifying Hook Loading and Payload Reception
To confirm `webhook` parses the JSON definition without syntax errors, the listener was launched manually in verbose mode:

```
webhook -hooks /etc/webhook/hooks.json -verbose
```

The console output confirmed `found 1 hook(s) in file` and `loaded: redeploy-container`.

![Webhook started and hook.js loaded](Images/webhook-started-hook-loaded.png)

*This screenshot shows `webhook` starting in verbose mode, confirming that `/etc/webhook/hooks.json` loaded cleanly and the `redeploy-container` endpoint is active.*

When testing live deliveries and monitoring `webhook` in production:

* **Monitoring `webhook` Logs:** Real-time logs from the background service are inspected using `sudo journalctl -u webhook.service -f` (or `sudo journalctl -u webhook.service -n 50`), which logs incoming HTTP requests, rule evaluation results (`matched` vs. `not matched`), and script execution output.

* **Inspecting `docker` Process Views:** Running `docker ps` before and after a webhook delivery confirms a successful deployment by displaying a newly generated `CONTAINER ID`, a reset `CREATED` / `STATUS` timestamp (`Up X seconds`), and the updated `hayden445/ceg3120-project6:latest` image.

### Configure a webhook Service on EC2 Instance
#### webhook Service File Summary
To ensure the webhook listener runs continuously in the background and starts automatically whenever the EC2 instance boots, a `systemd` unit file was created at `/etc/systemd/system/webhook.service` and saved in this repository at `deployment/webhook.service`.

* `[Unit]` Section: Defines the service description and uses `After=network.target docker.service` and `Requires=docker.service` so `webhook` waits until networking and the Docker daemon are online before starting.

* `[Service]` Section: Runs `/usr/bin/webhook -hooks /etc/webhook/hooks.json -verbose` under the `ubuntu` user and group (which have permissions to execute Docker commands without `sudo`) and sets `Restart=always` with `RestartSec=5` for automatic recovery.

* `[Install]` Section: Uses `WantedBy=multi-user.target` so `systemd` starts the service during normal multi-user system boot.

#### Enabling and Starting the `webhook` Service
After saving the unit file, `systemd` was reloaded, enabled for boot persistence, and started:

```
sudo systemctl daemon-reload
sudo systemctl enable webhook.service
sudo systemctl start webhook.service
```

#### Verifying Service Status and Script Execution
Running `sudo systemctl status webhook.service` verified that the service is both `enabled` and `active (running)`, including across system reboots. Combining `sudo journalctl -u webhook.service -f` with `docker ps` confirms that incoming valid payloads are captured by the `systemd` service and trigger `refresh-container.sh`.

![Webhook systemctl status](Images/webhook-systemctl.png)

*This screenshot shows `systemctl status webhook.service` reporting the service as `enabled` and `active (running)`.*

## Part 3 - Send a Payload

### Configuring a GitHub Webhook

#### Enabling GitHub Payloads to the EC2 Listener

To connect the repository to the EC2 webhook listener, a repository webhook was configured under **Settings -> Webhooks -> Add webhook** in `ceg3120-cicd-godwin20-f26`:

* **Payload URL:** `http://3.84.105.167:9000/hooks/redeploy-container`
* **Content type:** `application/json` (required so `adnanh/webhook` can parse JSON payload fields)
* **Secret:** Configured with the exact shared secret stored in `/etc/webhook/hooks.json`
* **SSL verification:** Disabled (using HTTP over port `9000`)
* **Event selection:** Configured under *Let me select individual events* with **only** `Workflow runs` (`workflow_run`) selected

#### Event Selection Justification (`workflow_run` vs. `push` and Alternatives)

* **Chosen Event (`workflow_run`):** This event triggers whenever a GitHub Actions workflow run is requested or completed. Combined with the `trigger-rule` checks in `hooks.json` (`action == "completed"` and `workflow_run.conclusion == "success"`), the EC2 server only executes `refresh-container.sh` *after* the CI workflow finishes building and pushing the updated `latest` image to DockerHub.
* **Why `push` was rejected:** A `push` event fires immediately when commits or tags arrive on GitHub—*before* GitHub Actions has built or uploaded the new container image. Triggering a deployment on `push` creates a race condition where the EC2 instance pulls the stale `latest` image still sitting on DockerHub.
* **Why other events (`release`, `deployment_status`, `check_run`) were rejected:** A `release` event fires when a GitHub Release is published rather than confirming that the Docker build job succeeded. While `check_run` fires per individual job, `workflow_run` cleanly tracks the overall completion and conclusion status of the entire CI workflow pipeline in a single payload.

#### Verifying Payload Delivery and End-to-End Deployment

Successful delivery was verified by inspecting **Settings -> Webhooks -> Recent Deliveries** on GitHub (confirming an HTTP `200` response with `Redeploying container...`) alongside `sudo journalctl -u webhook.service` on the EC2 instance.

![GitHub Webhook Recent Deliveries and Service Log](Images/webhook-delivery.png)
*This screenshot shows GitHub's Recent Deliveries reporting a successful `200` delivery for a completed `workflow_run` alongside the matching `webhook.service` journal log entry on the EC2 instance.*

To verify the full end-to-end pipeline without manually logging into the EC2 server, a visible text update was committed to `web-content/index.html` and pushed with a new semantic version tag (`git tag -a v1.0.1 -m "Release v1.0.1" && git push origin v1.0.1`). Once the GitHub Actions workflow completed, `docker ps` confirmed a new `CONTAINER ID` was running and refreshing the browser at `http://3.84.105.167` displayed the updated page content.

![End-to-End Automated Deployment Proof](Images/end-to-end-test.png)
*This screenshot shows `docker ps` before and after pushing a new version tag alongside the updated web page in a browser, proving the container refreshed automatically without manual SSH intervention.*

#### Validating Webhook Authenticity (Negative Security Test)

To prove that the listener rejects unauthenticated or spoofed requests, a manual `curl` POST request containing a forged JSON payload (`{"action":"completed","workflow_run":{"conclusion":"success"}}`)—but lacking a valid `X-Hub-Signature-256` HMAC header—was sent to `http://3.84.105.167:9000/hooks/redeploy-container`.

The endpoint returned `Hook rules were not satisfied.`, the `webhook.service` logs recorded the failed HMAC rule evaluation, and `docker ps` confirmed that the running `CONTAINER ID` remained unchanged.

![Negative Security Test Proof](Images/negative-test.png)
*This screenshot shows the `curl` POST request without a valid HMAC signature being rejected by `webhook`, the corresponding `webhook.service` log entry, and `docker ps` confirming the active container ID did not change.*

---

### GitHub Webhooks vs. DockerHub Webhooks

| Comparison Dimension | GitHub Webhooks (`workflow_run`) | DockerHub Webhooks |
| :--- | :--- | :--- |
| **Trigger Event & Pipeline Timing** | Fires when a GitHub Actions workflow completes (`action: completed`, `conclusion: success`), immediately after the `docker push` step finishes in CI. | Fires directly when a repository image tag (such as `latest`) is pushed and indexed on DockerHub's registry. |
| **Sender Verification Mechanism** | Signs every HTTP request with an HMAC-SHA256 digest in the `X-Hub-Signature-256` header using a shared secret, enabling local cryptographic verification. | Does not sign payloads with an HMAC secret; instead includes a `callback_url` in the JSON body that the receiver can POST back to in order to validate delivery. |
| **Network / Firewall Filtering** | GitHub publishes official webhook CIDR blocks via `https://api.github.com/meta` (`hooks`), allowing strict EC2 Security Group IP allowlisting. | DockerHub does not publish a narrow, dedicated static CIDR list exclusively for webhook senders, making strict IP-based Security Group filtering harder. |

#### Selection Justification

For this deployment, **GitHub webhooks** are the preferred choice over DockerHub webhooks. GitHub natively supports HMAC-SHA256 payload signing (`X-Hub-Signature-256`), which integrates directly with `adnanh/webhook`'s `payload-hmac-sha256` rule to block spoofed requests before any shell script executes. Additionally, combining GitHub's published `hooks` IP ranges in the AWS Security Group with workflow conclusion filtering ensures strong defense-in-depth while still triggering immediately once the new image is pushed to DockerHub.



### Resources
* [Docker Post-Installation Steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/): Used for adding the ubuntu user to the docker group to run Docker commands without sudo and configuring container restart policies (--restart unless-stopped).
* [Docker run CLI Reference](https://docs.docker.com/reference/cli/docker/container/run/): Referenced for comparing detached (-d) versus interactive (-it) container execution flags and port publishing (-p).
* [`adnanh/webhook` Repository](https://github.com/adnanh/webhook): Referenced for CLI flags (`-hooks`, `-verbose`) and webhook endpoint URL structure (`/hooks/{id}`).
* [`adnanh/webhook` Hook Rules Documentation](https://github.com/adnanh/webhook/blob/master/docs/Hook-Rules.md): Used to configure `and` trigger rules combining `payload-hmac-sha256` signature validation on `X-Hub-Signature-256` with JSON payload `value` matching.
* [Linux Handbook — How to Create a `systemd` Service](https://linuxhandbook.com/create-systemd-services/): Referenced for structuring `[Unit]`, `[Service]`, and `[Install]` sections and using `systemctl daemon-reload`, `enable`, and `start`.
* [GitHub Docs — Creating & Validating Webhooks](https://docs.github.com/en/webhooks/using-webhooks/creating-webhooks) and (https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries):Used for configuring `application/json` payloads, selecting the `workflow_run` event, and verifying `X-Hub-Signature-256` headers.
* [GitHub Docs — Webhook Events and Payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads): Referenced to inspect the JSON payload structure of `workflow_run` (`action` and `workflow_run.conclusion`).
* [Docker Docs — DockerHub Webhooks](https://docs.docker.com/docker-hub/repos/manage/webhooks/): Researched to compare DockerHub's `callback_url` webhook mechanism against GitHub's HMAC-signed webhooks.
* [GitHub Blog — Mermaid Diagrams in Markdown](https://github.blog/developer-skills/github/include-diagrams-markdown-files-mermaid/): Referenced for syntax to render the continuous deployment architecture flowchart directly inside `README-CD.md`.
* [Google Gemini](gemini.google.com): Used for troubleshooting for when I ran into issues throughout this project.