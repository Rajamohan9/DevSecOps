# Local DevSecOps Stack — Setup Walkthrough (Tiered Architecture)

## 0. Architecture Overview

This is **20 containers across 8 tiers**, each in its own compose file, all attaching to a shared `devsecops-net` network created by the core tier.

| Tier | File | Containers |
|---|---|---|
| 1. Workstation | `workstation/docker-compose.workstation.yml` | dev-workstation |
| 2-5. Core (SCM, CI/CD, Security Tooling, Registry, Ops) | `docker-compose.core.yml` | gitea, gitea-db, jenkins-controller, jenkins-agent, sonarqube, sonarqube-db, vault, zap, registry, registry-ui, portainer |
| 6. Artifacts (extra) | `artifacts/docker-compose.artifacts.yml` | nexus |
| 7. Deploy Targets | `deploy-targets/docker-compose.deploy-targets.yml` | staging-internal, prod-internal, staging-external, prod-external |
| 8. Monitoring | `monitoring/docker-compose.monitoring.yml` | cadvisor, prometheus, grafana |

Full directory:
```
devsecops-local-stack/
├── docker-compose.core.yml
├── .env.example
├── .env
├── jenkins/
│   ├── Dockerfile            # controller
│   ├── Dockerfile.agent      # agent — this is where the security tools live
│   └── plugins.txt
├── artifacts/
│   └── docker-compose.artifacts.yml
├── deploy-targets/
│   └── docker-compose.deploy-targets.yml
├── monitoring/
│   ├── docker-compose.monitoring.yml
│   └── prometheus.yml
├── workstation/
│   ├── docker-compose.workstation.yml
│   ├── Dockerfile
│   └── workspace/             # you create this — your local repo clones go here
└── SETUP.md
```

## 1. Resource Requirements

Running **all 8 tiers at once**: 16GB+ RAM, 6+ CPUs, 60GB+ disk.

You don't have to run everything simultaneously — that's the point of splitting by tier. A realistic day-to-day footprint is **core + deploy-targets** (~15 containers, ~10GB RAM); bring up artifacts/monitoring/workstation only when you're specifically working with them.

## 2. Bring Up the Core Tier First (Always Required)

```bash
cd devsecops-local-stack
cp .env.example .env
# edit .env with real values

docker compose -f docker-compose.core.yml build
docker compose -f docker-compose.core.yml up -d
docker compose -f docker-compose.core.yml ps
```

Core tier URLs:

| Service | URL |
|---|---|
| Gitea | http://localhost:3000 |
| Jenkins | http://localhost:8080 |
| SonarQube | http://localhost:9000 |
| Vault | http://localhost:8200 |
| Registry UI | http://localhost:8081 |
| ZAP API | http://localhost:8090 |
| Portainer | https://localhost:9443 |

## 3. Initialize Gitea, Jenkins Controller, SonarQube, Vault

*(Same as before — Gitea install wizard, Jenkins unlock via `docker exec jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword`, SonarQube password reset + token, Vault dev-mode login.)*

### 3.1 Connect the Jenkins Agent (new — this is the key architectural change)

The agent doesn't come up connected automatically — Jenkins needs to know about it first:

1. In Jenkins: **Manage Jenkins → Nodes → New Node**
2. Name: `docker-agent-1`, type: **Permanent Agent**
3. Remote root directory: `/home/jenkins/agent`
4. Launch method: **Launch agent by connecting it to the controller**
5. Save — Jenkins shows you a **secret** on the node's detail page. Copy it.
6. Put that secret into your `.env` as `JENKINS_AGENT_SECRET`
7. Bring the agent up:
   ```bash
   docker compose -f docker-compose.core.yml up -d jenkins-agent
   docker compose -f docker-compose.core.yml logs -f jenkins-agent
   ```
   You should see `Connected` in the logs, and the node shows online in the Jenkins UI.
