# DevSecOps Employee Management System

## Project Overview

This project demonstrates how to build, secure, test, containerize, and deploy
a real-world employee management application using DevOps and DevSecOps practices.

The application will provide REST APIs to manage employee information.

## Project Goals

- Build a Python FastAPI application.
- Integrate PostgreSQL as the database.
- Manage source code using Git and GitHub.
- Automate CI/CD using GitHub Actions.
- Perform code quality analysis using SonarQube.
- Scan application vulnerabilities using Trivy.
- Containerize the application using Docker.
- Provision cloud infrastructure using Terraform.
- Deploy the application on Kubernetes.
- Monitor application health using Prometheus and Grafana.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Database | PostgreSQL |
| Version Control | Git and GitHub |
| CI/CD | GitHub Actions |
| Code Quality | SonarQube |
| Security Scanning | Trivy |
| Containerization | Docker |
| Infrastructure as Code | Terraform |
| Cloud Platform | AWS |
| Container Orchestration | Kubernetes |
| Package Management | Helm |
| Monitoring | Prometheus and Grafana |

## Project Structure

```text
devsecops-employee-management/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── sonarqube.yml
├── app/
├── tests/
├── docs/
├── sonar-project.properties
├── requirements.in
├── requirements.txt
├── compose.yml
├── .gitignore
└── README.md
```

## CI/CD and Code Quality Integration

### GitHub Actions

GitHub Actions is used to automate the continuous integration process.

The CI workflow performs the following tasks:

- Checks out the application source code.
- Sets up Python 3.12.
- Installs project dependencies.
- Executes automated tests using pytest.
- Scans Python dependencies for known vulnerabilities using Trivy.

### SonarQube Integration

SonarQube is integrated with GitHub Actions to perform static code analysis and evaluate code quality.

Implementation architecture:

1. GitHub Actions triggers the SonarQube workflow when code is pushed to the configured branches.
2. A self-hosted GitHub Actions runner executes the workflow.
3. The runner communicates with the locally hosted SonarQube server.
4. Automated tests execute and generate a coverage report.
5. SonarQube analyzes the application source code and test coverage.
6. The Quality Gate action checks the analysis result.
7. The workflow fails if the Quality Gate fails.

Technologies used:

| Component | Purpose |
|---|---|
| GitHub Actions | Workflow automation |
| Self-hosted runner | Executes SonarQube workflow |
| Docker | Runs SonarQube locally |
| SonarQube | Static code analysis |
| pytest | Automated testing |
| pytest-cov | Code coverage reporting |
| SonarQube Quality Gate Action | Enforces Quality Gate results |

### Quality Gate Enforcement

The SonarQube Quality Gate action is configured after the SonarQube scan.

This ensures that GitHub Actions checks the Quality Gate result rather than simply submitting the analysis.

A failed Quality Gate causes the workflow job to fail.

### Security Analysis Limitations

SonarQube Community Build has limitations in its security analysis capabilities and does not cover certain critical injection vulnerabilities, including SQL injection and cross-site scripting (XSS).

Additional security testing tools are therefore important for broader application security coverage.

Note: The self-hosted runner and locally hosted SonarQube server must be running for the SonarQube workflow to execute successfully.
