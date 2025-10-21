# RAG Monitor Helm Chart

## Install

```bash
helm install rag-monitor ./helm   --set image.repository=ghcr.io/<OWNER>/<REPO>   --set image.tag=latest   --set secrets.SLACK_BOT_TOKEN=xoxb-...   --set secrets.OPENAI_API_KEY=sk-...   --set secrets.WANDB_API_KEY=...   --set config.ANOMALY_THRESHOLD=0.1   --set config.SLACK_CHANNEL="#rag-reports"
```

Upgrade:
```bash
helm upgrade rag-monitor ./helm
```

Uninstall:
```bash
helm uninstall rag-monitor
```
