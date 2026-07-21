# Complete DevSecOps Pipeline Walkthrough
### One Hybrid, Complex Pipeline — Internal + External + Cloud + AI-Augmented Security
*Full command-level walkthrough: tools, integrations, plugins, artifacts, deployment*

---

## 0. The Scenario

We'll build security into **one realistic, complex pipeline** end-to-end so every integration point is concrete, not abstract.

**Fictional company: GlobalCommerce** — a fintech/e-commerce platform with:

- **Internal system**: Admin/back-office portal — runs on-prem, on an internal-only network segment, used by employees (finance, support, ops)
- **External system**: Customer-facing web app + public REST/GraphQL API — runs in AWS, internet-facing
- **Hybrid infrastructure**: On-prem Kubernetes (K3s) for internal workloads + AWS EKS for external workloads, connected via site-to-site VPN
- **Microservices**: ~15 services (Node.js, Python/FastAPI, Go), PostgreSQL, Redis, Kafka
- **SCM**: GitHub (Enterprise)
- **CI/CD**: GitHub Actions (cloud jobs) + self-hosted runners (on-prem/internal jobs)
- **IaC**: Terraform (AWS) + Ansible (on-prem servers) + Helm (Kubernetes)
- **Registries**: GitHub Container Registry (external) + Harbor (internal, on-prem)

This single pipeline touches everything: internal network security, external attack surface, cloud posture, container/K8s security, IaC, secrets, supply chain, and AI-augmented tooling at multiple stages.

---

## 1. Repository & Branch Architecture

```
globalcommerce/
├── services/
│   ├── payments-api/          # Go, external-facing, PCI scope
│   ├── admin-portal/          # Node.js, internal-only
│   ├── customer-api/          # Python FastAPI, external-facing
│   └── ... (12 more)
├── infra/
│   ├── terraform/aws/         # EKS, VPC, RDS, IAM
│   ├── ansible/onprem/        # K3s node provisioning, hardening
│   └── helm/                  # Helm charts per service
├── policy/
│   ├── opa-rego/
│   └── kyverno/
├── .github/workflows/         # CI/CD pipeline definitions
└── docs/threat-models/
```

**Branch protection (GitHub):**
```bash
gh api repos/globalcommerce/payments-api/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["sast","sca","secrets-scan","image-scan","iac-scan"]}' \
  --field enforce_admins=true \
  --field required_pull_request_reviews='{"required_approving_review_count":2}' \
  --field restrictions=null
```
This ensures **no merge to `main` is possible unless every security gate below has passed** — the single most important control in the whole pipeline.

---

## 2. Stage 1 — Plan & Design: Threat Modeling (AI-Augmented)

Before code is written for `payments-api` (PCI-scoped, highest risk), run structured threat modeling.

**Traditional tool:** OWASP Threat Dragon (STRIDE-based diagramming)

**AI-augmented addition (2025-2026 trend):** Use an LLM (Claude/GPT-4 class model) as a **threat-modeling co-pilot** — feed it the architecture diagram + data flow description and have it generate a STRIDE-categorized threat list as a first pass, which a human security architect then validates and refines. This cuts initial threat-model drafting time significantly while keeping a human in the loop for judgment calls.

Example prompt pattern used internally:
```
Given this data flow: [customer browser] → [API Gateway] → [payments-api] → [PostgreSQL, encrypted at rest] → [external payment processor via mTLS]
Enumerate STRIDE threats per trust boundary crossing, prioritized by likelihood x impact.
```

**Output artifact:** `docs/threat-models/payments-api-threat-model.md` — committed to the repo, reviewed on every major architecture change (tracked via PR).

**AI-SAST-adjacent tools now emerging:** Semgrep Assistant (AI-generated fix suggestions on top of rule-based findings), GitHub Copilot Autofix (auto-generates a PR-ready patch for CodeQL findings), Snyk DeepCode AI (AI-driven vulnerability explanation + fix).

---

## 3. Stage 2 — Code: Local Dev, Pre-Commit, IDE

### 3.1 Developer machine setup
```bash
# Pre-commit framework
pip install pre-commit --break-system-packages
pre-commit install
```

`.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.0
    hooks:
      - id: gitleaks
  - repo: https://github.com/returntocorp/semgrep
    rev: v1.99.0
    hooks:
      - id: semgrep
        args: ['--config=auto', '--error']
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.5.0
    hooks:
      - id: detect-secrets
```

