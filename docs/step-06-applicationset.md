# Step 6: ApplicationSet (one file, three environments)

Jira: EAG-8
Project: eks-argocd-gitops
Date: 10-12-2026

## 1. Goal
Replace the 3 separate Argo CD application files (dev, staging, prod) with ONE ApplicationSet file:
1. One file creates the 3 apps.
2. Dev and staging sync by themselves (auto-sync).
3. Prod stays manual.
4. Show that the ApplicationSet owns the apps.

## 2. Theory (plain words)
- **Problem:** in Step 5 I had 3 app files. For a 4th environment I would copy a 4th file. Files can drift apart and people forget to update one.
- **ApplicationSet** is one file that makes many Argo CD apps. It has two parts:
  - **Generator:** says what to make. Mine is a list: dev, staging, prod.
  - **Template:** the Application written once, with blanks like `{{.env}}`. Argo CD fills the blanks for each item.
- **Auto-sync only for dev and staging:** each list item has a flag `autoSync`. A `templatePatch` adds the `automated` block only when the flag is "true". Prod has "false", so it has no `automated` block and stays manual.
- **Owner:** the ApplicationSet owns its apps. If someone deletes an app, it is created again. If the ApplicationSet is deleted, its apps go too.
- **Finalizer** `resources-finalizer.argocd.argoproj.io`: when an app is deleted, its pods and load balancer are deleted too. Without it, they would stay behind and cost money.

## 3. What I did

### 6.1 Remove the 3 apps from Step 5
They had the same names as the new ones, so they would clash.
```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete petapp-dev --cascade -y
argocd app delete petapp-staging --cascade -y
argocd app delete petapp-prod --cascade -y
kubectl get applications -n argocd
kubectl get svc -A | grep LoadBalancer
```
- `--cascade` also deletes the pods and the load balancers.
- Result: `No resources found in argocd namespace`, and no LoadBalancer service.
- A plain `kubectl delete application` does not remove the pods and load balancers, because these apps had no finalizer.

### 6.2 Write the ApplicationSet file
File: `applicationsets/petapp.yaml` (42 lines)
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
What each part does:
- `goTemplate: true`: lets me use `{{.env}}` blanks. `missingkey=error` stops the file if a blank has no value.
- `generators > list`: the 3 environments and their `autoSync` flag.
- `template`: one Application. The name, folder and namespace come from `env`.
- `path: kustomize/petapp/overlays/{{.env}}`: uses my Step 5 overlays. Nothing else had to change.
- `templatePatch`: adds `automated` (prune and selfHeal) only for dev and staging.

Check without creating anything:
```bash
wc -l applicationsets/petapp.yaml
kubectl apply --dry-run=server -f applicationsets/petapp.yaml
```
Result: 42 lines, and `applicationset.argoproj.io/petapp created (server dry run)`.

### 6.3 Push to Git
```bash
git add applicationsets/
git commit -m "EAG-8: add petapp ApplicationSet for dev, staging and prod"
git push
```
Commit `9d0e0ea`.

### 6.4 Create it in the cluster
```bash
kubectl apply -f applicationsets/petapp.yaml
kubectl get applicationset -n argocd
kubectl get applications -n argocd
kubectl describe applicationset petapp -n argocd | tail -20
```
- The ApplicationSet created the 3 apps at the same moment (Events: `created Application "petapp-dev"`, `"petapp-prod"`, `"petapp-staging"`). Resources Count: 3.
- First dev and staging were Progressing. After 1 to 2 minutes: Synced and Healthy.
- `petapp-prod`: OutOfSync and Missing. This is correct, prod is manual.

### 6.5 Deploy prod by hand
```bash
argocd app sync petapp-prod
kubectl get applications -n argocd
kubectl get pods -A | grep petapp
```
- The output showed `Sync Policy: Manual` for prod, and the sync used commit `9d0e0ea`.
- Result: all 3 apps Synced and Healthy. Pods: dev 1, staging 2, prod 3, all Running.
- The Argo CD browser page showed the 3 apps, all green.

### 6.6 Proof: the ApplicationSet owns the apps
```bash
kubectl delete application petapp-dev -n argocd
kubectl get applications -n argocd
kubectl get pods -A | grep petapp
kubectl get svc -A | grep LoadBalancer
```
- I deleted `petapp-dev` by hand. The ApplicationSet created it again by itself.
- The dev pod and the dev load balancer were rebuilt (new pod about 78 seconds old, new load balancer address). Staging and prod were not touched.
- Result: 3 apps Synced and Healthy, pods 1/2/3, 3 load balancers.

## 4. Errors and troubleshooting

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | Risk: same app names as Step 5 | The ApplicationSet makes `petapp-dev`, `petapp-staging` and `petapp-prod` too | Deleted the 3 old apps first with `argocd app delete --cascade`, and checked that no app and no load balancer was left. |
| 2 | `kubectl delete application` would leave pods and load balancers | The Step 5 apps had no finalizer | Used `argocd app delete --cascade`. In the ApplicationSet template I added the finalizer, so deletes now clean up. |
| 3 | `broken pipe` and `Unhandled Error` lines in Terminal 1 | Normal noise from the port-forward when a browser tab reconnects | Ignored. The loop keeps running, and `Handling connection for 8080` still appears. |
| 4 | Dev and staging were Progressing right after creation | Pods and load balancers need 1 to 2 minutes | Waited, then checked again. |

No real errors in this step.

## 5. Useful commands
```bash
kubectl get applicationset -n argocd
kubectl describe applicationset petapp -n argocd | tail -20
kubectl get applications -n argocd
argocd app sync petapp-prod
kubectl get pods -A | grep petapp
kubectl get svc -A | grep LoadBalancer
```

## 6. What I learned
- One ApplicationSet file replaces many app files. A new environment is one more line in the list.
- The template is written once, so the apps cannot drift apart.
- `templatePatch` lets me turn auto-sync on or off for each environment. Prod stays manual.
- The ApplicationSet owns its apps and creates a deleted app again.
- The finalizer makes sure pods and load balancers are deleted with the app, so no cost is left behind.
- The old files `applications/petapp-dev.yaml`, `petapp-staging.yaml` and `petapp-prod.yaml` stay in Git as history. Do not apply them together with the ApplicationSet, because the names clash.

## 7. Screenshots
- screenshots/step-06-applicationset-created.png
- screenshots/step-06-three-apps-synced.png
- screenshots/step-06-prod-manual-sync.png
- screenshots/step-06-pods-1-2-3.png
- screenshots/step-06-dev-recreated.png

## 8. Result
One ApplicationSet (`petapp`) creates 3 apps from the Kustomize overlays. Dev and staging sync by themselves, prod is synced by hand. Deleting an app makes the ApplicationSet create it again.

## 9. Open point
The trainer's task says "3 services". I used the same petapp in 3 environments. Confirm with the trainer if he meant 3 different apps.
