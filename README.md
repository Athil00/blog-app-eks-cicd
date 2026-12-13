# BlogReact Application Deployment on Amazon EKS Using Jenkins CI/CD

## 1. Project Overview

This project demonstrates the deployment and automation of a three-tier BlogReact application on Amazon Elastic Kubernetes Service (Amazon EKS) using Jenkins CI/CD.

The application consists of a React frontend, Node.js backend, and MySQL database. Docker was used to containerize the frontend and backend applications, while Nexus Repository Manager was configured to store and distribute Docker images.

Jenkins automates the application build, code quality analysis, vulnerability scanning, Docker image publishing, and Kubernetes deployment process.

Prometheus and Grafana were deployed to monitor Kubernetes workloads and EKS worker node resources.

The project also focuses on secure container configurations, Kubernetes access control, persistent database storage, and application availability during deployment.

## 2. Project Objectives

- Deploy a three-tier React, Node.js, and MySQL application on Amazon EKS.
- Automate application build and deployment using Jenkins CI/CD.
- Perform source code quality analysis using SonarQube.
- Scan Docker images for vulnerabilities using Trivy.
- Store and retrieve application Docker images using Nexus Repository Manager.
- Deploy frontend and backend applications with multiple Kubernetes replicas.
- Configure persistent storage for MySQL using AWS EBS.
- Implement Kubernetes health checks, resource limits, and non-root container execution.
- Monitor application workloads and worker nodes using Prometheus and Grafana.
- Maintain application, Docker, Jenkins, Kubernetes, and monitoring configurations in GitHub.

## 3. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, Nginx |
| Backend | Node.js, Express |
| Database | MySQL 8.4 |
| Cloud Platform | AWS |
| Containerization | Docker |
| Container Orchestration | Amazon EKS, Kubernetes |
| CI/CD | Jenkins |
| Container Registry | Nexus Repository Manager |
| Code Quality | SonarQube |
| Security Scanning | Trivy |
| Kubernetes Package Management | Helm |
| Monitoring | Prometheus, Grafana |
| Infrastructure Storage | AWS EBS gp3 |
| Version Control | Git, GitHub |
| Operating System | Ubuntu 24.04, Amazon Linux 2023 |

## 4. Application Architecture

The project uses a three-tier architecture:

**Frontend Layer**
- React application built using Vite.
- Nginx used to serve the production frontend.
- Three frontend replicas deployed in Amazon EKS.
- Frontend exposed through a Kubernetes NodePort Service on port `30080`.

**Backend Layer**
- Node.js backend application.
- Three backend replicas deployed in Amazon EKS.
- Backend exposed internally through a Kubernetes ClusterIP Service on port `5000`.
- Backend communicates with MySQL using Kubernetes Service discovery.
- Environment configuration and sensitive credentials are managed using ConfigMaps and Secrets.

**Database Layer**
- MySQL 8.4 deployed using a Kubernetes StatefulSet.
- One MySQL replica configured for the application database.
- Persistent storage provisioned using a 5 GiB AWS EBS gp3 volume.
- Database credentials managed through Kubernetes Secrets.
- Database initialization handled through a Kubernetes ConfigMap.

## 5. AWS Infrastructure Setup

Created and configured the required AWS infrastructure in the Mumbai region (`ap-south-1`).

The infrastructure included:

- Jenkins EC2 instance for CI/CD automation.
- Dedicated EC2 instance for Nexus Repository and SonarQube.
- Amazon EKS cluster named `blogapp-eks-cluster`.
- Managed node group with two `m7i-flex.large` worker nodes.
- IAM roles and permissions for Jenkins, EKS, and worker nodes.
- Security group rules for communication between the Jenkins server, tools server, and EKS cluster.

Configured Jenkins IAM access to Amazon EKS and verified Kubernetes connectivity using `kubectl`.

## 6. Jenkins CI/CD Pipeline

Created a Jenkins Pipeline job named `blog-app-eks-cicd` to automate the application delivery process.

The pipeline configuration was maintained in the project's GitHub repository using a `Jenkinsfile`.

The pipeline included the following activities:

