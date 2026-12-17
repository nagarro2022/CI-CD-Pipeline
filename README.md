# End-to-End CI/CD Pipeline with GitHub Actions and DevSecOps

## 1. Project Overview

This project implements an end-to-end CI/CD pipeline using GitHub Actions with a self-hosted runner.

The pipeline automates the complete software delivery lifecycle, starting from source code checkout and compilation to security scanning, unit testing, code quality analysis, Docker image creation, vulnerability scanning, and pushing the Docker image to Docker Hub.

The primary objective is to integrate DevOps and DevSecOps practices into a single automated pipeline to ensure application quality, security, and reliable delivery.

### Project Objectives

- Automate application compilation and build processes.
- Integrate security scanning into the CI/CD pipeline.
- Identify vulnerabilities, exposed secrets, and configuration issues.
- Execute unit tests to validate application functionality.
- Perform static code analysis using SonarQube.
- Enforce quality gates before application deployment.
- Build Docker images for application containerization.
- Scan Docker images for vulnerabilities.
- Push validated Docker images to Docker Hub.

---

## 2. Architecture and Workflow

The pipeline follows this execution sequence:

```text
              Developer
                  |
                  |
          Push Code to GitHub
                  |
                  v
          GitHub Repository
                  |
                  v
        GitHub Actions Workflow
                  |
                  v
          Self-Hosted Runner
                  |
                  v
        1. Compile Application
                  |
                  v
        2. Security Scanning
           |             |
           |             |
         Trivy        Gitleaks
           |             |
           +------+------+
                  |
                  v
          3. Unit Testing
                  |
                  v
       4. Build Application
                  |
                  v
        SonarQube Analysis
                  |
                  v
        SonarQube Quality Gate
                  |
                  v
          5. Docker Build
                  |
                  v
        6. Docker Image Scan
                  |
                  v
        7. Push Docker Image
                  |
                  v
             Docker Hub
```

Each stage executes only when the previous required stage completes successfully.

---

## 3. Technologies and Tools Required

The following tools and software are used in this project.

| Tool | Purpose |
|---|---|
| Git | Source code version control |
| GitHub | Source code repository |
| GitHub Actions | CI/CD pipeline automation |
| Self-Hosted Runner | Executes pipeline jobs |
| Ubuntu Linux | Runner operating system |
| Java 17 | Application development and compilation |
| Apache Maven | Dependency management and build automation |
| Trivy | Filesystem and Docker image vulnerability scanning |
| Gitleaks | Secret detection in source code |
| SonarQube | Static code analysis |
| Docker | Application containerization |
| Docker Buildx | Advanced Docker image building |
| Docker Hub | Docker image registry |

### Infrastructure Requirements

**Self-hosted runner machine:**

- Ubuntu 22.04 or 24.04 LTS.
- Minimum 2 CPU cores.
- Recommended 4 GB RAM or more.
- Sufficient disk space for Maven dependencies, Docker images, and security databases.
- Internet connectivity.
- GitHub Actions runner configured and connected to the repository.

### Required Software on Runner

Install the following software on your Ubuntu machine:

**1. Update Ubuntu**

```bash
sudo apt update
sudo apt upgrade -y
```

**2. Install Git**

```bash
sudo apt install git -y
git --version
```

**3. Install Java 17**

```bash
sudo apt install openjdk-17-jdk -y
java -version
```

**4. Install Maven**

```bash
sudo apt install maven -y
mvn -version
```

**5. Install Docker**

```bash
sudo apt install docker.io -y

sudo systemctl enable docker
sudo systemctl start docker

docker --version
```

Allow the Ubuntu user to execute Docker commands:

```bash
sudo usermod -aG docker ubuntu
```

Log out and log in again for the group change to take effect.

**6. Install Trivy**

```bash
sudo apt-get update
sudo apt-get install -y wget gnupg lsb-release

sudo mkdir -p -m 755 /etc/apt/keyrings

wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
sudo gpg --dearmor --yes -o /etc/apt/keyrings/trivy.gpg

sudo chmod 644 /etc/apt/keyrings/trivy.gpg

echo "deb [signed-by=/etc/apt/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | \
sudo tee /etc/apt/sources.list.d/trivy.list

sudo apt-get update
sudo apt-get install -y trivy

trivy --version
```

**7. Install Gitleaks**

```bash
sudo apt install gitleaks -y

gitleaks version
```

