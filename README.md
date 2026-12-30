# DevSecOps Employee Management System

## 1. Project Overview

The DevSecOps Employee Management System is a Python-based REST API application developed to demonstrate DevOps and DevSecOps practices throughout the software development lifecycle.

The application uses FastAPI for backend development and PostgreSQL for persistent data storage.

The project integrates automated testing, CI/CD automation, static code analysis, dependency vulnerability scanning, Docker containerization, and container security hardening.

Future development phases will extend the implementation with Terraform, AWS, Kubernetes, Helm, Prometheus, and Grafana.

## 2. Project Objectives

- Develop a REST API using Python and FastAPI.
- Integrate PostgreSQL for persistent data storage.
- Manage source code using Git and GitHub.
- Automate testing using GitHub Actions.
- Integrate SonarQube for static code analysis.
- Generate test coverage reports using pytest-cov.
- Scan dependencies for known vulnerabilities using Trivy.
- Containerize the application using Docker.
- Apply Docker container security practices.
- Extend the project with Infrastructure as Code and cloud deployment.

## 3. Architecture Overview

The current implementation contains the following components:

1. FastAPI: Provides employee management REST APIs.
2. PostgreSQL: Stores employee information.
3. GitHub Actions: Automates testing and security scanning.
4. Trivy: Scans dependency information for known vulnerabilities.
5. Self-hosted GitHub Actions runner: Executes the SonarQube workflow.
6. SonarQube: Performs static code analysis and Quality Gate evaluation.
7. Docker: Containerizes the application.
8. Docker Compose: Runs the application, database, and local SonarQube services.

## 4. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python 3.12 |
| Backend Framework | FastAPI |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy |
| Automated Testing | pytest |
| Code Coverage | pytest-cov |
| Version Control | Git and GitHub |
| CI/CD | GitHub Actions |
| Code Quality | SonarQube Community Build |
| Vulnerability Scanning | Trivy |
| Containerization | Docker |
| Container Orchestration | Kubernetes (planned) |
| Infrastructure as Code | Terraform (planned) |
| Cloud Platform | AWS (planned) |
| Package Management | Helm (planned) |
| Monitoring | Prometheus and Grafana (planned) |

## 5. Application Features

The Employee Management API supports employee record management through REST endpoints.

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Application welcome endpoint |
| `/health` | GET | Application health check |
| `/employees` | GET | Retrieve employee records |
| `/employees` | POST | Create an employee |
| `/employees/{id}` | GET | Retrieve an employee by ID |
| `/employees/{id}` | PUT | Update employee information |
| `/employees/{id}` | DELETE | Delete an employee |

Employee information includes:

- Employee ID
- Name
- Email
- Department
- Salary

## 6. Repository Structure

```text
devsecops-employee-management/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── sonarqube.yml
│
├── app/
│   ├── __init__.py
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   └── schemas.py
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_main.py
│   └── test_schemas.py
│
├── scripts/
│   └── test_db_connection.py
│
├── docs/
│   └── docker-security-hardening.md
│
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── compose.yml
├── init_db.py
├── requirements.in
├── requirements.txt
├── requirements-prod.in
├── requirements-prod.txt
├── sonar-project.properties
└── README.md
```

## 7. CI/CD and Security Integration

### 7.1 GitHub Actions – Continuous Integration

Workflow file:

`.github/workflows/ci.yml`

Triggers:

- Push to `main`.
- Push to `feature/**` branches.
- Pull requests targeting `main`.

The workflow contains two independent jobs.

Job 1: Automated Testing

- Checks out the source code.
- Sets up Python 3.12.
- Installs dependencies from `requirements.txt`.
- Executes automated tests using pytest.

Job 2: Trivy Vulnerability Scanning

- Checks out the source code.
- Runs Trivy filesystem scanning.
- Scans dependency information for known library vulnerabilities.
- Fails the job when matching vulnerabilities are detected according to the configured severity levels.

### 7.2 SonarQube Integration

Workflow file:

`.github/workflows/sonarqube.yml`

The workflow performs:

1. Source code checkout with full Git history.
2. Python environment setup.
3. Dependency installation.
4. Automated test execution.
5. Coverage report generation.
6. SonarQube static code analysis.
7. Quality Gate evaluation.

The coverage report is generated in XML format as `coverage.xml`.

### 7.3 Self-Hosted GitHub Actions Runner

A self-hosted GitHub Actions runner is used to execute the SonarQube workflow because the SonarQube server is hosted locally.

Workflow execution:

1. GitHub Actions triggers the SonarQube workflow.
2. GitHub assigns the job to the self-hosted runner.
3. The runner checks out the repository and installs dependencies.
4. Automated tests execute and generate coverage information.
5. The runner communicates with the locally hosted SonarQube server.
6. SonarQube performs code analysis.
7. The Quality Gate action checks the analysis result.

Start the runner manually:

