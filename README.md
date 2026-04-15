# Zomato Clone — DevSecOps Project

I built this project to get hands-on experience with a real-world DevOps workflow. The idea was simple — take a Zomato clone application and deploy it properly, from end to end: automated pipelines, security scanning at every stage, containerisation, Kubernetes deployment, and monitoring. By the end I had the app running in two ways — inside a Docker container and inside a Kubernetes cluster on AWS — with Prometheus and Grafana watching everything.

---

## What I used

**CI/CD:** Jenkins — **Code Quality:** SonarQube — **Security:** OWASP, Trivy, Docker Scout

**Containers:** Docker, Docker Hub — **Kubernetes:** AWS EKS — **GitOps:** ArgoCD

**Monitoring:** Prometheus, Grafana, Node Exporter — **Cloud:** AWS EC2, AWS EKS

---

## How the pipeline works

Every time I trigger a build, Jenkins runs through 11 stages automatically:

1. **Clean workspace** — wipe everything from the last build so nothing carries over
2. **Git checkout** — pull the latest code from GitHub
3. **SonarQube analysis** — scan the actual source code for bugs and security issues
4. **Quality gate** — Jenkins waits here for SonarQube to report back. If the code fails the gate it gets flagged
5. **npm install** — download all the Node.js dependencies the app needs
6. **OWASP scan** — check every single npm package against a database of 343,978 known CVEs
7. **Trivy scan** — broader filesystem scan, saves the report to trivy.txt
8. **Docker build** — package the app into a Docker image using the Dockerfile
9. **Push to Docker Hub** — tag the image as mashak09/zomato:latest and push it
10. **Docker Scout** — scan the image itself for vulnerabilities and get fix recommendations
11. **Deploy** — spin up the container, app runs on port 3000
12. **Email** — send a notification with the build result and attach the Trivy report

The reason I have four different security tools is they each catch different things. SonarQube looks at your code. OWASP looks at your dependencies. Trivy scans the filesystem broadly. Docker Scout goes deep on the container image. Together they give pretty comprehensive coverage.

---

## Infrastructure

I ran this across four EC2 instances:

| Server | What runs on it | Type |
| Zomato Server | Jenkins, Docker, SonarQube | t2.large |
| Monitoring Server | Prometheus, Grafana, Node Exporter | t2.large |
| EKS Node 1 | Kubernetes worker | t3.medium |
| EKS Node 2 | Kubernetes worker | t3.medium |

I used t2.large for the main servers because running Jenkins, SonarQube (in Docker), and the build process simultaneously needs at least 8GB RAM. t2.micro just crashes.

---

## Kubernetes deployment

Once the Docker image was built and pushed, I created an EKS cluster using eksctl and deployed the app using ArgoCD. ArgoCD watches the GitHub repo — whenever the deployment.yml changes it automatically syncs the cluster. The app runs on port 30001 via a NodePort service.

```bash
eksctl create cluster --name=kastrocluster --region=us-east-1 \
  --zones=us-east-1a,us-east-1b --without-nodegroup

eksctl create nodegroup --cluster=kastrocluster \
  --node-type=t3.medium --nodes=2 --nodes-min=2 --nodes-max=4
```

---

## Monitoring

Prometheus scrapes metrics from four targets every 15 seconds:

- **prometheus** — monitors itself
- **node_exporter** — CPU, memory, disk of the monitoring server
- **jenkins** — build counts, durations, success/failure rates
- **k8s** — metrics from the Kubernetes worker nodes

Grafana sits on top of Prometheus and turns all that data into dashboards.

---

## Screenshots

### Jenkins — full pipeline, all stages green
![Jenkins](screenshots/jenkins.png)

### App running on Docker (port 3000)
![Docker](screenshots/zomatdkrimg.png)

### Same app running on Kubernetes (port 30001)
![Kubernetes](screenshots/zomatoonk8s.png)

### Prometheus — all 4 targets up
![Prometheus](screenshots/prometheus.png)

### SonarQube — quality gate passed
![SonarQube](screenshots/sonarqube.png)

### Docker Hub — image published
![DockerHub](screenshots/docker img.png)

### EKS cluster active
![EKS](screenshots/eks.png)

### All EC2 instances running
![EC2](screenshots/ec2instances.png)

---

## Things that broke along the way

Honestly this took longer than expected because a lot of the tutorial commands were outdated. Here's what I ran into:

The Jenkins installation kept failing with a GPG key error — turned out the script was using `jenkins.io-2023.key` which Jenkins had already rotated. Spent a while on this before checking the official docs and finding they'd moved to `jenkins.io-2026.key`. Also the tutorial was installing Java 17 but Jenkins now requires Java 21 as a minimum, so that needed updating too.

Docker Hub rejected my login every time I tried to authenticate from the terminal. Didn't realise Docker Hub had deprecated password-based CLI login — you have to use a Personal Access Token now. Obvious in hindsight but it wasn't obvious at the time.

The OWASP scan was failing halfway through downloading the CVE database with a `CVSS v4 parse error`. The plugin version installed by Jenkins was too old to handle a new data format NVD had recently introduced. Switching from `--update` to `--noupdate` was the fix — it just uses whatever database is already cached instead of trying to re-download the incompatible data.

Docker Scout kept throwing `client version 1.29 is too old`. The Jenkins Docker tool was pulling down a very outdated Docker binary to run commands with. Removing `toolName: 'docker'` from that pipeline stage made it use the Docker version already installed on the server (27.x) instead of downloading its own old one.

Prometheus refused to start after installation — `status=217/USER` in the service logs. The prometheus system user existed but didn't have ownership of the config and data directories because I'd run the setup commands from the wrong directory earlier. `chown -R prometheus:prometheus /etc/prometheus/ /data/` sorted it.

---

## Links

- [App source code](https://github.com/Mashak09/DevOps-Project-Zomato-Kastro)
- [Docker Hub image](https://hub.docker.com/r/mashak09/zomato)

---

**Mashak Ibrahim** — MSc student, Weimar
EOF
