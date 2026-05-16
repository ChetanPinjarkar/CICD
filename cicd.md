# CI/CD Pipeline Complete Guide

## What is CI/CD?

CI/CD stands for:

- CI → Continuous Integration
- CD → Continuous Deployment / Continuous Delivery

CI/CD automates:
- Code validation
- Testing
- Security scanning
- Build process
- Deployment

---

# CI (Continuous Integration)

CI focuses on integrating developer code changes frequently and validating them automatically.

## CI Activities

- Code checkout from GitHub
- Install dependencies
- Run unit tests
- Validate code quality
- Security scanning
- Build artifact/container

## Goal of CI

- Detect issues early
- Maintain code quality
- Reduce manual effort

---

# CD (Continuous Deployment)

CD focuses on deploying validated code automatically into environments.

## CD Activities

- Deploy application
- Run smoke tests
- Verify health checks
- Rollback if failure occurs

---

# Real-Time CI/CD Flow

Developer Push
↓
GitHub Trigger
↓
CI Pipeline
    - Checkout
    - Install Dependencies
    - Unit Testing
    - SonarQube Scan
    - Trivy Scan
    - Docker Build
↓
CD Pipeline
    - Deploy
    - Smoke Test
    - Monitoring

---

# Tools Used

| Tool | Purpose |
|------|----------|
| GitHub | Source Code |
| Jenkins / GitHub Actions | CI/CD |
| SonarQube | Code Quality |
| Trivy | Security Scan |
| Docker | Containerization |
| Kubernetes / EKS | Deployment |
| AWS | Cloud Infrastructure |
| Terraform | Infrastructure Provisioning |

---

# Example Python Project Structure

project/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── tests/
├── functional_tests/
└── .github/workflows/
    └── cicd.yml

---

# GitHub Actions CI/CD Pipeline Example

File:
.github/workflows/cicd.yml

```yaml
name: Python CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:

  ci_pipeline:

    runs-on: ubuntu-latest

    steps:

    # Step 1 - Checkout Code
    - name: Checkout Repository
      uses: actions/checkout@v4

    # Step 2 - Setup Python
    - name: Setup Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.11'

    # Step 3 - Install Dependencies
    - name: Install Dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov

    # Step 4 - Unit Testing
    - name: Run Unit Tests
      run: |
        pytest tests/ \
        --cov=. \
        --cov-fail-under=70

    # Step 5 - Functional Testing
    - name: Functional Tests
      run: |
        pytest functional_tests/

    # Step 6 - SonarQube Scan
    - name: SonarQube Scan
      run: |
        sonar-scanner

    # Step 7 - Trivy Security Scan
    - name: Trivy Scan
      run: |
        docker run --rm \
        -v $PWD:/app aquasec/trivy fs /app

    # Step 8 - Docker Build
    - name: Build Docker Image
      run: |
        docker build -t python-app:v1 .

  cd_pipeline:

    needs: ci_pipeline

    runs-on: ubuntu-latest

    steps:

    # Step 9 - Deploy Application
    - name: Deploy Container
      run: |
        docker run -d -p 5000:5000 python-app:v1

    # Step 10 - Health Check
    - name: Application Health Check
      run: |
        curl http://localhost:5000