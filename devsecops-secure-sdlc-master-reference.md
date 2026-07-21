# DevSecOps & Secure SDLC — Master Reference
*Complete lifecycle, hardware/infra setup, integration points, tools, purpose & detection mapping*

---

## 1. What This Document Covers

1. Infrastructure / hardware setup for a DevSecOps platform
2. Full SDLC stages with exact security integration points
3. Every tool category — purpose, what it detects, where it plugs in
4. End-to-end reference architecture
5. Sizing guidance (small team vs enterprise)

---

## 2. Infrastructure & Hardware Setup

### 2.1 Core Platform Components You Need to Stand Up

| Component | Purpose | Self-Hosted Option | Managed/SaaS Option |
|---|---|---|---|
| Source Control | Code + IaC repos | GitLab CE (self-hosted) | GitHub, GitLab.com, Bitbucket |
| CI/CD Orchestrator | Runs pipelines | Jenkins, GitLab Runner, Tekton | GitHub Actions, GitLab.com CI, Azure DevOps, CircleCI |
| Artifact/Container Registry | Store scanned images/packages | Harbor, Nexus Repository | ECR, ACR, GCR, GitHub Container Registry |
| Secrets Manager | Central credential store | HashiCorp Vault (self-hosted) | AWS Secrets Manager, Azure Key Vault |
| SAST/SCA/Secrets Server | Static/dependency/secrets scanning engine | SonarQube server, Semgrep (runs in pipeline, no server needed) | Snyk SaaS, Checkmarx SaaS |
| DAST Scanner Host | Dynamic scanning against staging | OWASP ZAP (containerized, runs in pipeline or dedicated VM) | Burp Suite Enterprise, Invicti |
| Policy Engine | Admission control / policy-as-code | OPA/Gatekeeper, Kyverno (runs inside K8s cluster) | Prisma Cloud policy engine |
| CSPM/CWPP | Cloud posture + workload protection | Wazuh (partial), open-source CNAPP stacks | Wiz, Prisma Cloud, Defender for Cloud |
| SIEM/Log Aggregation | Central security event correlation | Elastic Stack (ELK), Wazuh, Graylog | Splunk Cloud, Microsoft Sentinel |
| Ticketing/Workflow | Findings → remediation tracking | Jira (self-hosted Data Center) | Jira Cloud, ServiceNow |

### 2.2 Sizing Guidance

**Small team / single client (up to ~20 repos, <50 pipeline runs/day)**
- 1x CI/CD runner VM: 4 vCPU / 16GB RAM / 100GB SSD (scales horizontally by adding runners)
- 1x SonarQube or scanning server: 4 vCPU / 8GB RAM / 50GB SSD (PostgreSQL backend)
- 1x Vault instance: 2 vCPU / 4GB RAM (HA needs 3+ nodes with Raft/Consul backend)
- Container registry: 2 vCPU / 8GB RAM / storage sized to image retention policy (start 200GB)
- ELK/Wazuh single-node: 4 vCPU / 16GB RAM / 200GB+ SSD (log retention dependent)

**Enterprise / multi-client (100+ repos, high pipeline concurrency)**
- CI/CD runners: auto-scaling pool (Kubernetes-based runners recommended — e.g., GitLab Kubernetes executor or GitHub Actions self-hosted runner scale sets)
- SonarQube: dedicated cluster mode (Enterprise/DCE edition) with load balancer
- Vault: HA cluster, 3-5 nodes, integrated with cloud KMS for auto-unseal
- Registry: Harbor HA deployment with S3-compatible backend storage
- SIEM: distributed Elastic cluster (hot/warm/cold tiering) or Splunk indexer cluster
- Dedicated network segment/VLAN for security tooling, isolated from general dev network

### 2.3 Network & Access Considerations
- Scanning tools (SAST/SCA servers, registries) sit behind a **private network segment**; CI runners reach them via internal DNS, not public internet
- **Egress control**: CI runners typically need outbound access to package registries (npm, PyPI, Maven Central), the container registry, and the git host — nothing else. Lock this down with an egress proxy/allowlist
- **Runner isolation**: use ephemeral/containerized runners (spun up per job, destroyed after) to prevent cross-build contamination and secret leakage between pipeline runs
- **Air-gapped/regulated environments**: mirror package registries internally (Nexus/Artifactory as pull-through cache), host scanning tool vulnerability DBs on internal update mirrors