Note: Trivy and Gitleaks are also installed or invoked through the GitHub Actions workflow. Their installation requirements depend on the selected runner and workflow steps.

---

## 4. External Service Configuration

Before executing the pipeline, configure the following external services.

### 4.1 GitHub Repository

1. Create a GitHub repository.
2. Push the Java application source code.
3. Create the main branch.
4. Add the workflow file.

Repository structure:

```text
bankapp/
│
├── .github/
│   └── workflows/
│       └── cicd-pipeline.yml
│
├── src/
│   ├── main/
│   └── test/
│
├── Dockerfile
├── pom.xml
├── sonar-project.properties
└── README.md
```

### 4.2 Configure GitHub Self-Hosted Runner

1. Open your GitHub repository.
2. Navigate to Settings.
3. Select Actions.
4. Select Runners.
5. Click New self-hosted runner.
6. Select Linux and x64.
7. Execute the provided installation and configuration commands on your Ubuntu machine.
8. Start the runner.

Verify the runner status:

```bash
cd ~/actions-runner

sudo ./svc.sh status
```

The runner should show as online and idle in GitHub.

### 4.3 SonarQube Configuration

1. Set up a SonarQube server.
2. Create a project for the Bank Application.
3. Generate a SonarQube authentication token.
4. Configure the project analysis settings.

Add the following GitHub repository secrets:

```text
SONAR_TOKEN
```

Add the following GitHub repository variable:

```text
SONAR_HOST_URL
```

Example:

```text
SONAR_HOST_URL = http://<sonarqube-server>:9000
```

Ensure the self-hosted runner can communicate with the SonarQube server.

### 4.4 Docker Hub Configuration

1. Create a Docker Hub account.
2. Generate a Docker Hub access token.
3. Configure the following GitHub repository variable:

```text
DOCKERHUB_USERNAME
```

4. Configure the following GitHub repository secret:

```text
DOCKERHUB_TOKEN
```

The pipeline uses these credentials to authenticate with Docker Hub and push the application image.

### GitHub Configuration Summary

| Type | Name |
|---|---|
| Secret | SONAR_TOKEN |
| Secret | DOCKERHUB_TOKEN |
| Variable | SONAR_HOST_URL |
| Variable | DOCKERHUB_USERNAME |

Never store authentication tokens or passwords directly in workflow YAML files.

---

## 5. CI/CD Pipeline Stages

### Stage 1: Compile Application

**Tool:** Maven

**Objective:** Compile the Java application and download all required dependencies.

Steps:

1. Checkout the application source code from GitHub.
2. Configure Java 17 using Temurin.
3. Configure Maven dependency caching.
4. Download Maven dependencies.
5. Compile the application.

Commands:

```bash
mvn dependency:go-offline dependency:resolve-plugins

mvn clean compile
```

Expected result:

- Source code is successfully compiled.
- Maven dependencies are downloaded.
- Compilation errors are identified early.

### Stage 2: Security Scanning

**Tools:** Trivy and Gitleaks

This stage identifies security issues before proceeding with application testing.

#### 2.1 Trivy Filesystem Scan

Objective:

Scan the application repository for:

- Vulnerable dependencies.
- Exposed secrets.
- Infrastructure and configuration misconfigurations.

Command:

```bash
trivy fs \
  --scanners vuln,secret,misconfig \
  --severity HIGH,CRITICAL \
  --format json \
  --output fs-report.json \
  .
```

The scan generates a JSON report containing identified security findings.

#### 2.2 Gitleaks Secret Detection

Objective:

Identify accidentally committed secrets such as:

- API keys.
- Passwords.
- Access tokens.
- Cloud credentials.
- Private keys.

Command:

```bash
gitleaks detect \
  --source . \
  --report-format json \
  --report-path gitleaks-report.json
```

#### 2.3 Upload Security Reports

The pipeline uploads the generated security reports as GitHub Actions artifacts.

Reports:

```text
fs-report.json
gitleaks-report.json
```

Artifact name:

```text
security-reports
```

Retention period: 7 days.

#### 2.4 Security Gate

The security gate prevents the pipeline from proceeding when the security checks fail.

Only after successful security validation does the pipeline proceed to unit testing.

### Stage 3: Unit Testing

**Tool:** Maven

Objective:

Validate application functionality by executing automated unit tests.

Command:

```bash
mvn test
```

This stage:

