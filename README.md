# Assignment Submission Portal with Jenkins CI/CD Automation

## 1. Project Overview

The Assignment Submission Portal is a Flask-based web application that allows students to submit assignment details through an online form.

The application collects student information, validates submission details, saves submissions, and displays them on the portal.

This project implements automated software testing and Continuous Integration using **Jenkins, Docker, Git, Python and Pytest**.

The Jenkins architecture uses a separate Controller and Linux Agent. The Controller manages pipeline execution, while the Agent performs the actual build and testing tasks.

The pipeline also generates JSON test reports, archives build artifacts, and sends reports to a local Flask report receiver.

## 2. Project Objectives

- Develop a web-based assignment submission portal.
- Validate student information and submission URLs.
- Store and display assignment submissions.
- Implement automated testing using Pytest.
- Configure Jenkins Controller-Agent architecture.
- Run Jenkins Controller and Agent in separate Docker containers.
- Automate the build and testing process through a Jenkins pipeline.
- Generate JSON test reports.
- Archive test reports as Jenkins build artifacts.
- Send test reports to a local report receiver.
- Demonstrate successful builds, failed builds and corrected builds.
- Demonstrate Agent disconnection, build queueing and recovery.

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
| Jenkins | Continuous Integration automation |
| Docker | Containerization |
| Docker Compose | Controller-Agent orchestration |
| Linux | Jenkins Agent environment |
| PowerShell | Windows command-line operations |

## 4. Project Structure

```text
assignment-portal/
│
├── app.py
├── receiver.py
├── send_report.py
├── send_email.py
├── requirements.txt
├── Jenkinsfile
├── docker-compose.yml
├── README.md
├── .gitignore
│
├── agent/
│   └── Dockerfile
│
├── templates/
│   └── index.html
│
├── tests/
│   └── test_app.py
│
├── docs/
│   └── index.html
│
└── .github/
    └── workflows/
        ├── ci.yml
        └── pages.yml
```

## 5. Application Features

1. Student assignment submission form.
2. Student name and registration number fields.
3. Assignment title and submission URL fields.
4. Required-field validation.
5. Submission URL validation.
6. Saving and displaying assignment submissions.

## 6. Installation and Setup

### 6.1 Clone the Repository

```bash
git clone https://github.com/Faareh008/assignment-portal.git
```

Navigate to the project directory:

```bash
cd assignment-portal
```

### 6.2 Create a Python Virtual Environment

```bash
python -m venv .venv
```

Activate it in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 6.3 Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 7. Running the Flask Application

Start the application:

```powershell
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

The Assignment Submission Portal will be available in your browser.

## 8. Automated Testing

The project uses Pytest to verify application functionality.

Run the tests:

```powershell
python -m pytest -v
```

### Test Cases

| Test Case | Description |
|---|---|
| test_valid_submission_is_saved_and_displayed | Checks that a valid submission is accepted, saved and displayed. |
| test_missing_registration_number_is_rejected | Checks that a missing registration number is rejected. |
| test_invalid_submission_url_is_rejected | Checks that an invalid submission URL is rejected. |

Expected successful result:

```text
3 passed
```

## 9. Jenkins Controller-Agent Architecture

The project uses two separate Docker containers.

### Jenkins Controller

The Controller manages Jenkins jobs, pipeline execution, build history and communication with Agents.

- Container: `ciit-fa23-bse-021-atk-jenkins-controller`
- Host URL: `http://localhost:8081`
- Built-in executors: 0
- Persistent volume: `ciit-fa23-bse-021-atk-jenkins-home`

### Jenkins Linux Agent

The Linux Agent performs the actual pipeline tasks, including dependency installation, testing and report generation.

- Container: `ciit-fa23-bse-021-atk-jenkins-agent`
- Node name: `ciit-fa23-bse-021-atk-linux`
- Label: `ciit-fa23-bse-021-atk-linux`
- Executors: 1
- Remote root directory: `/home/jenkins/agent`
- Persistent volume: `ciit-fa23-bse-021-atk-agent-workspace`

### Separate Persistent Volumes

The Controller and Agent use separate Docker volumes so their data and workspaces remain independent.

## 10. Running Jenkins with Docker Compose

Start Docker Desktop first.

Build and start the Controller and Agent:

```powershell
docker compose up -d --build
```

Check container status:

```powershell
docker compose ps
```

View Controller logs:

```powershell
docker compose logs jenkins-controller
```

View Agent logs:

```powershell
docker compose logs jenkins-agent
```

Open Jenkins:

```text
http://localhost:8081
```

Stop the containers:

```powershell
docker compose down
```

The named persistent volumes are retained when containers are stopped or removed with this command.

## 11. Jenkins Pipeline Configuration

The pipeline is defined in the root-level `Jenkinsfile`.

Jenkins is configured to retrieve the pipeline directly from GitHub.

### Repository Configuration

| Setting | Value |
|---|---|
| Repository URL | https://github.com/Faareh008/assignment-portal.git |
| Branch | main |
| Pipeline Definition | Pipeline script from SCM |
| SCM | Git |
| Script Path | Jenkinsfile |

### Pipeline Stages

The Jenkins pipeline contains seven stages:

