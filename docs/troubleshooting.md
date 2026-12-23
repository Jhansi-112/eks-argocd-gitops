# Troubleshooting: all problems at a glance

[← Back to README](../README.md) · [Architecture](architecture.md)

My method every time: **read the message, find the real cause with a command, fix it in Git (or in the config), check again.**

| Step | Problem | How I found the cause | Fix |
|---|---|---|---|
| 0 | `unzip` asks `replace aws/README.md?` | Old zip folder | Answer `A` |
| 0 | `Found preexisting AWS CLI installation` | Older AWS CLI installed | `sudo ./aws/install --update` |
| 1 | `exceeded max wait time for StackCreateComplete waiter` | `aws autoscaling describe-scaling-activities` showed `not eligible for Free Tier` | Use `c7i-flex.large`, delete and recreate |
| 1 | Browser `Not secure` | Self-signed certificate | Continue, use `--insecure` in CLI |
| 2 | `ERR_EMPTY_RESPONSE` | `kubectl logs`: app listens on 5000, manifests said 8080 | Fix ports in Git |
| 2 | `lost connection to pod` | Port-forward dropped | Start again |
| 3 | `--replicas` value error | Typo in command | Type it again |
| 3 | `DIFF` grey while `Synced` | Nothing to compare | Expected |
| 4 | Clicked DELETE on the app | App gone | `kubectl apply -f applications/petapp.yaml` |
| 4 | Old state right after `git push` | Argo CD polls every ~3 min | REFRESH |
| 4 | `syntax error near unexpected token` | I pasted output as commands | Paste commands only |
| 5 | Service type `ClusterIP` in preview | Wrong base file | Copy my own `service.yml` to the base |
| 5 | Prod `OutOfSync` / `Missing` | Prod is manual | Expected |
| 6 | Name clash with old apps | Old Step 5 apps still there | `argocd app delete ... --cascade -y` first |
| 7 | App source missing | Source only inside the image | `docker inspect` + `docker run`, build v2 `FROM` v1 |
| 7 | Prod stays on v1 after merge | Manual sync by design | Press Sync |
| 8 | `unknown command "argo"` | Plugin not installed | Install in `~/.local/bin`, add to `PATH` |
| 8 | `address already in use` on 8080 | Port-forward already running | Reuse it |
| 8 | `ImagePullBackOff` on v3 | `kubectl describe pod`: tag does not exist | Abort, then `git revert` |
| 8 | Argo CD `Degraded` but `Synced` after abort | Abort changes only the cluster | `git revert HEAD --no-edit`, push |

## Useful debug commands

```bash
kubectl get pods -A
kubectl describe pod <pod> -n <namespace>
kubectl logs -n <namespace> deploy/<name> --tail=30
argocd app get <app>
argocd app diff <app>
kubectl get applications -n argocd
kubectl argo rollouts get rollout <name> -n <namespace> --watch
```