---

## 3. Full SDLC Stages — Where Security Integrates

```
1. PLAN  →  2. CODE  →  3. BUILD  →  4. TEST  →  5. RELEASE  →  6. DEPLOY  →  7. OPERATE  →  8. MONITOR/RESPOND
   │            │           │           │            │              │             │                │
   ▼            ▼           ▼           ▼            ▼              ▼             ▼                ▼
Threat      Pre-commit   SAST/SCA/   DAST/IAST/   Image scan,   Policy gate  Runtime       SIEM/SOAR,
Modeling,   hooks,       Secrets     API sec      SBOM,         (OPA/        protection    incident
Security    IDE          scan,       testing,     sign          Kyverno),   (Falco/CWPP),  response,
Reqs        security     Unit sec    Fuzzing,     artifact,     admission   CSPM           patch mgmt
            plugins      tests       Pen test     IaC scan      control     continuous
                                                                              compliance
```

### Stage-by-Stage Detail

**1. Plan / Requirements**
- Security integration: define data classification, compliance scope (CIS/PCI/HIPAA/etc.), abuse-case requirements alongside functional requirements
- Output: Security requirements doc, risk tier assignment for the app/service

**2. Design**
- Security integration: threat modeling before a single line of code is written
- Tools: Microsoft Threat Modeling Tool, OWASP Threat Dragon, IriusRisk
- Detects: design-level flaws (missing auth boundary, unencrypted data flow, trust boundary violations) — cheapest place to fix issues

**3. Code (Development)**
- Security integration: pre-commit hooks, IDE plugins, secure coding standards, peer review checklists
- Tools: GitLeaks/detect-secrets (pre-commit), SonarLint/Semgrep IDE plugin
- Detects: hardcoded secrets before they're ever committed, common insecure patterns in real-time as the developer types

**4. Build**
- Security integration: automated gates in CI the moment code is pushed
- Tools: SAST (Semgrep/SonarQube/Checkmarx), SCA (Snyk/Dependency-Check), secrets scan (GitLeaks in CI as a backstop), license compliance check
- Detects: injection flaws, insecure deserialization, known-vulnerable dependencies (CVEs), license violations (GPL contamination in proprietary code), leaked credentials that slipped past pre-commit

**5. Test**
- Security integration: dynamic testing against a running instance
- Tools: DAST (OWASP ZAP/Burp Suite), IAST (Contrast Security), API security testing (42Crunch), fuzzing (AFL, OSS-Fuzz)
- Detects: runtime issues invisible to static analysis — broken auth, session management flaws, SSRF, business logic abuse, XXE, insecure API endpoints

**6. Release / Package**
- Security integration: everything that ships gets scanned and provably attested
- Tools: Container image scan (Trivy/Grype), IaC scan (Checkov/tfsec), SBOM generation (Syft), artifact signing (Cosign)
- Detects: vulnerable OS packages in the base image, misconfigured infrastructure definitions (public S3 buckets, open security groups, missing encryption), unsigned/tampered artifacts

**7. Deploy**
- Security integration: policy gate before anything reaches a cluster/environment
- Tools: OPA/Gatekeeper, Kyverno admission controllers
- Detects: attempts to deploy unsigned images, privileged containers, missing resource limits, non-compliant workloads — blocks at the Kubernetes API server level

**8. Operate / Monitor / Respond**
- Security integration: continuous runtime visibility and posture management
- Tools: Falco/Sysdig (runtime container security), CSPM (Wiz/Prisma Cloud), SIEM (Splunk/Sentinel/Wazuh), SOAR (Cortex XSOAR)
- Detects: live exploitation attempts, privilege escalation, cryptomining processes, cloud misconfiguration drift, anomalous network behavior — triggers automated or human incident response

---

## 4. Master Tool Matrix — Purpose & Detection