8. In your Jenkins pipeline/job, set **Restrict where this project can run** to `docker-agent-1` — this forces builds onto the agent (which has Trivy/Semgrep/Checkov/etc.), not the controller (which doesn't).

## 4. Bring Up Deploy Targets

```bash
docker compose -f docker-compose.core.yml -f deploy-targets/docker-compose.deploy-targets.yml up -d
```

| Target | URL | Network |
|---|---|---|
| staging-internal | http://localhost:8091 | internal-segment (no internet egress — mirrors a real internal net) |
| prod-internal | http://localhost:8092 | internal-segment |
| staging-external | http://localhost:8093 | external-segment |
| prod-external | http://localhost:8094 | external-segment |

These start as a placeholder demo image (`nginxdemos/hello`) — once you build a real app in Gitea, your Jenkins pipeline deploys it here by replacing the running container (a `docker service update`-style step, shown in the upcoming Jenkinsfile).

## 5. Bring Up Artifacts (Nexus) — Optional, When Needed

```bash
docker compose -f docker-compose.core.yml -f artifacts/docker-compose.artifacts.yml up -d
```
Nexus UI: http://localhost:8082 (default admin password is in a file inside the container on first run: `docker exec nexus cat /nexus-data/admin.password`)

## 6. Bring Up Monitoring — Optional

```bash
docker compose -f docker-compose.core.yml -f monitoring/docker-compose.monitoring.yml up -d
```
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (login `admin` / your `GRAFANA_ADMIN_PASSWORD`) — add Prometheus as a data source (`http://prometheus:9090`) and import a "Docker Container" community dashboard for instant container metrics.

## 7. Bring Up the Dev Workstation — Optional, On-Demand

```bash
docker compose -f docker-compose.core.yml -f workstation/docker-compose.workstation.yml run --rm dev-workstation bash
```
Drops you into a shell with git/docker/gitleaks/vault CLI, network-joined to everything else. Clone from Gitea using the container-to-container address: `git clone http://gitea:3000/globalcommerce/payments-api.git`

## 8. Run Everything At Once

```bash
docker compose \
  -f docker-compose.core.yml \
  -f artifacts/docker-compose.artifacts.yml \
  -f deploy-targets/docker-compose.deploy-targets.yml \
  -f monitoring/docker-compose.monitoring.yml \
  up -d
```

## 9. Tear Down

```bash
# Stop a specific tier
docker compose -f docker-compose.core.yml -f deploy-targets/docker-compose.deploy-targets.yml down

# Stop everything, wipe all data
docker compose -f docker-compose.core.yml -f artifacts/docker-compose.artifacts.yml \
  -f deploy-targets/docker-compose.deploy-targets.yml -f monitoring/docker-compose.monitoring.yml down -v
```

## 10. Next Step

With core + deploy-targets running, you have everything needed for a real pipeline: SCM → CI/CD agent with security tools → registry → deploy targets (internal/external, staging/prod) → DAST. Next: the actual **Jenkinsfile** implementing secrets scan → SAST → SCA → build → image scan → sign → push → deploy to the right target → DAST — say the word and I'll write it against these exact container names, ports, and credential IDs.




Yes — the `devsecops-local-stack.zip` I gave you last has everything needed: `docker-compose.core.yml` + the 4 optional tier files (`artifacts/`, `deploy-targets/`, `monitoring/`, `workstation/`) + both Jenkins Dockerfiles + `.env.example` + `SETUP.md`. Nothing missing — that's the complete, current version.

Here's the full command reference for running it:

## 1. First-Time Setup

```bash
cd devsecops-local-stack
cp .env.example .env
nano .env    # or any editor — set real passwords, leave JENKINS_AGENT_SECRET for step 3
```

## 2. Build & Start Core Tier (always required)

```bash
docker compose -f docker-compose.core.yml build
docker compose -f docker-compose.core.yml up -d
docker compose -f docker-compose.core.yml ps
```

## 3. Connect the Jenkins Agent (manual — Jenkins generates the secret)

```bash
# After creating the node in Jenkins UI (Manage Jenkins > Nodes > New Node)
# and copying its secret into .env as JENKINS_AGENT_SECRET:
docker compose -f docker-compose.core.yml up -d jenkins-agent
docker compose -f docker-compose.core.yml logs -f jenkins-agent
```

## 4. Bring Up Optional Tiers (layer on top of core)

```bash
# Deploy targets (internal/external, staging/prod)
docker compose -f docker-compose.core.yml -f deploy-targets/docker-compose.deploy-targets.yml up -d

# Artifacts (Nexus)
docker compose -f docker-compose.core.yml -f artifacts/docker-compose.artifacts.yml up -d

# Monitoring (Prometheus/Grafana/cAdvisor)
docker compose -f docker-compose.core.yml -f monitoring/docker-compose.monitoring.yml up -d

# Dev workstation (interactive, on-demand — not a background service)
docker compose -f docker-compose.core.yml -f workstation/docker-compose.workstation.yml run --rm dev-workstation bash
```

## 5. Everything At Once

```bash
docker compose \
  -f docker-compose.core.yml \
  -f artifacts/docker-compose.artifacts.yml \
  -f deploy-targets/docker-compose.deploy-targets.yml \
  -f monitoring/docker-compose.monitoring.yml \
  up -d
```

## 6. Day-to-Day Operations

```bash
# Check status of everything
docker compose -f docker-compose.core.yml -f deploy-targets/docker-compose.deploy-targets.yml ps

# Tail logs for one service
docker compose -f docker-compose.core.yml logs -f jenkins-controller

# Restart one service
docker compose -f docker-compose.core.yml restart sonarqube

# Get Jenkins initial admin password (first run only)
docker exec jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword

# Get Nexus initial admin password (first run only)
docker exec nexus cat /nexus-data/admin.password

# Shell into any container to poke around
docker exec -it jenkins-agent bash
```

## 7. Stop / Reset

```bash
# Stop a tier, keep data
docker compose -f docker-compose.core.yml -f deploy-targets/docker-compose.deploy-targets.yml down

# Stop everything, wipe ALL data (clean slate)
docker compose \
  -f docker-compose.core.yml \
  -f artifacts/docker-compose.artifacts.yml \
  -f deploy-targets/docker-compose.deploy-targets.yml \
  -f monitoring/docker-compose.monitoring.yml \
  down -v
```

## 8. Quick Full-Stack Health Check

```bash
curl -s http://localhost:3000/api/healthz          # Gitea
curl -s http://localhost:8080/login                # Jenkins
curl -s http://localhost:9000/api/system/status     # SonarQube
curl -s http://localhost:8200/v1/sys/health          # Vault
curl -s http://localhost:5000/v2/_catalog             # Registry
curl -s http://localhost:8090/JSON/core/view/version/  # ZAP
```

Run core → confirm health checks pass → then say the word and I'll write the Jenkinsfile against these exact container names/ports/credentials.
