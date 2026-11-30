# Task List CI/CD Pipeline

Task 3 - DevOps in Action: Creating a mini-pipeline
Sean Doyle (L00205287)

This repository holds a small Flask task list web application (add, complete and delete tasks, stored in SQLite) and the accompanying CI/CD pipeline for the app.
The premise for this project is the development of a continuous integration/continuous deployment pipeline that supports the application's production and deployment process by testing, scanning, packaging, deploying and monitoring it.

The pipeline is one GitHub Actions workflow, `.github/workflows/ci.yml`, built one stage at a time, with each additional stage aiming to automate another part of the development process.

## v0.1.0 - The application

This release is the application on its own, before any pipeline exists. It is a Flask task list where you can add, complete and delete tasks, with SQLite storing the data. Flask is small and has a built-in test client, which suits the testing stage. SQLite keeps the database in one file, so no separate atabase server is needed.

I chose Flask for three reasons. The app is one file plus one template, so a larger framework such as Django would add structure the app does not need. Flask also has a built-in test client that sends requests to the app without starting a server, which suits the testing stage. Finally, a production web server such as Gunicorn can run it in Docker, and Terraform can later deploy that container.

chose SQLite because it is built into Python (import sqlite3 in app.py), not into Flask, and it keeps the whole database in one file, tasks.db. It runs inside the app and needs no separate database server, so the container later only needs to hold the app.

## v0.2.0 - Automated testing with GitHub Actions

This release adds automated testing. A GitHub Actions workflow, `.github/workflows/ci.yml`, runs the pytest tests on every pull request and every merge into `main`.

When the workflow triggers, GitHub creates an empty Ubuntu Linux machine and downloads the repo, installs Python 3.13 and the packages from `requirements-dev.txt`, and runs `python -m pytest`. The runner is deleted when the run ends. A failing test fails the run, markedb by a red cross on the pull request.

The 11 tests in `tests/test_tasks.py` check adding, completing and deleting tasks functionality. Blank titles, titles over the 200 character limit and task numbers that do not exist are handled correctly. Each test uses its own temporary database, so tests do not affect each other.

`requirements.txt` lists what the app needs to run, and `requirements-dev.txt` adds pytest. This keeps the test tools out of the final container image.

## v0.3.0 - Static analysis and security scanning

This release adds three jobs to the workflow, which run beside the test job on every pull request and every merge into `main`:

- **Ruff 0.17.5** is a Python linter. It checks the code for coding mistakes such as an unused import, and fails on any finding.
- **Bandit 1.9.4** is a Python security scanner. It checks the code against a list of known risky patterns, and fails on medium or high severity findings.
- **Trivy v0.74.0** checks the packages in `requirements.txt` against a database of known vulnerabilities. It fails on high or critical findings.

## v0.4.0 - Docker

Package the app as a Docker image.  Allows image to run the same way on any machine with Docker. The `Dockerfile` has features:

- **Multi-stage build.** Stage 1 installs the packages. Stage 2 copies in only the finished packages and the app code. Build-only files stay out of the final image.
- **Slim base image.** A slim Python image (`python:3.13-slim-trixie`) has fewer packages to attack or scan.
- **Non-root user.** The app runs as a user without administrator rights, so a compromised app has fewer permissions. Only the `/app/instance` and `/data` folders are writable.
- **Gunicorn.** Adds production web server and restarts any worker process that crashes.

`docker-compose.yml` runs the container locally and keeps the database in a volume outside the container. A task survived deleting the container and creating a new one, which shows the volume works. `.dockerignore` file keeps `.git`, `.env`, local databases, tests and development tools out of the image.

`docker-build` job builds the image on every pull request and every merge. Broken `Dockerfile` fails before it is merged. The same job scans the built image with Trivy, fails on high or critical vulnerabilities.

## v0.5.0 - Smoke test, Terraform and push to ECR

Store the tested image in AWS for later deployment. Adds a smoke test to the `docker-build` job.

**Smoke test.** Job starts the built container and requests the home page with `curl`, retrying for about ten seconds. The job fails if the page does not load. App that builds but does not start is fails.

**Terraform.** The AWS resources are described as code in the `terraform/` folder.
Terraform keeps a state file, which records the resources it created, so it knows what to change on the next run. The state file is stored in S3 (Simple Storage Service) bucket with versioning.`terraform plan` is run before applying, to check that only the expected resources are created. A budget alert emails a warning if daily costs go over the limit.

**ECR.** The images are stored in an ECR (Elastic Container Registry) repository. Cluster that runs the app will also be in AWS, access can be controlled with IAM (Identity and Access Management) roles. 

Tags are immutable and each image is tagged with its commit ID. A tag always refers to the same image and can be traced to its code.

**OIDC.** The pipeline signs in to AWS with OIDC (OpenID Connect). Each run gets temporary credentials, so no access key is stored in GitHub. The pipeline's IAM role only accepts runs from the `main` branch of this repository and can only push to this one ECR repository.

**Push.** After a merge into `main`, and only if all other jobs have passed, the `docker-build` job signs in to AWS and pushes the same image that was scanned and smoke tested. The push never runs on a pull request, so unreviewed code does not reach the registry, and an image that fails a check is never stored.

## v0.6.0 - Deployment to AWS

