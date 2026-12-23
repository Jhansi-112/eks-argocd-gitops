# GitOps Continuous Delivery on AWS EKS with Argo CD

A hands-on GitOps project. I built it step by step on AWS EKS: first app, drift and self-heal, prune, Kustomize environments, ApplicationSet, image promotion by Pull Requests, and safe releases with Argo Rollouts (canary and blue/green).

**Start here:** [PORTFOLIO.md](PORTFOLIO.md) (case study) · [Architecture and flow](docs/architecture.md) · [Troubleshooting](docs/troubleshooting.md)

## What this project shows

- A real EKS cluster created with `eksctl`, Argo CD installed with Helm
- Git as the single source of truth (pull-based delivery, no `kubectl apply` for the app)
- Auto-sync, **self-heal** and **prune**, with a drill for each
- **Kustomize** base and overlays for dev, staging and prod
- One **ApplicationSet** for all three environments (prod stays manual)
- Image promotion v1 to v2: dev, staging, prod, each with a **Pull Request**
- **Argo Rollouts**: canary, a failed release stopped with `abort`, fixed with `git revert`, and blue/green
- Cost control: cluster deleted every night and checked in AWS

## Tools

| Tool | Version | Use |
|---|---|---|
| Git | 2.53.0 | Version control |
| AWS CLI | 2.43.2 | Manage AWS |
| kubectl | v1.36.7 | Manage Kubernetes (runs Kustomize too) |
| eksctl | 0.232.0 | Create and delete the EKS cluster |
| Helm | v4.3.2 | Install Argo CD and Argo Rollouts |
| Argo CD CLI | v3.6.4 | Control Argo CD (UI showed v3.6.6 in Step 8 because the new cluster got a newer Helm chart) |
| kubectl argo rollouts plugin | v1.11.0 | Watch and control rollouts |
| Docker | WSL | Build and push the v2 image |

Environment: Ubuntu on WSL2, VS Code, AWS region `ap-south-1` (Mumbai), Kubernetes 1.36, 2 x `c7i-flex.large`.

## Architecture (short)

```
Me (git push / Pull Request)
        |
        v
GitHub repo (main)  <----  Argo CD checks Git about every 3 minutes (or REFRESH)
        |
        v
Argo CD inside EKS compares Git with the cluster
        |
        v
Deployment / Service / Rollout
        |
        v
AWS load balancer  -->  Users
```

More diagrams (traffic path, GitOps loop, Kustomize, promotion, canary, blue/green): [docs/architecture.md](docs/architecture.md)

## The 9 steps

| Step | Page | Result |
|---|---|---|
| 0 | [Setup](docs/step-00-setup.md) | Tools ready, AWS login works, my own repo `eks-argocd-gitops` is on GitHub (branch `main`). |
| 1 | [Create the EKS cluster and install Argo CD](docs/step-01-install.md) | 2 worker nodes `Ready`, Argo CD running, admin password changed, initial secret deleted. |
| 2 | [Deploy my first app from Git (petapp)](docs/step-02-first-app.md) | The app answers `Hello from Backend API` through the AWS load balancer. Everything came from Git. |
| 3 | [Drift drill and self-heal](docs/step-03-drift-drill.md) | Manual change is detected. With self-heal ON, the cluster goes back to what Git says. Git wins. |
| 4 | [Prune drill](docs/step-04-prune-drill.md) | With prune OFF, deleted files stay in the cluster. With prune ON, the cluster follows Git completely. |
| 5 | [Kustomize overlays for dev, staging and prod](docs/step-05-kustomize-overlays.md) | Three environments from one base. Prod needs a human to press Sync. |
| 6 | [One ApplicationSet for all three environments](docs/step-06-applicationset.md) | One file controls all environments. Dev and staging auto-sync. Prod stays manual. |
| 7 | [Promote an image with Pull Requests](docs/step-07-image-promotion.md) | v1 to v2 went dev, then staging, then prod, each with a reviewed PR. Git history shows who changed what and when. |
| 8 | [Canary and blue/green with Argo Rollouts](docs/step-08-argo-rollouts.md) | Canary and blue/green both worked. A bad release was stopped with no user impact and fixed in Git. Cluster and AWS resources were deleted. Cost: zero. |

Every step page has: goal, workflow, exact commands, screenshots with highlights, errors with fixes, and the result.

## Screenshot legend

🟧 orange box = command · 🟥 red box = error · 🟩 green box = good result. Private text is blurred.

## Cost and security

- The cluster is deleted after every session. AWS was checked and shows no cluster, no load balancer and no instance.
- No passwords, tokens or keys are in this repository. The Argo CD initial admin secret is deleted after the first login.

## Practice note

I used Jira only to assign myself tasks while practising, the way a DevOps engineer plans daily work (my trainer asked for this).
