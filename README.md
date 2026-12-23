<p align="center"><img src="docs/images/banner.png" alt="GitOps with Argo CD on AWS EKS" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/AWS-EKS-f59e0b?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS EKS">
<img src="https://img.shields.io/badge/Argo%20CD-GitOps-ef7b4d?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD">
<img src="https://img.shields.io/badge/Argo-Rollouts-0ea5e9?style=for-the-badge&logo=argo&logoColor=white" alt="Argo Rollouts">
<img src="https://img.shields.io/badge/Kubernetes-1.36-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Helm-Kustomize-0f1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
</p>

## Overview

I built a full **GitOps delivery pipeline** on AWS EKS. **Git is the only place I change things.** Argo CD runs in the cluster, pulls from Git and keeps the cluster equal to Git. I tested what a real DevOps engineer must know: drift, self-heal, prune, environments, safe releases and rollback.

> 📘 **Full case study:** [PORTFOLIO.md](PORTFOLIO.md) · 🌐 **Web page version:** [PORTFOLIO.html](PORTFOLIO.html) · 🏗️ [Architecture](docs/architecture.md) · 🛠️ [Troubleshooting](docs/troubleshooting.md)

| | |
|---|---|
| **Problem** | `kubectl apply` from a laptop: no history, hidden manual changes, risky releases |
| **Solution** | Git as source of truth, Argo CD pulls, Kustomize environments, PR promotion, Argo Rollouts |
| **Environments** | dev (1 replica), staging (2), prod (3, manual sync) |
| **Releases** | Rolling update by PR, canary, blue/green, abort and revert |
| **Cost control** | Cluster deleted every night, AWS checked: no cluster, no load balancer, no instance |

## Architecture

![Architecture](docs/images/architecture.png)

### How a change flows

1. I push a change or open a **Pull Request** on GitHub.
2. After the merge, **Argo CD pulls** Git (about every 3 minutes, or REFRESH).
3. Argo CD compares Git with the cluster. Different means `OutOfSync`.
4. **dev and staging** sync by themselves. **prod** waits for me to press Sync.
5. Kubernetes starts the new pods. The **AWS load balancer** sends users to healthy pods.
6. If someone changes the cluster by hand, **self-heal** puts it back.

<details><summary><b>More diagrams (click to open)</b></summary>

### Environments
![Environments](docs/images/environments.png)

### Release flow
![Release flow](docs/images/promotion-flow.png)

### Canary and blue/green
![Rollouts](docs/images/rollouts.png)

</details>

## The 9 steps with proof

🟧 orange box = command · 🟥 red box = error · 🟩 green box = good result. Private text is blurred.

| Step | Proof | What I did and the result |
|---|---|---|
| **0** | <a href="docs/step-00-setup.md"><img src="screenshots/step-00/02-tool-versions.png" width="420" alt="Step 0: Setup"></a> | **[Setup](docs/step-00-setup.md)**<br>Get a clean laptop ready (WSL Ubuntu) and put the starting code in my own GitHub repo.<br><br>✅ Tools ready, AWS login works, my own repo `eks-argocd-gitops` is on GitHub (branch `main`). |
| **1** | <a href="docs/step-01-install.md"><img src="screenshots/step-01/04-cluster-ready-and-nodes.png" width="420" alt="Step 1: Create the EKS cluster and install Argo CD"></a> | **[Create the EKS cluster and install Argo CD](docs/step-01-install.md)**<br>Build a real Kubernetes cluster on AWS EKS with `eksctl`, then install Argo CD with Helm.<br><br>✅ 2 worker nodes `Ready`, Argo CD running, admin password changed, initial secret deleted. |
| **2** | <a href="docs/step-02-first-app.md"><img src="screenshots/step-02/04-argocd-synced-healthy.png" width="420" alt="Step 2: Deploy my first app from Git (petapp)"></a> | **[Deploy my first app from Git (petapp)](docs/step-02-first-app.md)**<br>Deploy a small Flask app (`petapp-backend`) only from Git, using an Argo CD Application.<br><br>✅ The app answers `Hello from Backend API` through the AWS load balancer. Everything came from Git. |
| **3** | <a href="docs/step-03-drift-drill.md"><img src="screenshots/step-03/03-argocd-app-diff.png" width="420" alt="Step 3: Drift drill and self-heal"></a> | **[Drift drill and self-heal](docs/step-03-drift-drill.md)**<br>Show that Git is the source of truth: change the cluster by hand (drift), see Argo CD report it, then turn on self-heal.<br><br>✅ Manual change is detected. With self-heal ON, the cluster goes back to what Git says. Git wins. |
| **4** | <a href="docs/step-04-prune-drill.md"><img src="screenshots/step-04/03-prune-off-outofsync.png" width="420" alt="Step 4: Prune drill"></a> | **[Prune drill](docs/step-04-prune-drill.md)**<br>Show what `prune` does: when a file is removed from Git, should Argo CD also delete the object in the cluster?<br><br>✅ With prune OFF, deleted files stay in the cluster. With prune ON, the cluster follows Git completely. |
| **5** | <a href="docs/step-05-kustomize-overlays.md"><img src="screenshots/step-05/04-all-three-synced-healthy.png" width="420" alt="Step 5: Kustomize overlays for dev, staging and prod"></a> | **[Kustomize overlays for dev, staging and prod](docs/step-05-kustomize-overlays.md)**<br>One base, three environments. Same app, different replicas and namespaces.<br><br>✅ Three environments from one base. Prod needs a human to press Sync. |
| **6** | <a href="docs/step-06-applicationset.md"><img src="screenshots/step-06/05-all-apps-healthy.png" width="420" alt="Step 6: One ApplicationSet for all three environments"></a> | **[One ApplicationSet for all three environments](docs/step-06-applicationset.md)**<br>Replace three Application files with one ApplicationSet.<br><br>✅ One file controls all environments. Dev and staging auto-sync. Prod stays manual. |
| **7** | <a href="docs/step-07-image-promotion.md"><img src="screenshots/step-07/07-prod-synced-to-merge-commit.png" width="420" alt="Step 7: Promote an image with Pull Requests"></a> | **[Promote an image with Pull Requests](docs/step-07-image-promotion.md)**<br>Release v2 the GitOps way: dev first, then staging, then prod. Every move is a Pull Request.<br><br>✅ v1 to v2 went dev, then staging, then prod, each with a reviewed PR. Git history shows who changed what and when. |
| **8** | <a href="docs/step-08-argo-rollouts.md"><img src="screenshots/step-08/13-argocd-degraded-but-synced.png" width="420" alt="Step 8: Canary and blue/green with Argo Rollouts"></a> | **[Canary and blue/green with Argo Rollouts](docs/step-08-argo-rollouts.md)**<br>Safer releases than a plain rolling update: canary (a small part of traffic first) and blue/green (a full copy, switch when ready). Includes a bad release that I stopped.<br><br>✅ Canary and blue/green both worked. A bad release was stopped with no user impact and fixed in Git. Cluster and AWS resources were deleted. Cost: zero. |