| Category | Tool Examples | Purpose | What It Identifies | Integration Point |
|---|---|---|---|---|
| **Threat Modeling** | OWASP Threat Dragon, IriusRisk, MS TMT | Model attack surface before build | Design flaws, missing controls, trust boundary gaps | Design phase, pre-code |
| **Pre-commit Secrets** | GitLeaks, detect-secrets, git-secrets | Stop secrets before commit | API keys, passwords, tokens, private keys in diffs | Git hook (local, pre-push) |
| **SAST** | Semgrep, SonarQube, Checkmarx, Veracode | Analyze source without executing | SQLi, XSS, insecure crypto, hardcoded secrets, injection flaws, code smells | CI, on every PR/push |
| **SCA** | Snyk, OWASP Dependency-Check, Black Duck | Analyze third-party dependencies | Known CVEs in libraries, outdated packages, license risk (GPL/AGPL exposure) | CI, on every build |
| **IAST** | Contrast Security, Seeker | Instrumented runtime + static hybrid | Real exploitable data-flow vulnerabilities with lower false positives | Test environment, agent-based |
| **DAST** | OWASP ZAP, Burp Suite, Invicti | Black-box test of running app | Broken auth, session flaws, SSRF, XXE, misconfig headers, injection at runtime | Staging, post-deploy in pipeline |
| **API Security Testing** | 42Crunch, Salt Security, Postman | Validate API contracts and behavior | Broken object-level auth (BOLA), excessive data exposure, rate-limit gaps (OWASP API Top 10) | CI/CD + runtime API gateway |
| **Fuzzing** | AFL++, OSS-Fuzz, libFuzzer | Feed malformed input to find crashes | Memory corruption, buffer overflows, unhandled exceptions, DoS conditions | Build/test, especially C/C++/Rust/Go |
| **Container Image Scan** | Trivy, Grype, Docker Scout | Scan image layers | OS package CVEs, embedded secrets, misconfigured Dockerfile, malware signatures | CI post-build + registry scan-on-push |
| **IaC Scan** | Checkov, tfsec, Terrascan, KICS | Scan infra definitions pre-deploy | Public storage buckets, open security groups, missing encryption, over-privileged IAM roles | CI on `terraform plan`, PR check |
| **SBOM Generation** | Syft, CycloneDX, SPDX tools | Produce full component inventory | Complete dependency tree for vulnerability/license tracking and compliance reporting | Build/release stage |
| **Artifact Signing** | Cosign (Sigstore), Notary v2 | Cryptographically sign builds | Tampering, supply-chain injection, unauthorized artifact substitution | Release stage, verified at deploy gate |
| **Policy-as-Code / Admission Control** | OPA/Gatekeeper, Kyverno | Enforce policy at deploy time | Privileged containers, missing signatures, non-compliant resource specs, banned images | Kubernetes admission controller |
| **Kubernetes Benchmarking** | kube-bench, kube-hunter | Validate cluster hardening | CIS Kubernetes Benchmark violations, exposed attack surface, weak RBAC | Scheduled + CI for manifest changes |
| **CSPM** | Wiz, Prisma Cloud, Defender for Cloud, AWS Security Hub | Continuously audit live cloud config | Misconfigurations vs CIS/NIST benchmarks, drift from IaC baseline, exposed resources | Continuous, cloud API integration |
| **CWPP / Runtime Container Security** | Falco, Sysdig Secure, Aqua | Monitor running workloads | Anomalous syscalls, privilege escalation, crypto-mining, reverse shells, container escape attempts | Runtime, in-cluster agent/daemonset |
| **Secrets Management** | HashiCorp Vault, AWS Secrets Manager, Azure Key Vault | Centralize and rotate credentials | Replaces hardcoded secrets; provides audit trail of secret access | App runtime + pipeline injection |
| **SIEM** | Splunk, Microsoft Sentinel, Elastic Security, Wazuh | Aggregate and correlate security events | Multi-source attack patterns, lateral movement, brute force, log tampering | Continuous, all layers feed in |
| **SOAR** | Cortex XSOAR, Splunk SOAR | Automate incident response | N/A (orchestration layer) — executes playbooks: isolate host, revoke token, notify | Triggered by SIEM alert |
| **Vulnerability Management** | Tenable.io, Qualys, Rapid7 InsightVM | Track and prioritize all findings org-wide | Aggregated risk view across SAST/DAST/SCA/CSPM findings with EPSS/CVSS prioritization | Continuous, ticketing integration |

