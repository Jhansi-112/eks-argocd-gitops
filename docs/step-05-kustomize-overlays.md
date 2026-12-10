# Step 5: Kustomize overlays (dev, staging, prod)

Jira: EAG-7
Project: eks-argocd-gitops
Date: 10-12-2026

## 1. Goal
Deploy the same app (petapp) to 3 environments with Kustomize and Argo CD:
1. One common base.
2. One small overlay per environment (dev, staging, prod).
3. One Argo CD application per overlay.
4. Prove that a change in one overlay changes only that environment.

## 2. Theory (plain words)
- **Problem:** the same app needs different settings in dev, staging and prod. Copying the YAML 3 times is risky. A fix must be made in 3 places.
- **Kustomize** keeps one common copy and a small file for each environment with only the differences. It is plain YAML. There is no template language. It is built into kubectl.
- **Base:** the full app, written once (deployment, service).
- **Overlay:** a folder per environment. It points to the base and changes a few things (namespace, replicas, image tag).
- **Preview:** `kubectl kustomize <folder>` prints the final YAML. It changes nothing in the cluster.
- **Argo CD and Kustomize:** Argo CD understands Kustomize by itself. In the Application, `path` points to an overlay folder.
- **Sync policy per environment:** dev and staging deploy by themselves (auto-sync). Prod is manual. A person clicks Sync.

## 3. Start of the day: rebuild
The cluster was deleted last night to save cost. Git has everything, so I rebuilt it.

Terminal 2 (all commands) and Terminal 1 (port-forward only):
```bash
eksctl create cluster -f cluster/eksctl-cluster.yaml
kubectl get nodes
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd
kubectl get pods -n argocd
while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done    # Terminal 1
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --insecure
argocd account update-password
kubectl delete secret argocd-initial-admin-secret -n argocd
```
Result: 2 nodes Ready, 7 Argo CD pods Running, password changed. I did not deploy the old `petapp` app today. Step 5 makes new apps.

## 4. What I did

### 5.1 Look at the trainer's folders (read only)
```bash
ls base
ls overlays
find base overlays -type f | head -50
find base overlays -name "kustomization.y*ml" -exec sh -c 'echo "=== $1 ==="; cat "$1"' _ {} \;
```
What I found:
- `base/`: Caddyfile, deployment.yaml, ingress.yaml, kustomization.yaml, service.yaml.
- `overlays/`: ingress.yaml, kustomization.yaml (only one overlay).
- The base builds a ConfigMap `caddy-config` from the Caddyfile. The overlay points to `../base`, sets namespace `default`, and patches the Ingress `caddy-ingress`.
- It is a Caddy web server app with an Ingress and only one overlay. It is a different app from petapp, and it has no dev, staging and prod.
- `grep -n "type" base/service.yaml` printed nothing, so his service has no `type` and uses ClusterIP by default.

Decision: use the same pattern (base + overlay) with my own petapp files, in a new folder. The trainer's folders stay untouched.

Service type: I chose LoadBalancer (like Step 2) so each environment gets its own address. Cost: 3 AWS load balancers. They are deleted at the end of the day, before the cluster.

### 5.2 Build base and overlays
```bash
mkdir -p kustomize/petapp/base kustomize/petapp/overlays/dev kustomize/petapp/overlays/staging kustomize/petapp/overlays/prod
cp petapp/deployment.yml kustomize/petapp/base/deployment.yaml
cp petapp/service.yml kustomize/petapp/base/service.yaml
```
I copied the real petapp files, so the image, port and names stay the same.

Base file `kustomize/petapp/base/kustomization.yaml`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```
Dev overlay `kustomize/petapp/overlays/dev/kustomization.yaml`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: petapp-dev
resources:
  - ../../base
replicas:
  - name: petapp-backend
    count: 1
images:
  - name: jhansi977/petapp-backend
    newTag: v1
```
Staging is the same with `namespace: petapp-staging` and `count: 2`. Prod is the same with `namespace: petapp-prod` and `count: 3`.

What each field does:
- `namespace`: puts everything in this namespace.
- `resources: ../../base`: starts from the base.
- `replicas`: changes the pod count for the deployment `petapp-backend`.
- `images ... newTag`: chooses the image tag. In the promotion step, only this line changes.

Result structure (6 files):
```
kustomize/petapp/base/{deployment.yaml, service.yaml, kustomization.yaml}
kustomize/petapp/overlays/{dev,staging,prod}/kustomization.yaml
```

### 5.3 Preview each overlay
```bash
kubectl kustomize kustomize/petapp/overlays/dev | grep -E "namespace:|replicas:|type:|image:"
kubectl kustomize kustomize/petapp/overlays/staging | grep -E "namespace:|replicas:|type:|image:"
kubectl kustomize kustomize/petapp/overlays/prod | grep -E "namespace:|replicas:|type:|image:"
```
Result after the fix in section 5:

| | namespace | replicas | type | image |
|---|---|---|---|---|
| dev | petapp-dev | 1 | LoadBalancer | jhansi977/petapp-backend:v1 |
| staging | petapp-staging | 2 | LoadBalancer | jhansi977/petapp-backend:v1 |
| prod | petapp-prod | 3 | LoadBalancer | jhansi977/petapp-backend:v1 |

### 5.4 Push the overlays to Git
```bash
git add kustomize/
git commit -m "EAG-7: add petapp kustomize base and dev/staging/prod overlays"
git push
```
Commit `0758aac`. Argo CD reads from GitHub, so the files must be pushed first.

### 5.5 Create the 3 Argo CD applications
Files in `applications/`: `petapp-dev.yaml`, `petapp-staging.yaml`, `petapp-prod.yaml`. Example (dev):
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: petapp-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Jhansi-112/eks-argocd-gitops.git
    targetRevision: main
    path: kustomize/petapp/overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: petapp-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