1. Retrieve application source code from GitHub.
2. Validate frontend and backend application configurations.
3. Build frontend and backend Docker images.
4. Perform SonarQube code quality analysis.
5. Evaluate the SonarQube Quality Gate.
6. Scan Docker images using Trivy.
7. Stop the pipeline if HIGH or CRITICAL vulnerabilities are detected.
8. Publish security-verified Docker images to Nexus.
9. Deploy updated frontend and backend images to Amazon EKS.
10. Verify the Kubernetes deployment and application availability.

Successfully executed Jenkins Build #2 and Build #6 during project verification.

SonarQube analysis returned an `OK` Quality Gate result. Webhook communication between SonarQube and Jenkins was also verified, allowing the pipeline to continue after successful quality evaluation.

## 7. Docker Image Management Using Nexus

Configured Nexus Repository Manager on a dedicated EC2 instance.

Created a private Docker Hosted repository named `blogapp-docker-hosted` with an HTTP connector on port `8082`.

Configured separate Dockerfiles and `.dockerignore` files for the frontend and backend applications.

Implemented multi-stage Docker builds to prepare production images.

Created dedicated Nexus accounts for:
- Jenkins Docker image publishing.
- Kubernetes image pulling.

Configured Kubernetes registry authentication using the `nexus-registry-secret`.

Successfully published backend and frontend Docker images to Nexus and verified image retrieval from Amazon EKS.

## 8. SonarQube Code Quality Analysis

Deployed SonarQube Community Build with PostgreSQL using Docker Compose.

Integrated SonarQube with Jenkins using the SonarQube Scanner plugin, configured server authentication, and installed SonarScanner CLI.

Configured the SonarQube webhook to communicate Quality Gate results to Jenkins.

Successfully verified:
- Source code analysis.
- SonarQube dashboard results.
- Quality Gate status `OK`.
- Webhook communication with Jenkins.
- Successful continuation of the CI/CD pipeline after Quality Gate evaluation.

## 9. Container Security Using Trivy

Integrated Trivy vulnerability scanning into the Jenkins CI/CD workflow.

Scanned frontend and backend production Docker images to identify security vulnerabilities.

The initial backend production image scan identified HIGH and CRITICAL findings in bundled npm dependencies. These were addressed by updating the relevant dependency components and rebuilding the production image.

The frontend image was also rebuilt using an updated Nginx unprivileged Alpine `3.24` base image and upgraded BusyBox security packages.

Verified that the remediated frontend and backend production images contained zero HIGH and zero CRITICAL vulnerabilities.

Updated the Jenkins pipeline with a security gate that prevents vulnerable images from being published or deployed when HIGH or CRITICAL findings are detected.

During testing, the security gate successfully stopped a pipeline after detecting frontend vulnerabilities. Following remediation, the security scan passed and the updated images were deployed successfully.

## 10. Kubernetes Application Deployment

Created Kubernetes manifests for the application components and maintained them in GitHub.

Deployed the following resources in the `blog-app` namespace:

- Frontend Deployment with three replicas.
- Backend Deployment with three replicas.
- MySQL StatefulSet with one replica.
- Frontend NodePort Service.
- Backend ClusterIP Service.
- MySQL headless Services.
- ConfigMaps and Secrets.
- PersistentVolumeClaim and persistent storage configuration.
- Kubernetes image pull authentication Secret.

Configured container resource requests and limits, readiness and liveness probes, and non-root execution.

Verified successful frontend and backend rollouts and confirmed that all seven application pods were running across the two EKS worker nodes.

## 11. Database Persistence and Recovery Testing

Configured MySQL StatefulSet with a 5 GiB AWS EBS gp3 persistent volume.

Verified that the PersistentVolumeClaim and PersistentVolume reached `Bound` status.

Created and initialized the `blogdb` database and verified its application tables and sample records.

Published new blog posts through the application and confirmed that the records were stored in the MySQL database.

Performed a database pod recovery test by deleting and recreating the MySQL pod through the StatefulSet.

After recreation, verified that:
- The MySQL pod returned to `Ready` status.
- The existing persistent volume was reused.
- Database tables and records remained intact.
- The previously published blog post retained the same ID and timestamp.
- The frontend and backend continued functioning successfully.