### 3.2 IDE plugins (real-time, as-you-type)
- **SonarLint** (VS Code/IntelliJ) — flags SAST issues inline before commit
- **Snyk IDE plugin** — flags vulnerable dependencies as they're added to `package.json`/`requirements.txt`/`go.mod`
- **GitHub Copilot with security filters enabled** — blocks suggesting code matching known-insecure patterns (AI-generated code is now a top source of subtle vulnerabilities, so this filter matters)
- **AI code-review bot on PR** (e.g., CodeRabbit, Copilot code review) — supplements human review with an AI first-pass comment summary flagging risky diffs (auth logic changes, crypto usage, SQL construction)

### 3.3 What gets caught here
| Tool | Detects |
|---|---|
| GitLeaks (pre-commit) | AWS keys, private keys, JWT secrets, DB connection strings |
| Semgrep (pre-commit, `auto` config) | SQL injection patterns, unsafe deserialization, hardcoded crypto keys |
| Copilot/AI review bot | Logic-level risk flags a linter misses (e.g., "this diff removes an auth check") |

---

## 4. Stage 3 — Build: CI Pipeline (GitHub Actions)

`.github/workflows/security-pipeline.yml`

```yaml
name: security-pipeline
on:
  pull_request:
    branches: [main]

jobs:
  secrets-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: GitLeaks scan
        uses: gitleaks/gitleaks-action@v2
        env:
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}

  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Semgrep SAST
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/secrets
            p/owasp-top-ten
      - name: CodeQL Analysis
        uses: github/codeql-action/analyze@v3

  sca:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Snyk Open Source scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high --fail-on=all
      - name: Generate SBOM
        run: |
          curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin
          syft . -o cyclonedx-json > sbom.json
      - uses: actions/upload-artifact@v4
        with: { name: sbom, path: sbom.json }

  iac-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Checkov IaC scan (Terraform + Helm)
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: infra/
          framework: terraform,helm,ansible
          soft_fail: false
      - name: tfsec
        uses: aquasecurity/tfsec-action@v1.0.3
        with: { working_directory: infra/terraform/aws }

  build-and-image-scan:
    needs: [secrets-scan, sast, sca, iac-scan]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build container image
        run: docker build -t ghcr.io/globalcommerce/payments-api:${{ github.sha }} .
      - name: Trivy image scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/globalcommerce/payments-api:${{ github.sha }}
          severity: CRITICAL,HIGH
          exit-code: '1'
      - name: Grype secondary scan (defense in depth)
        run: |
          curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin
          grype ghcr.io/globalcommerce/payments-api:${{ github.sha }} --fail-on high

  sign-and-attest:
    needs: [build-and-image-scan]
    runs-on: ubuntu-latest
    steps:
      - name: Install Cosign
        uses: sigstore/cosign-installer@v3
      - name: Sign image (keyless, OIDC)
        run: cosign sign --yes ghcr.io/globalcommerce/payments-api:${{ github.sha }}
      - name: Attach SBOM attestation
        run: cosign attest --yes --predicate sbom.json --type cyclonedx ghcr.io/globalcommerce/payments-api:${{ github.sha }}
      - name: Push to Harbor (internal registry mirror)
        run: |
          docker tag ghcr.io/globalcommerce/payments-api:${{ github.sha }} harbor.internal.globalcommerce.com/payments-api:${{ github.sha }}
          docker push harbor.internal.globalcommerce.com/payments-api:${{ github.sha }}
```

**What each gate catches, concretely:**
| Gate | Catches |
|---|---|
| `secrets-scan` | Committed credentials, tokens |
| `sast` (Semgrep + CodeQL) | Injection flaws, SSRF, insecure crypto, XSS patterns, taint-tracked data flow bugs |
| `sca` (Snyk) | Known CVEs in `go.mod`/`package.json`/`requirements.txt` dependencies, license violations |
| `iac-scan` (Checkov/tfsec) | Public S3 buckets, open security groups, unencrypted RDS, missing IAM least-privilege, insecure Ansible playbook defaults |
| `build-and-image-scan` (Trivy/Grype) | Vulnerable OS packages in base image, embedded secrets in layers |
| `sign-and-attest` (Cosign) | Establishes provenance — anything unsigned is rejected later at the K8s admission gate |

---

## 5. Stage 4 — Test: DAST, IAST, API Security (Internal + External Split)

Because GlobalCommerce has both internal and external services, DAST runs differently for each.

