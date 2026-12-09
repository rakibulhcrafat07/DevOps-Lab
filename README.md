# DevOps-Lab

**DevOps · CI/CD Automation · DevSecOps** — one hands-on lab, 36 projects in three parts: build and run infrastructure (Part A), automate delivery (Part B), and secure every stage from commit to runtime (Part C).

---

## Lab Environment

| Layer | Tooling |
|---|---|
| Compute | Local VMs (Ubuntu Server 24.04 / Rocky Linux 9), AWS Free Tier |
| Containers | Docker, Docker Compose, GHCR |
| Orchestration | Kubernetes (kind / k3s), Helm, Argo CD |
| IaC / Config | Terraform, Ansible |
| CI/CD | GitHub Actions, Jenkins |
| Network automation | Ansible, Netmiko / NAPALM, MikroTik RouterOS (CHR in a VM) |
| Observability | Prometheus, Grafana, Loki, Alertmanager |
| Security | Gitleaks, Semgrep/CodeQL, Trivy, Syft, Checkov, OWASP ZAP, Vault, Kyverno, Cosign, Falco |
| SIEM / Vuln mgmt | Wazuh, DefectDojo |

## End-to-End Pipeline

```
Code → Secrets scan → SAST/SCA/IaC scan → Build + image scan + SBOM + sign
     → Terraform (infra) → Ansible (config) → Argo CD / Helm (deploy) → DAST
     → Canary release → Prometheus/Grafana/Loki (monitor) → Falco → Wazuh (detect)
```

## Repository Structure

```
DevOps-Lab/
├── part-a-devops-foundations/
│   ├── A01-linux-admin-bash/          ├── A07-ansible-config-management/
│   ├── A02-git-workflow/              ├── A08-kubernetes-fundamentals/
│   ├── A03-docker-containerization/   ├── A09-helm-k8s-config/
│   ├── A04-docker-compose-stack/      ├── A10-monitoring-prometheus-grafana/
│   ├── A05-nginx-reverse-proxy-tls/   ├── A11-centralized-logging/
│   └── A06-terraform-aws-infra/       └── A12-capstone-platform/
├── part-b-cicd-automation/
│   ├── B01-github-actions-basics/     ├── B07-gitops-argocd/
│   ├── B02-docker-build-push-ghcr/    ├── B08-blue-green-canary/
│   ├── B03-multi-env-deployment/      ├── B09-network-automation-ci/
│   ├── B04-jenkins-pipeline/          ├── B10-release-automation/
│   ├── B05-terraform-pipeline/        ├── B11-runners-and-optimization/
│   └── B06-ansible-deployment-pipeline/ └── B12-capstone-full-pipeline/
├── part-c-devsecops/
│   ├── C01-secrets-scanning-precommit/ ├── C07-secrets-management/
│   ├── C02-sast/                       ├── C08-kubernetes-security/
│   ├── C03-sca-and-sbom/               ├── C09-supply-chain-security/
│   ├── C04-container-security/         ├── C10-runtime-security-siem/
│   ├── C05-iac-security/               ├── C11-security-gates-defectdojo/
│   └── C06-dast-owasp-zap/             └── C12-capstone-secure-pipeline/
├── final-capstone/
└── docs/
```

Each project folder contains: `README.md` (goal, architecture, steps, results), source/config files, and `screenshots/`.

---

## Part A — DevOps Foundations

### A01 — Linux Server Administration & Bash Automation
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

### A02 — Git Workflow & Branching Strategy
**Goal:** Use Git like a team, not just a single user.
**Tools:** Git, GitHub, Conventional Commits
**Tasks:**
- Feature-branch and GitFlow workflows compared
- Pull requests, code review, branch protection rules
- Merge vs rebase, resolving conflicts, `git bisect`, `git revert`
- Tagging and semantic versioning

**Deliverables:** Workflow guide, `.github/` PR + issue templates, CODEOWNERS

---

### A03 — Containerize a Multi-Tier App with Docker
**Goal:** Turn the sample app into small, secure, reproducible images.
**Tools:** Docker, multi-stage builds
**Tasks:**
- Dockerfiles for frontend and API
- Multi-stage builds, non-root user, `.dockerignore`, healthchecks
- Compare image size before/after optimization
- Docker networking and volumes

**Deliverables:** Dockerfiles, image-size comparison table

---