Each step page has the goal, workflow, exact commands, all screenshots with highlights, errors with fixes, and the result.

## Skills shown

| Area | What I did |
|---|---|
| GitOps | Pull-based delivery, Application, ApplicationSet, auto-sync, `selfHeal`, `prune` |
| Kubernetes on AWS | EKS with `eksctl`, Helm installs, LoadBalancer Services, NodePort traffic path |
| Environments | Kustomize base and overlays, manual prod |
| Release safety | PR promotion, canary, blue/green, `abort`, `git revert` |
| Troubleshooting | Found every cause with a command (`kubectl logs`, `describe`, `aws autoscaling`) |
| Cost and security | Delete with `--cascade`, delete cluster, verify AWS; initial admin secret deleted; no secrets in Git |

## Top problems I solved

| Problem | Cause | Fix |
|---|---|---|
| Cluster create failed after about 25 min | `t3.medium` not free-tier eligible (found with `aws autoscaling describe-scaling-activities`) | Use `c7i-flex.large`, recreate |
| App showed `ERR_EMPTY_RESPONSE` | App listens on 5000, manifests said 8080 (found with `kubectl logs`) | Fix ports in Git, Argo CD applied it |
| Bad image `v3` | Tag does not exist: `ImagePullBackOff` | Users stayed on v2. `abort`, then `git revert` |
| Argo CD `Degraded` but `Synced` after abort | `abort` changes only the cluster, Git still had `v3` | `git revert HEAD --no-edit` and push |

All problems: [docs/troubleshooting.md](docs/troubleshooting.md)

## Tools

| Tool | Version | Use |
|---|---|---|
| Git | 2.53.0 | Version control |
| AWS CLI | 2.43.2 | Manage AWS |
| kubectl | v1.36.7 | Manage Kubernetes (runs Kustomize too) |
| eksctl | 0.232.0 | Create and delete the EKS cluster |
| Helm | v4.3.2 | Install Argo CD and Argo Rollouts |
| Argo CD CLI | v3.6.4 | Control Argo CD (UI showed v3.6.6 in Step 8: the new cluster got a newer Helm chart) |
| kubectl argo rollouts plugin | v1.11.0 | Watch and control rollouts |
| Docker | WSL | Build and push the v2 image |

Environment: Ubuntu on WSL2, VS Code, AWS `ap-south-1`, Kubernetes 1.36, 2 x `c7i-flex.large`.

## Repository layout

| Folder | What is in it |
|---|---|
| `cluster/` | `eksctl-cluster.yaml` |
| `petapp/` | Deployment and Service (plain YAML) |
| `applications/` | Argo CD Application files |
| `kustomize/petapp/` | `base/` and `overlays/dev, staging, prod` |
| `applicationsets/` | `petapp.yaml` |
| `app/` | `app.py` and `Dockerfile` for image v2 |
| `rollouts/` | `petapp-canary/` and `petapp-bluegreen/` |
| `docs/` | One page per step, architecture, troubleshooting, diagrams |
| `screenshots/` | Proof screenshots with highlights |

The trainer's folders (`argocd/`, `base/`, `overlays/`, `hpa/`, `mychart/` and others) are kept as a pattern to learn from. I do not apply them.

## Cost and security

- The cluster is deleted after every session. Final AWS check: no cluster, no load balancer, no instance.
- No passwords, tokens or keys are in this repository. The Argo CD initial admin secret is deleted after the first login.

## Practice note

I used Jira only to assign myself tasks while practising, the way a DevOps engineer plans daily work (my trainer asked for this).
