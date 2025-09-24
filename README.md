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

## First Apply of ArgoCD App of Apps

```bash
kubectl apply -f clusters/pss
```