- Executes unit test cases.
- Validates application logic.
- Identifies test failures.
- Generates test reports.

Maven test reports are generally available under:

```text
target/surefire-reports/
```

If tests fail, the pipeline stops and subsequent stages are skipped.

### Stage 4: Application Build and SonarQube Analysis

**Tools:** Maven and SonarQube

#### 4.1 Package Application

Command:

```bash
mvn package
```

This generates the executable JAR file.

Expected output:

```text
target/bankapp.jar
```

The actual filename depends on the Maven project configuration.

#### 4.2 Upload JAR Artifact

The generated JAR is uploaded to GitHub Actions artifacts.

Artifact name:

```text
app-jar
```

This allows the Docker build job to download the application package from the previous job.

#### 4.3 SonarQube Code Analysis

Objective:

Analyze the application source code for:

- Code quality issues.
- Code smells.
- Bugs.
- Security vulnerabilities.
- Maintainability issues.
- Code coverage, when test coverage reports are configured.

The pipeline uses the official SonarQube GitHub Actions scanner.

#### 4.4 SonarQube Quality Gate

The Quality Gate validates the application against the configured SonarQube quality conditions.

If the Quality Gate fails, the pipeline stops before Docker image creation.

### Stage 5: Docker Image Build

**Tools:** Docker and Docker Buildx

Objective:

Containerize the Java application.

Steps:

1. Checkout the source code.
2. Download the previously generated JAR artifact.
3. Authenticate with Docker Hub.
4. Initialize Docker Buildx.
5. Build the Docker image locally.

Docker image:

```text
prabhakar32/bankapp:latest
```

The image is initially built locally without pushing it to Docker Hub.

Example Dockerfile:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY app/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

The Dockerfile assumes the downloaded JAR is located in the app directory.

### Stage 6: Docker Image Vulnerability Scanning

**Tool:** Trivy

Objective:

Scan the generated Docker image for operating system and application dependency vulnerabilities.

The pipeline scans for:

- HIGH vulnerabilities.
- CRITICAL vulnerabilities.
- OS package vulnerabilities.
- Java library vulnerabilities.

Configuration:

```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@v0.36.0
  with:
    image-ref: 'docker.io/prabhakar32/bankapp:latest'
    format: 'table'
    ignore-unfixed: true
    vuln-type: 'os,library'
    severity: 'CRITICAL,HIGH'
```

If the scan passes, the pipeline proceeds to the Docker image push stage.

### Stage 7: Push Docker Image to Docker Hub

**Tool:** Docker Hub

Objective:

Publish the validated Docker image to the container registry.

Command:

```bash
docker push prabhakar32/bankapp:latest
```

The image is now available in Docker Hub.

Repository:

```text
prabhakar32/bankapp
```

Image tag:

```text
latest
```

The image can subsequently be used for deployment to Kubernetes, AWS EKS, or other container platforms.

---

## 6. How to Execute the Pipeline

Follow these steps to execute the complete CI/CD pipeline.

### Step 1: Clone the GitHub Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd bankapp
```

### Step 2: Verify Project Files

Ensure the repository contains:

```text
pom.xml
Dockerfile
src/
.github/workflows/cicd-pipeline.yml
```

### Step 3: Configure GitHub Secrets and Variables

Add the SonarQube and Docker Hub credentials under:

GitHub Repository → Settings → Secrets and variables → Actions.

### Step 4: Verify Self-Hosted Runner

Navigate to:

GitHub Repository → Settings → Actions → Runners.

Confirm that the runner is online.

### Step 5: Push Changes to Main Branch

```bash
git add .

git commit -m "Add end-to-end CI/CD pipeline"