### A04 — Docker Compose: Full Application Stack
**Goal:** Run the whole app (frontend + API + PostgreSQL + Redis) with one command.
**Tools:** Docker Compose
**Tasks:**
- Compose file with networks, named volumes, env files, depends_on + healthchecks
- Separate dev and prod overrides
- Database backup/restore container

**Deliverables:** `docker-compose.yml`, `docker-compose.prod.yml`, runbook

---

### A05 — Nginx Reverse Proxy, Load Balancing & TLS
**Goal:** Put a production-style edge in front of the app.
**Tools:** Nginx, Let's Encrypt (Certbot) / self-signed CA
**Tasks:**
- Reverse proxy to multiple backend containers
- Round-robin and least-connections load balancing
- HTTPS with automatic certificate renewal, HTTP→HTTPS redirect
- Rate limiting, security headers, gzip, caching

**Deliverables:** Nginx configs, TLS test results (e.g. SSL Labs grade)

---

### A06 — Infrastructure as Code with Terraform (AWS)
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

### A07 — Configuration Management with Ansible
**Goal:** Configure many servers the same way, every time.
**Tools:** Ansible, roles, Ansible Vault
**Tasks:**
- Inventory (static + dynamic AWS inventory)
- Roles: common, docker, nginx, node_exporter
- Idempotent playbooks, handlers, templates (Jinja2)
- Secrets with Ansible Vault

**Deliverables:** `roles/`, `site.yml`, run output

---

### A08 — Kubernetes Fundamentals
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

### A09 — Helm Charts & Kubernetes Configuration
**Goal:** Package the app so it can be deployed to any environment.
**Tools:** Helm, ConfigMaps, Secrets
**Tasks:**
- Write a Helm chart for the app
- `values-dev.yaml` / `values-prod.yaml`
- ConfigMaps and Secrets, chart versioning, `helm upgrade` / `rollback`

**Deliverables:** `charts/app/`, deployment guide

---

### A10 — Monitoring with Prometheus & Grafana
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

### A11 — Centralized Logging
**Goal:** Collect and search logs from every component in one place.
**Tools:** Grafana Loki + Promtail (or ELK stack)
**Tasks:**
- Ship system, Nginx, container and app logs
- Parse and label logs, LogQL queries
- Log-based alerts (e.g. spike in HTTP 5xx)
- Retention policy

**Deliverables:** Loki/Promtail configs, sample queries, dashboard

---

### A12 — Capstone: End-to-End DevOps Platform
**Goal:** Combine everything into one working platform.
**Flow:** Terraform provisions AWS → Ansible configures nodes → k3s cluster → app deployed with Helm via GitHub Actions → monitored with Prometheus/Grafana/Loki
**Deliverables:** Architecture diagram, full runbook, demo screenshots, lessons learned


---

## Part B — CI/CD & Automation

### B01 — GitHub Actions Basics: Lint, Test, Build
**Goal:** Every push and PR is automatically checked.
**Tools:** GitHub Actions
**Tasks:**
- Workflow triggers: push, pull_request, workflow_dispatch, schedule
- Jobs for lint, unit test, build; matrix builds (multiple versions)
- Caching dependencies, uploading artifacts
- Status badges in README

**Deliverables:** `.github/workflows/ci.yml`, passing/failing run screenshots

---

### B02 — Docker Image Build & Push to GHCR
**Goal:** Build versioned images automatically.
**Tools:** GitHub Actions, Docker Buildx, GHCR
**Tasks:**
- Build and push on merge to `main`
- Tags: commit SHA, `latest`, semantic version
- Multi-arch build (amd64/arm64), layer caching
- Fail the build if the image does not start (smoke test)

**Deliverables:** `docker-publish.yml`, image tagging strategy doc

---

### B03 — Multi-Environment Deployment (Dev → Staging → Prod)
**Goal:** Promote the same artifact safely across environments.
**Tools:** GitHub Environments, secrets, SSH deploy / kubectl
**Tasks:**
- Environment-specific secrets and variables
- Automatic deploy to dev, manual approval for prod
- Post-deploy health check and automatic rollback on failure
- Deployment notifications (Slack/Telegram/email)

**Deliverables:** `deploy.yml`, promotion flow diagram

---

### B04 — Jenkins Pipeline as Code
**Goal:** Build the same pipeline in Jenkins to compare tools.
**Tools:** Jenkins (Docker), Jenkinsfile, Docker agents
**Tasks:**
- Install Jenkins in Docker, configure credentials
- Declarative `Jenkinsfile`: checkout → test → build → push → deploy
- Docker-based build agents, parallel stages
- Webhook trigger from GitHub

