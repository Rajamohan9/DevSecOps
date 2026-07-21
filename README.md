# DevSecOps & Secure SDLC — Master Reference

Living knowledge base and toolkit for leading DevSecOps / Secure SDLC engagements — covering strategy, tooling, CI/CD pipeline configs, IaC and container security policy, and compliance automation (CIS, NIST, SOC2, ISO27001).

This repo is the single source of truth I reuse and extend across client engagements. Anything reusable — playbooks, pipeline YAML, scripts, policy-as-code, assessment templates — lands here rather than living in one-off project folders.

## Structure

```
├── docs/
│   ├── DevSecOps_SecureSDLC_Playbook.md   # master strategy & tooling reference
│   ├── compliance-mapping/                # CIS / NIST / SOC2 / ISO mapping notes
│   └── client-onboarding/                 # assessment templates, maturity scorecards
│
├── pipelines/
│   ├── github-actions/                    # reusable CI/CD workflow templates
│   ├── gitlab-ci/
│   └── jenkins/
│
├── policy-as-code/
│   ├── opa-rego/                          # OPA/Gatekeeper policies
│   └── kyverno/                           # Kyverno policies
│
├── iac-security/
│   ├── checkov-custom-policies/
│   └── terraform-baseline-modules/
│
├── container-security/
│   ├── trivy-configs/
│   └── dockerfile-hardening-templates/
│
├── scripts/
│   ├── cis-benchmark-automation/          # PowerShell/Python CIS audit scripts (e.g. FortiGate exide.ps1)
│   └── report-generation/                 # Excel/PDF reporting utilities
│
└── templates/
    ├── threat-model-templates/
    └── sow-proposal-templates/
```

## Purpose

- **Reusability** — don't rebuild pipeline gates or policy files from scratch per client
- **Version history** — track how policies and thresholds evolve as engagements mature
- **Consistency** — every client engagement starts from the same audited baseline
- **Evidence trail** — policy-as-code + pipeline configs double as audit evidence for compliance work

## Usage

Each client/project gets its own branch or fork-and-adapt from `main`. Anything genuinely reusable (a hardened Dockerfile template, a Checkov custom rule, a CI gate pattern) gets merged back into `main` after use.

## Status

🟢 Active — updated as engagements progress.
