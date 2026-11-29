# Linux System Health Monitoring with CI/CD Automation

A Python-based system health monitoring application that checks CPU, RAM, and disk utilization on a Linux environment. The project also integrates DevOps practices through GitHub Actions, Docker, Trivy, and Kubernetes to automate testing, container image building, security scanning, deployment, and rollback workflows.

## Project Overview

This project monitors essential system resource metrics and identifies high resource utilization using configurable threshold-based checks.

It also demonstrates how a Python application can be integrated into a CI/CD pipeline to automate software testing, containerization, security scanning, and Kubernetes-based execution.

## Key Features

### System Health Monitoring
- Monitors CPU utilization using `psutil`.
- Checks RAM utilization.
- Monitors root filesystem disk usage.
- Uses an 85% threshold to identify high resource utilization.
- Supports individual checks and combined monitoring through command-line arguments.

### Logging and Error Detection
- Maintains application logs in a dedicated log directory.
- Records monitoring results and critical conditions.
- Scans application logs for error messages.

### CI/CD Automation
- Uses GitHub Actions to automate the CI/CD workflow.
- Runs automated tests using Pytest.
- Generates test coverage reports.
- Builds and pushes Docker images to Docker Hub.
- Scans container images using Trivy.
- Supports separate development and production workflows.

### Kubernetes Deployment
- Executes the monitoring application as a Kubernetes Job.
- Supports development and production environments.
- Uses Kubernetes to manage job execution and retrieve application logs.

### Rollback Automation
- Provides a manually triggered rollback workflow.
- Accepts a previously built Docker image identified by its commit SHA.
- Redeploys the selected image to the production environment.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| System Monitoring | psutil |
| Testing | Pytest, pytest-cov |
| CI/CD | GitHub Actions |
| Containerization | Docker |
| Security Scanning | Trivy |
| Orchestration | Kubernetes |
| Logging | Python Logging |
| Version Control | Git, GitHub |

## Project Structure

```text
.
├── src/
│   └── main.py
├── tests/
├── k8s/
│   ├── devguard-job.yaml
│   └── service.yaml
├── .github/
│   └── workflows/
├── Dockerfile
├── .dockerignore
├── .coveragerc
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11
- Git
- Docker (for containerization)
- Kubernetes and kubectl (for Kubernetes execution)

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux/macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Monitoring Application

Check all supported system resources:

```bash
python src/main.py --check all
```

Check individual resources:

```bash
python src/main.py --check cpu
python src/main.py --check ram
python src/main.py --check disk
```

The application reports resource utilization and records monitoring information in its log file.

## Docker Execution

### Build the Docker Image

```bash
docker build -t devguard:latest .
```

### Run the Container

```bash
docker run --rm -e DOCKER_ENV=true devguard:latest
```

The Docker image uses Python 3.11 and installs the dependencies specified in `requirements.txt`.

## CI/CD Pipeline

The GitHub Actions workflow automates the following stages:

1. **Testing:** Installs dependencies and runs Pytest with coverage reporting.
2. **Build:** Builds the Docker image and pushes it to Docker Hub using image tags.
3. **Security Scanning:** Scans the container image using Trivy.
4. **Deployment:** Executes the Kubernetes Job using a self-hosted runner.
5. **Environment Management:** Uses separate development and production workflows, with production approval configured through GitHub Environments.

## Rollback Workflow

The project includes a manually triggered GitHub Actions rollback workflow.

The workflow:
- Accepts a previous Docker image commit SHA.
- Requires confirmation before proceeding.
- Retrieves the selected image.
- Applies the Kubernetes Job configuration for production.
- Waits for job completion and displays execution logs.

This provides a way to redeploy a previously built application image.

## Configuration

The application supports environment-based configuration:

| Variable | Purpose |
|---|---|
| `LOG_DIR` | Defines the application log directory. |
| `DOCKER_ENV` | Controls the application's Git automation behavior. |
| `ENVIRONMENT` | Identifies the deployment environment. |

## Learning Outcomes

Through this project, I explored:

- Python-based Linux system resource monitoring.
- Command-line application development.
- Application logging and error detection.
- Automated testing and code coverage.
- Docker image creation and management.
- CI/CD pipeline configuration using GitHub Actions.
- Container image security scanning with Trivy.
- Kubernetes Job execution.
- Automated deployment and manual rollback workflows.

## Future Improvements

- Add configurable monitoring thresholds.
- Improve historical log analysis and error handling.
- Add unit tests for CPU, RAM, and disk monitoring functions.
- Implement continuous monitoring instead of one-time job execution.
- Add monitoring dashboards and alert notifications.
- Improve deployment health checks and security controls.

---

**Project:** Linux System Health Monitoring with CI/CD Automation

**Primary Language:** Python

**Focus Areas:** Linux Fundamentals | System Monitoring | DevOps | CI/CD | Docker | Kubernetes
