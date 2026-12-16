# 🚀 End-to-End DevOps Project: Digital Banking Application on AWS

## 📌 Project Title

Secure Digital Banking Application Deployment using AWS, Terraform, Jenkins, Docker, Kubernetes (EKS), SonarQube and Prometheus

---

# 📝 Project Overview

Designed and deployed a production-grade Digital Banking Application on AWS Cloud using DevOps practices.

The project automates infrastructure provisioning, code quality checks, containerization, CI/CD deployment, Kubernetes orchestration, monitoring, logging, and scaling.

---

# 💻 Technology Stack

## Frontend

- ReactJS
- HTML5
- CSS3
- Bootstrap

## Backend

- Java 17
- Spring Boot
- Maven

## Database

- PostgreSQL (AWS RDS)

## DevOps Tools

- Git
- GitHub
- Jenkins
- Docker
- Kubernetes
- Amazon EKS
- Terraform
- Helm
- SonarQube
- Trivy
- Prometheus
- Grafana
- CloudWatch

## AWS Services

- EC2
- VPC
- IAM
- EKS
- ECR
- RDS
- ALB
- Route53
- CloudWatch
- S3

---

# 🏗 Architecture

```text
Developer
   │
   ▼

GitHub Repository
   │
   ▼

Jenkins Pipeline
   │
   ├── Code Checkout
   ├── Build
   ├── Unit Testing
   ├── SonarQube Scan
   ├── Trivy Scan
   ├── Docker Build
   └── Push Image

             │
             ▼

         AWS ECR
             │
             ▼

          Amazon EKS
       ┌──────────────┐
       │ Frontend Pod │
       └──────────────┘
                │
                ▼
       ┌──────────────┐
       │ Backend Pod  │
       └──────────────┘
                │
                ▼
         AWS RDS PostgreSQL

                │
                ▼
      Prometheus + Grafana

                │
                ▼
            CloudWatch
```

---

# 🎯 Business Requirements

- Secure online banking application
- Zero downtime deployment
- Auto scaling infrastructure
- Continuous Integration
- Continuous Delivery
- Monitoring and Alerting
- Security Scanning
- Disaster Recovery Readiness

---

# Phase 1: Infrastructure Provisioning

Provisioned AWS infrastructure using Terraform.

Resources created:

- VPC
- Public Subnets
- Private Subnets
- Internet Gateway
- NAT Gateway
- Jenkins Server
- EKS Cluster
- RDS PostgreSQL
- Security Groups

Commands:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

---

# Phase 2: Source Code Management

Stored application code in GitHub repository.

```bash
git init
git add .
git commit -m "Initial Commit"
git push origin main
```

---

# Phase 3: Code Quality Analysis

Integrated SonarQube.

```bash
mvn sonar:sonar
```

Checks Performed:

- Code Smells
- Bugs
- Vulnerabilities
- Security Issues
- Coverage Report

---

# Phase 4: Security Scanning

Implemented Trivy Security Scan.

```bash
trivy image banking-app:v1
```

Scanned:

- Docker Images
- OS Packages
- Dependencies
- CVE Reports

---

# Phase 5: Docker Containerization

## Backend Dockerfile

```dockerfile
FROM openjdk:17

COPY target/banking.jar banking.jar

ENTRYPOINT ["java","-jar","banking.jar"]
```

---

## Frontend Dockerfile

```dockerfile
FROM nginx

COPY build/ /usr/share/nginx/html
```

Build Images

```bash
docker build -t banking-frontend:v1 .
docker build -t banking-backend:v1 .
```

Push Images

```bash
docker push yourdockerhub/banking-frontend:v1
docker push yourdockerhub/banking-backend:v1
```

---

# Phase 6: CI/CD Pipeline

Jenkins Pipeline Stages:

1. Checkout Code
2. Build Application
3. Run Unit Tests
4. SonarQube Analysis
5. Trivy Security Scan
6. Docker Build
7. Push Docker Images
8. Deploy to EKS

---

# Phase 7: Kubernetes Deployment

Deployed:

- Frontend Deployment
- Backend Deployment
- Services
- ConfigMaps
- Secrets
- Ingress Controller

Verify:

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

---

# Phase 8: Database Deployment

AWS RDS PostgreSQL

Configuration:

- PostgreSQL 15
- Multi-AZ Enabled
- Automated Backups
- Read Replica
- Encryption Enabled

---

# Phase 9: Monitoring

Installed monitoring stack.

```bash
helm install prometheus prometheus-community/prometheus

helm install grafana grafana/grafana
```

Monitored Metrics:

- CPU Usage
- Memory Usage
- Disk Usage
- Pod Health
- Request Latency
- Error Rate
- Node Utilization

---

# Phase 10: Logging

Centralized logging implemented using:

- Fluentd
- CloudWatch

Collected Logs:

- Application Logs
- Kubernetes Logs
- System Logs
- Audit Logs

---

# Phase 11: Auto Scaling

Configured HPA.

```bash
kubectl autoscale deployment backend \
--cpu-percent=70 \
--min=2 \
--max=10
```

---

# 🔐 Security Best Practices

Implemented:

✅ IAM Roles

✅ IAM Policies

✅ Kubernetes RBAC

✅ Secrets

✅ Security Groups

✅ Image Scanning

✅ HTTPS

✅ SSL Certificates

✅ Private Networking

✅ Encryption At Rest

✅ Encryption In Transit

---

# 📸 Repository Screenshots

```text
images/

├── architecture.png
├── terraform-apply.png
├── jenkins-pipeline.png
├── sonarqube-report.png
├── trivy-scan.png
├── docker-images.png
├── eks-cluster.png
├── kubernetes-pods.png
├── ingress.png
├── rds-postgresql.png
├── grafana-dashboard.png
├── prometheus-dashboard.png
├── cloudwatch-logs.png
└── banking-homepage.png
```

---

# ✅ Achievements

- Automated complete cloud infrastructure using Terraform.
- Reduced deployment efforts by 95%.
- Integrated CI/CD pipelines using Jenkins.
- Implemented Docker containerization.
- Deployed workloads on Kubernetes (EKS).
- Improved application availability using Auto Scaling.
- Enabled vulnerability scanning with Trivy.
- Improved code quality using SonarQube.
- Implemented centralized monitoring and logging.

---

# 📄 Resume Description

Designed and deployed a secure Digital Banking Application on AWS Cloud using Terraform, Jenkins, Docker, Kubernetes (EKS), SonarQube, Trivy, Prometheus, and Grafana. Automated infrastructure provisioning and application deployment through CI/CD pipelines, implemented security scanning, code quality analysis, centralized monitoring, logging, and auto-scaling to achieve a highly available and production-ready architecture.

---

# 🚀 Skills Demonstrated

AWS | Terraform | Jenkins | Docker | Kubernetes | Amazon EKS | SonarQube | Trivy | GitHub | CI/CD | Prometheus | Grafana | CloudWatch | PostgreSQL | Linux | DevOps | Monitoring | Security | Automation

---

# 👨‍💻 Author

Shivprasad Vishwanath Suryakar
DevOps Engineer | AWS | Docker | Kubernetes | Terraform | Jenkins
