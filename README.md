# Assignment Submission Portal with Jenkins CI/CD Automation

## 1. Project Overview

The Assignment Submission Portal is a Flask-based web application that allows students to submit assignment details through an online form.

The application collects student information, validates submission details, saves submissions and displays them on the portal.

This project implements containerization, automated testing and Continuous Integration using Python, Flask, Pytest, Docker, Docker Compose, Jenkins, Git and GitHub.

The Jenkins architecture uses a separate Controller and Linux Agent. The Controller manages pipeline execution, while the Agent performs the actual build, testing and deployment tasks.

The pipeline also generates JSON and JUnit test reports, archives build artifacts, sends test reports to a local Flask report receiver and automatically publishes Docker images to Docker Hub.

It also verifies application health after deployment using Docker health checks and HTTP status verification.

## 2. Project Objectives

- Develop a web-based assignment submission portal.
- Validate student information and submission URLs.
- Store and display assignment submissions.
- Implement automated testing using Pytest.
- Containerize the application using Docker.
- Use Docker named volumes for persistent data storage.
- Configure Jenkins Controller-Agent architecture.
- Run Jenkins Controller and Agent in separate Docker containers.
- Automate building, testing and deployment through a Jenkins pipeline.
- Execute tests using Docker and Docker Compose.
- Generate and archive test reports.
- Send test reports to a local Flask report receiver.
- Configure automatic Jenkins builds through GitHub webhooks.
- Demonstrate successful, failed and corrected builds.
- Demonstrate that failed tests prevent deployment.
- Verify application data persistence after container removal and redeployment.
- Automatically publish Docker images to Docker Hub.
- Tag published Docker images using Git commit SHA.
- Verify application deployment using Docker health checks and HTTP status verification.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Web application and report receiver |
| HTML | Web form and user interface |
| Pytest | Automated testing |
| pytest-json-report | JSON test report generation |
| Git | Version control |
| GitHub | Source code repository |
| GitHub Webhooks | Automatic pipeline triggering |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Docker Hub | Docker image registry and automated image publishing |
| Linux | Jenkins Agent environment |
| ngrok | Public access to local Jenkins |
| PowerShell | Windows command-line operations |

## 4. Project Structure

```text
assignment-portal/
|
|-- app.py
|-- receiver.py
|-- send_report.py
|-- send_email.py
|-- requirements.txt
|-- Dockerfile
|-- .dockerignore
|-- Jenkinsfile
|-- docker-compose.yml
|-- compose.yaml
|-- README.md
|-- .gitignore
|
|-- agent/
|   |-- Dockerfile
|
|-- templates/
|   |-- index.html
|
|-- tests/
|   |-- test_app.py
|
|-- data/
|   |-- submissions.json
|
|-- docs/
|   |-- index.html
|
|-- .github/
    |-- workflows/
        |-- ci.yml
        |-- pages.yml
```

Note: Runtime data, virtual environments, generated reports and secret files may be excluded from Git using `.gitignore` and `.dockerignore`.

## 5. Application Features

1. Student assignment submission form.
2. Student name and registration number fields.
3. Assignment title and submission URL fields.
4. Required-field validation.
5. Submission URL validation.
6. Saving assignment submissions in JSON format.
7. Displaying saved submissions on the portal.
8. Persistent storage using Docker named volumes.

## 6. Installation and Setup

### 6.1 Clone the Repository

```powershell
git clone https://github.com/Faareh008/assignment-portal.git
```

Navigate to the project directory:

```powershell
cd assignment-portal
```

### 6.2 Create a Python Virtual Environment