This release runs the app on AWS and has the pipeline deploy it automatically.

**Server.** Terraform creates an EC2 (Elastic Compute Cloud) instancein `terraform/ec2.tf`. It runs k3s (small version of Kubernetes) on a single machine. A start-up script installs a pinned k3s version when the instance first starts, so a rebuilt instance gets the same version.

**Access.** The instance has no inbound rules, so nothing can connect to it from the internet. Administrators connect through AWS Systems Manager Session Manager, which uses the instance's IAM role (`terraform/instance-role.tf`). This means there is no open port and no SSH key to protect.

**Image pulls.** The image is in a private registry, so the cluster needs a login to download it. Registry logins expire after twelve hours, so a stored login would stop working and would also be a secret to protect. The instance instead runs the Kubernetes `ecr-credential-provider` helper, which gets a temporary login from the instance's role each time. The role can only pull from the `task-list` repository.

**Manifests.** Plain Kubernetes manifests in `k8s/` describe how the app runs, because one app in one environment needs no Helm templating:

- `deployment.yaml` runs one copy of the app and stops the old version before starting the new one, because SQLite is a single file that allows only one writer.
- `service.yaml` gives the app a stable address inside the cluster.
- `pvc.yaml` attaches 1Gi of storage for the database, so tasks survive a new deployment.

**Deploy job.** The pipeline deploys by sending a script to the instance through Systems Manager, so it needs no open port and no stored key. The pipeline's role is limited to sending commands to this one instance (`terraform/pipeline-deploy.tf`). The `deploy` job runs only after a merge into `main`, and only if every earlier job passed. The script downloads that commit, puts the commit ID into the image name, applies the manifests, waits for the new pod, and loads the home page through the Service. The job fails if the pod is not ready within 80 seconds, or if the home page does not load after ten attempts. Terraform is not part of the pipeline and is still run by hand.

## v0.7.0 - Monitoring and logging

This release lets the pipeline and the person running it see whether the deployed app is healthy.

**Metrics.** The app publishes numbers about itself on a `/metrics` page, built with the Prometheus client library: requests counted by route and status, request times, and tasks added. Gunicorn runs one worker with four threads, because two workers would each keep separate counts.

**Prometheus.** Prometheus runs in the cluster as plain manifests in `k8s/`. It reads `/metrics` every 15 seconds and stores the numbers

**Grafana.** Grafana runs in the cluster and draws charts from the numbers Prometheus stores. Its connection to Prometheus and its dashboard are loaded from files in `k8s/` same dashboard is created on every deploy. The dashboard shows whether the app is up, tasks added, server errors, requests per second by status, and the 95th percentile request time.

**Admin password.** Grafana needs an admin password kept in AWS Parameter Store. The deploy script reads it using the instance's role and creates a Kubernetes Secret, so the password is not stored anywhere in the repository. The instance role can read that one parameter only.

**Alerts.** Prometheus alert rules flag three conditions: the app is down, the app returned server errors, and responses are slow. They are shown on the Prometheus Alerts page and send no messages.

**Pipeline feedback.** After applying the manifests, the deploy script asks Prometheus two questions. If the app is not shown as up after about a minute, the deploy fails. If the app returned any server error in the last two minutes, the deploy fails.

**Logs.** The app writes one line of structured text per request, with named values for the method, route, status and duration. The logs are read with `kubectl logs`. The old Gunicorn request log is turned off, so requests are not logged twice.

Ten new tests in `tests/test_metrics.py` and `tests/test_logging.py` cover the metrics page and the logs.

## v0.8.0 - Browser tests

This release adds browser tests. Selenium controls a Chrome browser and tests the app through its web page.

The 4 tests are in `browser_tests/`. They add a task, complete it, delete it, and check that an empty title is not submitted. Each test uses a unique task title and removes its task afterwards, so tests do not match each other's tasks. Selenium is installed from `requirements-dev.txt`, with pytest as the test runner.

The tests run in the `docker-build` job, after the container has started and passed the home page check. Chrome runs without a window on the runner, locally, the tests open a visible Chrome window against the container started with Docker Compose.

The tests run before the image is pushed, so a failure stops the pipeline before the broken version reaches AWS. Running them inside the pipeline also needs no open port on the AWS instance.

## The complete pipeline

The pipeline is triggered by every pull request and every merge into `main`.

1. **Checks.** Four jobs run at the same time: `test` runs the 21 pytest tests, `lint` runs Ruff, `code-security` runs Bandit, and `dependency-scan` runs Trivy on the packages. If any job fails, the later jobs do not run.
2. **Image.** The `docker-build` job builds the Docker image, scans it with Trivy, starts it as a container, checks that the home page loads, and runs the 4 Selenium browser tests against it.
3. **Pull requests stop here.** Nothing is pushed to AWS and nothing is deployed from a pull request.
4. **Push.** After a merge into `main`, the job signs in to AWS with OIDC and pushes the tested image to ECR, tagged with the commit ID.
5. **Deploy.** The `deploy` job sends a script to the EC2 instance through Systems Manager. The script applies the Kubernetes manifests for that commit to k3s, waits for the new pod, and loads the home page.
6. **Health check.** The script asks Prometheus whether the app is up and whether it has returned server errors. If not, the job fails.
