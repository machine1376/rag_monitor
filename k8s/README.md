# RAG Monitor Kubernetes Deployment

Apply all manifests in order:
```bash
kubectl apply -f k8s/base-resources.yaml
kubectl apply -f k8s/rbac.yaml
kubectl apply -f k8s/cronjob-nightly.yaml
kubectl apply -f k8s/deployment.yaml  # optional for Streamlit UI
```