```powershell
python -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 6.3 Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 7. Running the Flask Application Locally

Start the application:

```powershell
python app.py
```

Open the following address in your browser:

```text
http://localhost:5000
```

The Assignment Submission Portal will be available in your browser.

The application uses the `DATA_DIR` environment variable to determine where submissions are stored. Its default data directory is the project's `data` folder.

The application also supports the `PORT` environment variable to configure its listening port.

The application listens on `0.0.0.0` so it can accept connections from outside its container.

## 8. Automated Testing

The project uses Pytest to verify application functionality.

Run the tests:

```powershell
python -m pytest -v
```

### Test Cases

| Test Case | Description |
|---|---|
| `test_valid_submission_is_saved_and_displayed` | Checks that a valid submission is accepted, saved and displayed. |
| `test_missing_registration_number_is_rejected` | Checks that a missing registration number is rejected. |
| `test_invalid_submission_url_is_rejected` | Checks that an invalid submission URL is rejected. |

Expected successful result:

```text
3 passed
```

The tests use temporary storage so test submissions do not modify the actual application data.

## 9. Docker Configuration

The project includes a `Dockerfile` to build a container image for the Flask application.

### 9.1 Build the Docker Image

```powershell
docker build -t assignment-portal:v1 .
```

### 9.2 Verify the Image

```powershell
docker images assignment-portal
```

### 9.3 Create a Persistent Volume

```powershell
docker volume create portal-data
```

### 9.4 Run the Application Container

```powershell
docker run -d --name assignment-portal -p 5000:5000 -v portal-data:/app/data assignment-portal:v1
```

Open:

```text
http://localhost:5000
```

### 9.5 Check Container Status

```powershell
docker ps
```

### 9.6 Verify Data Persistence

First, submit an assignment through the application.

Remove the application container:

```powershell
docker rm -f assignment-portal
```

Run the same image again using the same volume:

```powershell
docker run -d --name assignment-portal -p 5000:5000 -v portal-data:/app/data assignment-portal:v1
```

Open the application again:

```text
http://localhost:5000
```

Previously saved submissions remain available because the named volume stores application data independently of the container.

Inspect the volume:

```powershell
docker volume inspect portal-data
```

## 10. Running the Application with Docker Compose

The project provides a separate `compose.yaml` file for running the application and executing automated tests.

### 10.1 Validate Compose Configuration

```powershell
docker compose -f compose.yaml config
```

### 10.2 Run Automated Tests

```powershell
docker compose -f compose.yaml run --rm test
```

Expected result:

```text
3 passed
```

### 10.3 Start the Application

```powershell
docker compose -f compose.yaml up -d --build
```

Open:

```text
http://localhost:5000
```

### 10.4 Check Running Services

```powershell
docker compose -f compose.yaml ps
```

### 10.5 Stop the Application

```powershell
docker compose -f compose.yaml down
```

### 10.6 Restart and Verify Persistence

```powershell
docker compose -f compose.yaml up -d
```

Previously saved submissions remain available because the application uses the named `portal-data` volume.

**Important:** Avoid `docker compose down -v` when you want to preserve stored submissions, because this command removes Compose-managed volumes. The application data volume is configured as an external volume.

### 10.7 Docker Health Check

The Docker Compose configuration includes a health check for the application container.

The health check sends a request to:

```text
http://127.0.0.1:5000/
```

Health check configuration:

| Setting | Value |
|---|---|
| Interval | 10 seconds |
| Timeout | 5 seconds |
| Retries | 5 |
| Start Period | 15 seconds |

Check the application container health:

```powershell
docker inspect --format='{{.State.Health.Status}}' assignment-portal-deploy
```

Expected result:

```text
healthy
```

The Jenkins pipeline also includes a Health Check Verification stage. It waits for the container to become healthy and verifies that the deployed application returns HTTP status code `200`.

This confirms that the application is running correctly after deployment.

## 11. Jenkins Controller-Agent Architecture

The project uses two separate Docker containers for Jenkins.

### Jenkins Controller

The Controller manages Jenkins jobs, pipeline execution, build history and communication with Agents.

- Container: `ciit-fa23-bse-021-atk-jenkins-controller`
- Host URL: `http://localhost:8081`
- Built-in executors: 0
- Persistent volume: `ciit-fa23-bse-021-atk-jenkins-home`

### Jenkins Linux Agent

The Linux Agent performs the actual pipeline tasks, including dependency installation, Docker image building, automated testing and deployment.

- Container: `ciit-fa23-bse-021-atk-jenkins-agent`
- Node name: `ciit-fa23-bse-021-atk-linux`
- Label: `ciit-fa23-bse-021-atk-linux`
- Executors: 1
- Remote root directory: `/home/jenkins/agent`
- Persistent volume: `ciit-fa23-bse-021-atk-agent-workspace`