This confirmed that MySQL data persisted across pod recreation.

## 12. Application Testing and Verification

Accessed the deployed React application through the public IP addresses of the EKS worker nodes using NodePort `30080`.

Performed the following application tests:

- Verified homepage loading and blog post display.
- Opened individual blog posts and checked their details.
- Tested the notes functionality.
- Registered a new test user.
- Verified user login and authentication.
- Created and published new blog posts.
- Confirmed newly published posts appeared on the homepage.
- Verified that published records were stored in MySQL.
- Tested frontend-to-backend API communication.
- Verified backend health and readiness endpoints returned HTTP `200`.
- Confirmed successful application access after Jenkins deployments and MySQL pod recreation.

## 13. Kubernetes Monitoring Using Prometheus and Grafana

Installed Helm version `v3.22.2` on the Jenkins EC2 instance to manage Kubernetes monitoring components.

Validated the custom monitoring Helm configuration and completed chart linting with zero failures.

Deployed the following monitoring components in the EKS monitoring namespace:

- Prometheus.
- Grafana.
- Prometheus Operator.
- Kube State Metrics.
- Node Exporter.

Configured persistent storage for Prometheus using a 5 GiB AWS EBS gp3 volume.

Verified that Prometheus monitored 19 targets with zero failed targets.

Accessed Grafana dashboards to monitor:

- Kubernetes namespace and workload metrics.
- CPU utilization.
- Memory utilization.
- CPU and memory requests and limits.
- EKS worker node CPU usage.
- Worker node memory usage.
- Disk and network metrics.

Successfully committed and pushed the Prometheus and Grafana Helm configuration files to GitHub.

## 14. Kubernetes and Container Security Verification

Performed additional security and configuration checks during project validation.

- Verified that frontend and backend containers execute as non-root users.
- Confirmed that the frontend Nginx container runs with UID `101`.
- Verified frontend container health and HTTP `200` response.
- Checked Kubernetes default ServiceAccount permissions.
- Confirmed that the default ServiceAccount could not access Secrets, create pods, delete Deployments, or read cluster nodes.
- Verified that sensitive application credentials were configured through Kubernetes Secrets.
- Reviewed staged project files using a security-pattern scan before committing them to Git.

## 15. GitHub Version Control

Maintained the project source code and deployment configurations in the GitHub repository:

**Repository:** https://github.com/Athil00/blog-app-eks-cicd

The repository includes:

- `frontend/` – React application and frontend Docker configuration.
- `backend/` – Node.js application and backend Docker configuration.
- `database/` – Database initialization files.
- `kubernetes/` – Kubernetes application deployment manifests.
- `monitoring/` – Prometheus and Grafana Helm configuration.
- `Jenkinsfile` – Jenkins CI/CD pipeline.
- `sonar-project.properties` – SonarQube project configuration.
- `.gitignore` and `.gitattributes` – Git repository configuration.

Committed and pushed application source code, Docker configurations, Jenkins pipeline, SonarQube settings, Kubernetes manifests, and monitoring configurations to the GitHub `main` branch.

## 16. Final Project Outcome

Successfully implemented and verified an automated CI/CD workflow for deploying the BlogReact three-tier application on Amazon EKS.

The project demonstrated:

- Automated application builds using Jenkins.
- Code quality analysis and Quality Gate integration using SonarQube.
- Docker image vulnerability scanning using Trivy.
- Secure Docker image publishing and retrieval through Nexus.
- Automated frontend and backend deployment to Amazon EKS.
- Multi-replica application deployment.
- Persistent MySQL database storage and recovery.
- Kubernetes health checks and non-root container execution.
- Monitoring of Kubernetes workloads and worker nodes using Prometheus and Grafana.
- Git-based version control for application and infrastructure configurations.

All major deployment, application, security, database persistence, and monitoring checks were successfully verified during the project.

**Note:** AWS resources created specifically for this project were removed after project completion to avoid ongoing infrastructure charges. The GitHub repository and project documentation were retained.

## 17. Repository

GitHub: https://github.com/Athil00/blog-app-eks-cicd
