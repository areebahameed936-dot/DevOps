# Lab 12: Jenkins Freestyle CI — Maven Builds and Docker Image Publishing

| | |
|---|---|
| **Name** | Areeba Hameed |
| **Registration number** | 2023-BSCS-015 |
| **Section** | A |
| **GitHub username** | areebahameed936-dot |

## Overview

Jenkins LTS was run in Docker on the assigned Ubuntu server and set up through the wizard. Maven and Node.js were configured, Freestyle jobs were chained, a Git repository was checked out and built with Maven, and the resulting Docker image was pushed to Docker Hub and Nexus.

## Repository Structure

```
DevOps/
└── Labs/
    └── Lab12/
        ├── README.md
        ├── Lab12_Solution.pdf
        ├── assets/
        └── screenshots/   (25 PNG files)
```

## Task 1: Install Jenkins and Complete Initial Setup

- Started Jenkins LTS with host port 8000 mapped to 8080, port 50000 for agents, and the `jenkins_home` named volume.
- Traced `/var/jenkins_home` in the container to the volume mount point on Ubuntu and located `secrets/initialAdminPassword` (value kept private).
- Installed the suggested plugins, created the administrator account and opened the dashboard.

```bash
docker run -d --name jenkins -p 8000:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home --restart unless-stopped jenkins/jenkins:lts
docker ps | grep jenkins
docker volume inspect jenkins_home
sudo ls /var/lib/docker/volumes/jenkins_home/_data/secrets
```

Screenshots: `task1_jenkins_running.png`, `task1_jenkins_volume.png`, `task1_jenkins_dashboard.png`

## Task 2: Configure Maven and Node.js in Jenkins

- Added Maven installation `maven-3` (3.9.x) under Manage Jenkins → Tools.
- Installed the NodeJS plugin and added the NodeJS installation `my-nodejs`.
- Installed Node.js 26 and npm inside the container from the NodeSource repository and verified the versions.

```bash
docker exec -u 0 -it jenkins bash
apt update && apt install -y curl
curl -fsSL https://deb.nodesource.com/setup_26.x -o nodesource_setup.sh
bash nodesource_setup.sh && apt install -y nodejs
node --version && npm --version
```

Screenshots: `task2_jenkins_maven.png`, `task2_jenkins_nodejs_plugin.png`, `task2_jenkins_nodejs_tool.png`, `task2_nodejs_versions.png`

## Task 3: Create and Chain Freestyle Jobs

- **1st-Job:** Invoke top-level Maven targets (`--version`), then Execute shell (`npm --version`).
- **2nd-Job:** Execute shell (`node --version`).
- Added the post-build action *Build other projects* in 1st-Job to trigger 2nd-Job only if the build is stable. 2nd-Job ran automatically ("Started by upstream project 1st-Job").

Screenshots: `task3_maven_console.png`, `task3_npm_console.png`, `task3_downstream_trigger.png`, `task3_nodejs_console.png`

## Task 4: Check Out a Git Repository in Jenkins

- Created the `Pull-Repo` Freestyle job using `https://github.com/WaqasSaleem47/java-maven-app.git`, branch `*/main`, no credentials (public repository).
- Inspected the job and build records and the workspace inside the container.

```bash
docker exec -it jenkins bash
ls /var/jenkins_home/jobs/Pull-Repo/builds/1/
ls /var/jenkins_home/workspace/Pull-Repo/
```

Screenshots: `task4_pull_repo_git_config.png`, `task4_pull_repo_console.png`, `task4_pull_repo_build_files.png`, `task4_pull_repo_workspace.png`

## Task 5: Run a Script and Build with Maven

- Switched Pull-Repo to branch `*/jenkins-jobs` and ran `chmod +x freestyle-build.sh && ./freestyle-build.sh`.
- Added Maven steps with goals `test` and `package`.
- Located `java-maven-app-1.1.0-SNAPSHOT.jar` in `/var/jenkins_home/workspace/Pull-Repo/target`.

Screenshots: `task5_freestyle_script_console.png`, `task5_maven_test_console.png`, `task5_maven_package_console.png`, `task5_maven_jar.png`

## Task 6: Build and Push a Docker Image from Jenkins

- Recreated the Jenkins container with the host Docker socket and Docker CLI mounted, then adjusted socket permissions (isolated lab only) so the `jenkins` user can run Docker.
- Pulled `redis` to verify Docker access from the container.
- Built the image in Pull-Repo with `docker build -t java-maven-app:1.0 .`.
- Created the public Docker Hub repository `java-maven-app`, bound credentials as `USERNAME`/`PASSWORD` and pushed tag `1.0`.

```bash
docker build -t <docker-username>/java-maven-app:1.0 .
echo $PASSWORD | docker login -u $USERNAME --password-stdin
docker push <docker-username>/java-maven-app:1.0
```

Screenshots: `task6_redis_image.png`, `task6_docker_build_console.png`, `task6_java_maven_image.png`, `task6_dockerhub_tag.png`

## Task 7: Push the Docker Image to Nexus Repository

- Reused the Nexus instance (web UI on 8006, Docker registry on 8007) and added the registry to `insecure-registries` in `/etc/docker/daemon.json`.
- Bound Nexus credentials as `NEXUS_USERNAME`/`NEXUS_PASSWORD` and extended the Execute shell step.
- Verified `java-maven-app` tag `1.0` under Browse → docker-hosted.

```bash
docker tag java-maven-app:1.0 <NEXUS_URL>:8007/java-maven-app:1.0
echo $NEXUS_PASSWORD | docker login -u $NEXUS_USERNAME --password-stdin <NEXUS_URL>:8007
docker push <NEXUS_URL>:8007/java-maven-app:1.0
```

Screenshots: `task7_nexus_push_console.png`, `task7_nexus_image_tag.png`

## Notes

- Passwords, access tokens and the initial admin password are not included in any screenshot or file.
- Mounting `docker.sock` and relaxing its permissions was done only on an isolated lab server.
- The full write-up with captions is in [`Lab12_Solution.pdf`](Lab12_Solution.pdf).
