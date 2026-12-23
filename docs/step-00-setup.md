# Step 0: Setup

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Get a clean laptop ready (WSL Ubuntu) and put the starting code in my own GitHub repo.

## What I did (workflow)

1. Install and check the tools: Git, AWS CLI, kubectl, eksctl, Helm, Argo CD CLI.
2. Connect the AWS CLI to my AWS account with an IAM user.
3. Clone the trainer's `helm_argo` branch, remove its `.git` folder, start my own repo and push to GitHub.

## Commands (in order)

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

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![Installing the tools. The two highlighted AWS CLI messages are the errors I fixed (see below).](../screenshots/step-00/01-install-tools-and-aws-cli-errors.png)

*Installing the tools. The two highlighted AWS CLI messages are the errors I fixed (see below).*

![All tools respond with their versions.](../screenshots/step-00/02-tool-versions.png)

*All tools respond with their versions.*

![Clone, `git init -b main` and the first commit.](../screenshots/step-00/03-clone-trainer-repo-and-first-commit.png)

*Clone, `git init -b main` and the first commit.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| `unzip` asked `replace aws/README.md?` | The old AWS CLI zip folder was still there. | Answer `A` (replace all). |
| `Found preexisting AWS CLI installation` | An older AWS CLI was already installed. | Run `sudo ./aws/install --update`. |

## Result

Tools ready, AWS login works, my own repo `eks-argocd-gitops` is on GitHub (branch `main`).

**Next:** [Step 1](step-01-setup.md)
