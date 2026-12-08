# Step 4: Prune drill (prune OFF vs prune ON)

Jira: EAG-6
Project: eks-argocd-gitops
Date: 08-12-2026

## 1. Goal
Show what Argo CD does when a file is deleted from Git.
1. Add a ConfigMap file to Git. Argo CD creates it.
2. Delete the file from Git with prune OFF. See what happens.
3. Turn prune ON. See what happens.
4. Compare the two results.

## 2. Theory (plain words)
- In Step 3, someone changed the cluster by hand. Self-heal fixed it.
- In Step 4, someone removes a file from Git. The item is still in the cluster.
- **Prune** decides what Argo CD does with that leftover item.
- **Prune OFF:** the item stays in the cluster. The app shows OutOfSync.
- **Prune ON:** Argo CD deletes the item. The app goes back to Synced.
- Prune is OFF by default because it is dangerous. If someone deletes `service.yml` by mistake, the AWS load balancer is deleted too.
- A resource can be protected with the annotation `argocd.argoproj.io/sync-options: Prune=false`.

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
kubectl port-forward svc/argocd-server -n argocd 8080:443      # Terminal 1
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --insecure
argocd account update-password
kubectl delete secret argocd-initial-admin-secret -n argocd
kubectl apply -f applications/petapp.yaml
```
Result: 2 nodes Ready, all Argo CD pods Running, petapp deployed from Git by itself (3 pods, new LoadBalancer address). This is the GitOps idea: Git is the truth.

## 4. What I did

### 4.1 Add the test file
```bash
cat > petapp/configmap.yml <<'EOF2'
apiVersion: v1
kind: ConfigMap
metadata:
  name: petapp-config
data:
  APP_MODE: "prune-test"
EOF2
git add petapp/configmap.yml
git commit -m "EAG-6: add petapp-config ConfigMap for prune test"
git push
```
- Commit `ccf27a0`.
- I clicked REFRESH in the UI (Argo CD checks Git only every 3 minutes).
- `kubectl get configmap petapp-config -n petapp` showed the ConfigMap. The tree showed a new `petapp-config` box.

### 4.2 Delete the file with prune OFF
Check prune was OFF:
```bash
kubectl get application petapp -n argocd -o jsonpath='{.spec.syncPolicy}'; echo
```
Result: `{"automated":{"prune":false,"selfHeal":true},"syncOptions":["CreateNamespace=true"]}`

Delete the file:
```bash
git rm petapp/configmap.yml
git commit -m "EAG-6: remove petapp-config ConfigMap from Git"
git push
```
- Commit `0f24435`. REFRESH in the UI.
- Result: app showed **OutOfSync** from `main (0f24435)`. The `petapp-config` box stayed in the tree with an orange trash sign (needs pruning).
- `kubectl get configmap petapp-config -n petapp` showed the ConfigMap **still there** (age 12m).
- Meaning: Git says "delete it", but with prune OFF Argo CD leaves it.

### 4.3 Turn prune ON (UI)
UI > petapp > DETAILS > SYNC POLICY > tick PRUNE RESOURCES > OK
- Result: within seconds the `petapp-config` box disappeared. App went **Synced** to `0f24435`.
- Auto-sync did the delete. I did not click Sync.

### 4.4 Repeat with prune ON
```bash
git add petapp/configmap.yml
git commit -m "EAG-6: add ConfigMap again for prune ON test"
git push
git rm petapp/configmap.yml
git commit -m "EAG-6: remove ConfigMap again with prune ON"
git push
```
- Commits `3d6935d` (add) and `0d2f86b` (remove).
- Result: ConfigMap was created, then deleted by Argo CD by itself. App stayed **Synced** (to `0d2f86b`). No OutOfSync stayed.
- `kubectl get configmap petapp-config -n petapp` gave `NotFound`.

### 4.5 Save prune ON in Git
```bash
sed -i 's/prune: false/prune: true/' applications/petapp.yaml
kubectl apply -f applications/petapp.yaml
git add applications/petapp.yaml
git commit -m "EAG-6: enable prune on petapp Application"
git push
```
- Commit `f68246d`.
- `kubectl apply` said `configured`, not `unchanged`. Reason: kubectl compares the file with the file it applied last time, and that one had `prune: false`. The cluster already had prune ON from the UI, so nothing really changed.
- Final check: `{"automated":{"prune":true,"selfHeal":true},"syncOptions":["CreateNamespace=true"]}`
- UI: **Synced** to `f68246d`, **Healthy**.

## 5. Compare

| | Prune OFF | Prune ON |
|---|---|---|
| File deleted from Git | ConfigMap stays in cluster | ConfigMap deleted by Argo CD |
| App status | OutOfSync | Synced |
| Risk | Leftover items | Deleting a file by mistake deletes the real item |

## 6. Errors and troubleshooting

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | I clicked DELETE on petapp in the UI by mistake | I mixed up the DELETE and REFRESH buttons | Delete removed the app, pods and load balancer. I ran `kubectl apply -f applications/petapp.yaml`. Argo CD rebuilt everything from Git. The load balancer address changed. Use only REFRESH. |
| 2 | `kubectl get configmap` showed `NotFound` (after add) or the ConfigMap still there (after delete), right after `git push` | Argo CD checks Git only every 3 minutes. I checked too early. | Click REFRESH in the UI, wait 20 seconds, run the check again. |
| 3 | Port-forward died: `error: lost connection to pod`, `Timeout occurred` | The kubectl port-forward connection drops now and then | Restart it. A self-restarting version: `while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done` |
| 4 | UI page showed old data (old commit, "2 hours ago", "Refreshing") | The port-forward was dead, so the browser had no fresh data | Restarted the port-forward and reloaded the page (F5). The page showed the right state. |
| 5 | `kubectl apply` said `configured`, not `unchanged` | kubectl compares with the last applied file (`prune: false`) | Harmless. The cluster already had prune ON. |
| 6 | A stray empty file named `main` showed in the repo folder (untracked) | A typing slip in a paste | Removed with `rm main`. It was never committed. |

## 7. Useful commands
```bash
kubectl get configmap petapp-config -n petapp
kubectl get application petapp -n argocd -o jsonpath='{.spec.syncPolicy}'; echo
git rm petapp/configmap.yml
```

## 8. What I learned
- With prune OFF, a file deleted from Git leaves the item in the cluster and the app is OutOfSync.
- With prune ON, Argo CD deletes the item and the cluster matches Git.
- Prune is powerful. A wrong delete in Git can delete real things like a Service or a volume.
- Argo CD does not poll Git instantly. REFRESH makes it look now.
- Deleting the app in the UI removes its pods and load balancer. Git can bring it all back.
- Settings made in the UI should also be saved in the YAML file in Git.

## 9. Screenshots
- screenshots/step-04-configmap-created.png
- screenshots/step-04-prune-off-outofsync.png
- screenshots/step-04-prune-off-diff.png
- screenshots/step-04-sync-policy-prune.png
- screenshots/step-04-prune-on-deleted.png

## 10. Result
Prune OFF left the deleted item in the cluster (OutOfSync). Prune ON deleted it and kept the app Synced. Prune ON and self-heal are now saved in `applications/petapp.yaml` (commit `f68246d`).
