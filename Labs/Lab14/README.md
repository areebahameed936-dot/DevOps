# Lab 14: Jenkins CI/CD Pipeline with Maven, Docker Hub and Nexus

**GitHub username:** areebahameed936-dot

## Objective

Build, test and package a Java application with Jenkins, publish its Docker image to Docker Hub and Nexus, and discover branches with a Multibranch Pipeline.

## Environment

| Item | Value |
|---|---|
| Jenkins | `http://10.0.2.15:8000` |
| Nexus web / Docker registry | `10.0.2.15:8006` / `10.0.2.15:8007` |
| Application repository | https://github.com/areebahameed936-dot/java-maven-app |
| Pipeline branch | `complete-pipeline` |
| Image | `java-maven-app:2.0` |

## Task 1: Pipeline and Registry Credentials

Created the `complete-pipeline` job and added two credentials: `docker-hub-repo` and `nexus-docker-repo`.

![Pipeline job](screenshots/task1_complete_pipeline_job.png)
![Registry credentials](screenshots/task1_registry_credentials.png)

## Task 2: Build and Publish from Git

The job loads `Jenkinsfile` from the `complete-pipeline` branch, which calls the functions in `script.groovy`.

| Stage | Action |
|---|---|
| init | Loads `script.groovy` |
| run test | Runs `mvn test` |
| build jar | Runs `mvn package` |
| build image | Builds and tags the Docker image |
| deploy | Pushes the image to Docker Hub and Nexus |

![SCM configuration](screenshots/task2_pipeline_scm_config.png)
![Maven test result](screenshots/task2_maven_test_console.png)
![Pipeline result](screenshots/task2_pipeline_result.png)
![Docker Hub tag](screenshots/task2_dockerhub_tag.png)
![Nexus tag](screenshots/task2_nexus_tag.png)

## Task 3: Multibranch Pipeline

Created `my-multi-branch-pipeline` with automatic SCM triggering suppressed. The first scan found a `Jenkinsfile` in 5 branches. After creating `multibranch-scan-demo` and rescanning, 6 branches were listed.

![Git branch source](screenshots/task3_multibranch_git_source.png)
![Scan log](screenshots/task3_multibranch_scan_log.png)
![Branch list](screenshots/task3_multibranch_branch_list.png)

## Result

The tests passed (1 run, 0 failures), all pipeline stages succeeded, and the rescan discovered the new branch.
