# DevOps-Lab

Hands-on DevOps lab: Linux, Git, Docker, CI/CD, Infrastructure as Code, Kubernetes and monitoring — built project by project, from a single server to a fully automated, observable platform.

> Companion repos: [DevOps-CI-CD-Automation-Lab](https://github.com/rakibulhcrafat07/DevOps-CI-CD-Automation-Lab) · [DevSecOps-Lab](https://github.com/rakibulhcrafat07/DevSecOps-Lab)

---

## Lab Environment

| Layer | Tooling |
|---|---|
| Compute | Local VMs (Ubuntu Server 24.04 / Rocky Linux 9), AWS Free Tier |
| Containers | Docker, Docker Compose |
| Orchestration | Kubernetes (kind / k3s), Helm |
| IaC | Terraform, Ansible |
| CI/CD | GitHub Actions |
| Observability | Prometheus, Grafana, Loki, Alertmanager |
| Sample app | Small 3-tier app (frontend + API + PostgreSQL) |

## Repository Structure

```
DevOps-Lab/
├── 01-linux-admin-bash/
├── 02-git-workflow/
├── 03-docker-containerization/
├── 04-docker-compose-stack/
├── 05-nginx-reverse-proxy-tls/
├── 06-terraform-aws-infra/
├── 07-ansible-config-management/
├── 08-kubernetes-fundamentals/
├── 09-helm-k8s-config/
├── 10-monitoring-prometheus-grafana/
├── 11-centralized-logging/
├── 12-capstone-platform/
└── docs/
```

Each project folder contains: `README.md` (goal, architecture, steps, results), source/config files, and `screenshots/`.

---

## Projects

### 01 — Linux Server Administration & Bash Automation
**Goal:** Build and harden a Linux server the way it is done in production.
**Tools:** Ubuntu/Rocky Linux, systemd, cron, Bash, UFW/firewalld
**Tasks:**
- Users, groups, sudo, SSH key-only login, disable root login
- LVM, disk partitioning, mounting, permissions and ACLs
- systemd service + timer for a custom script
- Bash scripts: system health report, log rotation, automated backup with retention
- Firewall rules and basic hardening checklist

**Deliverables:** `scripts/` (health-check.sh, backup.sh), hardening checklist, systemd unit files

---

### 02 — Git Workflow & Branching Strategy
**Goal:** Use Git like a team, not just a single user.
**Tools:** Git, GitHub, Conventional Commits
**Tasks:**
- Feature-branch and GitFlow workflows compared
- Pull requests, code review, branch protection rules
- Merge vs rebase, resolving conflicts, `git bisect`, `git revert`
- Tagging and semantic versioning

**Deliverables:** Workflow guide, `.github/` PR + issue templates, CODEOWNERS

---

### 03 — Containerize a Multi-Tier App with Docker
**Goal:** Turn the sample app into small, secure, reproducible images.
**Tools:** Docker, multi-stage builds
**Tasks:**
- Dockerfiles for frontend and API
- Multi-stage builds, non-root user, `.dockerignore`, healthchecks
- Compare image size before/after optimization
- Docker networking and volumes

**Deliverables:** Dockerfiles, image-size comparison table

---

### 04 — Docker Compose: Full Application Stack
**Goal:** Run the whole app (frontend + API + PostgreSQL + Redis) with one command.
**Tools:** Docker Compose
**Tasks:**
- Compose file with networks, named volumes, env files, depends_on + healthchecks
- Separate dev and prod overrides
- Database backup/restore container

**Deliverables:** `docker-compose.yml`, `docker-compose.prod.yml`, runbook

---

### 05 — Nginx Reverse Proxy, Load Balancing & TLS
**Goal:** Put a production-style edge in front of the app.
**Tools:** Nginx, Let's Encrypt (Certbot) / self-signed CA
**Tasks:**
- Reverse proxy to multiple backend containers
- Round-robin and least-connections load balancing
- HTTPS with automatic certificate renewal, HTTP→HTTPS redirect
- Rate limiting, security headers, gzip, caching

**Deliverables:** Nginx configs, TLS test results (e.g. SSL Labs grade)

---

### 06 — Infrastructure as Code with Terraform (AWS)
**Goal:** Provision cloud infrastructure from code only.
**Tools:** Terraform, AWS (VPC, EC2, Security Groups, S3)
**Tasks:**
- Custom VPC: public/private subnets, IGW, route tables
- EC2 instance with user-data bootstrap
- Reusable modules and variables per environment
- Remote state in S3 with state locking
- `terraform plan` / `apply` / `destroy` workflow

**Deliverables:** `modules/`, `envs/dev`, architecture diagram, cost notes (Free Tier)

---

### 07 — Configuration Management with Ansible
**Goal:** Configure many servers the same way, every time.
**Tools:** Ansible, roles, Ansible Vault
**Tasks:**
- Inventory (static + dynamic AWS inventory)
- Roles: common, docker, nginx, node_exporter
- Idempotent playbooks, handlers, templates (Jinja2)
- Secrets with Ansible Vault

**Deliverables:** `roles/`, `site.yml`, run output

---

### 08 — Kubernetes Fundamentals
**Goal:** Deploy the app on Kubernetes.
**Tools:** kind or k3s, kubectl
**Tasks:**
- Deployments, ReplicaSets, Services (ClusterIP/NodePort), Ingress
- Liveness/readiness probes, resource requests/limits
- Rolling update and rollback
- Horizontal Pod Autoscaler with load test
- StatefulSet + PersistentVolume for PostgreSQL

**Deliverables:** `manifests/`, HPA test results

---

### 09 — Helm Charts & Kubernetes Configuration
**Goal:** Package the app so it can be deployed to any environment.
**Tools:** Helm, ConfigMaps, Secrets
**Tasks:**
- Write a Helm chart for the app
- `values-dev.yaml` / `values-prod.yaml`
- ConfigMaps and Secrets, chart versioning, `helm upgrade` / `rollback`

**Deliverables:** `charts/app/`, deployment guide

---

### 10 — Monitoring with Prometheus & Grafana
**Goal:** See what is happening on servers, containers, apps and network devices.
**Tools:** Prometheus, Grafana, Alertmanager, node_exporter, cAdvisor, blackbox_exporter, snmp_exporter
**Tasks:**
- Scrape servers, containers and the app's `/metrics`
- Blackbox probes for HTTP/ICMP latency and uptime
- SNMP monitoring of routers/switches (interface traffic, errors, CPU)
- Grafana dashboards + alert rules (CPU, disk, down host, high latency)
- Alerts to email/Telegram

**Deliverables:** `prometheus.yml`, alert rules, exported Grafana dashboards (JSON)

---

### 11 — Centralized Logging
**Goal:** Collect and search logs from every component in one place.
**Tools:** Grafana Loki + Promtail (or ELK stack)
**Tasks:**
- Ship system, Nginx, container and app logs
- Parse and label logs, LogQL queries
- Log-based alerts (e.g. spike in HTTP 5xx)
- Retention policy

**Deliverables:** Loki/Promtail configs, sample queries, dashboard

---

### 12 — Capstone: End-to-End DevOps Platform
**Goal:** Combine everything into one working platform.
**Flow:** Terraform provisions AWS → Ansible configures nodes → k3s cluster → app deployed with Helm via GitHub Actions → monitored with Prometheus/Grafana/Loki
**Deliverables:** Architecture diagram, full runbook, demo screenshots, lessons learned

---

## Progress

| # | Project | Status |
|---|---|---|
| 01 | Linux Admin & Bash | ⬜ Planned |
| 02 | Git Workflow | ⬜ Planned |
| 03 | Docker Containerization | ⬜ Planned |
| 04 | Docker Compose Stack | ⬜ Planned |
| 05 | Nginx Reverse Proxy & TLS | ⬜ Planned |
| 06 | Terraform AWS | ⬜ Planned |
| 07 | Ansible | ⬜ Planned |
| 08 | Kubernetes Fundamentals | ⬜ Planned |
| 09 | Helm | ⬜ Planned |
| 10 | Prometheus & Grafana | ⬜ Planned |
| 11 | Centralized Logging | ⬜ Planned |
| 12 | Capstone Platform | ⬜ Planned |

## Author

**Rakibul Hoque Chowdhury** — Network & Security Engineer
[GitHub](https://github.com/rakibulhcrafat07)

## License

MIT