**Deliverables:** `Jenkinsfile`, Jenkins setup guide, GitHub Actions vs Jenkins comparison

---

### B05 — Terraform CI/CD Pipeline
**Goal:** Change infrastructure only through reviewed pull requests.
**Tools:** Terraform, GitHub Actions, AWS (OIDC), S3 remote state
**Tasks:**
- `fmt`, `validate`, `plan` on every PR; plan posted as a PR comment
- `apply` only after merge to `main` with approval
- AWS authentication via OIDC (no stored access keys)
- Drift detection on a schedule

**Deliverables:** `terraform.yml`, `infra/`, sample PR with plan comment

---

### B06 — Ansible Deployment Pipeline
**Goal:** Configure and deploy to servers automatically.
**Tools:** Ansible, GitHub Actions, Ansible Vault
**Tasks:**
- `ansible-lint` and syntax check in CI
- Run playbooks on merge (dev), manual trigger (prod)
- Rolling deployment across multiple hosts (`serial`)
- Vault password from CI secrets

**Deliverables:** `playbooks/`, `ansible.yml` workflow

---

### B07 — GitOps with Argo CD
**Goal:** Git is the single source of truth for what runs in Kubernetes.
**Tools:** Argo CD, Helm, Kubernetes
**Tasks:**
- Install Argo CD, connect a config repo
- CI updates the image tag in Git → Argo CD syncs automatically
- App-of-apps pattern, auto-sync and self-heal
- Rollback by reverting a Git commit

**Deliverables:** Argo CD Application manifests, GitOps flow diagram

---

### B08 — Blue-Green & Canary Deployments
**Goal:** Release with zero downtime and limited risk.
**Tools:** Kubernetes, Argo Rollouts (or Nginx Ingress weights)
**Tasks:**
- Blue-green switch with instant rollback
- Canary: 10% → 50% → 100% traffic with pauses
- Automatic abort based on error-rate metrics from Prometheus

**Deliverables:** Rollout manifests, traffic-shift screenshots

---

### B09 — Network Automation CI (Routers & Switches)
**Goal:** Apply DevOps practices to network configuration.
**Tools:** Ansible (`community.routeros`, `cisco.ios`), Netmiko/NAPALM, MikroTik CHR, GitHub Actions
**Tasks:**
- Scheduled config backups from devices, committed to Git (change history)
- Config templates (Jinja2) for interfaces, VLANs, firewall, BGP peers
- Pre-deployment validation: lint templates, dry-run / diff
- Push changes to a lab router through the pipeline; post-check (ping, BGP session state)

**Deliverables:** `network/` playbooks + templates, backup workflow, change-report sample

---

### B10 — Release Automation
**Goal:** Versioning and changelogs without manual work.
**Tools:** Conventional Commits, semantic-release / release-please
**Tasks:**
- Auto version bump from commit messages
- Generated CHANGELOG and GitHub Releases with artifacts
- Tag-triggered production deploy

**Deliverables:** `release.yml`, sample release

---

### B11 — Self-Hosted Runners & Pipeline Optimization
**Goal:** Faster, cheaper pipelines.
**Tools:** GitHub self-hosted runner (VM or container), caching
**Tasks:**
- Register a self-hosted runner, label-based job routing
- Reusable workflows and composite actions
- Measure pipeline time before/after (cache, parallel jobs, path filters)

**Deliverables:** Reusable workflow library, timing comparison table

---

### B12 — Capstone: Complete Automated Delivery Pipeline
**Goal:** One commit goes all the way to production automatically and safely.
**Flow:** PR checks → image build → Terraform infra → Ansible config → Argo CD deploy → canary release → monitoring and notification
**Deliverables:** Architecture diagram, end-to-end demo, runbook, lessons learned


---

## Part C — DevSecOps

### C01 — Secrets Scanning & Pre-commit Hooks
**Goal:** Stop passwords, API keys and tokens from ever reaching Git.
**Tools:** Gitleaks, TruffleHog, pre-commit
**Tasks:**
- Pre-commit hooks that block commits containing secrets
- CI scan of full Git history
- Custom rules and an allowlist for false positives
- Incident procedure: what to do when a secret is leaked (rotate, revoke, purge history)

**Deliverables:** `.pre-commit-config.yaml`, `gitleaks.toml`, leaked-secret runbook

