[README.md](https://github.com/user-attachments/files/37081380/README.md)
# flask-devops-pipeline
A two-tier Flask application with MySQL, containerized using Docker and automated through Jenkins CI/CD for cloud deployment.
# Two-Tier Flask Application | Docker, MySQL & Jenkins CI/CD

A hands-on DevOps learning project that packages a Python Flask web application and a MySQL database with Docker Compose, then uses a Jenkins pipeline to build and deploy the application on a Linux host such as an AWS EC2 instance.

> **Project status:** The repository includes the application, container configuration, and a Jenkins pipeline definition. A successful cloud deployment depends on completing the AWS, Docker, Jenkins, credentials, and network configuration steps below.

## Table of contents

- [Project overview](#project-overview)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Run locally with Docker Compose](#run-locally-with-docker-compose)
- [Deploy on AWS EC2](#deploy-on-aws-ec2)
- [Configure Jenkins CI/CD](#configure-jenkins-cicd)
- [Verify the deployment](#verify-the-deployment)
- [Useful commands](#useful-commands)
- [Security notes](#security-notes)
- [Learning outcomes](#learning-outcomes)
- [Acknowledgement](#acknowledgement)

## Project overview

This project demonstrates a simple two-tier application:

1. **Application tier:** A Flask web application provides the web interface and application endpoints.
2. **Database tier:** MySQL stores messages submitted through the application.

Docker packages the Flask application, while Docker Compose runs the Flask and MySQL containers on a private network. Jenkins automates the checkout, image build, and deployment steps when its pipeline is triggered.

### Main features

- Flask application connected to a MySQL database.
- Containerized application using Docker.
- Multi-container orchestration using Docker Compose.
- MySQL persistent storage using a named Docker volume.
- Application health endpoint at `/health`.
- Jenkins pipeline defined as code in `Jenkinsfile`.

## Architecture

The following diagram shows the intended flow. Jenkins and the application containers can run on the same EC2 instance in this learning setup.

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GitHub[GitHub Repository]
    GitHub -->|SCM checkout / webhook trigger| Jenkins[Jenkins on AWS EC2]
    Jenkins -->|docker build| Image[Flask Docker Image]
    Jenkins -->|docker compose up| Compose[Docker Compose]
    Compose --> Flask[Flask Application Container]
    Compose --> MySQL[MySQL Container]
    Flask -->|SQL over private Compose network| MySQL
    User[Browser] -->|HTTP :5000| Flask
```

### Infrastructure diagram

![Infrastructure diagram](diagrams/Infrastructure.png)

### CI/CD workflow diagram

![Project workflow](diagrams/project_workflow.png)

## Technology stack

| Component | Purpose |
|---|---|
| Python 3.11 | Application runtime |
| Flask | Web application framework |
| MySQL 8.4 | Relational database |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Jenkins | CI/CD automation |
| Git and GitHub | Source control |
| AWS EC2 | Example Linux deployment host |

## Repository structure

```text
.
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── .env.example
├── .gitignore
├── message.sql
├── templates/
│   └── index.html
└── diagrams/
    ├── Infrastructure.png
    ├── project_workflow.png
    └── 01.png ... 06.png
```

## Run locally with Docker Compose

### Prerequisites

Install the following on your computer:

- Git
- Docker Desktop (Windows/macOS) or Docker Engine with the Docker Compose plugin (Linux)

Check that Docker is available:

```bash
docker --version
docker compose version
```

### 1. Get the project

Clone your own repository (replace the URL with your GitHub repository URL):

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Create the environment file

Copy the example file:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**Linux/macOS**

```bash
cp .env.example .env
```

Open `.env` and replace the example values with strong passwords. Keep `.env` private; it should not be committed to Git.

### 3. Build and start the containers

```bash
docker compose up -d --build
```

### 4. Open the application

Visit:

```text
http://localhost:5000
```

Check the application health endpoint:

```text
http://localhost:5000/health
```

A healthy response should return HTTP `200` with a JSON status indicating that the database is connected.

### 5. Check container status and logs

```bash
docker compose ps
docker compose logs -f
```

Stop the containers:

```bash
docker compose down
```

To remove the database volume as well:

```bash
docker compose down -v
```

**Warning:** `docker compose down -v` deletes the persisted MySQL data for this project.

## Deploy on AWS EC2

The following is an example single-EC2 learning deployment. Instance pricing and free-tier eligibility depend on your AWS account and current AWS terms; check the AWS pricing page before launching resources.

### 1. Launch an EC2 instance

1. Open the AWS EC2 console.
2. Launch an Ubuntu Server LTS instance.
3. Choose an instance size suitable for running Jenkins, Docker, and MySQL together. A very small instance may run out of memory.
4. Create or select an SSH key pair and keep the private key secure.
5. Attach a security group with only the required inbound access.

### 2. Configure the security group

Recommended starting rules:

| Service | Port | Source |
|---|---:|---|
| SSH | 22 | Your public IP only |
| Application | 5000 | Your IP only for testing |
| Jenkins | 8080 | Your IP only, or access through a secure private route |

Do **not** expose MySQL port `3306` publicly. The Compose configuration keeps MySQL on the internal Docker network.

For a public production service, use a properly configured reverse proxy and HTTPS rather than exposing the Flask development port directly. Restrict Jenkins access; do not leave its administration interface open to the whole internet.

### 3. Connect to EC2

From a terminal on your computer:

```bash
ssh -i /path/to/your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Use the actual path to your key and the public IP shown in the EC2 console.

### 4. Install Git and Docker

On Ubuntu:

```bash
sudo apt update
sudo apt install -y git docker.io docker-compose-v2
sudo systemctl enable --now docker
```

To allow the Ubuntu user to run Docker without `sudo`:

```bash
sudo usermod -aG docker $USER
```

Sign out and reconnect for the group change to take effect. Then check:

```bash
docker --version
docker compose version
```

### 5. Get and configure the application

Clone your GitHub repository on the EC2 instance:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Create the private environment file:

```bash
cp .env.example .env
nano .env
```

Set strong, unique values for `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD`. Do not paste these passwords into GitHub, screenshots, or public logs.

Start the application:

```bash
docker compose up -d --build
docker compose ps
```

Test it from a browser using `http://YOUR_EC2_PUBLIC_IP:5000` only if your security group permits your IP on port `5000`.

## Configure Jenkins CI/CD

The repository contains a `Jenkinsfile` with these stages:

1. **Checkout:** Jenkins checks out the repository configured in the Pipeline job.
2. **Build Docker image:** Jenkins builds the Flask image.
3. **Deploy with Docker Compose:** Jenkins starts or updates the Compose services.
4. **Check deployment:** Jenkins displays the Compose service status.

### 1. Install Java and Jenkins

On an Ubuntu EC2 host, install a Java version supported by the Jenkins release you choose. Follow the current official Jenkins installation instructions for Ubuntu rather than relying on an old repository-key command.

Official guide: https://www.jenkins.io/doc/book/installing/linux/

After installation, enable and start Jenkins:

```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

The initial setup password is available at:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open the Jenkins dashboard at:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

Only do this from an IP allowed by your security group. Complete the unlock process, install the suggested plugins, and create an administrator account.

### 2. Provide Docker access to Jenkins

The Jenkins agent that runs this pipeline must have Docker Engine and the Docker Compose plugin installed and must be allowed to access the Docker daemon.

On a single EC2 host where the Jenkins service runs locally, one possible setup is:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Granting access to the Docker socket is highly privileged. Only do this on a host you control and understand; a user with Docker access can effectively gain root-level control of the host.

### 3. Provide database configuration securely

The Compose file requires `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD`.

The Jenkins pipeline currently runs `docker compose` directly. Before running it, make sure those variables are securely available to the Jenkins build environment, or that a protected `.env` file is present in the deployment directory where Compose is executed. Do not commit a real `.env` file.

For a more robust deployment, configure Jenkins Credentials and update the pipeline to inject secrets at runtime. The exact credential binding depends on how Jenkins is configured and where the deployment runs.

### 4. Create a Pipeline job

1. From the Jenkins dashboard, choose **New Item**.
2. Enter a job name, select **Pipeline**, and choose **OK**.
3. In the job configuration, find the **Pipeline** section.
4. Set **Definition** to **Pipeline script from SCM**.
5. Select **Git** as the SCM.
6. Enter your own GitHub repository URL.
7. Set the branch specifier to `*/main` (or the branch you actually use).
8. Set **Script Path** to `Jenkinsfile`.
9. Save the job.

### 5. Run the pipeline

Choose **Build Now**, then open the build and inspect **Console Output** or **Stage View**.

To trigger builds automatically after pushes, configure a GitHub webhook and the matching Jenkins GitHub integration. A webhook is not configured automatically by this repository.

## Verify the deployment

On the Docker host, run:

```bash
docker compose ps
docker compose logs --tail=100
```

Check the health endpoint:

```bash
curl -i http://localhost:5000/health
```

From your browser, visit:

```text
http://YOUR_EC2_PUBLIC_IP:5000
```

The deployment should only be described as successful after the containers are running and the application and database health check have been verified.

## Useful commands

| Task | Command |
|---|---|
| Build and start | `docker compose up -d --build` |
| List services | `docker compose ps` |
| Follow logs | `docker compose logs -f` |
| Stop services | `docker compose down` |
| Rebuild Flask image | `docker compose build flask` |
| Restart services | `docker compose restart` |
| Remove containers and network | `docker compose down` |
| Remove containers and database data | `docker compose down -v` |

## Security notes

- Never commit `.env`, private keys, access tokens, or real passwords.
- Use strong, different database application and root passwords.
- Keep MySQL private to the Docker network; do not publish port `3306` to the internet.
- Restrict SSH and Jenkins access to trusted IPs or a private network.
- Docker group membership is highly privileged.
- The included single-host deployment is for learning and demonstration. It is not a hardened production architecture.
- Review AWS costs and remove resources you no longer need.

## Learning outcomes

Working through this project provides practical experience with:

- Building a Flask application that uses MySQL.
- Creating a Docker image with a Dockerfile.
- Connecting services through Docker Compose.
- Managing application configuration with environment variables.
- Using GitHub for source control.
- Creating a Jenkins pipeline using a `Jenkinsfile`.
- Deploying and checking containers on a Linux cloud virtual machine.



The original repository was used as a reference and starting point. This version includes modifications to the application configuration, homepage, dependency file naming, Docker Compose setup, health endpoint, and Jenkins pipeline documentation.

The source archive provided for this work did not contain a license file. This acknowledgement does not grant redistribution rights or replace permission from the original author. Confirm the applicable license or obtain permission before publishing substantial portions of the original work publicly.
