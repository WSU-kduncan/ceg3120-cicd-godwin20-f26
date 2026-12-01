# CEG 3120 — Continuous Integration & Continuous Deployment (CI/CD)

## Repository Overview

This repository contains a containerized web application and an automated CI/CD pipeline. Code updates tagged with semantic versions (`v*.*.*`) automatically trigger a GitHub Actions workflow to build and push a Docker image to DockerHub, which in turn notifies an AWS EC2 server via a GitHub webhook to pull the updated image and redeploy the live container with zero manual intervention.

### Repository Structure

* [`web-content/`](web-content/) — Static HTML/CSS assets served by the containerized web server.
* [`Dockerfile`](Dockerfile) — Instructions for packaging the web application into a lightweight container image.
* [`.github/workflows/`](.github/workflows/) — GitHub Actions CI workflow definition that builds and pushes `hayden445/ceg3120-project6:latest` on version tag pushes.
* [`deployment/`](deployment/) — Server-side CD configuration files, including `refresh-container.sh`, `hooks.json`, and `webhook.service`.
* [`images/`](images/) — Verification screenshots embedded in the documentation.

---

## Project Documentation

* [Continuous Integration Guide (`README-CI.md`)](README-CI.md): Covers containerizing the web application with Docker, publishing images to DockerHub, and automating image builds and semantic version tagging using GitHub Actions.
* [Continuous Deployment Guide (`README-CD.md`)](README-CD.md): Covers provisioning and securing an AWS EC2 instance, scripting automated container refreshes, configuring `adnanh/webhook` as a `systemd` service with HMAC-SHA256 validation, and triggering deployments via GitHub `workflow_run` webhooks.