---

### C02 — Static Application Security Testing (SAST)
**Goal:** Find vulnerable code patterns before merge.
**Tools:** Semgrep, GitHub CodeQL, SonarQube (Community)
**Tasks:**
- Scan a vulnerable app; map findings to OWASP Top 10 / CWE
- Results uploaded as SARIF to GitHub Security tab
- Custom Semgrep rule for a project-specific bad pattern
- Fix examples: before/after code

**Deliverables:** `sast.yml`, findings report, custom rules

---

### C03 — Software Composition Analysis (SCA) & SBOM
**Goal:** Know every dependency and its known vulnerabilities.
**Tools:** Trivy, Grype, Syft, Dependabot, OWASP Dependency-Check
**Tasks:**
- Dependency vulnerability scan with severity thresholds
- Generate SBOM (CycloneDX / SPDX)
- Dependabot auto-PRs for vulnerable packages
- License compliance check

**Deliverables:** `sca.yml`, SBOM files, vulnerability summary

---

### C04 — Container Image Security & Hardening
**Goal:** Ship minimal images with no critical vulnerabilities.
**Tools:** Trivy, Dockle, Hadolint, distroless / Alpine base images
**Tasks:**
- Dockerfile linting (Hadolint) and best-practice checks (Dockle)
- Image vulnerability scan; fail build on CRITICAL
- Hardening: non-root, read-only filesystem, minimal base, no shell
- Compare CVE count: default image vs hardened image

**Deliverables:** Hardened Dockerfiles, CVE comparison table, `container-scan.yml`

---

### C05 — Infrastructure as Code (IaC) Security
**Goal:** Catch cloud misconfigurations before they are deployed.
**Tools:** Checkov, Trivy config, tfsec, KICS
**Tasks:**
- Scan Terraform, Kubernetes manifests and Dockerfiles
- Intentionally insecure examples (public S3 bucket, open 0.0.0.0/0 SSH, unencrypted EBS) and their fixes
- Map checks to CIS Benchmarks
- Block PRs with HIGH findings

**Deliverables:** Insecure vs secure IaC examples, `iac-scan.yml`

---

### C06 — Dynamic Application Security Testing (DAST)
**Goal:** Test the running application like an attacker would.
**Tools:** OWASP ZAP (baseline + full scan), Nuclei
**Tasks:**
- Deploy test app to a staging environment in CI
- ZAP baseline scan on every deploy, full scan on schedule
- Authenticated scanning
- Triage: real issues vs false positives

**Deliverables:** `dast.yml`, ZAP HTML report, triage notes

---

### C07 — Secrets Management
**Goal:** No static credentials anywhere.
**Tools:** HashiCorp Vault, GitHub OIDC, AWS IAM, Kubernetes External Secrets
**Tasks:**
- Vault setup: KV secrets, dynamic database credentials, policies
- GitHub Actions → AWS with OIDC short-lived tokens
- Inject secrets into Kubernetes pods from Vault
- Secret rotation demo

**Deliverables:** Vault policies, OIDC trust policy, architecture diagram

---

### C08 — Kubernetes Security
**Goal:** Harden the cluster and enforce policies.
**Tools:** kube-bench, kubescape, Kyverno (or OPA Gatekeeper), NetworkPolicies, RBAC
**Tasks:**
- CIS Kubernetes Benchmark scan and remediation
- Least-privilege RBAC for users and service accounts
- NetworkPolicies: default deny, allow only required traffic
- Admission policies: block privileged pods, `latest` tags, unsigned images
- Pod Security Standards (restricted)

**Deliverables:** Policies, RBAC manifests, before/after benchmark scores

---

### C09 — Software Supply Chain Security
**Goal:** Prove that what runs in production is what was built in CI.
**Tools:** Cosign (Sigstore), SLSA provenance, GitHub artifact attestations
**Tasks:**
- Sign images in CI (keyless signing)
- Attach SBOM and provenance attestations
- Verify signatures at deploy time (Kyverno policy)
- Pin GitHub Actions by commit SHA; limit `GITHUB_TOKEN` permissions

**Deliverables:** `sign-and-attest.yml`, verification policy, supply-chain threat model

---

