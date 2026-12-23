# Step 6: One ApplicationSet for all three environments

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Replace three Application files with one ApplicationSet.

## What I did (workflow)

1. Delete the three Step 5 applications with `--cascade` so their resources and AWS load balancers are removed first.
2. Write `applicationsets/petapp.yaml` with a list generator (dev, staging, prod) and a `templatePatch`: dev and staging auto-sync, prod manual.
3. Test with `--dry-run=server`, then apply. Argo CD creates the 3 apps.
4. Sync prod by hand. Delete a child app on purpose and watch the ApplicationSet create it again.

## Commands (in order)

**Remove the old apps**

```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete petapp-dev --cascade -y
argocd app delete petapp-staging --cascade -y
argocd app delete petapp-prod --cascade -y
kubectl get applications -n argocd
kubectl get svc -A | grep LoadBalancer
```

**The ApplicationSet**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: petapp
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - list:
        elements:
          - env: dev
            autoSync: "true"
          - env: staging
            autoSync: "true"
          - env: prod
            autoSync: "false"
  template:
    metadata:
      name: 'petapp-{{.env}}'
      finalizers:
        - resources-finalizer.argocd.argoproj.io
    spec:
      project: default
      source:
        repoURL: https://github.com/Jhansi-112/eks-argocd-gitops.git
        targetRevision: main
        path: 'kustomize/petapp/overlays/{{.env}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'petapp-{{.env}}'
      syncPolicy:
        syncOptions:
          - CreateNamespace=true
  templatePatch: |
    {{- if eq .autoSync "true" }}
    spec:
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    {{- end }}
```

**Test, push, apply**

```bash
wc -l applicationsets/petapp.yaml
kubectl apply --dry-run=server -f applicationsets/petapp.yaml
git add applicationsets/
git commit -m "add petapp ApplicationSet for dev, staging and prod"
git push
kubectl apply -f applicationsets/petapp.yaml
kubectl get applicationset -n argocd
kubectl get applications -n argocd
```

**Sync prod and try deleting a child**

```bash
argocd app sync petapp-prod
kubectl get applications -n argocd
kubectl delete application petapp-dev -n argocd
kubectl get applications -n argocd
```

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![File check and server dry run.](../screenshots/step-06/01-applicationset-dry-run.png)

*File check and server dry run.*

![`applicationset ... created` and three apps appear. Prod is `OutOfSync` / `Missing`.](../screenshots/step-06/02-applicationset-creates-three-apps.png)

*`applicationset ... created` and three apps appear. Prod is `OutOfSync` / `Missing`.*

![`argocd app sync petapp-prod`.](../screenshots/step-06/03-sync-prod-by-hand.png)

*`argocd app sync petapp-prod`.*

![I delete `petapp-dev`. About a second later the ApplicationSet creates it again.](../screenshots/step-06/04-delete-dev-app-by-hand.png)

*I delete `petapp-dev`. About a second later the ApplicationSet creates it again.*

![UI: all three apps `Healthy` and `Synced`.](../screenshots/step-06/05-all-apps-healthy.png)

*UI: all three apps `Healthy` and `Synced`.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| Name clash with the old Step 5 apps | Same names as the ApplicationSet children. | Deleted the old apps first with `--cascade`, which also removes the AWS load balancers. |
| `broken pipe` lines in the port-forward terminal | Port-forward noise. | Not an error. |
| Deleted child app comes back | The ApplicationSet owns it. | Expected. To remove an environment, remove it from the generator list in Git. |

## Result

One file controls all environments. Dev and staging auto-sync. Prod stays manual.

**Next:** [Step 7](step-07-applicationset.md)
