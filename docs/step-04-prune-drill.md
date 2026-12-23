# Step 4: Prune drill

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Show what `prune` does: when a file is removed from Git, should Argo CD also delete the object in the cluster?

## What I did (workflow)

1. Add a ConfigMap `petapp-config` in Git. Argo CD creates it.
2. With `prune: false`, remove the file from Git. The ConfigMap stays in the cluster and the app is `OutOfSync`.
3. Turn on `prune: true`. Remove the file again. The ConfigMap is deleted and the app is `Synced`.
4. At the start of the day I rebuilt the cluster (clusters are deleted every night to save money).

## Commands (in order)

**Add the ConfigMap**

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
git commit -m "add petapp-config ConfigMap for prune test"
git push
```

**Prune OFF test**

```bash
kubectl get application petapp -n argocd -o jsonpath='{.spec.syncPolicy}'; echo
git rm petapp/configmap.yml
git commit -m "remove petapp-config ConfigMap from Git"
git push
kubectl get configmap petapp-config -n petapp
```

**Turn prune ON and test again**

```bash
sed -i 's/prune: false/prune: true/' applications/petapp.yaml
kubectl apply -f applications/petapp.yaml
git add applications/petapp.yaml
git commit -m "enable prune on petapp Application"
git push
# add the ConfigMap again, push, then remove it again and push
```

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![New cluster: password change, delete initial secret, apply the Application, app answers.](../screenshots/step-04/01-rebuild-login-and-redeploy.png)

*New cluster: password change, delete initial secret, apply the Application, app answers.*

![Prune OFF: `git rm`, push. The ConfigMap is still in the cluster (`kubectl get configmap`).](../screenshots/step-04/02-git-rm-configmap.png)

*Prune OFF: `git rm`, push. The ConfigMap is still in the cluster (`kubectl get configmap`).*

![Argo CD shows `OutOfSync`. The ConfigMap is the extra object.](../screenshots/step-04/03-prune-off-outofsync.png)

*Argo CD shows `OutOfSync`. The ConfigMap is the extra object.*

![Prune ON: the extra object is deleted and the app is `Synced` again.](../screenshots/step-04/04-prune-on-synced.png)

*Prune ON: the extra object is deleted and the app is `Synced` again.*

![Error: I pasted terminal output as commands.](../screenshots/step-04/05-error-pasted-output-as-commands.png)

*Error: I pasted terminal output as commands.*

![Stray file `main` removed. `NotFound` here proves the ConfigMap was pruned.](../screenshots/step-04/06-stray-file-main-removed.png)

*Stray file `main` removed. `NotFound` here proves the ConfigMap was pruned.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| I clicked DELETE on the app in the UI by mistake | The app disappeared. | Rebuilt it in one line: `kubectl apply -f applications/petapp.yaml`. This is GitOps: the file in Git is the app. |
| Check after `git push` shows the old state | Argo CD polls Git about every 3 minutes. | Click REFRESH in the UI or wait. |
| Port-forward keeps dropping | Long port-forward sessions break. | Loop: `while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done` |
| `syntax error near unexpected token` / `command not found` | I pasted output lines, not only commands. | Copy only the command lines. |
| Empty file called `main` in the repo folder | A mistyped command created it. | `rm main`. |
| `kubectl apply` says `configured` | The object already existed. | Normal, not an error. |

## Result

With prune OFF, deleted files stay in the cluster. With prune ON, the cluster follows Git completely.

**Next:** [Step 5](step-05-prune-drill.md)
