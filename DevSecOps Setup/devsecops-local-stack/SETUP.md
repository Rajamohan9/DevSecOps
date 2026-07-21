# Local DevSecOps Stack — Setup Walkthrough

## 0. Resource Requirements

This stack runs Gitea + Jenkins + SonarQube + Vault + Registry + ZAP + Portainer simultaneously. Give Docker Desktop:

- **Minimum**: 8 GB RAM, 4 CPUs, 40 GB disk
- **Comfortable**: 16 GB RAM, 6 CPUs, 60 GB disk

Docker Desktop → Settings → Resources → adjust before starting.

## 1. Directory Structure

```
devsecops-local-stack/
├── docker-compose.yml
├── .env.example
├── .env                 # you create this (copy from .env.example)
├── jenkins/
│   ├── Dockerfile
│   └── plugins.txt
└── SETUP.md
```

## 2. Bring the Stack Up

```bash
cd devsecops-local-stack
cp .env.example .env
# edit .env — set real passwords/tokens, do not leave defaults

# Build the custom Jenkins image (takes a few minutes the first time — installs
# Trivy, Semgrep, Checkov, GitLeaks, Syft, Grype, Cosign into the image)
docker compose build jenkins

# Bring everything up
docker compose up -d

# Watch it come healthy
docker compose ps
docker compose logs -f jenkins
```

Services will be reachable at:

| Service | URL |
|---|---|
| Gitea | http://localhost:3000 |
| Jenkins | http://localhost:8080 |
| SonarQube | http://localhost:9000 |
| Vault | http://localhost:8200 |
| Registry UI | http://localhost:8081 |
| ZAP API | http://localhost:8090 |
| Portainer | https://localhost:9443 |

## 3. Initialize Each Service

### 3.1 Gitea (Source Control)
1. Open http://localhost:3000 — first run shows an install page; the DB fields are already correct (pulled from environment vars), just click **Install Gitea**.
2. Create your admin account when prompted.
3. Create an organization: **Gitea → New Organization** → e.g. `globalcommerce`.
4. Create your first repo inside it: **New Repository** → e.g. `payments-api`.
5. Generate a personal access token for Jenkins to use later: **Settings → Applications → Generate New Token** (scope: `repo`). Save it — you'll need it in step 4.2.

### 3.2 Jenkins (CI/CD)
1. Open http://localhost:8080 — get the initial admin password:
   ```bash
   docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```
2. Paste it in, choose **Install Suggested Plugins** (the custom plugins from `plugins.txt` are already baked in on top of this).
3. Create your admin user.
4. **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**
   - Add a **Username/Password** credential for Gitea (username + the token from 3.1.5) — ID it `gitea-creds`
   - Add a **Secret text** credential for the Vault root token from your `.env` — ID it `vault-token`
   - Add a **Secret text** credential for a SonarQube token (generate in step 3.3.3) — ID it `sonar-token`
5. **Manage Jenkins → System → SonarQube servers** — add SonarQube server: Name `local-sonarqube`, URL `http://sonarqube:9000` (container-to-container name, not localhost — they share `devsecops-net`), Token = the `sonar-token` credential.

### 3.3 SonarQube (SAST)
1. Open http://localhost:9000 — log in with default `admin`/`admin`, you'll be forced to change the password.
2. **Administration → Security → Users → Tokens** — generate a token for Jenkins to use. Put this into the Jenkins `sonar-token` credential from step 3.2.4.
3. Create a project manually (or let the pipeline auto-create it on first scan): **Projects → Create Project → Manually** → project key e.g. `payments-api`.

### 3.4 Vault (Secrets)
Vault is running in **dev mode** — fine for local practice, unsealed automatically, root token is what you set in `.env`.

```bash
# Exec into the container to interact with the CLI
docker exec -it vault sh
export VAULT_ADDR='http://127.0.0.1:8200'
vault login <your VAULT_ROOT_TOKEN from .env>

# Enable a KV secrets engine and store a sample secret
vault secrets enable -path=devsecops kv-v2
vault kv put devsecops/payments-api DB_PASSWORD="super-secret-db-pass" API_KEY="sample-api-key"

# Verify
vault kv get devsecops/payments-api
```

### 3.5 Registry
No login required by default (dev-only config — do not expose this port beyond localhost). Test it:

```bash
docker pull alpine:3.20
docker tag alpine:3.20 localhost:5000/test-alpine:latest
docker push localhost:5000/test-alpine:latest
```
Check it landed: http://localhost:8081

### 3.6 ZAP (DAST)
No setup needed — it's running as a daemon listening on port 8090 with the API key disabled for local convenience. Jenkins will call into it directly using the container network address `http://zap:8090`.

### 3.7 Portainer
1. Open https://localhost:9443, create an admin account on first visit.
2. It auto-detects the local Docker environment — gives you a visual view of every container/volume/network in this stack, useful while you're learning what's running where.

## 4. Wire Gitea → Jenkins (Webhook)

1. In Jenkins, create a new **Pipeline** job (or **Multibranch Pipeline** if you want it to auto-discover branches), pointing at your Gitea repo:
   - Repository URL: `http://gitea:3000/globalcommerce/payments-api.git` (container-to-container address)
   - Credentials: the `gitea-creds` you added
2. In Gitea, go to your repo → **Settings → Webhooks → Add Webhook → Gitea**:
   - Target URL: `http://jenkins:8080/gitea-webhook/post`
   - Trigger On: **Push events** (and **Pull Request events** if you want PR-triggered scans)
3. Push a commit and confirm the Jenkins job fires automatically.

## 5. Confirm Everything Talks to Everything

Quick sanity checks from inside the Jenkins container (it has the tools installed and sits on the same network):

```bash
docker exec -it jenkins bash

# Trivy
trivy image alpine:3.20

# Semgrep
semgrep --config=auto --help

# Checkov
checkov --version

# GitLeaks
gitleaks version

# Syft / Grype
syft version
grype version

# Cosign
cosign version

# Reach SonarQube over the internal network
curl -s http://sonarqube:9000/api/system/status

# Reach Vault
curl -s http://vault:8200/v1/sys/health

# Reach the registry
curl -s http://registry:5000/v2/_catalog

# Reach ZAP
curl -s http://zap:8090/JSON/core/view/version/
```

If all of these return output without connection errors, the stack is fully wired and ready for a real pipeline.

## 6. Next Step

Once this is confirmed running, the next deliverable is a **Jenkinsfile** implementing the full pipeline (secrets scan → SAST → SCA → image build/scan → sign → push to registry → deploy → DAST) against a sample app in your Gitea repo — say the word and I'll build that against this exact stack (container names, ports, and credential IDs already match what's configured here).

## 7. Tear Down / Reset

```bash
# Stop everything, keep data
docker compose down

# Stop and wipe all data (start completely fresh)
docker compose down -v
```

## Notes on This Being a Local/Lab Setup, Not Production

- Jenkins runs as `root` with the host's `docker.sock` mounted — standard for local lab convenience, but this gives any Jenkins job effective root on the host. In a real client environment, use rootless Docker, a dedicated build node, or Kaniko/Buildah instead of a mounted socket.
- Vault is in dev mode (auto-unsealed, single node, no persistence guarantees) — real deployments need Vault in HA mode with a proper unseal/auto-unseal strategy.
- The registry has no auth and no TLS — fine on localhost, never expose this configuration beyond your machine.