- Staging: same, with `petapp-staging`, path `.../overlays/staging`, namespace `petapp-staging`.
- Prod: same, with `petapp-prod`, path `.../overlays/prod`, namespace `petapp-prod`, and **no `automated` block**. Prod is manual.

```bash
git add applications/petapp-dev.yaml applications/petapp-staging.yaml applications/petapp-prod.yaml
git commit -m "EAG-7: add Argo CD applications for dev, staging and prod"
git push
kubectl apply -f applications/petapp-dev.yaml
kubectl apply -f applications/petapp-staging.yaml
kubectl apply -f applications/petapp-prod.yaml
kubectl get applications -n argocd
```
- Commit `61c2bd0`.
- I applied the files one by one. I did not run `kubectl apply -f applications/`, because it would also create the old `petapp` app and one more load balancer.
- Result: dev and staging were Synced and Healthy. Prod was OutOfSync and Missing. This is correct, because prod is manual.

### 5.6 Check dev and staging
```bash
kubectl get pods -n petapp-dev
kubectl get pods -n petapp-staging
kubectl get svc -A | grep petapp
```
- dev: 1 pod Running. Staging: 2 pods Running.
- Each environment got its own LoadBalancer address.
- I printed the address with `kubectl get svc petapp-backend -n <namespace> -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'` and opened it with `http://`. The page showed `Hello from Backend API`.

### 5.7 Deploy prod by hand
UI: petapp-prod > SYNC > SYNCHRONIZE
```bash
kubectl get pods -n petapp-prod
```
Result: 3 pods Running, and a third LoadBalancer address.

### 5.8 AWS check
AWS Console, region ap-south-1 (Mumbai):
- EC2 > Load Balancers: 3 load balancers (one for each environment).
- EC2 > Instances: 2 worker nodes Running.
- EKS: cluster `eks-argocd-gitops` Active.
- CloudFormation: the 2 eksctl stacks.

### 5.9 Change only prod (the proof)
```bash
sed -i 's/count: 3/count: 4/' kustomize/petapp/overlays/prod/kustomization.yaml
git add kustomize/petapp/overlays/prod/kustomization.yaml
git commit -m "EAG-7: scale prod overlay to 4 replicas"
git push
```
Commit `3d2aa1d`. After REFRESH in the UI:
- petapp-dev: Synced. petapp-staging: Synced. petapp-prod: **OutOfSync** (DIFF showed replicas 3 and 4).
- `kubectl get pods -n petapp-prod` still showed 3 pods. Nobody pressed Sync.
- After SYNC > SYNCHRONIZE: prod had 4 pods, dev 1 pod, staging 2 pods.

Then I put it back:
```bash
sed -i 's/count: 4/count: 3/' kustomize/petapp/overlays/prod/kustomization.yaml
git add kustomize/petapp/overlays/prod/kustomization.yaml
git commit -m "EAG-7: set prod overlay back to 3 replicas"
git push
```
Commit `24df1c5`. After REFRESH and a manual sync, prod went back to 3 pods.

## 5. Errors and troubleshooting

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | The preview showed `type: ClusterIP` in all 3 overlays | An earlier command (`sed`) had changed the base service from LoadBalancer to ClusterIP. I wanted LoadBalancer. | Nothing was in the cluster, only files. I copied the original again: `cp petapp/service.yml kustomize/petapp/base/service.yaml`. The preview then showed LoadBalancer. |
| 2 | The trainer's `base/` and `overlays/` were not usable for 3 environments | They are a Caddy app with an Ingress and only one overlay | Used the same pattern (base + overlays) with my own petapp files, in a new `kustomize/` folder. |
| 3 | petapp-prod showed OutOfSync and Missing right after creation | Prod has no `automated` sync policy, so nothing is deployed until a person syncs | Expected. Synced by hand in the UI. |
| 4 | LoadBalancer address did not open at first, or showed `<pending>` | AWS needs 1 to 3 minutes to create a load balancer and its DNS name | Waited, then opened it with `http://` (not https). |
| 5 | Risk: applying the whole `applications/` folder | It also contains the old `petapp.yaml`, so a 4th app and a 4th load balancer would be created | Applied the 3 files one by one. |
| 6 | After the prod change in Git, nothing changed in the cluster | Prod is manual by design | Clicked SYNC in the UI. |

## 6. Useful commands
```bash
kubectl kustomize kustomize/petapp/overlays/prod
kubectl get applications -n argocd
kubectl get pods -n petapp-dev
kubectl get svc -A | grep petapp
kubectl get svc petapp-backend -n petapp-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'; echo
```

## 7. What I learned
- One base, small overlays: a change in one overlay affects only that environment.
- `kubectl kustomize` previews the final YAML before anything is deployed.
- Argo CD builds the overlay folder by itself. No extra tool is needed.
- Dev and staging can deploy by themselves. Prod stays manual, so a person decides when it changes.
- Each LoadBalancer service creates a paid AWS load balancer. Delete the apps before the cluster.
- The trainer's folder is a pattern. For my own app I build my own base and overlays.

## 8. Screenshots
- screenshots/step-05-three-apps-synced.png
- screenshots/step-05-prod-outofsync-dev-staging-synced.png
- screenshots/step-05-prod-diff.png
- screenshots/step-05-aws-three-load-balancers.png
- screenshots/step-05-dev-staging-prod-pages.png
- screenshots/step-05-pods-1-2-4.png

## 9. Result
The same petapp runs in 3 namespaces (petapp-dev 1 pod, petapp-staging 2 pods, petapp-prod 3 pods) from one base and 3 overlays. Changing only the prod overlay changed only prod, and only after a manual sync.