### Separate Persistent Volumes

The Controller and Agent use separate Docker volumes so their Jenkins data and workspaces remain independent.

## 12. Running Jenkins with Docker Compose

The Jenkins Controller-Agent configuration is defined in `docker-compose.yml`.

Start Docker Desktop first.

### 12.1 Build and Start Jenkins

```powershell
docker compose -f docker-compose.yml up -d --build
```

### 12.2 Check Container Status

```powershell
docker compose -f docker-compose.yml ps
```

### 12.3 View Controller Logs

```powershell
docker compose -f docker-compose.yml logs jenkins-controller
```

### 12.4 View Agent Logs

```powershell
docker compose -f docker-compose.yml logs jenkins-agent
```

### 12.5 Open Jenkins Dashboard

```text
http://localhost:8081
```

### 12.6 Stop Jenkins Containers

```powershell
docker compose -f docker-compose.yml down
```

The named persistent volumes are retained when containers are stopped or removed using this command.

## 13. Jenkins Pipeline Configuration

The pipeline is defined in the root-level `Jenkinsfile`.

Jenkins is configured to retrieve the pipeline directly from GitHub using Pipeline script from SCM.

### Repository Configuration

| Setting | Value |
|---|---|
| Repository URL | https://github.com/Faareh008/assignment-portal.git |
| Branch | main |
| Pipeline Definition | Pipeline script from SCM |
| SCM | Git |
| Script Path | Jenkinsfile |
| Jenkins Job | ciit-fa23-bse-021-atk-assignment-portal |

### Pipeline Stages

The Jenkins pipeline contains eleven stages, executed in the following order:

**1. Checkout**

Retrieves the latest project code from GitHub and records the current Git commit SHA for reporting and Docker image tagging.

**2. Environment Check**

Checks the Linux Agent environment, including Python, Git, Docker and Docker Compose versions.

**3. Install Dependencies**

Creates a Python virtual environment and installs the required packages from `requirements.txt`.

**4. Build**

Builds the Assignment Submission Portal Docker image using the current Jenkins build number as its tag.

Example:

```text
assignment-portal:16
```

**5. Test with Docker**

Runs the automated Pytest test cases inside a Docker container.

It generates JUnit and JSON test reports and removes the temporary test container after execution.

**6. Test with Compose**

Runs the automated tests using the Docker Compose test service.

**7. Deploy**

Deploys the application only when both Docker and Compose test stages pass.

The deployment uses the persistent `portal-data` Docker volume.

**8. Health Check Verification**

Verifies that the deployed application container is healthy using Docker health status.

The pipeline waits for the container to become healthy and sends an HTTP request to the deployed application.

It verifies that the application returns HTTP status code `200`.

**9. Generate Report**

Reads the generated JSON test report and displays the total, passed and failed test counts.

**10. Send Report**

Sends the test report to the local Flask report receiver using Jenkins credentials.

**11. Push to Docker Hub**

Publishes the successfully built Docker image to the Docker Hub repository:

```text
faareh21/assignment-portal
```

The image is tagged using the Git commit SHA to identify the exact source-code version.

Jenkins retrieves Docker Hub credentials securely using the Jenkins credential ID `dockerhub-credentials`.

The pipeline logs in, tags the image, pushes it to Docker Hub and logs out.

### Test Result Archiving

Jenkins archives JUnit and JSON test reports through the `post` section of the Jenkinsfile.

This makes test results and report artifacts available on the Jenkins build page.

The pipeline uses an `always` post condition so report archiving is attempted even when a pipeline stage fails.

### Automatic Pipeline Trigger Using GitHub Webhook

The Jenkins pipeline is automatically triggered when changes are pushed to the GitHub repository.

The project uses a GitHub webhook instead of periodic SCM polling.

Jenkins job configuration:

- Job: `ciit-fa23-bse-021-atk-assignment-portal`
- Build trigger: **GitHub hook trigger for GITScm polling**

GitHub webhook configuration:

