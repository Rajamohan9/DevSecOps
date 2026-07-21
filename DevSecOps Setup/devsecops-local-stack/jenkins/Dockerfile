FROM jenkins/jenkins:lts-jdk17

USER root

# ------------------------------------------------------------------------------
# Base packages + Docker CLI (Jenkins builds/scans images via the mounted
# docker.sock from the host — Jenkins itself does not run Docker-in-Docker)
# ------------------------------------------------------------------------------
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    unzip \
    git \
    python3 \
    python3-pip \
    gnupg \
    lsb-release \
    ca-certificates \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
    && chmod a+r /etc/apt/keyrings/docker.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" \
       > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y docker-ce-cli \
    && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------------------------------
# Security tools baked into the Jenkins controller image
# ------------------------------------------------------------------------------

# Trivy — container image + IaC scanning
RUN curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | \
    sh -s -- -b /usr/local/bin v0.55.0

# Semgrep — SAST
RUN pip3 install --break-system-packages semgrep

# Checkov — IaC scanning (Terraform/CloudFormation/Kubernetes/Helm)
RUN pip3 install --break-system-packages checkov

# GitLeaks — secrets scanning
RUN curl -sSL https://github.com/gitleaks/gitleaks/releases/download/v8.21.0/gitleaks_8.21.0_linux_x64.tar.gz \
    -o /tmp/gitleaks.tar.gz \
    && tar -xzf /tmp/gitleaks.tar.gz -C /usr/local/bin gitleaks \
    && rm /tmp/gitleaks.tar.gz

# Syft — SBOM generation
RUN curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

# Grype — secondary vulnerability scanner (defense in depth alongside Trivy)
RUN curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin

# Cosign — artifact/image signing
RUN curl -sSL -o /usr/local/bin/cosign \
    https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 \
    && chmod +x /usr/local/bin/cosign

USER jenkins

# ------------------------------------------------------------------------------
# Jenkins plugins — installed at build time via plugins.txt
# ------------------------------------------------------------------------------
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
