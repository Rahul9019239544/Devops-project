# College Dashboard – End-to-End DevOps CI/CD Project

An end-to-end DevOps implementation of a College Dashboard application using Docker, Jenkins, Kubernetes (K3s), and AWS EC2.

The project demonstrates automated application building, containerization, image management, Kubernetes deployment, and application health verification through a Jenkins CI/CD pipeline.

## Project Overview

The College Dashboard is a web application with a frontend, backend API, and MySQL database.

The application is deployed using Docker Compose and Kubernetes. Jenkins automates the Kubernetes deployment whenever new code is pushed to the GitHub repository.

### Key Objectives

- Containerize frontend and backend applications using Docker.
- Deploy a multi-tier application on AWS EC2.
- Automate builds and deployments using Jenkins.
- Orchestrate application containers using Kubernetes.
- Implement GitHub webhook-based CI/CD automation.
- Verify application availability using health checks.

## Architecture

```text
                 Developer
                     |
                     v
               GitHub Repository
                     |
               Push Webhook
                     |
                     v
                  Jenkins
                     |
             Checkout Source Code
                     |
                     v
             Build Docker Images
              /              \
             v                v
       Backend Image     Frontend Image
              \              /
               v            v
                Export Images
                     |
                     v
                Import into K3s
                     |
                     v
              Kubernetes Deploy
                /          \
               v            v
          Frontend        Backend
          Service         Service
               \            /
                v          v
                  MySQL DB
                     |
                     v
             Health Check Verification
```

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud hosting |
| Linux / Amazon Linux 2023 | Server operating system |
| Git | Version control |
| GitHub | Source code management |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Docker Compose | Multi-container application |
| Kubernetes (K3s) | Container orchestration |
| Python / FastAPI | Backend API |
| React / Vite | Frontend |
| Nginx | Frontend web server and reverse proxy |
| MySQL 8.0 | Database |

## Application Architecture

The application consists of three main components.

### 1. Frontend

- React application built using Vite.
- Nginx serves the production frontend.
- Nginx forwards API requests to the backend Kubernetes Service.

### 2. Backend

- Python application using FastAPI.
- Runs using Uvicorn.
- Exposes the application API on port 8000.
- Connects to the MySQL database.

### 3. Database

- MySQL 8.0.
- Stores application data.
- Database credentials are configured outside the source code.

## Project Directory Structure

```text
Devops-project/
│
├── college-dashboard-docker/
│   ├── backend/
│   │   └── Dockerfile
│   │
│   ├── frontend/
│   │   ├── Dockerfile
│   │   ├── Dockerfile.k8s
│   │   ├── nginx.conf
│   │   └── nginx-k8s.conf
│   │
│   └── docker-compose.yml
│
├── kubernetes/
│   ├── backend-deployment.yml
│   ├── backend-service.yml
│   ├── frontend-deployment.yml
│   └── frontend-service.yml
│
├── Jenkinsfile
├── .gitignore
└── README.md
```

## CI/CD Pipeline

The Jenkins pipeline is defined in the `Jenkinsfile`.

### Pipeline Stages

**1. Checkout**

Jenkins retrieves the latest source code from GitHub.

**2. Build Backend Image**

Builds the backend Docker image.

**3. Build Frontend Image**

Builds the Kubernetes-specific frontend image using `Dockerfile.k8s`.

**4. Export Images**

Exports Docker images as TAR archives using `docker save`.

**5. Import Images into K3s**

Imports the exported images into the K3s container runtime.

**6. Deploy to Kubernetes**

Applies Kubernetes manifests and restarts the frontend and backend Deployments.

**7. Verify Deployment**

Checks Kubernetes rollout status and tests the application health endpoint.

The pipeline also removes temporary image archives after a successful deployment.

## Kubernetes Configuration

The application uses the following Kubernetes resources:

| Resource | Type | Purpose |
|---|---|---|
| college-backend | Deployment | Runs backend Pods |
| college-frontend | Deployment | Runs frontend Pods |
| college-backend-service | ClusterIP | Internal backend communication |
| college-frontend-service | NodePort | Frontend access |

### Application Ports

| Component | Port |
|---|---:|
| Frontend container | 80 |
| Frontend NodePort | 30080 |
| Backend API | 8000 |
| MySQL | 3306 |

The frontend communicates with the backend using the internal Kubernetes Service:

```text
college-backend-service:8000
```

## Deployment Workflow

The automated workflow is:

1. Developer pushes changes to GitHub.
2. GitHub sends a webhook notification to Jenkins.
3. Jenkins checks out the latest code.
4. Jenkins builds backend and frontend Docker images.
5. Jenkins exports and imports images into K3s.
6. Kubernetes manifests are applied.
7. Deployments are restarted.
8. Jenkins waits for successful rollouts.
9. Jenkins checks the application health endpoint.

## Useful Commands

### Docker

```bash
docker ps
docker images
docker compose ps
docker compose logs
```

### Kubernetes

```bash
k3s kubectl get pods
k3s kubectl get deployments
k3s kubectl get services
k3s kubectl get nodes
```

Check backend logs:

```bash
k3s kubectl logs deployment/college-backend
```

Check frontend logs:

```bash
k3s kubectl logs deployment/college-frontend
```

Check deployment rollout:

```bash
k3s kubectl rollout status deployment/college-backend
k3s kubectl rollout status deployment/college-frontend
```

### Jenkins

```bash
sudo systemctl status jenkins
sudo systemctl restart jenkins
```

## Health Check

The application health endpoint is:

```text
http://<EC2-PRIVATE-IP>:30080/api/health
```

Expected response:

```json
{
  "status": "ok",
  "timestamp": "application timestamp"
}
```

Jenkins uses this endpoint to verify application availability after deployment.

## Security Considerations

- Database credentials are stored outside the Git repository.
- Kubernetes database credentials are managed through Kubernetes Secrets.
- Jenkins uses a dedicated Kubernetes ServiceAccount with restricted RBAC permissions.
- Jenkins Kubernetes access is configured using a dedicated kubeconfig.
- A restricted sudo wrapper is used for importing images into K3s.
- MySQL is not exposed publicly through the EC2 Security Group.
- Sensitive files, credentials, and database backups should not be committed to GitHub.

## Current Project Status

The following components have been implemented and tested:

- [x] AWS EC2 environment
- [x] Docker application containerization
- [x] Docker Compose deployment
- [x] Kubernetes K3s installation
- [x] Kubernetes frontend and backend Deployments
- [x] Kubernetes Services
- [x] Jenkins installation and configuration
- [x] GitHub webhook integration
- [x] Automated Docker image builds
- [x] Automated K3s image imports
- [x] Automated Kubernetes deployment
- [x] Kubernetes rollout verification
- [x] Application health check
- [x] Successful end-to-end CI/CD pipeline

## Future Improvements

- Implement Terraform-based infrastructure provisioning.
- Add automated unit and integration testing.
- Integrate SonarQube for code quality analysis.
- Add Trivy container image vulnerability scanning.
- Implement Prometheus and Grafana monitoring.
- Improve deployment rollback and recovery.
- Introduce a managed Kubernetes platform when required.

## Learning Outcomes

Through this project, I gained practical experience in:

- Linux server administration.
- AWS EC2 deployment.
- Git and GitHub version control.
- Docker image creation and container management.
- Jenkins CI/CD pipeline development.
- GitHub webhook integration.
- Kubernetes Deployments, Services, and Pods.
- Container image management in K3s.
- Troubleshooting application and deployment failures.
- Automated application health verification.

## Author

**Rahul Chyate**

BCA Graduate | Aspiring AWS Cloud / DevOps Engineer


