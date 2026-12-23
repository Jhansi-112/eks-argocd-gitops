<p align="center"><img src="docs/images/banner.png" alt="GitOps with Argo CD on AWS EKS" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/AWS-EKS-f59e0b?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS EKS">
<img src="https://img.shields.io/badge/Argo%20CD-GitOps-ef7b4d?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD">
<img src="https://img.shields.io/badge/Argo-Rollouts-0ea5e9?style=for-the-badge&logo=argo&logoColor=white" alt="Argo Rollouts">
<img src="https://img.shields.io/badge/Kubernetes-1.36-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Helm-Kustomize-0f1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
</p>

# Project 11: GitOps Continuous Delivery with Argo CD on AWS EKS

## Table of contents

1. [Overview](#overview)
2. [Architecture and flow](#architecture-and-flow)
3. [Tools and repo layout](#tools-and-repo-layout)
4. [Step 0: Setup](#step-0-setup)
5. [Step 1: Create the EKS cluster and install Argo CD](#step-1-create-the-eks-cluster-and-install-argo-cd)
6. [Step 2: Deploy my first app from Git (petapp)](#step-2-deploy-my-first-app-from-git-petapp)
7. [Step 3: Drift drill and self-heal](#step-3-drift-drill-and-self-heal)
8. [Step 4: Prune drill](#step-4-prune-drill)
9. [Step 5: Kustomize overlays for dev, staging and prod](#step-5-kustomize-overlays-for-dev-staging-and-prod)
10. [Step 6: One ApplicationSet for all three environments](#step-6-one-applicationset-for-all-three-environments)
11. [Step 7: Promote an image with Pull Requests](#step-7-promote-an-image-with-pull-requests)
12. [Step 8: Canary and blue/green with Argo Rollouts](#step-8-canary-and-bluegreen-with-argo-rollouts)
13. [All problems and fixes](#all-problems-and-fixes)
13. [Results](#results)
13. [Cost and security](#cost-and-security)
13. [What I would add in a real team](#what-i-would-add-in-a-real-team)

## Overview

I built a full **GitOps delivery pipeline** on AWS EKS, step by step, with my own hands. **Git is the only place I change things.** Argo CD runs in the cluster, pulls from Git and keeps the cluster equal to Git.

| | |
|---|---|
| **Problem** | `kubectl apply` from a laptop: no history, hidden manual changes, risky releases |
| **Solution** | Git as source of truth, Argo CD pulls, Kustomize environments, PR promotion, Argo Rollouts |
| **Environments** | dev (1 replica), staging (2), prod (3, manual sync) |
| **Releases** | Rolling update by PR, canary, blue/green, abort and revert |
| **What I proved** | Drift detection, self-heal, prune, safe release, failed release stopped, rollback in Git |
| **Cost control** | Cluster deleted every night. AWS checked: no cluster, no load balancer, no instance |

**How to read the screenshots:** 🟧 **orange box** = command  ·  🟥 **red box** = error  ·  🟩 **green box** = good result  ·  Private text (email, account number) is blurred.

I used Jira only to assign myself tasks while practising, the way a DevOps engineer plans daily work (my trainer asked for this).

## Architecture and flow

![Architecture](docs/images/architecture.png)

### How a change flows

1. I push a change or open a **Pull Request** on GitHub.
2. After the merge, **Argo CD pulls** Git (about every 3 minutes, or REFRESH).
3. Argo CD compares Git with the cluster. Different means `OutOfSync`.
4. **dev and staging** sync by themselves. **prod** waits for me to press Sync.
5. Kubernetes starts the new pods. The **AWS load balancer** sends users to healthy pods.
6. If someone changes the cluster by hand, **self-heal** puts it back.

### Traffic path (what a user request does)

`Browser → AWS load balancer (port 80) → worker node (NodePort) → Kubernetes Service (80 → 5000) → pod (Flask on 5000)`

### Sync settings used

| Setting | Meaning | Where I used it |
|---|---|---|
| `automated` | Argo CD applies Git changes by itself | dev, staging |
| `selfHeal: true` | Manual changes in the cluster are undone | Step 3 onward |
| `prune: true` | Objects removed from Git are removed from the cluster | Step 4 onward |
| manual sync | A human presses Sync | prod |
| `CreateNamespace=true` | Argo CD creates the namespace | all apps |

### One base, three environments, one ApplicationSet

![Environments](docs/images/environments.png)

### Release flow: v1 to v2 with Pull Requests

![Release flow](docs/images/promotion-flow.png)

### Canary and blue/green

![Rollouts](docs/images/rollouts.png)

`autoPromotionEnabled: false` means Argo Rollouts waits for me. After promote, the old ReplicaSet is scaled down.

## Tools and repo layout

| Tool | Version | Use |
|---|---|---|
| Git | 2.53.0 | Version control |
| AWS CLI | 2.43.2 | Manage AWS |
| kubectl | v1.36.7 | Manage Kubernetes (runs Kustomize too) |
| eksctl | 0.232.0 | Create and delete the EKS cluster |
| Helm | v4.3.2 | Install Argo CD and Argo Rollouts |
| Argo CD CLI | v3.6.4 | Control Argo CD (the UI showed v3.6.6 in Step 8 because the new cluster got a newer Helm chart) |
| kubectl argo rollouts plugin | v1.11.0 | Watch and control rollouts |
| Docker | WSL | Build and push the v2 image |

Environment: Ubuntu on WSL2, VS Code, AWS `ap-south-1` (Mumbai), Kubernetes 1.36, 2 x `c7i-flex.large`, Docker Hub image `jhansi977/petapp-backend` (v1, v2).

| Folder | What is in it |
|---|---|
| `cluster/` | `eksctl-cluster.yaml` |
| `petapp/` | Deployment and Service (plain YAML) |
| `applications/` | Argo CD Application files |
| `kustomize/petapp/` | `base/` and `overlays/dev, staging, prod` |
| `applicationsets/` | `petapp.yaml` |
| `app/` | `app.py` and `Dockerfile` for image v2 |
| `rollouts/` | `petapp-canary/` and `petapp-bluegreen/` |
| `docs/images/` | Diagrams used in this README |
| `screenshots/` | Proof screenshots with highlights |

The trainer's folders (`argocd/`, `base/`, `overlays/`, `hpa/`, `mychart/` and others) are kept as a pattern to learn from. I do not apply them.


---

## Step 0: Setup

> **Goal:** Get a clean laptop ready (WSL Ubuntu) and put the starting code in my own GitHub repo.

### What I did (workflow)

1. Install and check the tools: Git, AWS CLI, kubectl, eksctl, Helm, Argo CD CLI.
2. Connect the AWS CLI to my AWS account with an IAM user.
3. Clone the trainer's `helm_argo` branch, remove its `.git` folder, start my own repo and push to GitHub.

### Commands (in order)

**Check all tools**

```bash
git --version
aws --version
kubectl version --client
eksctl version
helm version
argocd version --client
```

**Connect to AWS**

```bash
aws configure
aws sts get-caller-identity
```

**Start my own repo from the trainer code**

```bash
mkdir -p ~/projects && cd ~/projects
git clone -b helm_argo https://github.com/ankit20000/Helm-Argocd.git eks-argocd-gitops
cd ~/projects/eks-argocd-gitops && rm -rf .git
rm -rf .DS_Store mychart/.DS_Store argocd/__pycache__
git init -b main
git add .
git commit -m "Initial code from trainer repo (helm_argo branch)"
git remote add origin https://github.com/Jhansi-112/eks-argocd-gitops.git
git push -u origin main
```

### Screenshots and what each one shows

**0.1** Installing the tools. The two highlighted AWS CLI messages are the errors I fixed (see below).

<img src="screenshots/step-00/01-install-tools-and-aws-cli-errors.png" alt="Installing the tools. The two highlighted AWS CLI messages are the errors I fixed (see below)." width="100%">

**0.2** All tools respond with their versions.

<img src="screenshots/step-00/02-tool-versions.png" alt="All tools respond with their versions." width="100%">

**0.3** Clone, `git init -b main` and the first commit.

<img src="screenshots/step-00/03-clone-trainer-repo-and-first-commit.png" alt="Clone, `git init -b main` and the first commit." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| `unzip` asked `replace aws/README.md?` | The old AWS CLI zip folder was still there. | Answer `A` (replace all). |
| `Found preexisting AWS CLI installation` | An older AWS CLI was already installed. | Run `sudo ./aws/install --update`. |

### Result

✅ Tools ready, AWS login works, my own repo `eks-argocd-gitops` is on GitHub (branch `main`).


---

## Step 1: Create the EKS cluster and install Argo CD

> **Goal:** Build a real Kubernetes cluster on AWS EKS with `eksctl`, then install Argo CD with Helm.

### What I did (workflow)

1. Write the cluster file `cluster/eksctl-cluster.yaml` (ap-south-1, Kubernetes 1.36, 2 worker nodes).
2. Create the cluster with `eksctl`. First try failed because of the instance type. I found the reason in AWS and fixed it.
3. Install Argo CD with Helm in the `argocd` namespace.
4. Open the UI with `port-forward`, log in, change the admin password, delete the initial admin secret.

### Commands (in order)

**Cluster file (key part)**

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: eks-argocd-gitops
  region: ap-south-1
  version: "1.36"
managedNodeGroups:
  - name: ng-argocd
    instanceType: c7i-flex.large
    desiredCapacity: 2
    minSize: 2
    maxSize: 2
    volumeSize: 20
```

**Create the cluster**

```bash
aws sts get-caller-identity
eksctl get cluster --region ap-south-1
eksctl create cluster -f cluster/eksctl-cluster.yaml
kubectl get nodes
```

**Install Argo CD**

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd -n argocd
kubectl get pods -n argocd
```

**Open the UI and secure the login**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# new terminal:
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --insecure
argocd account update-password
kubectl delete secret argocd-initial-admin-secret -n argocd
```

### Screenshots and what each one shows

**1.1** The create command fails after about 25 minutes. The `aws autoscaling` command shows the real reason.

<img src="screenshots/step-01/01-create-cluster-failed-free-tier.png" alt="The create command fails after about 25 minutes. The `aws autoscaling` command shows the real reason." width="100%">

**1.2** List of free-tier instance types, then delete the half-built cluster.

<img src="screenshots/step-01/02-allowed-instance-types-and-delete.png" alt="List of free-tier instance types, then delete the half-built cluster." width="100%">

**1.3** `sed` changes `t3.medium` to `c7i-flex.large`, then I create the cluster again.

<img src="screenshots/step-01/03-fix-instance-type-and-recreate.png" alt="`sed` changes `t3.medium` to `c7i-flex.large`, then I create the cluster again." width="100%">

**1.4** Cluster is ready and the nodes are `Ready`.

<img src="screenshots/step-01/04-cluster-ready-and-nodes.png" alt="Cluster is ready and the nodes are `Ready`." width="100%">

**1.5** All Argo CD pods are `Running` (the init job shows `Completed`).

<img src="screenshots/step-01/05-argocd-pods-running.png" alt="All Argo CD pods are `Running` (the init job shows `Completed`)." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| `exceeded max wait time for StackCreateComplete waiter` after about 25 minutes | The CloudFormation stack waited for nodes that never started. I checked the scaling activity:<br>`aws autoscaling describe-scaling-activities --region ap-south-1 --max-items 5 --query "Activities[].[StatusCode,StatusMessage]" --output text`<br>It said `InvalidParameterCombination ... not eligible for Free Tier`. | `t3.medium` is not free-tier eligible on this account. I listed the allowed types with `aws ec2 describe-instance-types ... free-tier-eligible`, deleted the cluster (`eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait`), changed to `c7i-flex.large` and created it again. |
| Old cluster `eks-gitops-cluster` from earlier practice | I checked with `eksctl get cluster` before creating. | Deleted it first so nothing runs in the background and costs money. |
| Browser says `Not secure` on `https://localhost:8080` | Argo CD uses a self-signed certificate. | Safe for a local port-forward. I click Advanced and continue; the CLI uses `--insecure`. |
| Warning about `vpc-cni` / OIDC while creating | Only a warning. | No action needed. |

### Result

✅ 2 worker nodes `Ready`, Argo CD running, admin password changed, initial secret deleted.


---

## Step 2: Deploy my first app from Git (petapp)

> **Goal:** Deploy a small Flask app (`petapp-backend`) only from Git, using an Argo CD Application.

### What I did (workflow)

1. Push the trainer's image to my own Docker Hub: `jhansi977/petapp-backend:v1`.
2. Write `petapp/deployment.yml` (3 replicas) and `petapp/service.yml` (type LoadBalancer).
3. Create `applications/petapp.yaml` (the Argo CD Application) and apply it once with `kubectl`.
4. Open the AWS load balancer address in the browser and see the app answer.
5. The first page did not open. I read the logs, found the wrong port, fixed it in Git and Argo CD fixed the cluster by itself.

### Commands (in order)

**Image to my Docker Hub**

```bash
export DH_USER=jhansi977
docker login -u $DH_USER
docker pull ankit1111/python-backedn:v1
docker tag ankit1111/python-backedn:v1 $DH_USER/petapp-backend:v1
docker push $DH_USER/petapp-backend:v1
```

**Push the manifests**

```bash
git rm -q --ignore-unmatch petapp/ingress.yml
git add petapp
git commit -m "rename petapp resources, own image, LoadBalancer service"
git push
```

**The Argo CD Application**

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
    syncOptions:
      - CreateNamespace=true
```

**Apply and check**

```bash
kubectl apply -f applications/petapp.yaml
argocd login localhost:8080 --username admin --insecure
argocd app sync petapp
argocd app get petapp
kubectl get svc -n petapp
```

**Find the problem and fix it in Git**

```bash
kubectl logs -n petapp deploy/petapp-backend --tail=30
sed -i 's/containerPort: 8080/containerPort: 5000/' petapp/deployment.yml
sed -i 's/targetPort: 8080/targetPort: 5000/' petapp/service.yml
git add petapp
git commit -m "fix petapp port, app listens on 5000"
git push
```

### Screenshots and what each one shows

**2.1** Docker tag and push to my Docker Hub. The `lost connection to pod` line is the port-forward drop.

<img src="screenshots/step-02/01-docker-login-tag-and-lost-connection.png" alt="Docker tag and push to my Docker Hub. The `lost connection to pod` line is the port-forward drop." width="100%">

**2.2** Application created, `Synced`, and the LoadBalancer Service exists.

<img src="screenshots/step-02/02-app-created-and-synced.png" alt="Application created, `Synced`, and the LoadBalancer Service exists." width="100%">

**2.3** `sed` changes the ports to 5000, commit and push. New pods start.

<img src="screenshots/step-02/03-fix-port-in-git.png" alt="`sed` changes the ports to 5000, commit and push. New pods start." width="100%">

**2.4** Argo CD UI: `Healthy` and `Synced` to the fix commit `8a25ca5`.

<img src="screenshots/step-02/04-argocd-synced-healthy.png" alt="Argo CD UI: `Healthy` and `Synced` to the fix commit `8a25ca5`." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| `YOUR_DOCKERHUB_USERNAME` placeholder in the trainer files | Copy-paste kept the placeholder. | Set `export DH_USER=jhansi977` and use `$DH_USER`. |
| `ERR_EMPTY_RESPONSE` in the browser | I ran `kubectl logs` and saw the app listens on port 5000, but my manifests used 8080. | Changed `containerPort` and `targetPort` to 5000 in Git (commit `8a25ca5`). Argo CD applied it. |
| `lost connection to pod` on `port-forward` | Normal for a long-running port-forward. | Start it again. |
| `argocd login` took the password from my pasted block | I pasted many lines at once. | Run `argocd login` alone and type the password. |

### Result

✅ The app answers `Hello from Backend API` through the AWS load balancer. Everything came from Git.


---

## Step 3: Drift drill and self-heal

> **Goal:** Show that Git is the source of truth: change the cluster by hand (drift), see Argo CD report it, then turn on self-heal.

### What I did (workflow)

1. Scale the deployment from 3 to 5 with `kubectl` (a manual change).
2. Argo CD shows `OutOfSync`. Use `argocd app diff` to see exactly what is different.
3. Add `selfHeal: true` to the Application and apply it.
4. Scale to 5 again. Argo CD puts it back to 3 by itself.

### Commands (in order)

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

### Screenshots and what each one shows

**3.1** First scale command with a typo in `--replicas`. Kubernetes rejects it.

<img src="screenshots/step-03/01-scale-and-replicas-typo.png" alt="First scale command with a typo in `--replicas`. Kubernetes rejects it." width="100%">

**3.2** After scaling, `argocd app get petapp` says `OutOfSync` for the Deployment.

<img src="screenshots/step-03/02-argocd-app-get-outofsync.png" alt="After scaling, `argocd app get petapp` says `OutOfSync` for the Deployment." width="100%">

**3.3** `argocd app diff` shows `replicas: 3` in Git and `5` in the cluster.

<img src="screenshots/step-03/03-argocd-app-diff.png" alt="`argocd app diff` shows `replicas: 3` in Git and `5` in the cluster." width="100%">

**3.4** Self-heal enabled.

<img src="screenshots/step-03/04-apply-selfheal-yaml.png" alt="Self-heal enabled." width="100%">

**3.5** After self-heal, the extra pods go to `Terminating` and the count returns to 3.

<img src="screenshots/step-03/05-extra-pods-terminating.png" alt="After self-heal, the extra pods go to `Terminating` and the count returns to 3." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| `--replicas` value error | I typed the value wrong (empty value). | Wrote `--replicas=5` again. |
| `DIFF` button grey in the UI while `Synced` | Nothing to compare when Git and cluster match. | Expected. It becomes active when the app is `OutOfSync`. |
| Old pods show `Error` when scaled down | Pods being stopped. | Harmless. They disappear. |
| Red X from SonarCloud on commits | Code-scan check from the template, not part of this project. | Ignored. It does not touch Argo CD. |

### Result

✅ Manual change is detected. With self-heal ON, the cluster goes back to what Git says. Git wins.


---

## Step 4: Prune drill

> **Goal:** Show what `prune` does: when a file is removed from Git, should Argo CD also delete the object in the cluster?

### What I did (workflow)

1. Add a ConfigMap `petapp-config` in Git. Argo CD creates it.
2. With `prune: false`, remove the file from Git. The ConfigMap stays in the cluster and the app is `OutOfSync`.
3. Turn on `prune: true`. Remove the file again. The ConfigMap is deleted and the app is `Synced`.
4. At the start of the day I rebuilt the cluster (clusters are deleted every night to save money).

### Commands (in order)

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

### Screenshots and what each one shows

**4.1** New cluster: password change, delete initial secret, apply the Application, app answers.

<img src="screenshots/step-04/01-rebuild-login-and-redeploy.png" alt="New cluster: password change, delete initial secret, apply the Application, app answers." width="100%">

**4.2** Prune OFF: `git rm`, push. The ConfigMap is still in the cluster (`kubectl get configmap`).

<img src="screenshots/step-04/02-git-rm-configmap.png" alt="Prune OFF: `git rm`, push. The ConfigMap is still in the cluster (`kubectl get configmap`)." width="100%">

**4.3** Argo CD shows `OutOfSync`. The ConfigMap is the extra object.

<img src="screenshots/step-04/03-prune-off-outofsync.png" alt="Argo CD shows `OutOfSync`. The ConfigMap is the extra object." width="100%">

**4.4** Prune ON: the extra object is deleted and the app is `Synced` again.

<img src="screenshots/step-04/04-prune-on-synced.png" alt="Prune ON: the extra object is deleted and the app is `Synced` again." width="100%">

**4.5** Error: I pasted terminal output as commands.

<img src="screenshots/step-04/05-error-pasted-output-as-commands.png" alt="Error: I pasted terminal output as commands." width="100%">

**4.6** Stray file `main` removed. `NotFound` here proves the ConfigMap was pruned.

<img src="screenshots/step-04/06-stray-file-main-removed.png" alt="Stray file `main` removed. `NotFound` here proves the ConfigMap was pruned." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| I clicked DELETE on the app in the UI by mistake | The app disappeared. | Rebuilt it in one line: `kubectl apply -f applications/petapp.yaml`. This is GitOps: the file in Git is the app. |
| Check after `git push` shows the old state | Argo CD polls Git about every 3 minutes. | Click REFRESH in the UI or wait. |
| Port-forward keeps dropping | Long port-forward sessions break. | Loop: `while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done` |
| `syntax error near unexpected token` / `command not found` | I pasted output lines, not only commands. | Copy only the command lines. |
| Empty file called `main` in the repo folder | A mistyped command created it. | `rm main`. |
| `kubectl apply` says `configured` | The object already existed. | Normal, not an error. |

### Result

✅ With prune OFF, deleted files stay in the cluster. With prune ON, the cluster follows Git completely.


---

## Step 5: Kustomize overlays for dev, staging and prod

> **Goal:** One base, three environments. Same app, different replicas and namespaces.

### What I did (workflow)

1. Look at the trainer's `base/` and `overlays/`. They are for a different app (Caddy), so I build my own.
2. Create `kustomize/petapp/base` and overlays `dev` (1 replica), `staging` (2) and `prod` (3).
3. Check each overlay with `kubectl kustomize` before pushing.
4. Create one Argo CD Application per environment. Dev and staging auto-sync. Prod is manual.
5. Change prod replicas to 4 in Git: prod becomes `OutOfSync` and waits for me. Change back to 3.

### Commands (in order)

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

### Screenshots and what each one shows

**5.1** `kubectl kustomize` preview: namespace, replicas, type and image per environment.

<img src="screenshots/step-05/01-kustomize-preview.png" alt="`kubectl kustomize` preview: namespace, replicas, type and image per environment." width="100%">

**5.2** Three applications created. Dev and staging `Synced` and `Healthy`.

<img src="screenshots/step-05/02-three-applications-created.png" alt="Three applications created. Dev and staging `Synced` and `Healthy`." width="100%">

**5.3** Prod `OutOfSync`: Git says 4, but prod is manual so it waits.

<img src="screenshots/step-05/03-prod-outofsync-after-git-change.png" alt="Prod `OutOfSync`: Git says 4, but prod is manual so it waits." width="100%">

**5.4** All three environments `Synced` and `Healthy`.

<img src="screenshots/step-05/04-all-three-synced-healthy.png" alt="All three environments `Synced` and `Healthy`." width="100%">

**5.5** Prod set back to 3: one extra pod `Terminating`.

<img src="screenshots/step-05/05-prod-scale-test.png" alt="Prod set back to 3: one extra pod `Terminating`." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| Preview showed Service type `ClusterIP` | The base service file was the trainer's, not mine. | `cp petapp/service.yml kustomize/petapp/base/service.yaml` (type LoadBalancer). |
| Trainer `base/` and `overlays/` do not fit petapp | They deploy a Caddy app. | Built my own under `kustomize/petapp/`. The trainer folders stay untouched. |
| Prod `OutOfSync` / `Missing` at first | Prod has no auto-sync, by design. | Expected. Sync prod by hand. |
| Applying a whole folder created wrong objects | The folder holds many files. | Apply the files one by one. |

### Result

✅ Three environments from one base. Prod needs a human to press Sync.


---

## Step 6: One ApplicationSet for all three environments

> **Goal:** Replace three Application files with one ApplicationSet.

### What I did (workflow)

1. Delete the three Step 5 applications with `--cascade` so their resources and AWS load balancers are removed first.
2. Write `applicationsets/petapp.yaml` with a list generator (dev, staging, prod) and a `templatePatch`: dev and staging auto-sync, prod manual.
3. Test with `--dry-run=server`, then apply. Argo CD creates the 3 apps.
4. Sync prod by hand. Delete a child app on purpose and watch the ApplicationSet create it again.

### Commands (in order)

**Remove the old apps**

```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete petapp-dev --cascade -y
argocd app delete petapp-staging --cascade -y
argocd app delete petapp-prod --cascade -y
kubectl get applications -n argocd
kubectl get svc -A | grep LoadBalancer
```

**The ApplicationSet**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: petapp
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - list:
        elements:
          - env: dev
            autoSync: "true"
          - env: staging
            autoSync: "true"
          - env: prod
            autoSync: "false"
  template:
    metadata:
      name: 'petapp-{{.env}}'
      finalizers:
        - resources-finalizer.argocd.argoproj.io
    spec:
      project: default
      source:
        repoURL: https://github.com/Jhansi-112/eks-argocd-gitops.git
        targetRevision: main
        path: 'kustomize/petapp/overlays/{{.env}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'petapp-{{.env}}'
      syncPolicy:
        syncOptions:
          - CreateNamespace=true
  templatePatch: |
    {{- if eq .autoSync "true" }}
    spec:
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    {{- end }}
```

**Test, push, apply**

```bash
wc -l applicationsets/petapp.yaml
kubectl apply --dry-run=server -f applicationsets/petapp.yaml
git add applicationsets/
git commit -m "add petapp ApplicationSet for dev, staging and prod"
git push
kubectl apply -f applicationsets/petapp.yaml
kubectl get applicationset -n argocd
kubectl get applications -n argocd
```

**Sync prod and try deleting a child**

```bash
argocd app sync petapp-prod
kubectl get applications -n argocd
kubectl delete application petapp-dev -n argocd
kubectl get applications -n argocd
```

### Screenshots and what each one shows

**6.1** File check and server dry run.

<img src="screenshots/step-06/01-applicationset-dry-run.png" alt="File check and server dry run." width="100%">

**6.2** `applicationset ... created` and three apps appear. Prod is `OutOfSync` / `Missing`.

<img src="screenshots/step-06/02-applicationset-creates-three-apps.png" alt="`applicationset ... created` and three apps appear. Prod is `OutOfSync` / `Missing`." width="100%">

**6.3** `argocd app sync petapp-prod`.

<img src="screenshots/step-06/03-sync-prod-by-hand.png" alt="`argocd app sync petapp-prod`." width="100%">

**6.4** I delete `petapp-dev`. About a second later the ApplicationSet creates it again.

<img src="screenshots/step-06/04-delete-dev-app-by-hand.png" alt="I delete `petapp-dev`. About a second later the ApplicationSet creates it again." width="100%">

**6.5** UI: all three apps `Healthy` and `Synced`.

<img src="screenshots/step-06/05-all-apps-healthy.png" alt="UI: all three apps `Healthy` and `Synced`." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| Name clash with the old Step 5 apps | Same names as the ApplicationSet children. | Deleted the old apps first with `--cascade`, which also removes the AWS load balancers. |
| `broken pipe` lines in the port-forward terminal | Port-forward noise. | Not an error. |
| Deleted child app comes back | The ApplicationSet owns it. | Expected. To remove an environment, remove it from the generator list in Git. |

### Result

✅ One file controls all environments. Dev and staging auto-sync. Prod stays manual.


---

## Step 7: Promote an image with Pull Requests

> **Goal:** Release v2 the GitOps way: dev first, then staging, then prod. Every move is a Pull Request.

### What I did (workflow)

1. Build image v2. The app source was not on my laptop, so I read it from the v1 image with `docker inspect` and `docker run`, then built v2 `FROM` v1.
2. Test v2 locally, push it to Docker Hub, add `app/` to Git.
3. PR #1: change `newTag` to v2 in the dev overlay. PR #2: staging. PR #3: prod.
4. After each merge, Argo CD updates that environment (rolling update). Prod stays `OutOfSync` until I press Sync.

### Commands (in order)

**Read the old app from the image**

```bash
grep -rl "Hello from Backend API" ~/projects --include=*.py 2>/dev/null
docker inspect jhansi977/petapp-backend:v1 --format 'Workdir: {{.Config.WorkingDir}} | Entrypoint: {{.Config.Entrypoint}} | Cmd: {{.Config.Cmd}}'
docker run --rm --entrypoint sh jhansi977/petapp-backend:v1 -c "pwd; ls -la; head -40 *.py"
```

**Build and test v2**

```bash
mkdir -p app
cat > app/app.py <<'EOF'
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Backend API v2"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF
cat > app/Dockerfile <<'EOF'
FROM jhansi977/petapp-backend:v1
COPY app.py /app/app.py
EOF
docker build -t jhansi977/petapp-backend:v2 app/
docker run --rm -d -p 5001:5000 --name petapp-test jhansi977/petapp-backend:v2
sleep 3
curl http://localhost:5001
docker rm -f petapp-test
```

**Push the image and the source**

```bash
docker push jhansi977/petapp-backend:v2
git add app/
git commit -m "add petapp v2 source (Dockerfile and app.py)"
git push
```

**Promotion branch (dev). Same for staging and prod.**

```bash
git checkout -b promote-dev-v2
sed -i 's/newTag: v1/newTag: v2/' kustomize/petapp/overlays/dev/kustomization.yaml
git diff
git add kustomize/petapp/overlays/dev/kustomization.yaml
git commit -m "promote petapp v2 to dev"
git push -u origin promote-dev-v2
# open Pull Request on GitHub, review, merge
git checkout main
git pull
```

**Check each environment**

```bash
for e in dev staging prod; do echo -n "$e: "; kubectl get deployment petapp-backend -n petapp-$e -o jsonpath='{.spec.template.spec.containers[0].image}'; echo; done
for e in dev staging prod; do echo -n "$e: "; curl -s http://$(kubectl get svc petapp-backend -n petapp-$e -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo; done
kubectl get applications -n argocd
```

### Screenshots and what each one shows

**7.1** Reading the v1 app source from the image.

<img src="screenshots/step-07/01-read-app-source-from-image.png" alt="Reading the v1 app source from the image." width="100%">

**7.2** Build v2, local test returns `Hello from Backend API v2`, `docker push`.

<img src="screenshots/step-07/02-build-test-push-v2.png" alt="Build v2, local test returns `Hello from Backend API v2`, `docker push`." width="100%">

**7.3** Branch `promote-dev-v2`, change the tag, push.

<img src="screenshots/step-07/03-promote-dev-branch-and-push.png" alt="Branch `promote-dev-v2`, change the tag, push." width="100%">

**7.4** After the merge: image tag per environment.

<img src="screenshots/step-07/04-after-merge-check-images.png" alt="After the merge: image tag per environment." width="100%">

**7.5** Prod is `OutOfSync` after the merge. Dev and staging are already on v2.

<img src="screenshots/step-07/05-prod-outofsync-after-merge.png" alt="Prod is `OutOfSync` after the merge. Dev and staging are already on v2." width="100%">

**7.6** Prod sync and the final check.

<img src="screenshots/step-07/06-prod-sync-and-final-check.png" alt="Prod sync and the final check." width="100%">

**7.7** Argo CD UI: prod `Synced` to the prod merge commit.

<img src="screenshots/step-07/07-prod-synced-to-merge-commit.png" alt="Argo CD UI: prod `Synced` to the prod merge commit." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| App source not on my laptop | Only the image had it. | Read it with `docker inspect` and `docker run`, then built v2 `FROM` v1. |
| Output glued to the container name in the terminal | `curl` output has no newline. | Display issue only, not an error. |
| PR compare page confusing | GitHub shows nothing to compare if the branch has no new commit. | Push the commit first, then open the PR. |
| Prod stayed on v1 after merge | Prod is manual by design. | The first Sync in the UI did the real rollout. Later CLI `argocd app diff` and `sync` changed nothing. |

### Result

✅ v1 to v2 went dev, then staging, then prod, each with a reviewed PR. Git history shows who changed what and when.


---

## Step 8: Canary and blue/green with Argo Rollouts

> **Goal:** Safer releases than a plain rolling update: canary (a small part of traffic first) and blue/green (a full copy, switch when ready). Includes a bad release that I stopped.

### What I did (workflow)

1. Part A: new cluster, Argo CD with Helm, Argo Rollouts controller with Helm, `kubectl argo rollouts` plugin.
2. Part B: canary. Release v2 with steps `20%`, pause, `60%`, wait 30 s. Check the traffic split. Promote.
3. Part C: release a bad image `v3` (does not exist). Pods fail with `ImagePullBackOff`, but users still get v2. Abort the rollout, then fix Git with `git revert`.
4. Part D: blue/green. Active Service stays on v1, preview Service shows v2. Test preview, then promote.
5. Cleanup: delete apps with `--cascade`, delete the cluster, check that AWS has nothing left.

### Commands (in order)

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

### Screenshots and what each one shows

**8.1** New cluster created (11 Dec).

<img src="screenshots/step-08/01-rebuild-cluster.png" alt="New cluster created (11 Dec)." width="100%">

**8.2** Argo CD installed with Helm. 7 pods `Running`.

<img src="screenshots/step-08/02-helm-install-argocd-pods.png" alt="Argo CD installed with Helm. 7 pods `Running`." width="100%">

**8.3** Rollouts controller pods `Running` and the `rollouts.argoproj.io` CRD exists.

<img src="screenshots/step-08/03-argo-rollouts-controller-and-crd.png" alt="Rollouts controller pods `Running` and the `rollouts.argoproj.io` CRD exists." width="100%">

**8.4** Plugin download, `chmod`, move to `~/.local/bin`.

<img src="screenshots/step-08/04-install-rollouts-plugin.png" alt="Plugin download, `chmod`, move to `~/.local/bin`." width="100%">

**8.5** Canary at step 1: the Rollout is `Paused` with 20% on the new version.

<img src="screenshots/step-08/05-canary-release-paused.png" alt="Canary at step 1: the Rollout is `Paused` with 20% on the new version." width="100%">

**8.6** Argo CD shows `Suspended` while the Rollout waits.

<img src="screenshots/step-08/06-argocd-canary-suspended.png" alt="Argo CD shows `Suspended` while the Rollout waits." width="100%">

**8.7** Traffic split (14 old : 6 new in 20 calls) and the promote command.

<img src="screenshots/step-08/07-canary-traffic-split-and-promote.png" alt="Traffic split (14 old : 6 new in 20 calls) and the promote command." width="100%">

**8.8** After promote: `Healthy`, 5 of 5 pods on v2.

<img src="screenshots/step-08/08-argocd-canary-healthy.png" alt="After promote: `Healthy`, 5 of 5 pods on v2." width="100%">

**8.9** Bad release `v3` is committed. Rollout shows `SetWeight` stuck.

<img src="screenshots/step-08/09-bad-image-v3-commit.png" alt="Bad release `v3` is committed. Rollout shows `SetWeight` stuck." width="100%">

**8.10** New pods fail with `ImagePullBackOff`. The image tag does not exist.

<img src="screenshots/step-08/10-imagepullbackoff.png" alt="New pods fail with `ImagePullBackOff`. The image tag does not exist." width="100%">

**8.11** 20 of 20 requests still answer v2. Old pods keep serving.

<img src="screenshots/step-08/11-users-still-on-v2.png" alt="20 of 20 requests still answer v2. Old pods keep serving." width="100%">

**8.12** `kubectl argo rollouts abort`.

<img src="screenshots/step-08/12-abort-rollout.png" alt="`kubectl argo rollouts abort`." width="100%">

**8.13** Argo CD: `Degraded` (rollout aborted) but `Synced`, because Git still has the bad image.

<img src="screenshots/step-08/13-argocd-degraded-but-synced.png" alt="Argo CD: `Degraded` (rollout aborted) but `Synced`, because Git still has the bad image." width="100%">

**8.14** `git revert HEAD --no-edit` and push.

<img src="screenshots/step-08/14-git-revert-fix.png" alt="`git revert HEAD --no-edit` and push." width="100%">

**8.15** Argo CD `Healthy` and `Synced` to the revert commit `6a5b366`.

<img src="screenshots/step-08/15-argocd-healthy-after-revert.png" alt="Argo CD `Healthy` and `Synced` to the revert commit `6a5b366`." width="100%">

**8.16** Blue/green app created. 3 pods on v1, `stable, active`.

<img src="screenshots/step-08/16-bluegreen-created.png" alt="Blue/green app created. 3 pods on v1, `stable, active`." width="100%">

**8.17** Argo CD tree with two Services: `active` and `preview`.

<img src="screenshots/step-08/17-active-and-preview-services.png" alt="Argo CD tree with two Services: `active` and `preview`." width="100%">

**8.18** Release v2 to blue/green (commit `b814296`).

<img src="screenshots/step-08/18-release-v2-to-bluegreen.png" alt="Release v2 to blue/green (commit `b814296`)." width="100%">

**8.19** Preview Service answers v2. Active Service still answers v1.

<img src="screenshots/step-08/19-preview-v2-active-v1.png" alt="Preview Service answers v2. Active Service still answers v1." width="100%">

**8.20** `promote`: active Service moves to v2.

<img src="screenshots/step-08/20-promote-bluegreen.png" alt="`promote`: active Service moves to v2." width="100%">

**8.21** Final Argo CD tree: 3 pods on v2, old ReplicaSet scaled down.

<img src="screenshots/step-08/21-argocd-tree-final.png" alt="Final Argo CD tree: 3 pods on v2, old ReplicaSet scaled down." width="100%">

**8.22** `argocd app delete --cascade -y` and pods `Terminating`.

<img src="screenshots/step-08/22-cleanup-delete-apps.png" alt="`argocd app delete --cascade -y` and pods `Terminating`." width="100%">

**8.23** `eksctl delete cluster`, then clusters, load balancers and instances all return `[]`.

<img src="screenshots/step-08/23-delete-cluster-and-check.png" alt="`eksctl delete cluster`, then clusters, load balancers and instances all return `[]`." width="100%">

### Errors and troubleshooting

| Problem | How I found the cause | Fix |
|---|---|---|
| `unknown command "argo"` for kubectl | The Rollouts plugin was not installed yet. | Install it to `~/.local/bin` (no `sudo` needed) and add that folder to `PATH` in `~/.bashrc`. |
| Second port-forward: `address already in use` on 8080 | One port-forward was already running. | Use the one that runs, or stop it first. |
| Stray word `clear` typed into `applications/petapp-canary.yaml` | Shown as `M` in `git status`. | `git checkout -- applications/petapp-canary.yaml`. |
| Bad image `v3`: `ImagePullBackOff` | `kubectl argo rollouts get rollout ... --watch` stuck at `SetWeight`; `kubectl describe pod` shows the image pull error. | Users were safe (20 of 20 on v2). Abort first, then fix Git. |
| After abort Argo CD says `Degraded`, but `Synced` | `abort` changes only the cluster. Git still has `v3`. | `git revert HEAD --no-edit` and push. Argo CD sync reuses the old v2 ReplicaSet. |
| Argo CD UI shows v3.6.6 here, earlier steps v3.6.4 | The new cluster installed a newer Helm chart. | No effect on the work. |
| `couldn't attach to pod/curl-test` warning and glued output | Normal for `kubectl run --rm -it` with a short command. | Ignore. The `v2` answer is the proof. |

### Result

✅ Canary and blue/green both worked. A bad release was stopped with no user impact and fixed in Git. Cluster and AWS resources were deleted. Cost: zero.


---

## All problems and fixes

My method every time: **read the message, find the real cause with a command, fix it in Git (or in the config), check again.**

| Step | Problem | How I found the cause | Fix |
|---|---|---|---|
| 0 | `unzip` asked `replace aws/README.md?` | The old AWS CLI zip folder was still there. | Answer `A` (replace all). |
| 0 | `Found preexisting AWS CLI installation` | An older AWS CLI was already installed. | Run `sudo ./aws/install --update`. |
| 1 | `exceeded max wait time for StackCreateComplete waiter` after about 25 minutes | The CloudFormation stack waited for nodes that never started. I checked the scaling activity: `aws autoscaling describe-scaling-activities --region ap-south-1 --max-items 5 --query "Activities[].[StatusCode,StatusMessage]" --output text` It said `InvalidParameterCombination ... not eligible for Free Tier`. | `t3.medium` is not free-tier eligible on this account. I listed the allowed types with `aws ec2 describe-instance-types ... free-tier-eligible`, deleted the cluster (`eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait`), changed to `c7i-flex.large` and created it again. |
| 1 | Old cluster `eks-gitops-cluster` from earlier practice | I checked with `eksctl get cluster` before creating. | Deleted it first so nothing runs in the background and costs money. |
| 1 | Browser says `Not secure` on `https://localhost:8080` | Argo CD uses a self-signed certificate. | Safe for a local port-forward. I click Advanced and continue; the CLI uses `--insecure`. |
| 1 | Warning about `vpc-cni` / OIDC while creating | Only a warning. | No action needed. |
| 2 | `YOUR_DOCKERHUB_USERNAME` placeholder in the trainer files | Copy-paste kept the placeholder. | Set `export DH_USER=jhansi977` and use `$DH_USER`. |
| 2 | `ERR_EMPTY_RESPONSE` in the browser | I ran `kubectl logs` and saw the app listens on port 5000, but my manifests used 8080. | Changed `containerPort` and `targetPort` to 5000 in Git (commit `8a25ca5`). Argo CD applied it. |
| 2 | `lost connection to pod` on `port-forward` | Normal for a long-running port-forward. | Start it again. |
| 2 | `argocd login` took the password from my pasted block | I pasted many lines at once. | Run `argocd login` alone and type the password. |
| 3 | `--replicas` value error | I typed the value wrong (empty value). | Wrote `--replicas=5` again. |
| 3 | `DIFF` button grey in the UI while `Synced` | Nothing to compare when Git and cluster match. | Expected. It becomes active when the app is `OutOfSync`. |
| 3 | Old pods show `Error` when scaled down | Pods being stopped. | Harmless. They disappear. |
| 3 | Red X from SonarCloud on commits | Code-scan check from the template, not part of this project. | Ignored. It does not touch Argo CD. |
| 4 | I clicked DELETE on the app in the UI by mistake | The app disappeared. | Rebuilt it in one line: `kubectl apply -f applications/petapp.yaml`. This is GitOps: the file in Git is the app. |
| 4 | Check after `git push` shows the old state | Argo CD polls Git about every 3 minutes. | Click REFRESH in the UI or wait. |
| 4 | Port-forward keeps dropping | Long port-forward sessions break. | Loop: `while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done` |
| 4 | `syntax error near unexpected token` / `command not found` | I pasted output lines, not only commands. | Copy only the command lines. |
| 4 | Empty file called `main` in the repo folder | A mistyped command created it. | `rm main`. |
| 4 | `kubectl apply` says `configured` | The object already existed. | Normal, not an error. |
| 5 | Preview showed Service type `ClusterIP` | The base service file was the trainer's, not mine. | `cp petapp/service.yml kustomize/petapp/base/service.yaml` (type LoadBalancer). |
| 5 | Trainer `base/` and `overlays/` do not fit petapp | They deploy a Caddy app. | Built my own under `kustomize/petapp/`. The trainer folders stay untouched. |
| 5 | Prod `OutOfSync` / `Missing` at first | Prod has no auto-sync, by design. | Expected. Sync prod by hand. |
| 5 | Applying a whole folder created wrong objects | The folder holds many files. | Apply the files one by one. |
| 6 | Name clash with the old Step 5 apps | Same names as the ApplicationSet children. | Deleted the old apps first with `--cascade`, which also removes the AWS load balancers. |
| 6 | `broken pipe` lines in the port-forward terminal | Port-forward noise. | Not an error. |
| 6 | Deleted child app comes back | The ApplicationSet owns it. | Expected. To remove an environment, remove it from the generator list in Git. |
| 7 | App source not on my laptop | Only the image had it. | Read it with `docker inspect` and `docker run`, then built v2 `FROM` v1. |
| 7 | Output glued to the container name in the terminal | `curl` output has no newline. | Display issue only, not an error. |
| 7 | PR compare page confusing | GitHub shows nothing to compare if the branch has no new commit. | Push the commit first, then open the PR. |
| 7 | Prod stayed on v1 after merge | Prod is manual by design. | The first Sync in the UI did the real rollout. Later CLI `argocd app diff` and `sync` changed nothing. |
| 8 | `unknown command "argo"` for kubectl | The Rollouts plugin was not installed yet. | Install it to `~/.local/bin` (no `sudo` needed) and add that folder to `PATH` in `~/.bashrc`. |
| 8 | Second port-forward: `address already in use` on 8080 | One port-forward was already running. | Use the one that runs, or stop it first. |
| 8 | Stray word `clear` typed into `applications/petapp-canary.yaml` | Shown as `M` in `git status`. | `git checkout -- applications/petapp-canary.yaml`. |
| 8 | Bad image `v3`: `ImagePullBackOff` | `kubectl argo rollouts get rollout ... --watch` stuck at `SetWeight`; `kubectl describe pod` shows the image pull error. | Users were safe (20 of 20 on v2). Abort first, then fix Git. |
| 8 | After abort Argo CD says `Degraded`, but `Synced` | `abort` changes only the cluster. Git still has `v3`. | `git revert HEAD --no-edit` and push. Argo CD sync reuses the old v2 ReplicaSet. |
| 8 | Argo CD UI shows v3.6.6 here, earlier steps v3.6.4 | The new cluster installed a newer Helm chart. | No effect on the work. |
| 8 | `couldn't attach to pod/curl-test` warning and glued output | Normal for `kubectl run --rm -it` with a short command. | Ignore. The `v2` answer is the proof. |

### Debug commands I used most

```bash
kubectl get pods -A
kubectl describe pod <pod> -n <namespace>
kubectl logs -n <namespace> deploy/<name> --tail=30
argocd app get <app>
argocd app diff <app>
kubectl get applications -n argocd
kubectl argo rollouts get rollout <name> -n <namespace> --watch
```

### Rebuild routine (start of the day)

```bash
git pull
aws sts get-caller-identity
eksctl get cluster --region ap-south-1
eksctl create cluster -f cluster/eksctl-cluster.yaml
kubectl get nodes
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd
kubectl get pods -n argocd
while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done
```

### Cleanup routine (end of the day, so nothing costs money)

```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete <app-name> --cascade -y
kubectl get applications -n argocd
kubectl get svc -A | grep LoadBalancer
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
aws eks list-clusters --region ap-south-1
aws elbv2 describe-load-balancers --region ap-south-1 --query 'LoadBalancers[].LoadBalancerName'
aws ec2 describe-instances --region ap-south-1 --filters Name=instance-state-name,Values=running,pending --query 'Reservations[].Instances[].InstanceId'
```

## Results

| Item | Result |
|---|---|
| Cluster | EKS in `ap-south-1`, 2 worker nodes, created and deleted many times |
| Environments | dev (1), staging (2), prod (3 replicas) from one base |
| Release path | v1 to v2 with 3 Pull Requests, prod by manual sync |
| Canary | 20% then 60% then 100%, split checked with `curl` |
| Failed release | Bad image `v3` stopped. Users stayed on v2 (20 of 20 requests) |
| Blue/green | Preview tested on v2 while active stayed on v1, then promoted |
| Cost | Cluster deleted. AWS check shows no cluster, no load balancer, no instance |

## Cost and security

- The cluster is deleted after every session. Final AWS check: no cluster, no load balancer, no instance.
- No passwords, tokens or keys are in this repository. The Argo CD initial admin secret is deleted after the first login.
- Load balancers and the NAT gateway cost money, so Argo CD apps are deleted with `--cascade` first, then the cluster.

## What I would add in a real team

- CI to build and scan the image, then write the new tag to Git
- Argo CD SSO and RBAC instead of one admin user
- Sealed Secrets or External Secrets
- Analysis steps in Argo Rollouts (metrics check before promote)
- Slack notifications for `OutOfSync` and `Degraded`

---

Author: Jhansi Bukke · DevOps / SRE · [GitHub](https://github.com/Jhansi-112)
