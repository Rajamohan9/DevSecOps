# AI DevSecOps — Master Reference
### Part A: AI-for-Security (AI-augmented DevSecOps tooling)
### Part B: Security-of-AI (MLSecOps — securing AI/ML systems themselves)

---

## How This File Is Split

Most "AI security" conversations collapse two very different problems into one term. This file keeps them separate, then shows where they intersect:

- **Part A — AI *for* Security**: using AI/ML to make existing DevSecOps tooling smarter (AI SAST, AI SOC copilots, AI threat modeling)
- **Part B — Security *of* AI**: your AI/ML systems (models, training pipelines, LLM apps, agents) are now part of your attack surface and need their own secure SDLC — this is commonly called **MLSecOps** or **AI Security**
- **Part C** — where they converge: securing an AI-powered DevSecOps pipeline, and integrating AI security into your existing CI/CD

---

# PART A — AI *for* Security (AI-Augmented DevSecOps)

## A1. Where AI Plugs Into Each SDLC Stage

| SDLC Stage | Traditional Tool | AI-Augmented Addition | What the AI Adds |
|---|---|---|---|
| Design | OWASP Threat Dragon, manual STRIDE | LLM-assisted threat modeling (Claude/GPT-class model fed architecture diagrams) | Fast first-draft threat enumeration; human validates and prioritizes |
| Code | Manual review, linters | GitHub Copilot (security-filtered), CodeRabbit, Copilot code review | Flags risky diffs (auth logic, crypto, SQL construction) inline on PRs |
| SAST | Semgrep, SonarQube, Checkmarx | Semgrep Assistant, GitHub Copilot Autofix, Snyk DeepCode AI | Generates ready-to-merge fix patches, not just findings; reduces false positives via ML-tuned rule confidence |
| SCA | Snyk, Dependency-Check | AI/EPSS-based exploitability scoring | Ranks thousands of CVEs by real-world exploit likelihood instead of raw CVSS, cutting remediation noise |
| DAST | OWASP ZAP, Burp Suite | AI-guided crawling/fuzzing (Burp AI-assisted scanning) | Better coverage of complex SPA/API flows that traditional crawlers miss |
| IaC/CSPM | Checkov, tfsec, Wiz, Prisma | AI attack-path graphing (Wiz Security Graph, Prisma AI) | Prioritizes remediation by actual exploit chain across misconfigs, not finding count |
| Pentest/Red Team | Manual pentest, Metasploit | AI-augmented red teaming (PyRIT, autonomous recon agents) | Speeds recon and initial exploitation path discovery; still needs human validation |
| Runtime | Falco, Sysdig (rule-based) | ML behavioral baselining (Sysdig, Datadog CSM, CrowdStrike) | Learns "normal" per workload, flags statistical deviation — catches novel/zero-day patterns rules miss |
| SIEM/SOC | Splunk, Sentinel, Elastic | AI copilots (Microsoft Security Copilot, Splunk AI Assistant, CrowdStrike Charlotte AI, Google Gemini in SecOps) | Correlates and summarizes multi-stage alert chains in natural language — cuts triage time, not detection engineering |
| Incident Response | SOAR playbooks | AI-drafted incident summaries and RCA drafts | Speeds report writing; human still owns judgment calls and containment decisions |

## A2. Honest Positioning (use this with clients)

AI in DevSecOps today is strongest at **noise reduction and triage acceleration** — not at replacing deterministic, auditable gates. Compliance and audit trails need reproducible pass/fail logic, so:

- **Keep deterministic**: SAST/SCA/IaC/image-scan pass-fail gates, signature verification, policy-as-code enforcement
- **Layer AI on top**: fix suggestions, prioritization, alert correlation, natural-language summarization, threat-model drafting

This distinction matters in a client SOW — sell AI as an **efficiency multiplier on top of the control framework**, not a replacement for it.

## A3. Tool Landscape (AI-for-Security)

