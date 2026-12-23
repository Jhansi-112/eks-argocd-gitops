# Step 8: Canary and blue/green with Argo Rollouts

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Safer releases than a plain rolling update: canary (a small part of traffic first) and blue/green (a full copy, switch when ready). Includes a bad release that I stopped.

## What I did (workflow)

1. Part A: new cluster, Argo CD with Helm, Argo Rollouts controller with Helm, `kubectl argo rollouts` plugin.
2. Part B: canary. Release v2 with steps `20%`, pause, `60%`, wait 30 s. Check the traffic split. Promote.
3. Part C: release a bad image `v3` (does not exist). Pods fail with `ImagePullBackOff`, but users still get v2. Abort the rollout, then fix Git with `git revert`.
4. Part D: blue/green. Active Service stays on v1, preview Service shows v2. Test preview, then promote.
5. Cleanup: delete apps with `--cascade`, delete the cluster, check that AWS has nothing left.

## Commands (in order)

**Part A: install Rollouts**

```bash
helm install argo-rollouts argo/argo-rollouts -n argo-rollouts --create-namespace
kubectl get pods -n argo-rollouts
kubectl get crd | grep rollouts
```

**Part A: plugin (no sudo needed)**

```bash
mkdir -p ~/.local/bin
mv /tmp/kubectl-argo-rollouts-linux-amd64 ~/.local/bin/kubectl-argo-rollouts
chmod +x ~/.local/bin/kubectl-argo-rollouts
export PATH=$HOME/.local/bin:$PATH
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
kubectl argo rollouts version
```

**Canary Rollout (strategy part)**

```yaml
  strategy:
    canary:
      steps:
        - setWeight: 20
        - pause: {}
        - setWeight: 60
        - pause:
            duration: 30s
```

**Part B: add and release canary**

```bash
git add rollouts/petapp-canary applications/petapp-canary.yaml
git commit -m "add petapp canary rollout, service and Argo CD app"
git push
kubectl apply -f applications/petapp-canary.yaml
kubectl argo rollouts get rollout petapp-canary -n petapp-canary --watch
# new terminal:
sed -i 's#petapp-backend:v1#petapp-backend:v2#' rollouts/petapp-canary/rollout.yaml
git add rollouts/petapp-canary/rollout.yaml
git commit -m "release petapp v2 to canary rollout"
git push
```

**Part B: see the split and promote**

```bash
URL=$(kubectl get svc petapp-canary -n petapp-canary -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
for i in $(seq 1 20); do curl -s $URL; echo; done | sort | uniq -c
kubectl argo rollouts promote petapp-canary -n petapp-canary
```

**Part C: bad release, abort, fix Git**

```bash
sed -i 's#petapp-backend:v2#petapp-backend:v3#' rollouts/petapp-canary/rollout.yaml
git add rollouts/petapp-canary/rollout.yaml
git commit -m "release bad image v3 to canary rollout (abort demo)"
git push
kubectl argo rollouts abort petapp-canary -n petapp-canary
git log --oneline -3
git revert HEAD --no-edit
git push
grep "image:" rollouts/petapp-canary/rollout.yaml
```

**Part D: blue/green**

```bash
git add rollouts/petapp-bluegreen applications/petapp-bluegreen.yaml
git commit -m "add petapp blue/green rollout, services and Argo CD app"
git push
kubectl apply -f applications/petapp-bluegreen.yaml
kubectl argo rollouts get rollout petapp-bluegreen -n petapp-bluegreen --watch
sed -i 's#petapp-backend:v1#petapp-backend:v2#' rollouts/petapp-bluegreen/rollout.yaml
git add rollouts/petapp-bluegreen/rollout.yaml
git commit -m "release v2 to blue/green rollout"
git push
```

**Part D: test preview, then promote**

```bash
URL2=$(kubectl get svc petapp-bluegreen-active -n petapp-bluegreen -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
for i in $(seq 1 10); do curl -s $URL2; echo; done | sort | uniq -c
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -n petapp-bluegreen -- curl -s http://petapp-bluegreen-preview
kubectl argo rollouts promote petapp-bluegreen -n petapp-bluegreen
for i in $(seq 1 10); do curl -s $URL2; echo; done | sort | uniq -c
```

**Cleanup (so nothing costs money)**

```bash
argocd app delete petapp-canary --cascade -y
argocd app delete petapp-bluegreen --cascade -y
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
aws eks list-clusters --region ap-south-1
aws elbv2 describe-load-balancers --region ap-south-1 --query 'LoadBalancers[].LoadBalancerName'
aws ec2 describe-instances --region ap-south-1 --filters Name=instance-state-name,Values=running,pending --query 'Reservations[].Instances[].InstanceId'
```

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![New cluster created (11 Dec).](../screenshots/step-08/01-rebuild-cluster.png)

*New cluster created (11 Dec).*

![Argo CD installed with Helm. 7 pods `Running`.](../screenshots/step-08/02-helm-install-argocd-pods.png)

*Argo CD installed with Helm. 7 pods `Running`.*

![Rollouts controller pods `Running` and the `rollouts.argoproj.io` CRD exists.](../screenshots/step-08/03-argo-rollouts-controller-and-crd.png)

*Rollouts controller pods `Running` and the `rollouts.argoproj.io` CRD exists.*