| Setting | Configuration |
|---|---|
| Payload URL | `https://YOUR-NGROK-DOMAIN/github-webhook/` |
| Content type | `application/json` |
| SSL verification | Enabled |
| Events | Just the push event |
| Active | Enabled |

The `YOUR-NGROK-DOMAIN` placeholder must be replaced with the current public ngrok domain forwarding to Jenkins on port `8081`.

When a developer pushes changes to GitHub, GitHub sends a webhook notification to Jenkins. Jenkins detects the repository changes and automatically starts a new pipeline build.

The webhook was tested successfully, and GitHub returned an HTTP 200 response.

**Note:** The free ngrok URL can change when the tunnel restarts. If the public URL changes, the GitHub webhook Payload URL must also be updated.

## 14. Local JSON Report Receiver

The project includes a Flask-based report receiver in `receiver.py`.

The receiver runs outside Docker on the local Windows computer.

### Receiver Configuration

- Host: `0.0.0.0`
- Port: `5001`
- Report endpoint: `/report`
- Health endpoint: `/health`
- Output file: `test-report.json`

### 14.1 Configure and Start the Receiver

The receiver requires an authentication token stored in the local `.env` file.

The `receiver.py` application uses `python-dotenv` to load environment variables from `.env` automatically.

The `.env` file must contain:

```text
REPORT_RECEIVER_TOKEN=your-secret-token
```

Use your actual configured token locally. Never commit the `.env` file or share the token publicly.

Start the receiver:

```powershell
python .\receiver.py
```

Keep this PowerShell window open while Jenkins executes the pipeline.

### 14.2 Check Receiver Health

Open another PowerShell window and run:

```powershell
Invoke-RestMethod http://127.0.0.1:5001/health
```

Expected response:

```text
status
------
receiver running
```

### 14.3 Report Delivery

The Jenkins Agent sends the report to:

```text
http://host.docker.internal:5001/report
```

The receiver verifies the authentication token and saves the received JSON report as `test-report.json`.

## 15. Jenkins Credentials and Security

The report receiver token is stored in Jenkins as a Secret Text credential.

Credential ID:

```text
report-receiver-token
```

The Jenkinsfile retrieves this credential using `withCredentials`.

### Docker Hub Credentials

The Docker Hub username and Personal Access Token are stored separately in Jenkins using the Username with password credential type.

Credential configuration:

| Setting | Value |
|---|---|
| Credential Type | Username with password |
| Username | `faareh21` |
| Credential ID | `dockerhub-credentials` |
| Password | Docker Hub Personal Access Token |

The Jenkins pipeline accesses these credentials through `withCredentials` when publishing Docker images.

### Security Practices

- The `.env` file is excluded from Git.
- Sensitive credentials are not committed to the repository.
- The report receiver requires token authentication.
- Jenkins credentials are used instead of hardcoding secrets in the pipeline.
- Docker Hub authentication uses a Personal Access Token.
- Docker credentials are not written directly into the Jenkinsfile.
- The Jenkins Agent uses the Docker socket to execute Docker commands.

The Docker socket gives the Agent powerful control over the local Docker environment. Therefore, this configuration should only be used in a trusted lab environment.

## 16. Docker Hub Image Registry

The project includes automatic Docker image publishing to Docker Hub as part of the Jenkins CI/CD pipeline.

### Docker Hub Repository

Repository:

https://hub.docker.com/repository/docker/faareh21/assignment-portal

Docker Hub username:

```text
faareh21
```

The Docker Hub repository is configured as public.

### Automatic Image Publishing

After successful testing, deployment, health verification and report delivery, the Jenkins pipeline:

1. Authenticates with Docker Hub using Jenkins credentials.
2. Tags the Docker image using the Git commit SHA.
3. Pushes the image to the Docker Hub repository.
4. Logs out of Docker Hub.

Example published image:

```text
faareh21/assignment-portal:568deac2a7d935c9fe4d8027ffc0b758b1319b0b
```

Using the Git commit SHA as the image tag helps identify which source-code version was used to build the image.

### Pull the Published Image

A published image can be downloaded using:

```powershell
docker pull faareh21/assignment-portal:568deac2a7d935c9fe4d8027ffc0b758b1319b0b
```

