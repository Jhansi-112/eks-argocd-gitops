# Step 1: Create the EKS cluster and install Argo CD

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Build a real Kubernetes cluster on AWS EKS with `eksctl`, then install Argo CD with Helm.

## What I did (workflow)

1. Write the cluster file `cluster/eksctl-cluster.yaml` (ap-south-1, Kubernetes 1.36, 2 worker nodes).
2. Create the cluster with `eksctl`. First try failed because of the instance type. I found the reason in AWS and fixed it.
3. Install Argo CD with Helm in the `argocd` namespace.
4. Open the UI with `port-forward`, log in, change the admin password, delete the initial admin secret.

## Commands (in order)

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

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![The create command fails after about 25 minutes. The `aws autoscaling` command shows the real reason.](../screenshots/step-01/01-create-cluster-failed-free-tier.png)

*The create command fails after about 25 minutes. The `aws autoscaling` command shows the real reason.*

![List of free-tier instance types, then delete the half-built cluster.](../screenshots/step-01/02-allowed-instance-types-and-delete.png)

*List of free-tier instance types, then delete the half-built cluster.*

![`sed` changes `t3.medium` to `c7i-flex.large`, then I create the cluster again.](../screenshots/step-01/03-fix-instance-type-and-recreate.png)

*`sed` changes `t3.medium` to `c7i-flex.large`, then I create the cluster again.*

![Cluster is ready and the nodes are `Ready`.](../screenshots/step-01/04-cluster-ready-and-nodes.png)

*Cluster is ready and the nodes are `Ready`.*

![All Argo CD pods are `Running` (the init job shows `Completed`).](../screenshots/step-01/05-argocd-pods-running.png)

*All Argo CD pods are `Running` (the init job shows `Completed`).*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| `exceeded max wait time for StackCreateComplete waiter` after about 25 minutes | The CloudFormation stack waited for nodes that never started. I checked the scaling activity:<br>`aws autoscaling describe-scaling-activities --region ap-south-1 --max-items 5 --query "Activities[].[StatusCode,StatusMessage]" --output text`<br>It said `InvalidParameterCombination ... not eligible for Free Tier`. | `t3.medium` is not free-tier eligible on this account. I listed the allowed types with `aws ec2 describe-instance-types ... free-tier-eligible`, deleted the cluster (`eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait`), changed to `c7i-flex.large` and created it again. |
| Old cluster `eks-gitops-cluster` from earlier practice | I checked with `eksctl get cluster` before creating. | Deleted it first so nothing runs in the background and costs money. |
| Browser says `Not secure` on `https://localhost:8080` | Argo CD uses a self-signed certificate. | Safe for a local port-forward. I click Advanced and continue; the CLI uses `--insecure`. |
| Warning about `vpc-cni` / OIDC while creating | Only a warning. | No action needed. |

## Result

2 worker nodes `Ready`, Argo CD running, admin password changed, initial secret deleted.

**Next:** [Step 2](step-02-install.md)