### 5.1 External-facing (`customer-api`, `payments-api`) — deployed to AWS staging
```yaml
  dast-external:
    needs: [sign-and-attest]
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to AWS staging (Helm)
        run: helm upgrade --install payments-api ./infra/helm/payments-api \
          --set image.tag=${{ github.sha }} --namespace staging-external
      - name: OWASP ZAP full scan
        uses: zaproxy/action-full-scan@v0.10.0
        with:
          target: 'https://staging-external.globalcommerce.com'
          rules_file_name: '.zap/rules.tsv'
          fail_action: true
      - name: 42Crunch API contract security test
        run: |
          docker run --rm -v $(pwd):/work 42crunch/api-security-audit \
            /work/openapi/payments-api.yaml
```

**Detects:** broken authentication, session fixation, SSRF, XXE, insecure headers, BOLA/BFLA (broken object/function-level authorization) in the API contract — the OWASP API Security Top 10 class of issues SAST cannot see.

### 5.2 Internal-only (`admin-portal`) — deployed to on-prem staging, self-hosted runner
```yaml
  dast-internal:
    needs: [sign-and-attest]
    runs-on: self-hosted   # runner physically on the internal network segment
    steps:
      - name: Deploy to on-prem K3s staging
        run: helm upgrade --install admin-portal ./infra/helm/admin-portal \
          --set image.tag=${{ github.sha }} --namespace staging-internal \
          --kube-context onprem-k3s
      - name: Internal ZAP scan (auth'd, behind VPN-only reachable target)
        run: |
          docker run -t owasp/zap2docker-stable zap-full-scan.py \
            -t https://admin-staging.internal.globalcommerce.com \
            -z "-config replacer.full_list(0).description=auth \
                -config replacer.full_list(0).enabled=true \
                -config replacer.full_list(0).matchtype=REQ_HEADER \
                -config replacer.full_list(0).matchstr=Authorization \
                -config replacer.full_list(0).replacement=Bearer ${{ secrets.STAGING_TOKEN }}"
```

**Why the split matters:** internal admin tools often get *less* security testing in practice ("it's behind the VPN, low risk") — but insider threat and lateral movement make internal tools a major real-world breach vector. This pipeline explicitly does not skip DAST just because a service is internal-only; it just routes the job to a self-hosted runner that can actually reach it.

---

## 6. Stage 5 — Release: Cloud Security & Compliance Gate

Before promoting to production, run a CSPM check against the actual AWS environment (not just the Terraform code — drift matters).

```bash
# Wiz CLI example — scan live AWS account against CIS AWS Foundations Benchmark
wiz-cli cloud-scan --project globalcommerce-prod --framework CIS_AWS_1_5

# AWS-native alternative
aws securityhub get-findings --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}'
```

**AI angle here:** modern CSPM tools (Wiz, Prisma Cloud) now use **AI-driven attack path analysis** — instead of just listing 400 individual misconfigurations, they graph how a public-facing Lambda + overly permissive IAM role + exposed secret combine into an actual exploitable path to the production database, and rank remediation by real exploitability rather than raw finding count. This is the single biggest practical shift in CSPM over the last two years — triage by attack path, not by CVSS list.

**Gate logic:** production release pipeline queries the CSPM API; if any **Critical attack path** exists touching the service being deployed, the release is blocked and a Jira ticket auto-created.

---

## 7. Stage 6 — Deploy: Policy Gate + Hybrid Rollout

### 7.1 Kubernetes admission control (both clusters — EKS and on-prem K3s)