**1. Checkout**

Retrieves the latest project code from GitHub.

**2. Environment Check**

Checks the Linux Agent environment, Python version, Git version and workspace.

**3. Install Dependencies**

Creates a Python virtual environment and installs packages from `requirements.txt`.

**4. Test**

Executes the automated Pytest test cases and generates `pytest-report.json`.

**5. Generate Report**

Reads the generated JSON report and displays the total, passed and failed test counts.

**6. Archive Artifacts**

Archives `pytest-report.json` in Jenkins so it can be downloaded from the build page.

**7. Send Report**

Sends the test results to the local Flask report receiver.

### Automatic Pipeline Trigger

The Jenkins pipeline uses SCM polling:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

Jenkins checks the GitHub repository approximately every two minutes for changes.

## 12. Local JSON Report Receiver

The project includes a Flask-based report receiver in `receiver.py`.

The receiver runs outside Docker on the local Windows computer.

### Receiver Configuration

- Host: `0.0.0.0`
- Port: `5001`
- Report endpoint: `/report`
- Health endpoint: `/health`
- Output file: `test-report.json`

### Starting the Receiver

The receiver requires a secret token.

Keep `REPORT_RECEIVER_TOKEN` in the local `.env` file and do not commit that file to GitHub.

Load the token into PowerShell without displaying it:

```powershell
$line = Get-Content .env | Where-Object {
    $_ -match '^REPORT_RECEIVER_TOKEN='
} | Select-Object -First 1

$env:REPORT_RECEIVER_TOKEN = $line.Substring(
    'REPORT_RECEIVER_TOKEN='.Length
)
```

Start the receiver:

```powershell
python receiver.py
```

Keep the receiver running while Jenkins executes the pipeline.

### Checking Receiver Health

Open another PowerShell window:

```powershell
Invoke-RestMethod http://127.0.0.1:5001/health
```

Expected response:

```text
status
------
receiver running
```

### Report Delivery

The Jenkins Agent sends the report to:

```text
http://host.docker.internal:5001/report
```

The receiver verifies the authentication token and saves the received JSON report as `test-report.json`.

## 13. Jenkins Credentials and Security

The report receiver token is stored as a Jenkins Secret Text credential.

Credential ID:

```text
report-receiver-token
```

The Jenkinsfile retrieves this credential using `withCredentials`.

The `.env` file is excluded from Git using `.gitignore`.

Sensitive credentials should never be committed to the repository or included in screenshots.

## 14. Failure Detection and Recovery Demonstration

The pipeline was tested with successful, failed and corrected test scenarios.

### Successful Build

All three application tests passed.

```text
3 passed
```

The Jenkins build completed successfully, and the JSON report was archived and sent to the local receiver.

### Failed Build

A test assertion was deliberately changed to an incorrect expected success message.

Pytest detected the incorrect assertion.

```text
1 failed, 2 passed
```

Jenkins marked the overall build as failed.

The pipeline continued to generate the report, archive the JSON artifact and send the failure report to the local receiver.

### Corrected Build

The original correct assertion was restored.

All three tests passed again:

```text
3 passed
```

The final corrected Jenkins build completed successfully.

This demonstrates automated failure detection and successful recovery after fixing a defect.

## 15. Controller-Agent Queueing Demonstration

The Controller-Agent architecture was also tested by stopping the Linux Agent while keeping the Controller running.

The demonstration included:

1. Both Controller and Agent running.
2. Stopping the Jenkins Agent container.
3. Keeping the Jenkins Controller operational.
4. Triggering a pipeline build while the Agent was unavailable.
5. Observing the build waiting in the Jenkins queue.
6. Restarting the Agent.
7. Observing the queued build execute automatically.

The queued build completed successfully after the Agent reconnected.

## 16. Docker Resource Monitoring

Docker resource usage was checked using:

```powershell
docker stats --no-stream
```

This command displays:

- Container CPU usage.
- Memory usage and limits.
- Network input and output.
- Block input and output.
- Running process count.

The Controller and Agent have separate configured resource limits.

## 17. GitHub Actions and Additional Features

The repository also contains GitHub Actions workflows under:

```text
.github/workflows/
```

These workflows support additional CI and GitHub Pages functionality.

The project includes the following additional files:

- `send_email.py`: Email notification functionality.
- `docs/index.html`: Static demonstration website.
- `.github/workflows/ci.yml`: GitHub Actions workflow.
- `.github/workflows/pages.yml`: GitHub Pages deployment workflow.

The Jenkins Controller-Agent pipeline described in this README is the primary CI implementation for this assignment.

## 18. Conclusion

The Assignment Submission Portal demonstrates web application development, automated testing and Continuous Integration.

Jenkins automates the software testing process through a seven-stage pipeline. Docker provides isolated Controller and Agent environments, while separate persistent volumes maintain their data independently.

The project also demonstrates JSON report generation, artifact archiving, local report delivery, automatic build queueing and recovery after Agent disconnection.

Successful, failed and corrected builds demonstrate how automated testing helps identify software defects and verify their correction.

## 19. Repository

GitHub Repository:

https://github.com/Faareh008/assignment-portal

Jenkins Dashboard:

http://localhost:8081