### C10 — Runtime Security & SIEM Integration
**Goal:** Detect attacks inside running containers and alert the SOC.
**Tools:** Falco, Wazuh, Falcosidekick
**Tasks:**
- Deploy Falco on Kubernetes
- Simulate attacks: shell in container, reading `/etc/shadow`, crypto-miner-like process, unexpected outbound connection
- Forward Falco alerts to Wazuh; build detection rules and a dashboard
- Map detections to MITRE ATT&CK for Containers

**Deliverables:** Falco custom rules, Wazuh decoders/rules, attack simulation results

---

### C11 — Security Gates & Vulnerability Management
**Goal:** Turn scan results into decisions and tracked work.
**Tools:** DefectDojo, GitHub branch protection, custom gate scripts
**Tasks:**
- Import all scanner results into DefectDojo (deduplication, SLAs)
- Define gate policy: e.g. block on CRITICAL, warn on HIGH, exception process
- Security metrics: open vulns by severity, mean time to remediate

**Deliverables:** Gate policy doc, DefectDojo dashboard screenshots

---

### C12 — Capstone: End-to-End Secure Pipeline
**Goal:** One pipeline with security at every stage.
**Flow:** Secrets scan → SAST → SCA → IaC scan → image scan + SBOM + signing → deploy to staging → DAST → policy-checked prod deploy → Falco runtime monitoring → Wazuh alerts → DefectDojo reporting
**Deliverables:** Architecture diagram, full pipeline, demo, security report, lessons learned


---

## Final Capstone — Secure, Automated, Observable Platform

**Goal:** Combine the three part capstones (A12, B12, C12) into one platform.
**Flow:** Terraform provisions AWS → Ansible configures nodes → k3s cluster → every commit passes security gates (secrets, SAST, SCA, IaC, image scan, signing) → Argo CD deploys with canary release → DAST on staging → Prometheus/Grafana/Loki monitoring → Falco runtime alerts into Wazuh → findings tracked in DefectDojo
**Deliverables:** Architecture diagram, full runbook, demo video/screenshots, security report, lessons learned

---

## Progress

| # | Project | Status |
|---|---|---|
| A01 | Linux Admin & Bash | ⬜ Planned |
| A02 | Git Workflow | ⬜ Planned |
| A03 | Docker Containerization | ⬜ Planned |
| A04 | Docker Compose Stack | ⬜ Planned |
| A05 | Nginx Reverse Proxy & TLS | ⬜ Planned |
| A06 | Terraform AWS | ⬜ Planned |
| A07 | Ansible | ⬜ Planned |
| A08 | Kubernetes Fundamentals | ⬜ Planned |
| A09 | Helm | ⬜ Planned |
| A10 | Prometheus & Grafana | ⬜ Planned |
| A11 | Centralized Logging | ⬜ Planned |
| A12 | Capstone Platform | ⬜ Planned |
| B01 | GitHub Actions Basics | ⬜ Planned |
| B02 | Docker Build & Push | ⬜ Planned |
| B03 | Multi-Environment Deployment | ⬜ Planned |
| B04 | Jenkins Pipeline | ⬜ Planned |
| B05 | Terraform Pipeline | ⬜ Planned |
| B06 | Ansible Pipeline | ⬜ Planned |
| B07 | GitOps with Argo CD | ⬜ Planned |
| B08 | Blue-Green & Canary | ⬜ Planned |
| B09 | Network Automation CI | ⬜ Planned |
| B10 | Release Automation | ⬜ Planned |
| B11 | Runners & Optimization | ⬜ Planned |
| B12 | Capstone Pipeline | ⬜ Planned |
| C01 | Secrets Scanning | ⬜ Planned |
| C02 | SAST | ⬜ Planned |
| C03 | SCA & SBOM | ⬜ Planned |
| C04 | Container Security | ⬜ Planned |
| C05 | IaC Security | ⬜ Planned |
| C06 | DAST | ⬜ Planned |
| C07 | Secrets Management | ⬜ Planned |
| C08 | Kubernetes Security | ⬜ Planned |
| C09 | Supply Chain Security | ⬜ Planned |
| C10 | Runtime Security & SIEM | ⬜ Planned |
| C11 | Security Gates | ⬜ Planned |
| C12 | Capstone Secure Pipeline | ⬜ Planned |
| FC | Final Capstone | ⬜ Planned |

## Disclaimer

Intentionally vulnerable applications used in Part C are for isolated lab use only. Do not expose them to the internet.

## Author

**Rakibul Hoque Chowdhury** — Network & Security Engineer
[GitHub](https://github.com/rakibulhcrafat07)

## License

MIT