The example tag above was verified in the Docker Hub repository. New successful pipeline builds can publish additional commit-based tags.

This demonstrates automated Docker image publishing and version identification using Git commit SHA values.

## 17. Failure Detection and Recovery Demonstration

The pipeline was tested with successful, failed and corrected test scenarios.

### 17.1 Successful Build

All three application tests passed.

```text
3 passed
```

The Docker tests and Compose tests completed successfully.

The Jenkins pipeline deployed the application, verified its health, sent the test report to the local receiver and published the Docker image to Docker Hub.

### 17.2 Failed Build

A test assertion was deliberately changed from the correct expected HTTP status code of `200` to an incorrect expected status code of `500`.

Pytest detected the incorrect assertion.

```text
1 failed, 2 passed
```

Jenkins marked the build as failed.

The Docker test stage failed, and the following stages were skipped:

- Test with Compose
- Deploy
- Health Check Verification
- Generate Report
- Send Report
- Push to Docker Hub

The existing application deployment remained running.

The previously saved submissions remained visible because the failed pipeline did not remove or replace the existing deployment or its persistent data volume.

Jenkins still attempts to archive available test reports through its `post` section.

### 17.3 Corrected Build

The original correct assertion was restored:

```python
assert response.status_code == 200
```

All three tests passed again:

```text
3 passed
```

The corrected code was committed and pushed to GitHub.

Jenkins detected the update through the GitHub webhook, executed the pipeline successfully, verified the application health, sent the report and published the Docker image.

The application continued using the same `portal-data` volume, so previously saved submissions remained available after redeployment.

This demonstrates automated failure detection, deployment protection and recovery after correcting a defect.

## 18. Docker Volume and Resource Monitoring

Docker volumes were inspected to verify persistent storage.

List Docker volumes:

```powershell
docker volume ls
```

Inspect the application data volume:

```powershell
docker volume inspect portal-data
```

Monitor container resource usage:

```powershell
docker stats --no-stream
```

This command displays:

- Container CPU usage.
- Memory usage and limits.
- Network input and output.
- Block input and output.
- Running process count.

The Jenkins Controller and Agent have separate configured resource limits.

## 19. GitHub Actions and Additional Files

The repository also contains GitHub Actions workflows under:

```text
.github/workflows/
```

These include:

- `ci.yml`: Additional GitHub Actions CI workflow.
- `pages.yml`: GitHub Pages deployment workflow.

Other project files include:

- `send_email.py`: Additional email notification functionality.
- `docs/index.html`: Static demonstration website.

The Jenkins Controller-Agent pipeline is the primary CI implementation described in this assignment.

## 20. Conclusion

The Assignment Submission Portal demonstrates web application development, Docker containerization, automated testing and Continuous Integration.

The application can run independently using Docker or Docker Compose. Docker named volumes preserve assignment submissions even when application containers are removed and recreated.

Jenkins automates the build, testing, deployment, health verification, report delivery and Docker image publishing process through an eleven-stage pipeline.

The Controller manages pipeline execution, while the Linux Agent performs the actual tasks.

The project also demonstrates:

- Automated testing using Pytest.
- Docker-based testing.
- Docker Compose-based testing.
- Persistent data storage.
- Jenkins build reporting.
- JSON and JUnit report generation.
- Local report delivery.
- GitHub webhook-based automatic triggering.
- Failed-build detection.
- Prevention of deployment when tests fail.
- Successful recovery after correcting a defect.
- Docker health checks.
- HTTP 200 deployment verification.
- Automatic Docker Hub image publishing.
- Git commit SHA-based Docker image tagging.
- Secure Docker Hub authentication through Jenkins credentials.

The successful, failed and corrected build demonstrations show how CI automation helps identify defects, protect existing deployments and maintain application reliability.

## 21. Repository and Dashboard

**GitHub Repository**

https://github.com/Faareh008/assignment-portal

**Docker Hub Repository**

https://hub.docker.com/repository/docker/faareh21/assignment-portal

**Jenkins Dashboard**

http://localhost:8081

**Assignment Submission Portal**

http://localhost:5000

**Report Receiver Health Endpoint**

http://localhost:5001/health