| Category | Tools | Purpose |
|---|---|---|
| AI code review | GitHub Copilot code review, CodeRabbit, Qodo (CodiumAI) | AI first-pass PR risk commentary |
| AI SAST fix generation | GitHub Copilot Autofix, Semgrep Assistant, Snyk DeepCode AI | Auto-generate patch suggestions for findings |
| AI CVE prioritization | Snyk Priority Score, EPSS-integrated platforms (Nucleus Security, Vulcan Cyber) | Exploitability-based ranking over raw CVSS |
| AI CSPM/attack path | Wiz, Prisma Cloud, Orca Security | Graph-based attack path prioritization |
| AI SOC copilots | Microsoft Security Copilot, Splunk AI Assistant, CrowdStrike Charlotte AI, Google Gemini in Security Operations | Natural-language alert triage and correlation |
| AI red-teaming | PyRIT (Microsoft), Garak (LLM-focused, also useful for recon automation) | Automated adversarial testing assistance |
| AI runtime anomaly detection | Sysdig Secure, Datadog CSM, CrowdStrike Falcon | ML behavioral baselining per workload |

---

# PART B — Security *of* AI (MLSecOps)

## B1. Why This Is Now a Mandatory Track

Once a client has any of the following, they have AI-specific attack surface that traditional AppSec tooling doesn't cover: a model in production, an LLM-powered feature (chatbot, RAG, copilot), an AI agent with tool access, or a training pipeline consuming external/user data. This needs its own secure lifecycle — **MLSecOps** — layered onto the standard Secure SDLC.

## B2. The AI/ML Secure Lifecycle (Mirrors SDLC, AI-Specific Risks at Each Stage)

```
1. DATA COLLECTION → 2. DATA PREP/LABELING → 3. MODEL TRAINING → 4. MODEL VALIDATION →
5. MODEL PACKAGING/REGISTRY → 6. DEPLOYMENT/SERVING → 7. INFERENCE/RUNTIME → 8. MONITORING/RETRAINING
```

| Stage | AI-Specific Risk | Security Control |
|---|---|---|
| Data Collection | Poisoned/malicious training data, PII leakage into datasets | Data provenance tracking, source validation, PII scanning (Presidio, private data detection) |
| Data Prep/Labeling | Label poisoning, insecure data pipelines, third-party labeling vendor risk | Access control on data pipelines, vendor security review, data versioning (DVC) with integrity checks |
| Model Training | Backdoored pretrained models, dependency risk in training frameworks, training data exfiltration | Scan pretrained/base models before use (ModelScan), pin/verify training framework versions, isolate training environments |
| Model Validation | Adversarial robustness gaps, undetected bias/fairness issues, insufficient red-teaming | Adversarial testing (ART - Adversarial Robustness Toolbox), bias audits, red-team evaluation before promotion |
| Model Packaging/Registry | Insecure serialization (pickle RCE), unsigned model artifacts, missing model lineage | ModelScan / Fickling to detect malicious pickle files, sign models (Cosign-for-models pattern), MLflow model registry with access control |
| Deployment/Serving | Overly permissive model API, missing rate limiting, exposed model endpoints | API gateway in front of inference endpoint, auth + rate limiting, network segmentation for model-serving infra |
| Inference/Runtime | Prompt injection, jailbreaks, insecure output handling, excessive agency (agentic tool misuse), sensitive data leakage in responses | LLM guardrails (see B4), output filtering, human-in-the-loop for high-risk agent actions |
| Monitoring/Retraining | Model drift undetected, data poisoning via feedback loop, no anomaly detection on inference patterns | Drift monitoring (Evidently AI, WhyLabs), anomalous query pattern detection, periodic re-evaluation against adversarial test suite |

## B3. Governing Frameworks (cite these with clients — they carry real weight)

| Framework | Covers | Use For |
|---|---|---|
| **OWASP Top 10 for LLM Applications** | Prompt injection, insecure output handling, training data poisoning, model DoS, supply chain vulnerabilities, sensitive info disclosure, insecure plugin/tool design, excessive agency, overreliance, model theft | Baseline checklist for any LLM-powered feature |
| **OWASP Machine Learning Security Top 10** | Adversarial examples, data poisoning, model inversion, membership inference, model theft, transfer learning attacks, supply chain attacks | Baseline for traditional/classical ML models |
| **MITRE ATLAS** (Adversarial Threat Landscape for AI Systems) | Real-world adversary TTPs against AI systems, mapped like ATT&CK | Threat modeling for AI systems, red-team scenario design |
| **NIST AI Risk Management Framework (AI RMF)** | Govern/Map/Measure/Manage lifecycle for AI risk | Enterprise AI governance program structure |
| **ISO/IEC 42001** | AI management system standard (like ISO 27001, but for AI) | Formal AI governance certification target |
| **EU AI Act** | Risk-tiered regulatory obligations (unacceptable/high/limited/minimal risk AI systems) | Compliance scoping for clients operating in/serving the EU |

