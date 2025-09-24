# pss-argocd-apps

## Install ArgoCD

```bash
helm upgrade --install \
	argocd argo-cd \
	--repo https://argoproj.github.io/argo-helm \
	--create-namespace \
	--namespace argocd \
	--wait
```
