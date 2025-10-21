# RAG Monitoring System – Kubernetes + Helm + GitHub Actions

## Overview

This project provides a **RAG (Red-Amber-Green) Monitoring System** deployed on **Kubernetes** using **Helm**, with full **GitHub Actions CI/CD automation**.

Features:

- Nightly RAG monitoring CronJob  
- Optional Streamlit UI for visualization  
- GitHub Actions CI/CD:
  - Helm chart linting & chart-testing
  - Docker image build & push to GitHub Container Registry (GHCR)
  - Automated Helm deployment to Kubernetes
- Secrets management via GitHub Actions

---

## Prerequisites

- Kubernetes cluster (any cloud or on-prem)  
- `kubectl` installed locally (for manual operations)  
- GitHub repository with **GitHub Actions enabled**  
- Helm 3 installed locally (for testing or manual deploys)  
- GitHub Secrets set:
  - `KUBE_CONFIG_DATA` → base64-encoded kubeconfig  
  - `IMAGE_REPO` → Docker image repository (e.g., `ghcr.io/<OWNER>/<REPO>`)  
  - `SLACK_BOT_TOKEN` → Slack bot token  
  - `OPENAI_API_KEY` → OpenAI API key  
  - `WANDB_API_KEY` → W&B API key  
  - `ANOMALY_THRESHOLD` → e.g., `0.10`  
  - `SLACK_CHANNEL` → Slack channel name (e.g., `#rag-reports`)

---

## Project Structure

```
rag_monitor_full_ci_cd/
├── k8s/                        # Kubernetes manifests
├── helm/                       # Helm chart
├── .github/workflows/           # GitHub Actions CI/CD pipeline
│   └── helm-ci-cd.yml
├── ct.yaml                       # Chart-testing configuration
├── .ct-lint.yaml                 # Chart linting rules
├── README.md
```
---

## Local Helm Commands

### Lint chart
```bash
helm lint ./helm
```

### Dry-run deployment
```bash
helm upgrade --install rag-monitor ./helm   --namespace rag-monitor   --create-namespace   --set image.repository=ghcr.io/<OWNER>/<REPO>   --set image.tag=latest   --set secrets.SLACK_BOT_TOKEN=<TOKEN>   --set secrets.OPENAI_API_KEY=<KEY>   --set secrets.WANDB_API_KEY=<KEY>   --set config.SLACK_CHANNEL="#rag-reports"   --dry-run
```

### Full deployment
```bash
helm upgrade --install rag-monitor ./helm   --namespace rag-monitor   --create-namespace   --wait   --set image.repository=ghcr.io/<OWNER>/<REPO>   --set image.tag=latest
```

---

## GitHub Actions CI/CD

### Workflow: `.github/workflows/helm-ci-cd.yml`
- Runs on **push/PR** to `main` or `dev`  
- **Lint & chart-test** Helm charts  
- **Build & push Docker image** to GHCR  
- **Deploy Helm chart** to Kubernetes cluster  
- Only deploys from `main` branch  

### Running manually
Trigger workflow via GitHub Actions → **Run workflow** → select branch and click **Run workflow**.

---

## Chart Testing

- `ct.yaml` defines which charts to lint/test  
- `.ct-lint.yaml` contains additional lint rules  
- Run locally:
```bash
ct lint --config ct.yaml
```

---

## Updating Secrets

If you update secrets in GitHub:

```bash
kubectl -n rag-monitor create secret generic rag-monitor-secret   --from-literal=SLACK_BOT_TOKEN="${SLACK_BOT_TOKEN}"   --from-literal=WANDB_API_KEY="${WANDB_API_KEY}"   --from-literal=OPENAI_API_KEY="${OPENAI_API_KEY}"   --from-literal=ANOMALY_THRESHOLD="${ANOMALY_THRESHOLD}"   --from-literal=SLACK_CHANNEL="${SLACK_CHANNEL}"   --dry-run=client -o yaml | kubectl apply -f -
```

---

## Notes

- **UI Deployment**: Toggle `ui.enabled: true|false` in `values.yaml`  
- **Resource Config**: Adjust CPU/memory limits in `values.yaml`  
- **Docker Image**: Built automatically using commit SHA tags for traceability  