![Plugin download, `chmod`, move to `~/.local/bin`.](../screenshots/step-08/04-install-rollouts-plugin.png)

*Plugin download, `chmod`, move to `~/.local/bin`.*

![Canary at step 1: the Rollout is `Paused` with 20% on the new version.](../screenshots/step-08/05-canary-release-paused.png)

*Canary at step 1: the Rollout is `Paused` with 20% on the new version.*

![Argo CD shows `Suspended` while the Rollout waits.](../screenshots/step-08/06-argocd-canary-suspended.png)

*Argo CD shows `Suspended` while the Rollout waits.*

![Traffic split (14 old : 6 new in 20 calls) and the promote command.](../screenshots/step-08/07-canary-traffic-split-and-promote.png)

*Traffic split (14 old : 6 new in 20 calls) and the promote command.*

![After promote: `Healthy`, 5 of 5 pods on v2.](../screenshots/step-08/08-argocd-canary-healthy.png)

*After promote: `Healthy`, 5 of 5 pods on v2.*

![Bad release `v3` is committed. Rollout shows `SetWeight` stuck.](../screenshots/step-08/09-bad-image-v3-commit.png)

*Bad release `v3` is committed. Rollout shows `SetWeight` stuck.*

![New pods fail with `ImagePullBackOff`. The image tag does not exist.](../screenshots/step-08/10-imagepullbackoff.png)

*New pods fail with `ImagePullBackOff`. The image tag does not exist.*

![20 of 20 requests still answer v2. Old pods keep serving.](../screenshots/step-08/11-users-still-on-v2.png)

*20 of 20 requests still answer v2. Old pods keep serving.*

![`kubectl argo rollouts abort`.](../screenshots/step-08/12-abort-rollout.png)

*`kubectl argo rollouts abort`.*

![Argo CD: `Degraded` (rollout aborted) but `Synced`, because Git still has the bad image.](../screenshots/step-08/13-argocd-degraded-but-synced.png)

*Argo CD: `Degraded` (rollout aborted) but `Synced`, because Git still has the bad image.*

![`git revert HEAD --no-edit` and push.](../screenshots/step-08/14-git-revert-fix.png)

*`git revert HEAD --no-edit` and push.*

![Argo CD `Healthy` and `Synced` to the revert commit `6a5b366`.](../screenshots/step-08/15-argocd-healthy-after-revert.png)

*Argo CD `Healthy` and `Synced` to the revert commit `6a5b366`.*

![Blue/green app created. 3 pods on v1, `stable, active`.](../screenshots/step-08/16-bluegreen-created.png)

*Blue/green app created. 3 pods on v1, `stable, active`.*

![Argo CD tree with two Services: `active` and `preview`.](../screenshots/step-08/17-active-and-preview-services.png)

*Argo CD tree with two Services: `active` and `preview`.*

![Release v2 to blue/green (commit `b814296`).](../screenshots/step-08/18-release-v2-to-bluegreen.png)

*Release v2 to blue/green (commit `b814296`).*

![Preview Service answers v2. Active Service still answers v1.](../screenshots/step-08/19-preview-v2-active-v1.png)

*Preview Service answers v2. Active Service still answers v1.*

![`promote`: active Service moves to v2.](../screenshots/step-08/20-promote-bluegreen.png)

*`promote`: active Service moves to v2.*

![Final Argo CD tree: 3 pods on v2, old ReplicaSet scaled down.](../screenshots/step-08/21-argocd-tree-final.png)

*Final Argo CD tree: 3 pods on v2, old ReplicaSet scaled down.*

![`argocd app delete --cascade -y` and pods `Terminating`.](../screenshots/step-08/22-cleanup-delete-apps.png)

*`argocd app delete --cascade -y` and pods `Terminating`.*

![`eksctl delete cluster`, then clusters, load balancers and instances all return `[]`.](../screenshots/step-08/23-delete-cluster-and-check.png)

*`eksctl delete cluster`, then clusters, load balancers and instances all return `[]`.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| `unknown command "argo"` for kubectl | The Rollouts plugin was not installed yet. | Install it to `~/.local/bin` (no `sudo` needed) and add that folder to `PATH` in `~/.bashrc`. |
| Second port-forward: `address already in use` on 8080 | One port-forward was already running. | Use the one that runs, or stop it first. |
| Stray word `clear` typed into `applications/petapp-canary.yaml` | Shown as `M` in `git status`. | `git checkout -- applications/petapp-canary.yaml`. |
| Bad image `v3`: `ImagePullBackOff` | `kubectl argo rollouts get rollout ... --watch` stuck at `SetWeight`; `kubectl describe pod` shows the image pull error. | Users were safe (20 of 20 on v2). Abort first, then fix Git. |
| After abort Argo CD says `Degraded`, but `Synced` | `abort` changes only the cluster. Git still has `v3`. | `git revert HEAD --no-edit` and push. Argo CD sync reuses the old v2 ReplicaSet. |
| Argo CD UI shows v3.6.6 here, earlier steps v3.6.4 | The new cluster installed a newer Helm chart. | No effect on the work. |
| `couldn't attach to pod/curl-test` warning and glued output | Normal for `kubectl run --rm -it` with a short command. | Ignore. The `v2` answer is the proof. |

## Result

Canary and blue/green both worked. A bad release was stopped with no user impact and fixed in Git. Cluster and AWS resources were deleted. Cost: zero.
