# Beyond the Code — your DevOps roadmap

From the talk *Beyond the Code: An Introduction to DevOps* by Asaad Babiker, GDG Khartoum DevFest 2026.

**The idea:** learn the foundations first and finish every stage with something you built. You don't need all eight stages before applying for your first job. Stages 1–4 plus one project you built end to end is a strong start.

The live demo from the talk is **Nafeer**: https://github.com/asaadoov/nafeer. One `git push` tests, builds, deploys and verifies it, on a laptop and on GitHub Actions. Clone it and run it yourself: see its README.

## The eight stages

### 1 · Linux & networking
- **Learn:** the shell, files and permissions, processes, systemd, package managers, logs; IP addresses and subnets, DNS, TCP/UDP and ports, HTTP and TLS, SSH, firewalls.
- **Why:** almost every server and container runs Linux, and many production problems turn out to be networking problems.
- **Tools:** Ubuntu (in a VM or WSL), `ssh`, `curl`, `dig`, `ss`, `journalctl`, Nginx.
- **Build:** serve a website from a Linux VM with Nginx, and harden SSH (keys only, firewall on).
- **You're ready to move on when:** you can debug "the site is unreachable" step by step: DNS → port → process → logs.

### 2 · Git, programming & scripting
- **Learn:** branches, pull requests, merge conflicts; Bash; Python; YAML and JSON.
- **Why:** everything in DevOps lives in Git, and scripts are the glue between tools.
- **Tools:** Git, GitHub, Bash, Python.
- **Build:** a Python or Bash health checker that tests a list of URLs and reports failures.
- **You're ready when:** you use a pull-request workflow comfortably and you've automated a task you used to do by hand.

### 3 · CI/CD & automation
- **Learn:** pipelines, triggers, jobs and stages, artifacts, secrets, environments.
- **Why:** it turns delivery from a ritual into a repeatable process.
- **Tools:** GitHub Actions (or GitLab CI, Google Cloud Build).
- **Build:** a pipeline that lints and tests every pull request and blocks merging when tests fail.
- **You're ready when:** you can explain Continuous Integration vs. Continuous Delivery vs. Continuous Deployment, and your pipeline gives fast, readable feedback.

### 4 · Docker & containers
- **Learn:** images vs. containers, Dockerfiles, layers, multi-stage builds, volumes, networks, Docker Compose, registries.
- **Why:** containers are the standard way to package and ship software.
- **Tools:** Docker, Docker Compose.
- **Build:** containerize a web app plus its database with Compose.
- **You're ready when:** your image is small, runs as a non-root user, and you know why every line of the Dockerfile is there.

### 5 · Cloud fundamentals
- **Learn:** compute, storage, networking (VPC), identity and access management (IAM), managed services, regions, cost.
- **Why:** most production systems run in the cloud.
- **Tools:** one provider in depth: Google Cloud, Oracle Cloud Infrastructure, Azure or AWS. Most have free tiers or credits; check the current terms.
- **Build:** deploy your container to a managed service (for example Cloud Run) using a least-privilege service account.
- **You're ready when:** you can explain IAM and the shared-responsibility model, and you know what your setup costs.

### 6 · Terraform & Infrastructure as Code
- **Learn:** declarative configuration, providers, state, plan/apply, modules, remote state; Ansible basics for configuring machines.
- **Why:** environments become reproducible and reviewable.
- **Tools:** Terraform, Ansible.
- **Build:** rebuild your stage 5 infrastructure entirely in Terraform, then destroy it and recreate it.
- **You're ready when:** you can recreate your whole environment from the repository with one command.

### 7 · Kubernetes
- **Learn:** Pods, Deployments, Services, Ingress, ConfigMaps and Secrets, health probes, resource requests and limits, Helm basics.
- **Why:** it's the standard platform for running many containers reliably.
- **Tools:** kind or minikube on your laptop; a managed service such as Google Kubernetes Engine (GKE).
- **Build:** deploy your app with rolling updates, health probes and resource limits.
- **You're ready when:** you can debug a `CrashLoopBackOff` with `kubectl describe` and `kubectl logs`.

### 8 · Observability, security & production
- **Learn:** metrics, logs and traces; alerting; SLOs; incident response and postmortems; secrets management, vulnerability scanning, least privilege, supply-chain security.
- **Why:** this is what "operating" software really means.
- **Tools:** Prometheus, Grafana, OpenTelemetry, Trivy, a secrets manager.
- **Build:** add dashboards, alerts and image scanning to your pipeline; break your app on purpose and write a postmortem.
- **You're ready when:** you can answer "is it healthy?" with data, and recover calmly from a bad deployment.

## Try it on Google Cloud (Google Skills labs)

Each lab gives you a temporary Google Cloud project; use an incognito window and the lab's own username and password. Labs use credits: the Google Developer Program offers free monthly credits (check the current offer).

1. **Building a DevOps Pipeline with Cloud Run** — the lab from the end of the talk. Introductory, about 60 minutes. https://www.skills.google/catalog_lab/2461
2. **Introduction to Docker** — introductory, about 20 minutes. https://www.skills.google/catalog_lab/944
3. **Implement DevOps Workflows in Google Cloud** — intermediate skill badge (CI/CD to Kubernetes). https://www.skills.google/course_templates/716

## Three portfolio projects

1. **Ship it (beginner):** containerize a simple web app, run it on a Linux server, and write a README a stranger can follow.
2. **Automate it (intermediate):** add a CI/CD pipeline with tests on every pull request and automatic deployment. Make a failing test block the deploy.
3. **Run it (advanced):** a cloud-native app with Terraform, Docker, Kubernetes, monitoring, alerts and security scanning. Break it on purpose and write the postmortem.

Put each one in a public GitHub repository with a clear README, an architecture diagram and a short "what I learned" section. Certificates can help; projects prove you can do the work.

## Many ways in

Many DevOps engineers started as software developers, systems administrators, cloud engineers, QA and test-automation engineers, network engineers or security engineers, and moved over by automating their own work. Start where you are.

## Free resources

| Topic | Resource |
|---|---|
| Linux | *The Linux Command Line* by William Shotts — free at linuxcommand.org · Linux Foundation "Introduction to Linux" (LFS101, free to audit) |
| Networking | Cloudflare Learning Center — DNS, HTTP and TLS basics |
| Git | *Pro Git* by Scott Chacon & Ben Straub — free at git-scm.com/book · GitHub Skills (skills.github.com) |
| CI/CD | GitHub Actions documentation · Google Cloud Build documentation |
| Containers & Kubernetes | Docker docs: "Get started" · kubernetes.io tutorials |
| Cloud & IaC | Google Cloud Skills Boost · HashiCorp Terraform tutorials (developer.hashicorp.com) |
| Reliability | Google's SRE books — free at sre.google/books · DORA research at dora.dev · OpenTelemetry docs |
| Orientation | roadmap.sh/devops (community roadmap) |

**Books worth buying:** *The Phoenix Project* (Kim, Behr & Spafford) · *The DevOps Handbook* (Kim, Humble, Debois, Willis & Forsgren) · *Accelerate* (Forsgren, Humble & Kim).

---

Build it. Automate it. Deploy it. Monitor it. Break it. Fix it. Learn from it. Repeat.