git push origin main
```

### Step 6: Monitor Pipeline Execution

Navigate to:

GitHub Repository → Actions → CICD Pipeline.

GitHub Actions automatically triggers the workflow when code is pushed to the main branch.

Monitor each stage:

1. Compile Application.
2. Security Scan.
3. Unit Testing.
4. Application Build and SonarQube Analysis.
5. Docker Image Build.
6. Docker Image Vulnerability Scan.
7. Push Docker Image.

### Step 7: Verify Docker Image

After successful pipeline execution, verify the image:

```bash
docker images
```

Verify the image in Docker Hub:

```text
https://hub.docker.com/r/prabhakar32/bankapp
```

---

## 7. Pipeline Execution Flow and Dependencies

The pipeline uses GitHub Actions job dependencies through the `needs` keyword.

| Job | Depends On | Expected Result |
|---|---|---|
| compile | None | Application compilation |
| security-check | compile | Trivy and Gitleaks scans |
| test | security-check | Unit tests pass |
| build_project_and_sonar_scan | test | JAR generation and Quality Gate |
| build_docker_image_and_push | Previous job | Docker image scan and push |

The pipeline follows a sequential execution model.

If a required stage fails, dependent jobs will not execute.

---

## 8. Security and Quality Controls

The following security and quality controls are integrated into this project.

| Control | Tool | Purpose |
|---|---|---|
| Dependency vulnerability scan | Trivy | Identify vulnerable dependencies |
| Secret detection | Gitleaks | Detect exposed credentials |
| Configuration scanning | Trivy | Identify misconfigurations |
| Unit testing | Maven | Validate application functionality |
| Static code analysis | SonarQube | Identify code quality issues |
| Quality Gate | SonarQube | Enforce quality standards |
| Container vulnerability scanning | Trivy | Identify Docker image vulnerabilities |
| Container registry authentication | Docker Hub | Secure image publishing |

### Security Best Practices

- Store credentials using GitHub Secrets.
- Avoid committing sensitive information to GitHub.
- Use vulnerability scanning before publishing container images.
- Enforce SonarQube Quality Gates.
- Keep dependencies and base images updated.
- Prefer immutable Docker image tags instead of relying exclusively on `latest`.
- Restrict access to the self-hosted runner.

---

## 9. Troubleshooting

### Issue 1: Self-Hosted Runner Offline

Check runner status:

```bash
cd ~/actions-runner

sudo ./svc.sh status
```

Restart the service if installed:

```bash
sudo ./svc.sh restart
```

### Issue 2: Maven Build Failure

Check Java and Maven versions:

```bash
java -version

mvn -version
```

Try downloading dependencies:

```bash
mvn dependency:resolve
```

### Issue 3: Trivy Scan Failure

Check Trivy installation:

```bash
trivy --version
```

Check available disk space:

```bash
df -h

df -h /tmp
```

### Issue 4: Docker Permission Denied

Execute:

```bash
sudo usermod -aG docker ubuntu
```

Log out and log back in.

Verify:

```bash
docker ps
```

### Issue 5: SonarQube Connection Failure

Verify:

- SonarQube server is running.
- SONAR_TOKEN is configured correctly.
- SONAR_HOST_URL is correct.
- The runner can reach the SonarQube server.
- The project analysis configuration is correct.

### Issue 6: Docker Hub Authentication Failure

Verify:

- DOCKERHUB_USERNAME variable.
- DOCKERHUB_TOKEN secret.
- Docker Hub access token permissions.

---

## 10. Expected Final Outcome

After successful execution:

- Application source code is compiled.
- Security scans are completed.
- Unit tests are executed successfully.
- SonarQube analysis is completed.
- Quality Gate is passed.
- Application JAR is generated and uploaded.
- Docker image is built successfully.
- Docker image vulnerability scan is passed.
- Docker image is pushed to Docker Hub.

### Final Docker Image

```text
prabhakar32/bankapp:latest
```

---

## 11. Future Enhancements

The following improvements can extend this project into a complete production-oriented DevSecOps pipeline.

1. Implement multi-branch CI/CD pipelines for main, develop, and feature branches.
2. Add automated deployment using Helm.
3. Integrate Kubernetes deployment using a local Kind cluster or AWS EKS.
4. Implement Kubernetes RBAC and Network Policies.
5. Integrate Prometheus and Grafana for monitoring.
6. Add automated rollback for failed deployments.
7. Implement image signing and verification.
8. Integrate Terraform for infrastructure provisioning.
9. Implement environment-specific deployments such as Dev, QA, and Production.
10. Add approval gates before production deployment.

---

## 12. Conclusion

This project demonstrates an end-to-end CI/CD and DevSecOps implementation using GitHub Actions and a self-hosted runner.

It integrates application compilation, security scanning, unit testing, static code analysis, quality gates, Docker image creation, container vulnerability scanning, and image publishing.

The pipeline automates important software delivery activities and introduces security and quality validation at different stages of the application lifecycle.

**Technologies:** GitHub Actions, Self-Hosted Runner, Ubuntu, Java 17, Maven, Trivy, Gitleaks, SonarQube, Docker, Docker Buildx, and Docker Hub.
