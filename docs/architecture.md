# Architecture and Flow

[← Back to README](../README.md)

![Architecture](images/architecture.png)

## 1. The idea in one line

**Git is the only place where I change things. Argo CD inside the cluster pulls from Git and makes the cluster match.** Nobody runs `kubectl apply` for the app after the first setup.

## 2. Big picture

```mermaid
flowchart LR
    DEV["Me<br>laptop: WSL Ubuntu + VS Code"] -->|"git push / Pull Request"| GH["GitHub repo<br>eks-argocd-gitops<br>branch main"]
    DEV -->|"docker push v1 v2"| DH["Docker Hub<br>jhansi977/petapp-backend"]
    subgraph AWS["AWS ap-south-1  (EKS cluster, 2 worker nodes)"]
        ACD["Argo CD<br>namespace argocd"]
        subgraph APPS["Workloads"]
            DEVNS["petapp-dev<br>1 replica"]
            STG["petapp-staging<br>2 replicas"]
            PRD["petapp-prod<br>3 replicas"]
            ROL["Argo Rollouts<br>canary + blue/green"]
        end
        ACD -->|"apply"| DEVNS
        ACD -->|"apply"| STG
        ACD -->|"manual sync"| PRD
        ACD -->|"apply"| ROL
    end
    GH -->|"Argo CD pulls<br>every ~3 min or REFRESH"| ACD
    DH -->|"image pull"| APPS
    ELB["AWS load balancer"] --> APPS
    USER["Users / browser"] --> ELB
```

## 3. Traffic path (what a user request does)

```mermaid
flowchart LR
    B["Browser"] --> L["AWS load balancer<br>port 80"] --> N["Worker node<br>NodePort"] --> SV["Kubernetes Service<br>80 to 5000"] --> P1["Pod 1<br>Flask :5000"]
    SV --> P2["Pod 2"]
    SV --> P3["Pod 3"]
```

## 4. Repository layout

| Folder | What is in it |
|---|---|
| `cluster/` | `eksctl-cluster.yaml`, the cluster config |
| `petapp/` | Plain YAML: Deployment and Service |
| `applications/` | Argo CD Application files |
| `kustomize/petapp/` | `base/` and `overlays/dev`, `staging`, `prod` |
| `applicationsets/` | `petapp.yaml`, one file for all environments |
| `app/` | `app.py` and `Dockerfile` for image v2 |
| `rollouts/` | `petapp-canary/` and `petapp-bluegreen/` |
| `docs/` | One page per step, architecture, troubleshooting |
| `screenshots/` | Proof screenshots, with commands and errors highlighted |

The trainer's folders (`argocd/`, `base/`, `overlays/`, `hpa/`, `mychart/` and others) are kept as a pattern to learn from. I do not apply them.

## 5. GitOps loop

```mermaid
sequenceDiagram
    participant Me
    participant Git as GitHub
    participant Argo as Argo CD
    participant K8s as EKS cluster
    Me->>Git: commit and push change
    loop about every 3 minutes
        Argo->>Git: read desired state
    end
    Argo->>K8s: compare Git with live objects
    alt same
        Argo-->>Me: Synced
    else different
        Argo-->>Me: OutOfSync
        Argo->>K8s: apply (auto-sync) or wait for my Sync (prod)
    end
    K8s-->>Argo: Healthy / Degraded
```

Sync settings used in this project:

| Setting | Meaning | Where I used it |
|---|---|---|
| `automated` | Argo CD applies Git changes by itself | dev, staging |
| `selfHeal: true` | Manual changes in the cluster are undone | Step 3 onward |
| `prune: true` | Objects removed from Git are removed from the cluster | Step 4 onward |
| manual sync | A human presses Sync | prod |
| `CreateNamespace=true` | Argo CD creates the namespace | all apps |

## 6. Environments from one base (Kustomize and ApplicationSet)

![Environments](images/environments.png)

```mermaid
flowchart TB
    BASE["kustomize/petapp/base<br>Deployment + Service"] --> D["overlay dev<br>1 replica, namespace petapp-dev"]
    BASE --> S["overlay staging<br>2 replicas, namespace petapp-staging"]
    BASE --> P["overlay prod<br>3 replicas, namespace petapp-prod"]
    AS["ApplicationSet petapp<br>list generator: dev, staging, prod"] -->|"creates"| AD["Application petapp-dev<br>auto-sync"]
    AS --> ASG["Application petapp-staging<br>auto-sync"]
    AS --> AP["Application petapp-prod<br>manual sync"]
    AD --> D
    ASG --> S
    AP --> P
```

## 7. Image promotion (Step 7)

![Release flow](images/promotion-flow.png)

```mermaid
sequenceDiagram
    participant Me
    participant GH as GitHub
    participant A as Argo CD
    Me->>GH: PR 1: dev newTag v2
    GH-->>A: merge to main
    A->>A: dev rolling update to v2
    Me->>GH: PR 2: staging newTag v2
    GH-->>A: merge to main
    A->>A: staging rolling update to v2
    Me->>GH: PR 3: prod newTag v2
    GH-->>A: merge to main
    A-->>Me: prod OutOfSync, waits
    Me->>A: press Sync
    A->>A: prod rolling update to v2
```

## 8. Canary and blue/green (Step 8)

![Rollouts](images/rollouts.png)

### Canary

```mermaid
flowchart LR
    G1["Git: image v2"] --> R1["Step 1: setWeight 20<br>1 of 5 pods on v2"]
    R1 --> P1["pause<br>I check the split"]
    P1 -->|"promote"| R2["setWeight 60"] --> W["wait 30s"] --> F["100% on v2<br>Healthy"]
    G2["Git: bad image v3"] --> BAD["new pods: ImagePullBackOff<br>old v2 pods keep serving"]
    BAD -->|"abort"| DEG["Argo CD: Degraded but Synced"]
    DEG -->|"git revert + push"| OK["Git back to v2<br>Healthy and Synced"]
```

## 9. Blue/green (Step 8, Part D)

```mermaid
flowchart LR
    U["Users"] --> ACT["Service petapp-bluegreen-active"]
    ACT --> BLUE["Blue: v1 pods<br>live"]
    T["My test curl"] --> PRE["Service petapp-bluegreen-preview"]
    PRE --> GREEN["Green: v2 pods<br>3 new pods, no live traffic"]
    GREEN -.->|"promote: active Service switches"| ACT
```

`autoPromotionEnabled: false` means Argo Rollouts waits for me. After promote, the old ReplicaSet is scaled down.

## 10. Cost control

| Item | Cost? | What I did |
|---|---|---|
| EKS control plane | Yes, per hour | Cluster deleted every night |
| NAT gateway | Yes | Removed with the cluster |
| LoadBalancer Services (classic ELB) | Yes | Argo CD apps deleted with `--cascade` first |
| Worker nodes `c7i-flex.large` x 2 | Free-tier eligible here | Removed with the cluster |

Final check: `aws eks list-clusters`, `aws elbv2 describe-load-balancers` and `aws ec2 describe-instances` all returned `[]`.