```bash
cd ~/actions-runner
./run.sh
```

The runner must remain active to receive and execute jobs.

Operational note: The runner is currently started manually. Its terminal must remain open while it is running. The locally hosted SonarQube server must also be running and reachable from the runner.

### 7.4 Quality Gate Enforcement

The SonarQube Quality Gate action checks the analysis result after scanning.

A failed Quality Gate causes the SonarQube workflow job to fail.

The workflow uses:

- `SONAR_TOKEN`: stored as a GitHub Actions secret.
- `SONAR_HOST_URL`: configured as a GitHub Actions repository variable.

### 7.5 Security Analysis Considerations

SonarQube Community Build, Trivy dependency scanning, and Docker security controls provide complementary security checks.

They do not guarantee complete application security. Additional security testing and vulnerability management will be considered as the project develops.

## 8. Docker Containerization

The FastAPI application and PostgreSQL database are containerized using Docker Compose.

Configuration file:

`docker-compose.yml`

Application service:

- Builds the application image using the Dockerfile.
- Runs FastAPI using Uvicorn.
- Exposes port `8000`.
- Loads environment variables from `.env`.
- Connects to PostgreSQL using the Docker service name `db`.
- Waits for the PostgreSQL health check before starting.

PostgreSQL service:

- Uses PostgreSQL 16.
- Includes a database readiness health check.
- Stores database data in a named Docker volume.
- Uses environment variables for database configuration.

### 8.1 Docker Security Hardening

The Dockerfile and Compose configuration implement the following controls:

- Non-root application user.
- Read-only container root filesystem.
- Temporary writable storage using `tmpfs`.
- Production-specific dependency installation.
- Restricted temporary filesystem mount options.

These controls reduce unnecessary container privileges and writable filesystem access.

Detailed documentation:

`docs/docker-security-hardening.md`

## 9. Local Setup and Execution

### 9.1 Prerequisites

- Git
- Docker Engine
- Docker Compose
- Python 3.12 (for local development)
- A configured `.env` file

### 9.2 Clone the Repository

```bash
git clone https://github.com/kalyani-devops-eng/devsecops-employee-management.git

cd devsecops-employee-management
```

### 9.3 Configure Environment Variables

Create your local environment file:

```bash
cp .env.example .env
```

Update the database password in `.env` with a local password.

Do not commit `.env` or expose its credentials.

### 9.4 Start the Application

Build and start FastAPI and PostgreSQL:

```bash
docker compose -f docker-compose.yml up -d --build
```

Check container status:

```bash
docker compose -f docker-compose.yml ps
```

### 9.5 Verify Application Health

```bash
curl http://localhost:8000/health
```

The health endpoint should return a successful response.

### 9.6 Access API Documentation

Open:

`http://localhost:8000/docs`

FastAPI provides interactive API documentation through Swagger UI.

### 9.7 Stop the Application

```bash
docker compose -f docker-compose.yml down
```

This stops and removes the application containers and network while retaining the named PostgreSQL volume.

## 10. Run SonarQube Locally

SonarQube uses a separate Compose configuration:

`compose.yml`

Start SonarQube:

```bash
docker compose -f compose.yml up -d
```

Check its status:

```bash
docker compose -f compose.yml ps
```

Access the SonarQube interface:

`http://localhost:9000`

Stop SonarQube:

```bash
docker compose -f compose.yml down
```

The named SonarQube volumes are retained when the stack is stopped without removing volumes.

Important: The application and SonarQube use separate Docker Compose files. Always specify the intended Compose file using `-f`. Avoid using `--remove-orphans`, because it could remove containers belonging to the other Compose configuration. Do not use `down -v` unless you intentionally want to remove persistent volumes and their stored data.

## 11. Current Implementation Status

| Component | Status |
|---|---|
| FastAPI application | Completed |
| PostgreSQL integration | Completed |
| Automated testing | Completed |
| GitHub Actions CI | Completed |
| Trivy dependency scanning | Completed |
| SonarQube integration | Completed |
| Quality Gate enforcement | Completed |
| Self-hosted runner integration | Completed |
| Docker containerization | Completed |
| Docker security hardening | Completed |
| Terraform infrastructure provisioning | Planned |
| AWS deployment | Planned |
| Kubernetes deployment | Planned |
| Helm deployment | Planned |
| Prometheus and Grafana monitoring | Planned |

## 12. Future Enhancements

The next development phases will focus on:

1. Infrastructure provisioning using Terraform.
2. Deploying cloud infrastructure on AWS.
3. Deploying the application to Kubernetes.
4. Managing Kubernetes deployments using Helm.
5. Implementing application and infrastructure monitoring using Prometheus and Grafana.
6. Further improving deployment automation and security practices.

## 13. Project Goal

The overall goal is to demonstrate an end-to-end DevSecOps workflow, from application development and automated testing to secure containerization, infrastructure provisioning, cloud deployment, and monitoring.