Kyverno policy — block unsigned images:
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  validationFailureAction: Enforce
  rules:
    - name: check-cosign-signature
      match:
        resources:
          kinds: [Pod]
      verifyImages:
        - imageReferences:
            - "ghcr.io/globalcommerce/*"
            - "harbor.internal.globalcommerce.com/*"
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/globalcommerce/*"
                    issuer: "https://token.actions.githubusercontent.com"
```

Kyverno policy — block privileged containers, enforce non-root:
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-privileged-and-enforce-nonroot
spec:
  validationFailureAction: Enforce
  rules:
    - name: no-privileged
      match: { resources: { kinds: [Pod] } }
      validate:
        message: "Privileged containers are not allowed."
        pattern:
          spec:
            containers:
              - =(securityContext):
                  =(privileged): "false"
    - name: run-as-nonroot
      match: { resources: { kinds: [Pod] } }
      validate:
        message: "Containers must run as non-root."
        pattern:
          spec:
            securityContext:
              runAsNonRoot: true
```

### 7.2 Deployment strategy
- **External (`customer-api`, `payments-api`) on EKS**: canary rollout via Argo Rollouts, 10% → 50% → 100% traffic shift, automated rollback if error-rate/latency SLO breached
- **Internal (`admin-portal`) on-prem K3s**: blue/green (lower traffic, simpler rollback story is sufficient)

```bash
# Verify signature manually before any manual deploy override
cosign verify ghcr.io/globalcommerce/payments-api:${GIT_SHA} \
  --certificate-identity-regexp "https://github.com/globalcommerce/.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

### 7.3 CIS Kubernetes Benchmark validation (both clusters, scheduled)
```bash
kube-bench run --targets master,node,etcd,policies --benchmark cis-1.8
```
Results feed the same Excel/dashboard reporting pipeline you already run for CIS control tracking — treat both clusters as additional device rows in your existing dashboard.

---

## 8. Stage 7 — Operate: Runtime Security (AI-Augmented Detection)

### 8.1 Container/K8s runtime — Falco
```yaml
# falco_rules.local.yaml — custom rule for this environment
- rule: Unexpected outbound connection from payments-api
  desc: payments-api should only talk to Postgres, Redis, and the payment processor mTLS endpoint
  condition: >
    spawned_process and container.image.repository = "globalcommerce/payments-api"
    and not fd.sip in (allowed_payments_api_ips)
  output: >
    Unexpected outbound connection (command=%proc.cmdline connection=%fd.name container=%container.id)
  priority: CRITICAL
```

### 8.2 AI-driven anomaly detection layer
Modern runtime tools increasingly pair Falco's rule-based detection with **ML-based behavioral baselining** — the platform learns "normal" process/network behavior per workload over 1-2 weeks, then flags statistical deviations even when no explicit rule exists. Examples in this category: Sysdig Secure's ML-driven anomaly detection, Datadog Cloud Security Management's behavioral profiles, CrowdStrike Falcon's AI-based process-lineage analysis.

This matters specifically for **zero-day / novel attack patterns** — rule-based Falco catches known-bad; ML baselining catches "this container has never made a DNS query to this domain before, across 30 days of history."

### 8.3 Cloud + SIEM correlation with AI
```bash
# Example: Microsoft Sentinel / Splunk with built-in AI copilot for alert triage
# Analyst workflow: AI copilot summarizes a multi-stage alert chain in natural language
# rather than the analyst manually correlating 40 raw log lines
```

Tools in this space: **Microsoft Security Copilot**, **Splunk AI Assistant**, **Google Chronicle/Gemini in Security Operations**, **CrowdStrike Charlotte AI** — these don't replace the SIEM correlation engine, they sit on top of it to accelerate **triage speed**: turning "200 alerts overnight" into "3 correlated incident narratives an analyst reviews in 10 minutes instead of 2 hours."

**Important caveat to give a client:** AI-SOC copilots reduce triage time, not detection engineering effort — you still need well-tuned base rules/detections. Treat AI copilots as an analyst force-multiplier, not a replacement for the underlying SIEM content.

---

## 9. Stage 8 — Respond: SOAR Automation

Example SOAR playbook (Cortex XSOAR / Splunk SOAR logic, pseudocoded):
```
TRIGGER: Falco CRITICAL alert — unexpected outbound connection from payments-api
  1. Auto-isolate pod (kubectl cordon + network policy quarantine)
  2. Snapshot pod filesystem for forensics (Velero backup)
  3. Revoke associated Vault-issued dynamic DB credentials immediately
  4. Create Jira Sev-1 ticket, auto-populate with Falco output + SIEM correlation
  5. Page on-call via PagerDuty
  6. Post summary to #security-incidents Slack channel via webhook
```

Webhook wiring (Slack example):
```bash
curl -X POST -H 'Content-type: application/json' \
  --data '{"text":"🚨 SEV-1: payments-api anomalous egress detected. Pod isolated. Jira: SEC-4821"}' \
  https://hooks.slack.com/services/T000/B000/XXXXXXXX
```

---

## 10. Artifacts Produced by This Pipeline (End to End)

| Artifact | Produced At | Stored Where | Used For |
|---|---|---|---|
| Threat model doc | Design stage | `docs/threat-models/` (git) | Design review, audit evidence |
| SAST/SCA/secrets reports | Build stage | CI artifact storage + SARIF upload to GitHub Security tab | PR blocking, trend tracking |
| SBOM (CycloneDX) | Build stage | Attached to image via Cosign attestation + artifact storage | Vulnerability re-triage on new CVE disclosure, license audit |
| Signed container image | Build/Release | GHCR + Harbor | Deploy-time verification |
| IaC scan report | Build stage | CI artifact + PR comment | Infra change review |
| DAST report | Test stage | CI artifact, ticketed if findings | Pre-release risk sign-off |
| CSPM attack-path report | Release stage | CSPM platform + exported PDF for client | Executive risk reporting |
| kube-bench CIS report | Deploy/scheduled | Excel dashboard (existing pipeline pattern) | Continuous compliance evidence |
| Runtime alerts + forensic snapshots | Operate stage | SIEM + Velero backups | Incident response, RCA |
| SOAR incident timeline | Respond stage | Ticketing system | Post-incident review, compliance reporting |

---

## 11. Where AI Concretely Plugs Into This Pipeline (Summary)

| Stage | AI Tool/Technique | What It Adds |
|---|---|---|
| Design | LLM-assisted threat modeling | Faster first-draft STRIDE analysis, human validates |
| Code | AI code-completion security filters (Copilot) | Blocks suggesting known-insecure code patterns |
| Code review | AI PR review bots (CodeRabbit, Copilot review) | First-pass risk flagging on auth/crypto/SQL diffs |
| SAST | AI-generated autofix (Copilot Autofix, Semgrep Assistant) | Ready-to-merge patch suggestions, not just findings |
| SCA | AI-prioritized CVE triage (EPSS + exploitability ML models) | Cuts through CVE noise, ranks by real-world exploitability |
| CSPM | AI attack-path graphing (Wiz, Prisma) | Prioritizes remediation by exploit chain, not raw finding count |
| Runtime | ML behavioral baselining (Sysdig, Datadog, CrowdStrike) | Catches novel/zero-day anomalies rule-based tools miss |
| SOC/SIEM | AI copilots (Security Copilot, Charlotte AI, Splunk AI) | Cuts alert triage time via natural-language incident summarization |

**Balanced take for a client conversation:** AI tooling in DevSecOps right now is strongest at **noise reduction and triage acceleration** — not at replacing rule-based/deterministic security gates. The blocking gates in this pipeline (SAST, SCA, image scan, IaC scan, signature verification) stay rule-based and deterministic because compliance and audit trails need reproducible pass/fail logic. AI sits alongside them to make humans faster at everything the deterministic gates surface.

---

## 12. Full Pipeline Flow (One Diagram)

```
DEV MACHINE
  IDE plugins (SonarLint/Snyk) + AI-filtered Copilot → pre-commit (GitLeaks/Semgrep) → git push
        │
        ▼
GITHUB PR OPENED → AI review bot comments + branch protection requires:
        │
        ├─ secrets-scan (GitLeaks)
        ├─ sast (Semgrep + CodeQL, AI-autofix suggestions attached)
        ├─ sca (Snyk, SBOM generated via Syft)
        └─ iac-scan (Checkov + tfsec, covers Terraform/Ansible/Helm)
        │  [ALL MUST PASS TO MERGE]
        ▼
MERGE TO MAIN → build-and-image-scan (docker build → Trivy + Grype)
        │
        ▼
sign-and-attest (Cosign sign + SBOM attestation) → push to GHCR + Harbor (internal mirror)
        │
        ├──────────────────────────┬─────────────────────────────┐
        ▼ (external services)      ▼ (internal services)          │
  Deploy to AWS staging      Deploy to on-prem K3s staging         │
  (self-hosted runner in internal net)                             │
        │                           │                              │
  DAST: OWASP ZAP + 42Crunch   DAST: OWASP ZAP (authenticated)     │
        │                           │                              │
        └─────────────┬─────────────┘                              │
                       ▼                                            │
              CSPM attack-path gate (Wiz/Prisma, AI-prioritized)    │
                       ▼                                            │
        K8s admission control (Kyverno: signature + policy check)  │
                       ▼                                            │
        ┌──────────────┴───────────────┐                           │
        ▼                              ▼                           │
  EKS canary rollout          on-prem blue/green rollout            │
  (Argo Rollouts)             (Helm)                                │
        │                              │                            │
        └──────────────┬───────────────┘                            │
                        ▼                                            │
      Runtime: Falco (rules) + ML behavioral baselining (AI)         │
                        ▼                                            │
      SIEM correlation (Splunk/Sentinel) + AI copilot triage         │
                        ▼                                            │
      SOAR auto-response (isolate/revoke/ticket/page) ────────────────┘
                        ▼
            Jira/ServiceNow ticket + Slack/Teams webhook + RCA
```

---

*This walkthrough is intentionally built around one concrete, hybrid (internal + external + cloud) scenario so every tool, command, and integration point has real context rather than being a disconnected list. Adapt service names, cloud provider, and specific tool choices per client — the stage sequence and gate logic pattern stays constant.*