## B4. LLM/Agentic AI-Specific Risks — Detail

### Prompt Injection (OWASP LLM01)
- **Direct**: user directly instructs the model to ignore its system prompt/guardrails
- **Indirect**: malicious instructions embedded in content the model retrieves (a poisoned webpage, document, or email the model reads via RAG or a tool call) — this is the higher-risk variant in agentic systems
- **Mitigation**: input/output filtering (Lakera Guard, LLM Guard, Prompt Guard), privilege separation between the model and the actions it can take, treating all retrieved content as untrusted input

### Insecure Output Handling (OWASP LLM02)
- Model output passed unsanitized into a shell, SQL query, or rendered HTML → classic injection, just with an LLM as the new untrusted input source
- **Mitigation**: treat LLM output exactly like user input — sanitize/validate before it touches a downstream system

### Excessive Agency (OWASP LLM08)
- An agent with tool access (send email, execute code, make payments, call APIs) doing more than the task requires because guardrails on tool scope are too loose
- **Mitigation**: least-privilege tool grants per agent, human-in-the-loop approval gates for high-impact actions, hard action allowlists rather than trusting the model's judgment

### Model Theft / Extraction (OWASP LLM10 / ML Top 10)
- Attacker repeatedly queries a model API to reconstruct a functional copy or extract training data
- **Mitigation**: rate limiting, query pattern anomaly detection, output watermarking, legal/ToS controls

### Training Data Poisoning
- Attacker contributes malicious data into a dataset the model is later trained/fine-tuned on (public dataset contamination, poisoned RLHF feedback)
- **Mitigation**: dataset provenance tracking, anomaly detection on training data distribution, isolated fine-tuning environments

