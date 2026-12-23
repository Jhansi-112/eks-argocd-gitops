# Step 3: Drift drill and self-heal

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Show that Git is the source of truth: change the cluster by hand (drift), see Argo CD report it, then turn on self-heal.

## What I did (workflow)

1. Scale the deployment from 3 to 5 with `kubectl` (a manual change).
2. Argo CD shows `OutOfSync`. Use `argocd app diff` to see exactly what is different.
3. Add `selfHeal: true` to the Application and apply it.
4. Scale to 5 again. Argo CD puts it back to 3 by itself.

## Commands (in order)

**Make drift**

```bash
kubectl scale deployment petapp-backend -n petapp --replicas=5
kubectl get pods -n petapp -w
argocd app get petapp
argocd app diff petapp
```

**Turn on self-heal (in `applications/petapp.yaml`)**

```yaml
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

**Apply and push**

```bash
kubectl apply -f applications/petapp.yaml
git add applications/petapp.yaml
git commit -m "enable self-heal on petapp Application"
git push
kubectl scale deployment petapp-backend -n petapp --replicas=5
kubectl get deploy petapp-backend -n petapp
```

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![First scale command with a typo in `--replicas`. Kubernetes rejects it.](../screenshots/step-03/01-scale-and-replicas-typo.png)

*First scale command with a typo in `--replicas`. Kubernetes rejects it.*

![After scaling, `argocd app get petapp` says `OutOfSync` for the Deployment.](../screenshots/step-03/02-argocd-app-get-outofsync.png)

*After scaling, `argocd app get petapp` says `OutOfSync` for the Deployment.*

![`argocd app diff` shows `replicas: 3` in Git and `5` in the cluster.](../screenshots/step-03/03-argocd-app-diff.png)

*`argocd app diff` shows `replicas: 3` in Git and `5` in the cluster.*

![Self-heal enabled.](../screenshots/step-03/04-apply-selfheal-yaml.png)

*Self-heal enabled.*

![After self-heal, the extra pods go to `Terminating` and the count returns to 3.](../screenshots/step-03/05-extra-pods-terminating.png)

*After self-heal, the extra pods go to `Terminating` and the count returns to 3.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| `--replicas` value error | I typed the value wrong (empty value). | Wrote `--replicas=5` again. |
| `DIFF` button grey in the UI while `Synced` | Nothing to compare when Git and cluster match. | Expected. It becomes active when the app is `OutOfSync`. |
| Old pods show `Error` when scaled down | Pods being stopped. | Harmless. They disappear. |
| Red X from SonarCloud on commits | Code-scan check from the template, not part of this project. | Ignored. It does not touch Argo CD. |

## Result

Manual change is detected. With self-heal ON, the cluster goes back to what Git says. Git wins.

**Next:** [Step 4](step-04-drift-drill.md)
