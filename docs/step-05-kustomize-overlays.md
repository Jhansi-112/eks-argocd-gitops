# Step 5: Kustomize overlays for dev, staging and prod

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** One base, three environments. Same app, different replicas and namespaces.

## What I did (workflow)

1. Look at the trainer's `base/` and `overlays/`. They are for a different app (Caddy), so I build my own.
2. Create `kustomize/petapp/base` and overlays `dev` (1 replica), `staging` (2) and `prod` (3).
3. Check each overlay with `kubectl kustomize` before pushing.
4. Create one Argo CD Application per environment. Dev and staging auto-sync. Prod is manual.
5. Change prod replicas to 4 in Git: prod becomes `OutOfSync` and waits for me. Change back to 3.

## Commands (in order)

**Build the folders**

```bash
mkdir -p kustomize/petapp/base kustomize/petapp/overlays/dev kustomize/petapp/overlays/staging kustomize/petapp/overlays/prod
cp petapp/deployment.yml kustomize/petapp/base/deployment.yaml
cp petapp/service.yml kustomize/petapp/base/service.yaml
```

**Dev overlay `kustomization.yaml`**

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

**Preview before pushing**

```bash
kubectl kustomize kustomize/petapp/overlays/dev | grep -E "namespace:|replicas:|type:|image:"
kubectl kustomize kustomize/petapp/overlays/staging | grep -E "namespace:|replicas:|type:|image:"
kubectl kustomize kustomize/petapp/overlays/prod | grep -E "namespace:|replicas:|type:|image:"
```

**Push and create the three apps**

```bash
git add kustomize/
git commit -m "add petapp kustomize base and dev/staging/prod overlays"
git push
kubectl apply -f applications/petapp-dev.yaml
kubectl apply -f applications/petapp-staging.yaml
kubectl apply -f applications/petapp-prod.yaml
kubectl get applications -n argocd
```

**Prod change test**

```bash
sed -i 's/count: 3/count: 4/' kustomize/petapp/overlays/prod/kustomization.yaml
git add kustomize/petapp/overlays/prod/kustomization.yaml
git commit -m "scale prod overlay to 4 replicas"
git push
# then set it back:
sed -i 's/count: 4/count: 3/' kustomize/petapp/overlays/prod/kustomization.yaml
git add kustomize/petapp/overlays/prod/kustomization.yaml
git commit -m "set prod overlay back to 3 replicas"
git push
```

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![`kubectl kustomize` preview: namespace, replicas, type and image per environment.](../screenshots/step-05/01-kustomize-preview.png)

*`kubectl kustomize` preview: namespace, replicas, type and image per environment.*

![Three applications created. Dev and staging `Synced` and `Healthy`.](../screenshots/step-05/02-three-applications-created.png)

*Three applications created. Dev and staging `Synced` and `Healthy`.*

![Prod `OutOfSync`: Git says 4, but prod is manual so it waits.](../screenshots/step-05/03-prod-outofsync-after-git-change.png)

*Prod `OutOfSync`: Git says 4, but prod is manual so it waits.*

![All three environments `Synced` and `Healthy`.](../screenshots/step-05/04-all-three-synced-healthy.png)

*All three environments `Synced` and `Healthy`.*

![Prod set back to 3: one extra pod `Terminating`.](../screenshots/step-05/05-prod-scale-test.png)

*Prod set back to 3: one extra pod `Terminating`.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| Preview showed Service type `ClusterIP` | The base service file was the trainer's, not mine. | `cp petapp/service.yml kustomize/petapp/base/service.yaml` (type LoadBalancer). |
| Trainer `base/` and `overlays/` do not fit petapp | They deploy a Caddy app. | Built my own under `kustomize/petapp/`. The trainer folders stay untouched. |
| Prod `OutOfSync` / `Missing` at first | Prod has no auto-sync, by design. | Expected. Sync prod by hand. |
| Applying a whole folder created wrong objects | The folder holds many files. | Apply the files one by one. |

## Result

Three environments from one base. Prod needs a human to press Sync.

**Next:** [Step 6](step-06-kustomize-overlays.md)
