# Lab 11: Publish and Run Docker Images

## Student Information
* **Name:** Areeba Hameed
* **Registration Number:** 2023-BCS-015
* **GitHub Username:** `areebahameed936-dot`

## Overview
In this lab, I built a Docker image for a Node.js application from the `staging` branch, published it to Docker Hub, and used Docker Compose to pull and run the full stack (Node.js app, MongoDB, and Mongo Express). Finally, I tagged and pushed the image to a local Nexus Docker registry.

## Tasks Completed
- [x] **Task 1:** Built `areebahameed/my-app:1.0`, generated a Docker Hub Personal Access Token, logged in via CLI, and pushed the image. Verified the tag on Docker Hub and removed the local image.
- [x] **Task 2:** Updated `compose.yaml` to pull the image from Docker Hub (removed `build: .`). Started the stack via `docker compose up -d` and verified the app and Mongo Express in the browser.
- [x] **Task 3:** Configured Docker for the insecure HTTP registry, reset the Nexus admin password, created the `docker-hosted` repository on port 8007, tagged the image for Nexus, and pushed it successfully.
- [x] **Task 4:** Logged out of both Docker Hub and Nexus, confirming credentials were removed.

## Screenshots
All 15 required screenshots are located in the `screenshots/` directory.

## Troubleshooting Notes
During Task 3, the Nexus instance from Lab 06 had a corrupted admin password and a locked persistence directory. I resolved this by completely recreating the Nexus container and data volume (`docker rm nexus` and `docker volume rm nexus-data`), generating a new admin password, and recreating the `docker-hosted` repository.