---

## 5. Compliance Automation Layer (ties to CIS benchmark work)

| Framework | Automated By | Evidence Produced |
|---|---|---|
| CIS Benchmarks (OS/Cloud/K8s) | kube-bench, Checkov (CIS AWS/Azure/GCP rulesets), CIS-CAT Pro, custom PowerShell/Python scripts (e.g. FortiGate audit) | Pass/Fail per control, exportable to Excel/dashboard |
| NIST SSDF (SP 800-218) | Mapped 1:1 to the SDLC stages above | Pipeline gate logs as evidence of each SSDF practice |
| SOC 2 | Access logs (Vault), change mgmt (Jira + git history), scan reports | Auditor-ready evidence trail without manual collection |
| PCI-DSS 4.0 | DAST scan reports, network segmentation scans, WAF logs | Quarterly ASV scan equivalent, continuous instead of annual |
| SLSA (Supply Chain) | SBOM (Syft) + signing (Cosign) + provenance attestation | Verifiable build provenance level 2-3 |

---

## 6. Master Reference Architecture Diagram (text form)

```
┌─────────────────────────────────────────────────────────────────────┐
│  DEVELOPER WORKSTATION                                                │
│  IDE plugins (SAST) → pre-commit hooks (secrets) → git push          │
└───────────────────────────────┬───────────────────────────────────────┘
                                 │ webhook
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│  CI/CD ORCHESTRATOR (Jenkins / GitHub Actions / GitLab CI)            │
│  ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌─────────────┐  │
│  │  SAST   │ │  SCA    │ │ Secrets  │ │ IaC Scan  │ │ Image Build │  │
│  └─────────┘ └─────────┘ └──────────┘ └───────────┘ └──────┬──────┘  │
│                                                              ▼         │
│                                                     ┌─────────────┐   │
│                                                     │ Image Scan  │   │
│                                                     │ + Sign+SBOM │   │
│                                                     └──────┬──────┘   │
└────────────────────────────────────────────────────────────┼─────────┘
                                                               ▼
                                              ┌───────────────────────┐
                                              │ Container Registry     │
                                              │ (Harbor/ECR) - rescan  │
                                              └───────────┬────────────┘
                                                           ▼
                                              ┌───────────────────────┐
                                              │ Staging Deploy → DAST  │
                                              └───────────┬────────────┘
                                                           ▼
                                              ┌───────────────────────┐
                                              │ Policy Gate (OPA/      │
                                              │ Kyverno admission)     │
                                              └───────────┬────────────┘
                                                           ▼
                                              ┌───────────────────────┐
                                              │ Production Cluster     │
                                              │ + Falco (runtime)      │
                                              └───────────┬────────────┘
                                                           ▼
                              ┌────────────────────────────────────────┐
                              │ CSPM (cloud) + SIEM (logs) + SOAR       │
                              │ → Jira/ServiceNow ticket → remediation  │
                              └────────────────────────────────────────┘
```

---

## 7. Quick Reference — "Which Tool Catches This?"

| Vulnerability Type | Caught By |
|---|---|
| Hardcoded API key in code | Secrets scan (GitLeaks) |
| SQL injection | SAST |
| Vulnerable npm/pip package (known CVE) | SCA |
| Broken authentication at runtime | DAST / IAST |
| Public S3 bucket | IaC scan (Checkov) / CSPM |
| Vulnerable OS package in container | Image scan (Trivy) |
| Privileged container deployed | Admission control (Kyverno) |
| Container escape attempt at runtime | CWPP (Falco) |
| Cloud config drift from baseline | CSPM |
| Tampered/unsigned artifact | Cosign verification at deploy gate |
| API returning excessive data | API security testing |
| Weak K8s RBAC | kube-bench |
| Multi-stage attack across systems | SIEM correlation |

---

*This document is the master reference — update it as tools, stages, or client-specific requirements evolve. Version and date every major revision in git history rather than maintaining separate copies.*
