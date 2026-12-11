# EAG-3: Step 1 - Install Argo CD on AWS EKS

**Epic:** eks-argocd-gitops
**Repository:** https://github.com/Jhansi-112/eks-argocd-gitops
**Date:** 2026-12-06

## 1. Objective
Create an EKS cluster with eksctl, install Argo CD with Helm, and secure the admin login.

## 2. Background
- Argo CD is a GitOps tool. It runs inside the cluster and reads Kubernetes YAML from Git.
- It compares Git (desired state) with the cluster (live state) and shows Synced or OutOfSync.
- This is pull-based delivery. CI does not need cluster credentials.

## 3. Environment
| Item | Value |
|---|---|
| Cluster name | eks-argocd-gitops |
| Region | ap-south-1 (Mumbai) |
| Kubernetes | 1.36 (nodes ran v1.36.5-eks) |
| Worker nodes | 2 x c7i-flex.large (managed node group ng-argocd) |
| Argo CD | v3.6.4, installed with the argo/argo-cd Helm chart |
| Namespace | argocd |
| AWS user | argocd-eks-admin |

## 4. Cluster config file
File: `cluster/eksctl-cluster.yaml`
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
A config file is better than one long command. It is saved in Git, and the same cluster can be rebuilt any day.

## 5. Steps, commands and explanation

### 5.1 Check AWS identity and old clusters
```bash
aws sts get-caller-identity
eksctl get cluster --region ap-south-1
```
- The first command shows which AWS user the CLI uses. The ARN ended with `user/argocd-eks-admin`.
- The second command lists clusters in the region, so I do not create a duplicate or leave an old one running.

### 5.2 Create the EKS cluster
```bash
eksctl create cluster -f cluster/eksctl-cluster.yaml
kubectl get nodes
```
- eksctl builds the VPC, the EKS control plane and the worker nodes through CloudFormation. It takes 15 to 20 minutes.
- eksctl also saves the cluster login into `~/.kube/config`, so kubectl works right away.
- Result: 2 nodes in `Ready` state.

### 5.3 Install Argo CD with Helm
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd -n argocd
kubectl get pods -n argocd
```
- `helm repo add` and `update` download the list of Argo charts.
- `kubectl create namespace` makes a separate namespace for Argo CD.
- `helm install` installs all Argo CD parts into that namespace.
- Result: 7 pods in `Running` state.

| Pod | Job |
|---|---|
| argocd-server | UI, CLI and API |
| argocd-repo-server | Reads Git and renders YAML |
| argocd-application-controller | Compares Git with the cluster and syncs |
| argocd-applicationset-controller | Creates many apps from one template |
| argocd-notifications-controller | Sends alerts |
| argocd-dex-server | Single sign-on |
| argocd-redis | Cache |

`argocd-redis-secret-init` is a setup job. It shows `Completed` and then disappears. This is normal.

### 5.4 Open the UI and secure the admin account
Terminal 1 (keep it running):
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Terminal 2:
```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --insecure
argocd account update-password
kubectl delete secret argocd-initial-admin-secret -n argocd
```
- `port-forward` opens the Argo CD server on my laptop at port 8080.
- The first command reads the first random admin password from a Kubernetes secret.
- `argocd login` signs in the CLI. `--insecure` skips the certificate check because the certificate is self-signed.
- `update-password` replaces the default password. The CLI and the UI share the same admin account.
- The last command deletes the first password from the cluster.
- UI: https://localhost:8080 shows Applications (v3.6.4), with no applications yet.

## 6. Errors and troubleshooting

### Error 1: Existing cluster found
- **Symptom:** `eksctl get cluster` showed an older cluster, `eks-gitops-cluster`.
- **Cause:** It was left over from earlier practice and kept costing money.
- **Action:** Deleted the old cluster so it would stop costing money.

### Error 2: Cluster creation failed after 25 minutes
- **Symptom:** eksctl kept printing `waiting for CloudFormation stack ...nodegroup-ng-argocd`, then failed with `exceeded max wait time for StackCreateComplete waiter`.
- **Cause:** The free tier account does not allow `t3.medium`. The nodes never started.
- **How I found it:**
```bash
aws autoscaling describe-scaling-activities --region ap-south-1 --max-items 5 --query "Activities[].[StatusCode,StatusMessage]" --output text
```
The message said: `InvalidParameterCombination - The specified instance type is not eligible for Free Tier`.
- **Allowed types:**
```bash
aws ec2 describe-instance-types --region ap-south-1 --filters Name=free-tier-eligible,Values=true --query "InstanceTypes[].InstanceType" --output text
```
Result: c7i-flex.large, m7i-flex.large, t3.small, t3.micro, t4g.small, t4g.micro, t8i.small, t8i.micro.
- **Fix:** Deleted the failed cluster, changed the type, and created it again.
```bash
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
sed -i 's/t3.medium/c7i-flex.large/' cluster/eksctl-cluster.yaml
eksctl create cluster -f cluster/eksctl-cluster.yaml
```
- **Lesson:** When a create step waits too long, read the Auto Scaling and CloudFormation events to find the real cause. I read the logs before deleting anything.

### Warning (no action needed)
eksctl printed a warning about `vpc-cni` and OIDC. The cluster worked fine, so I ignored it.

### Browser says "Not secure"
Argo CD uses a self-signed certificate. It is safe on a local port-forward. Production needs an Ingress with a real TLS certificate.

## 7. Verification
| Check | Command or place | Result |
|---|---|---|
| Nodes | `kubectl get nodes` | 2 nodes Ready |
| Pods | `kubectl get pods -n argocd` | 7 pods Running |
| UI | https://localhost:8080 | Login works, Applications page opens |
| Default secret | `kubectl get secret -n argocd` | argocd-initial-admin-secret removed |

## 8. Where to see this in AWS Console (region Mumbai)
- EKS: Clusters, eks-argocd-gitops, Compute tab
- EC2: Instances (2 x c7i-flex.large)
- CloudFormation: eksctl-eks-argocd-gitops-cluster and nodegroup stacks
- VPC: eksctl-eks-argocd-gitops-cluster/VPC

## 9. Security and cost
- The admin password is not stored in Git, Jira or these notes.
- The default password secret was deleted.
- EKS costs money while it runs. The control plane alone is $0.10 per hour, plus servers and NAT gateway. I delete the cluster at the end of each session:
```bash
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
```

## 10. Interview points
- Pull-based GitOps: Argo CD runs inside the cluster, so CI holds no cluster credentials.
- Real troubleshooting: found a free tier instance type problem from Auto Scaling events.
- Basic security: rotated the default admin password and deleted the initial secret.
- Port-forward is for labs. Production uses Ingress with TLS and SSO.

## 11. Outcome
Argo CD v3.6.4 runs on EKS and I can log in with a new password. Next is Step 2: deploy the first app from Git.