### Supply Chain (Pretrained Models)
- Malicious code embedded in a Hugging Face model's pickle file (`.pt`/`.pkl` deserialization = arbitrary code execution on load) — this is a real, actively exploited vector, not theoretical
- **Mitigation**: scan every third-party model before loading (ModelScan, Fickling, Hugging Face's built-in scanning), prefer `safetensors` format over pickle, pin model revisions/hashes

## B5. MLSecOps Tool Matrix

| Category | Tools | Purpose | What It Detects |
|---|---|---|---|
| Model file scanning | ModelScan (Protect AI), Fickling, Hugging Face Safetensors scanner | Scan model files before load | Malicious pickle deserialization payloads (RCE), unsafe custom layers |
| LLM red-teaming / adversarial testing | Garak (NVIDIA), PyRIT (Microsoft), Giskard | Automated adversarial probing of LLM/ML models | Jailbreak susceptibility, prompt injection surface, toxic/harmful output generation, data leakage |
| LLM guardrails / firewalls | NeMo Guardrails (NVIDIA), Lakera Guard, LLM Guard, Prompt Guard (Meta) | Runtime input/output filtering | Prompt injection attempts, PII in outputs, toxic content, jailbreak patterns |
| Adversarial robustness (classical ML) | ART - Adversarial Robustness Toolbox (IBM), CleverHans | Test model robustness against adversarial perturbation | Evasion attacks, model fragility to crafted inputs |
| AI-BOM / ML-BOM generation | CycloneDX ML-BOM extension, Manifest, OWASP CycloneDX for AI | Inventory models, datasets, and dependencies | Full AI supply chain visibility — analogous to SBOM for software |
| Drift/anomaly monitoring | Evidently AI, WhyLabs, Arize AI, Fiddler | Monitor model behavior in production | Data drift, concept drift, anomalous inference patterns, silent model degradation |
| PII/data leakage scanning | Microsoft Presidio, Nightfall AI | Scan datasets and model outputs | PII/PHI in training data or LLM responses |
| Bias/fairness auditing | Fairlearn, AI Fairness 360 (IBM) | Evaluate model fairness | Disparate impact across protected groups |
| Model access governance | MLflow (with RBAC), Kubeflow (with RBAC), Protect AI Guardian | Secure the model registry/pipeline | Unauthorized model access, missing lineage, unsigned/unapproved model promotion |

## B6. Integrating MLSecOps Into CI/CD (Concrete Pipeline Addition)

```yaml
# Additional CI stage for any repo containing model training/serving code
ml-security-scan:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - name: Scan pretrained/base models before use
      run: |
        pip install modelscan --break-system-packages
        modelscan -p ./models/base-model.pt

    - name: Generate AI-BOM
      run: |
        # inventory of models, datasets, and ML dependencies
        cyclonedx-py --format json -o ai-bom.json .

    - name: LLM red-team scan (if serving an LLM endpoint)
      run: |
        pip install garak --break-system-packages
        garak --model_type rest --model_name staging-llm-endpoint \
          --probes promptinject,leakreplay,malwaregen

    - name: PII scan on training data sample
      run: |
        pip install presidio-analyzer --break-system-packages
        python scripts/scan_training_data_pii.py --sample data/train_sample.csv

    - name: Guardrail config validation
      run: |
        # verify NeMo Guardrails / Lakera Guard config is present and enforced
        # before promoting an LLM-serving deployment
        python scripts/verify_guardrail_config.py --config guardrails/config.yaml
```

---

# PART C — Where They Converge

## C1. Securing the AI Tools *Inside* Your DevSecOps Pipeline

If you deploy Copilot, an AI SOC copilot, or an internal LLM-based tool as part of the pipeline itself, that tool is now also subject to Part B risks:

- **Copilot/AI code assistants**: risk of suggesting insecure code patterns (mitigate: security-filtered completions, mandatory human review, SAST as final backstop regardless of AI-suggested or human-written code)
- **AI SOC copilots**: risk of prompt injection via malicious log content or attacker-crafted alert text designed to manipulate the copilot's summary/response (mitigate: treat log/alert content as untrusted input to the LLM, same as any other prompt-injection surface)
- **Internal RAG-based security chatbots** (e.g., "ask the compliance bot about our CIS controls"): risk of leaking sensitive internal documents to unauthorized users if RAG retrieval doesn't respect document-level access control (mitigate: enforce the same RBAC on the vector store/retrieval layer as on the source documents)

## C2. One Combined Governance Checklist for a Client Engagement

1. **Inventory** — do you know every model, LLM integration, and AI agent in production? (Most clients don't — start here)
2. **AI-BOM** — generate a bill of materials for models/datasets, same discipline as SBOM for software
3. **Threat model each AI feature** — map against OWASP LLM Top 10 / ML Top 10 / MITRE ATLAS, not generic STRIDE alone
4. **Gate model promotion** — no model reaches production without: source scan (ModelScan), adversarial/red-team pass (Garak/PyRIT), guardrail config validated
5. **Runtime guardrails deployed** — input/output filtering on every LLM-facing endpoint, not just the customer-facing ones
6. **Monitor drift and abuse patterns** — treat model behavior monitoring as continuously as you treat SIEM log monitoring
7. **Governance mapping** — document alignment to NIST AI RMF / ISO 42001 / EU AI Act risk tier, especially if the client operates in a regulated industry

---

## Quick Reference — "Which AI Security Tool Catches This?"

| Risk | Caught By |
|---|---|
| Malicious pickle file in downloaded model | ModelScan / Fickling |
| Prompt injection via user input | LLM Guard / Lakera Guard / NeMo Guardrails |
| Indirect prompt injection via RAG-retrieved document | Guardrails + treating retrieved content as untrusted |
| Agent taking an unintended high-impact action | Excessive-agency controls — tool allowlists, human-in-loop gates |
| Model leaking training data on repeated query | Rate limiting + Garak/PyRIT extraction testing |
| PII embedded in training dataset | Presidio / Nightfall AI scan |
| Model drift causing silent accuracy degradation | Evidently AI / WhyLabs / Arize monitoring |
| Biased model output across demographic groups | Fairlearn / AI Fairness 360 audit |
| Unauthorized access to model registry | MLflow/Kubeflow RBAC + Protect AI Guardian |
| AI code assistant suggesting vulnerable code | Security-filtered Copilot + mandatory SAST regardless of code origin |

---

*This file is deliberately separated from the general DevSecOps master reference — AI security is its own discipline with its own OWASP list, its own MITRE matrix, and its own regulatory framework (EU AI Act, NIST AI RMF). Treat it as an add-on track layered onto the standard Secure SDLC, not a replacement for it.*
