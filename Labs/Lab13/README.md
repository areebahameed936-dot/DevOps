# Lab 13: Jenkins Pipeline as Code — Maven Builds, Parameters, and Groovy Scripts

- **Student Name:** Areeba Hameed
- **Registration Number:** 2023-BCS-015
- **Section:** BCS 7A
- **GitHub Username:** areebahameed936-dot
- **Repository:** DevOps
- **Directory:** Labs/Lab13

## Objective
Create and configure a Jenkins Declarative Pipeline job (`my-pipeline`) reading a `Jenkinsfile` from the `jenkins-jobs` branch of a Java Maven repository on GitHub. Implement post actions, conditional stages using `when` and Jenkins environment variables, environment variables and credentials binding, Maven packaging, build parameters, and external Groovy script loading.

## Prerequisites
- Ubuntu server with Jenkins running at `http://YOUR_UBUNTU_IP:8000`
- Jenkins plugins: Pipeline, Git, Credentials Binding
- GitHub fork of the Java Maven starter repository (`java-maven-app`) with the `jenkins-jobs` branch
- Maven configured in Jenkins Global Tool Configuration (named `Maven`)

## Tasks Summary
1. **Task 1:** Create `my-pipeline`, load Hello World sample with Groovy Sandbox, configure Pipeline script from SCM (Git, `*/jenkins-jobs`, `Jenkinsfile`), observe missing Jenkinsfile failure, commit Jenkinsfile to GitHub, and verify Build/Test/Deploy stages succeed.
2. **Task 2:** Add `post` block with `always`, `success`, and `failure` conditions. Verify success post actions and deliberate `error(...)` failure in Test stage skipping Deploy.
3. **Task 3:** Use `when` expressions with `env.BRANCH_NAME == 'dev'` and `env.BUILD_NUMBER.toInteger() % 2 == 0` to conditionally run stages.
4. **Task 4:** Set `NEW_VERSION = '1.3.0'` in environment block, bind practice credential `Dockerhub-Credentials` globally in `environment` and locally via `withCredentials`, verify password masking (`****`).
5. **Task 5:** Configure Maven tool in Jenkins, add `tools { maven 'Maven' }`, run `sh 'mvn package'` in Build stage, verify JAR and `BUILD SUCCESS`.
6. **Task 6:** Add `parameters` block (`ENVIRONMENT`, `VERSION`, `EXEC_TESTS`), control Test stage with `params.EXEC_TESTS`, print values in Deploy stage, test both enabled and skipped cases.
7. **Task 7:** Create `script.groovy` with `buildApp`, `testApp`, `deployApp` functions, load it in `init` stage via `load "script.groovy"`, call functions from pipeline stages.

## Submission Contents
- `README.md` — this file
- `Lab13_Solution.pdf` — solution report with identity, captions, and 19 screenshots in task order
- `assets/` — Jenkins Pipeline example assets
- `screenshots/` — 19 original PNG screenshots with exact required filenames:
  - `task1_pipeline_script_sandbox.png`
  - `task1_pipeline_scm_config.png`
  - `task1_missing_jenkinsfile.png`
  - `task1_jenkinsfile_on_github.png`
  - `task1_pipeline_success.png`
  - `task2_post_success.png`
  - `task2_post_failure.png`
  - `task3_test_branch_condition.png`
  - `task3_build_even.png`
  - `task3_build_odd.png`
  - `task4_version_console.png`
  - `task4_environment_credentials_console.png`
  - `task4_with_credentials_console.png`
  - `task5_maven_tool_config.png`
  - `task5_maven_package_console.png`
  - `task6_build_parameters.png`
  - `task6_tests_enabled_console.png`
  - `task6_tests_skipped_console.png`
  - `task7_groovy_pipeline_console.png`

