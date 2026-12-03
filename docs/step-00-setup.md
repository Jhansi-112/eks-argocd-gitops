# EAG-2: Step 0 - Environment Setup and Repository Bootstrap

**Epic:** eks-argocd-gitops
**Repository:** https://github.com/Jhansi-112/eks-argocd-gitops

## 1. Objective
Prepare the workstation, AWS access and Git repository for GitOps delivery on AWS EKS using Argo CD.

## 2. Environment
| Item | Value |
|---|---|
| OS | Ubuntu on WSL2 (Windows) |
| Editor | VS Code |
| AWS Region | ap-south-1 |
| IAM User | argocd-eks-admin |

## 3. Tools Installed
| Tool | Version | Purpose |
|---|---|---|
| Git | 2.53.0 | Version control |
| AWS CLI | 2.43.2 | Manage AWS from terminal |
| kubectl | v1.36.7 | Manage Kubernetes |
| eksctl | 0.232.0 | Create and delete EKS clusters |
| Helm | v4.3.2 | Kubernetes package manager |
| Argo CD CLI | v3.6.4 | Manage Argo CD from terminal |

Verify:
```bash
git --version
aws --version
kubectl version --client
eksctl version
helm version
argocd version --client
```

## 4. AWS Configuration
1. Created IAM user `argocd-eks-admin`.
2. Attached `AdministratorAccess` (practice only).
3. Created a CLI access key.
4. Configured the AWS CLI:
```bash
aws configure
aws sts get-caller-identity
```

## 5. Repository Bootstrap
- Source: https://github.com/ankit20000/Helm-Argocd.git (branch `helm_argo`)
- Target: `eks-argocd-gitops` (branch `main`)
- Method: clone, not fork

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

## 6. Issue and Fix
| Issue | Cause | Fix |
|---|---|---|
| unzip asked to replace `aws/README.md` | AWS CLI files already existed in `/tmp` | Selected `A` (replace all) |

## 7. Security
- Access keys are never committed to Git.
- The access key will be deleted after the project.

## 8. Outcome
Environment is ready for Step 1: Install Argo CD on EKS.