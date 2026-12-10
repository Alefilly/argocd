# Argo CD demo

Lo stesso deployment di test (nginx non privilegiato + Service) in due formati:

| Cartella | Tipo | Namespace |
|---|---|---|
| `plain-manifests/` | YAML puri (Namespace, Deployment, Service) | `demo-plain` |
| `helm-chart/` | Helm chart `demo-app` | `demo-helm` |
| `argocd-apps/` | Application Argo CD che puntano alle due cartelle | `argocd` |

## Uso

```bash
kubectl apply -f argocd-apps/
```

Argo CD sincronizza le due app in automatico (`prune` + `selfHeal`).

## Idee per la demo

- **Self-heal**: `kubectl -n demo-plain scale deploy demo-app --replicas=5` → Argo CD lo riporta a 2.
- **GitOps**: cambia `replicaCount` in `helm-chart/values.yaml`, fai push e guarda il sync.
- **Prune**: elimina `plain-manifests/service.yaml` dal repo → il Service sparisce dal cluster.

## Test locali

```bash
kubectl apply --dry-run=client -f plain-manifests/
helm lint helm-chart
helm template demo-app helm-chart
```
