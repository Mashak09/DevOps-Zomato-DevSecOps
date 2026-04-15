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

## Things that broke and how I fixed them

This is probably the most useful part of this README for anyone trying to do the same thing.

**Jenkins wouldn't install** — the tutorial script used an old GPG key (`jenkins.io-2023.key`). Jenkins rotated their key to `jenkins.io-2026.key`. Updated the key and it worked.

**Java version** — Jenkins now requires Java 21 minimum. The tutorial installed Java 17. Switched to `openjdk-21-jre`.

**Docker Hub login failing** — Docker Hub no longer accepts your regular password for CLI login. You have to generate a Personal Access Token and use that instead.

**OWASP scan crashing** — The plugin was too old to parse the new CVSS v4 data format that NVD recently added. Switching from `--update` to `--noupdate` fixed it by using the existing database instead of trying to re-download.

**Docker Scout failing** — Jenkins was downloading an old Docker client (v1.29) which was incompatible with the server's Docker daemon. Removing `toolName: 'docker'` from the pipeline made Jenkins use the server's existing Docker 27.x instead.

**Prometheus not starting** — `status=217/USER` error. The prometheus system user didn't have ownership of the config and data directories. Fixed with `chown -R prometheus:prometheus /etc/prometheus/ /data/`.

**ArgoCD couldn't find the app** — The path field was case sensitive. My folder was called `Kubernetes` but I'd typed `kubernetes`. Changed it to match exactly.

---

## Links

- [App source code](https://github.com/Mashak09/DevOps-Project-Zomato-Kastro)
- [Docker Hub image](https://hub.docker.com/r/mashak09/zomato)

---

**Mashak Ibrahim** — MSc student, Weimar
EOF
