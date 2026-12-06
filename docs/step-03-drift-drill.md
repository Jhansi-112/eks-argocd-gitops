# Step 3: Drift drill (OutOfSync and self-heal)

Jira: EAG-5
Project: eks-argocd-gitops
Date: 06-12-2026

## 1. Goal
Show what Argo CD does when someone changes the cluster by hand.
1. Make drift with kubectl.
2. See the app go OutOfSync.
3. Turn on self-heal.
4. Watch Argo CD undo the change by itself.

## 2. Theory (plain words)
- **Git is the truth.** Argo CD compares Git with the cluster.
- **Synced** means the cluster matches Git.
- **OutOfSync** means the cluster is different from Git.
- **Drift** is a change made by hand in the cluster, for example `kubectl scale`.
- **Manual sync:** Argo CD only shows OutOfSync. A person must click Sync.
- **Auto-sync:** Argo CD syncs by itself when Git changes.
- **Self-heal:** Argo CD also fixes changes made in the cluster. It puts back what Git says.
- **Prune:** Argo CD deletes cluster items that were removed from Git. It stays OFF in this step. It is Step 4.

## 3. What I did

### 3.1 Check the start
- App `petapp` was Synced and Healthy.
- Git says 3 replicas. The cluster had 3 pods.
- The DIFF button was grey. There was nothing to compare, because the app was Synced.

### 3.2 Create drift
```bash
kubectl scale deployment petapp-backend -n petapp --replicas=5
```
- The cluster now had 5 pods. Git still said 3.
- Argo CD showed OutOfSync.
- DIFF showed `replicas: 3` in Git and `replicas: 5` in the cluster.

### 3.3 Turn on self-heal (UI)
Argo CD UI > petapp > DETAILS > SYNC POLICY
- ENABLE AUTO-SYNC: ticked
- SELF HEAL: ticked
- PRUNE RESOURCES: left OFF

The app went back to 3 pods and showed Synced.

Note: the app was already OutOfSync when I turned on auto-sync. So this first fix was from auto-sync. It was not yet the proof of self-heal. The proof is in 3.4.

### 3.4 The real proof
```bash
kubectl scale deployment petapp-backend -n petapp --replicas=5
kubectl get pods -n petapp -w
```
Result:
- 2 new pods appeared.
- Within about 2 seconds they went to Terminating.
- 3 pods stayed Running.
- I did not click Sync. Argo CD fixed it by itself.

Check:
```bash
kubectl get deploy petapp-backend -n petapp
```
Result: `petapp-backend   3/3`

### 3.5 Save the setting in Git
The UI setting lives only in the cluster. I wrote the same setting in the YAML file, so Git matches.

`applications/petapp.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: petapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Jhansi-112/eks-argocd-gitops.git
    targetRevision: main
    path: petapp
  destination:
    server: https://kubernetes.default.svc
    namespace: petapp
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
```bash
kubectl apply -f applications/petapp.yaml
git add applications/petapp.yaml
git commit -m "EAG-5: enable self-heal on petapp Application"
git push
```
- `kubectl apply` said `unchanged`. This is correct, because the UI setting and the YAML are the same.
- Commit: `6aaf4be` (parent `e0c9c24`).

### 3.6 Optional test (delete the deployment)
Status: done - deployment came back by itself, 3/3

## 4. Errors and troubleshooting

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | DIFF button was grey | App was Synced, so there was nothing to compare | Made drift first with `kubectl scale ... --replicas=5`. Then DIFF worked. |
| 2 | Old pods showed `Error` status after scale-down | Flask exits with a non-zero code when it is stopped. Pods were being removed. | Harmless. Final state was 3 pods Running. |
| 3 | Typed `--replicas=5=5` by mistake | Typing mistake | It still worked. Use `--replicas=5`. |
| 4 | Terminal showed many `Handling connection for 8080` lines | Normal log of the Argo CD port-forward | No fix needed. Keep that terminal open. |
| 5 | Red X on the GitHub commit: SonarCloud Code Analysis, Quality Gate failed | SonarCloud scans the repo, including the trainer's copied files. It is not about my change. | Ignored. It does not touch Argo CD or the cluster. Decide at the end: turn it off or fix it. |

## 5. Useful commands
```bash
kubectl get deploy petapp-backend -n petapp
kubectl scale deployment petapp-backend -n petapp --replicas=5
kubectl get pods -n petapp -w
kubectl apply -f applications/petapp.yaml
```

## 6. What I learned
- OutOfSync is a signal. It means the cluster is different from Git.
- With manual sync, drift stays until a person syncs.
- With self-heal, Argo CD removes drift in seconds.
- Changes made by hand do not last. To change anything, change Git.
- Settings made in the UI should also be saved in YAML in Git.

## 7. Screenshots
- screenshots/step-03-outofsync-diff.png
- screenshots/step-03-sync-policy-selfheal.png
- screenshots/step-03-selfheal-terminal.png
- screenshots/step-03-synced-healthy.png
- screenshots/step-03-github-commit.png

## 8. Result
Self-heal works. The cluster went back to 3 replicas by itself in about 2 seconds.
