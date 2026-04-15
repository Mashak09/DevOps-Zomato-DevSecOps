# 🍕 Zomato Clone — Full DevSecOps Deployment

A complete **DevSecOps pipeline** for deploying a Zomato clone application using industry-standard tools. The project covers CI/CD, security scanning, containerisation, Kubernetes orchestration, GitOps, and monitoring.

---

## 🏗️ Architecture
GitHub Repository
↓
Jenkins CI/CD Pipeline (11 stages)
↓
4-Layer Security Scanning
SonarQube → OWASP → Trivy → Docker Scout
↓
Docker Image → Docker Hub (mashak09/zomato)
↓
Docker Container (port 3000) + Kubernetes EKS (port 30001)
↓
Monitoring — Prometheus + Grafana

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| **CI/CD** | Jenkins |
| **Code Quality** | SonarQube |
| **Security Scanning** | OWASP Dependency Check, Trivy, Docker Scout |
| **Containerisation** | Docker, Docker Hub |
| **Orchestration** | Kubernetes (AWS EKS) |
| **GitOps** | ArgoCD |
| **Monitoring** | Prometheus, Grafana, Node Exporter |
| **Cloud** | AWS EC2, AWS EKS |

---

## 📋 Pipeline Stages

| Stage | Tool | Purpose |
|---|---|---|
| Clean Workspace | Jenkins | Fresh build environment |
| Git Checkout | Git | Pull latest source code |
| SonarQube Analysis | SonarQube | Source code quality and security |
| Code Quality Gate | SonarQube | Pass/fail threshold check |
| Install NPM Dependencies | Node.js | Install packages |
| OWASP FS Scan | OWASP | Scan dependencies against CVE database |
| Trivy File Scan | Trivy | Filesystem vulnerability scan |
| Build Docker Image | Docker | Package app into container image |
| Tag and Push to DockerHub | Docker Hub | Store image in registry |
| Docker Scout Analysis | Docker Scout | Image CVE analysis |
| Deploy to Container | Docker | Run app on port 3000 |
| Email Notification | Gmail | Build result + trivy report |

---

## 🔒 DevSecOps Security Layers

| Layer | Tool | What it scans |
|---|---|---|
| 1 | **SonarQube** | Source code bugs and security hotspots |
| 2 | **OWASP** | npm packages against CVE database |
| 3 | **Trivy** | Filesystem files configs and dependencies |
| 4 | **Docker Scout** | Docker image layers and container vulnerabilities |

---

## 🏛️ Infrastructure

| Server | Purpose | Instance Type |
|---|---|---|
| Zomato Server | Jenkins + Docker + SonarQube | t2.large |
| Monitoring Server | Prometheus + Grafana | t2.large |
| EKS Node 1 | Kubernetes worker | t3.medium |
| EKS Node 2 | Kubernetes worker | t3.medium |

---

## 📊 Monitoring Setup

Prometheus scrapes metrics from 4 targets:

| Target | What it monitors |
|---|---|
| prometheus | Prometheus itself |
| node_exporter | Monitoring server system metrics |
| jenkins | CI/CD pipeline metrics |
| k8s | Kubernetes node metrics |

---

## 🚀 Deployment

### Stage 1 — Docker Container
App deployed via Jenkins pipeline to Docker container running on port 3000.

### Stage 2 — Kubernetes EKS
Same app deployed via ArgoCD GitOps to AWS EKS cluster running on port 30001.

---

## 📸 Screenshots

### Jenkins Pipeline — All Stages Green
![Jenkins Pipeline](screenshots/jenkins.png)

### Zomato App on Docker Container
![App on Docker](screenshots/zomatdkrimg.png)

### Zomato App on Kubernetes EKS
![App on Kubernetes](screenshots/zomatoonk8s.png)

### Prometheus — All 4 Targets Green
![Prometheus](screenshots/prometheus.png)

### SonarQube — Quality Gate Passed
![SonarQube](screenshots/sonarqube.png)

### Docker Hub — Image Published
![Docker Hub](screenshots/docker img.png)

### AWS EKS Cluster Active
![EKS](screenshots/eks.png)

### AWS EC2 Instances Running
![EC2](screenshots/ec2instances.png)

---

## ⚠️ Issues Encountered and Fixed

| Issue | Cause | Fix |
|---|---|---|
| Jenkins GPG key error | Outdated jenkins.io-2023.key | Use jenkins.io-2026.key |
| Jenkins requires Java 21 | Old tutorial used Java 17 | Install openjdk-21-jre |
| Docker login rejected | Docker Hub deprecated password auth | Use Personal Access Token PAT |
| OWASP NVD parse error | CVSS v4 format incompatibility | Use --noupdate flag |
| Docker Scout client too old | Jenkins tool downloads old Docker | Remove toolName docker |
| Prometheus 217/USER error | Wrong file ownership | chown -R prometheus:prometheus |
| ArgoCD path error | Wrong case kubernetes vs Kubernetes | Use exact folder name Kubernetes |

---

## 🔗 Related Links

- [Application Source Code](https://github.com/Mashak09/DevOps-Project-Zomato-Kastro)
- [Docker Hub Image](https://hub.docker.com/r/mashak09/zomato)

---

## 👤 Author

**Mashak Ibrahim**
- GitHub: [@Mashak09](https://github.com/Mashak09)
- Location: Weimar, Germany
