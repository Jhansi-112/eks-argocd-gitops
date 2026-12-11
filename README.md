# Project 11: GitOps on AWS EKS with Argo CD

**By:** Jhansi (GitHub: Jhansi-112)
**Repository:** https://github.com/Jhansi-112/eks-argocd-gitops
**Jira:** project EAG, epic EAG-1 (one ticket per step)
**Dates:** 2026-12-06 to 2026-12-11

## 1. What this project is

This is a hands-on GitOps project on AWS EKS. Git is the single source of truth. Argo CD runs inside the cluster, watches my GitHub repo, and makes the cluster match what is in Git.

In 8 steps I built this:
- An EKS cluster, created with eksctl.
- Argo CD, installed with Helm.
- An app (petapp) deployed from Git.
- Drift and prune drills (what Argo CD does when the cluster or Git changes).
- Kustomize overlays for dev, staging and prod.
- One ApplicationSet that creates all 3 apps.
- Image promotion with Pull Requests (v1 to v2).
- Canary and blue/green releases with Argo Rollouts, including a bad release that was stopped and rolled back.

The cluster was deleted at the end of each working day to save cost. Everything is in Git, so it was rebuilt every morning.

## 2. The 8 steps at a glance

| Step | Jira | What I did | Result |
|---|---|---|---|
| 0 | EAG-2 | Set up tools, AWS access and the repo | Ready to start |
| 1 | EAG-3 | EKS cluster, Argo CD with Helm, CLI login, new admin password | 2 nodes Ready, 7 Argo CD pods Running |
| 2 | EAG-4 | Deployed petapp from Git (UI first, then Application YAML) | Synced and Healthy, 3 pods, AWS load balancer |
| 3 | EAG-5 | Drift drill with self-heal | Argo CD fixed a manual change in about 2 seconds |
| 4 | EAG-6 | Prune drill (prune OFF and ON) | Prune ON deleted the leftover item |
| 5 | EAG-7 | Kustomize base and overlays for dev, staging, prod | 3 environments from one base |
| 6 | EAG-8 | One ApplicationSet for all 3 apps | Dev and staging auto-sync, prod manual |
| 7 | EAG-9 | Promote image v1 to v2 with 3 Pull Requests | All 3 environments on v2 |
| 8 | EAG-10 | Argo Rollouts: canary, abort, revert, blue/green | Safe releases, bad release stopped |

## 3. Big picture

```
Me (git push / Pull Request)
        |
        v
GitHub repo (branch main)  <---- Argo CD checks Git (about every 3 minutes, or REFRESH)
        |
        v
Argo CD (inside EKS) compares Git with the cluster
        |
        v
Kubernetes objects (Deployment, Service, Rollout)
        |
        v
AWS load balancer  -->  Users
```

## 4. Tools and versions

| Tool | Version | Use |
|---|---|---|
| Git | 2.53.0 | Version control |
| AWS CLI | 2.43.2 | Manage AWS |
| kubectl | v1.36.7 | Manage Kubernetes (also runs Kustomize) |
| eksctl | 0.232.0 | Create and delete the EKS cluster |
| Helm | v4.3.2 | Install Argo CD and Argo Rollouts |
| Argo CD CLI | v3.6.4 | Control Argo CD from the terminal |
| kubectl argo rollouts plugin | v1.11.0 | Watch and control rollouts |
| Docker | (WSL) | Build and push the v2 image |

Environment: Ubuntu on WSL2, VS Code, AWS region ap-south-1 (Mumbai), IAM user `argocd-eks-admin`.

## 5. Repository layout

My own folders:

| Folder | What is in it |
|---|---|
| `cluster/` | `eksctl-cluster.yaml` (the cluster config) |
| `petapp/` | Plain YAML for petapp (Deployment and Service) |
| `applications/` | Argo CD Application files |
| `kustomize/petapp/` | `base/` and `overlays/dev, staging, prod` |
| `applicationsets/` | `petapp.yaml` (the ApplicationSet) |
| `app/` | `app.py` and `Dockerfile` for image v2 |
| `rollouts/` | `petapp-canary/` and `petapp-bluegreen/` |
| `docs/` | One notes file per step |
| `screenshots/` | Screenshots (added later with the portfolio) |

The trainer's folders (`argocd/`, `base/`, `overlays/`, `hpa/`, `manifest/`, `mychart/`, `monitoring-stack/`, `vpasa/` and others) were copied as a pattern to learn from. I did not edit `base/` and `overlays/` at the repo root. I never apply the files in the trainer's `argocd/` folder.

---

## Step 0: Setup (EAG-2)

**Goal:** get the computer, AWS and Git ready.

**Theory:** GitOps needs the tools to talk to AWS (aws, eksctl), to the cluster (kubectl, helm, argocd) and to Git. The repo is created first, because Argo CD reads from GitHub.

**Commands**
```bash
git --version
aws --version
kubectl version --client
eksctl version
helm version
argocd version --client
```

AWS access:
1. Created IAM user `argocd-eks-admin` and attached `AdministratorAccess` (practice only).
2. Created a CLI access key.
3. Configured and checked the CLI:
```bash
aws configure
aws sts get-caller-identity
```

Repo (copied from the trainer's repo, branch `helm_argo`, with a clone, not a fork):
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

**Errors and fixes**

| Problem | Cause | Fix |
|---|---|---|
| `unzip` asked to replace `aws/README.md` | AWS CLI files already existed in `/tmp` | Chose `A` (replace all) |

**Security:** access keys are never committed to Git. The access key is deleted at the end of the project.

---

## Step 1: Create the EKS cluster and install Argo CD (EAG-3)

**Goal:** create an EKS cluster with eksctl, install Argo CD with Helm, and secure the admin login.

**Theory**
- Argo CD is a GitOps tool. It runs inside the cluster and reads Kubernetes YAML from Git.
- It compares Git (wanted state) with the cluster (live state) and shows **Synced** or **OutOfSync**.
- This is pull-based delivery. CI does not need cluster credentials.
- A config file for eksctl is better than one long command. It is saved in Git, and the same cluster can be rebuilt any day.

**Cluster file `cluster/eksctl-cluster.yaml`**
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

**Commands**

1. Check who I am and whether old clusters exist:
```bash
aws sts get-caller-identity
eksctl get cluster --region ap-south-1
```

2. Create the cluster (15 to 20 minutes). eksctl builds the VPC, the control plane and the nodes through CloudFormation, and saves the login into `~/.kube/config`:
```bash
eksctl create cluster -f cluster/eksctl-cluster.yaml
kubectl get nodes
```
Result: 2 nodes `Ready`.

3. Install Argo CD with Helm:
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd -n argocd
kubectl get pods -n argocd
```
Result: 7 pods `Running`.

| Pod | Job |
|---|---|
| argocd-server | UI, CLI and API |
| argocd-repo-server | Reads Git and builds the YAML |
| argocd-application-controller | Compares Git with the cluster and syncs |
| argocd-applicationset-controller | Makes many apps from one template |
| argocd-notifications-controller | Sends alerts |
| argocd-dex-server | Single sign-on |
| argocd-redis | Cache |

`argocd-redis-secret-init` is a setup job. It shows `Completed` and then goes away. This is normal.

4. Open the UI and secure the admin account.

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
- The first command reads the random first admin password.
- `--insecure` skips the certificate check (the certificate is self-signed).
- `update-password` replaces the default password.
- The last command deletes the first password from the cluster.
- UI: https://localhost:8080 shows the Applications page with no apps yet.

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `eksctl get cluster` showed an older cluster `eks-gitops-cluster` | Left over from earlier practice. It costs money while it runs. | Always check for old clusters before creating a new one. |
| 2 | Cluster creation failed after 25 minutes: `exceeded max wait time for StackCreateComplete waiter` | The free tier account does not allow `t3.medium`. The nodes never started. | Read the Auto Scaling events, then switched to a free tier type (below). |
| 3 | `vpc-cni` and OIDC warning from eksctl | Informational | Ignored, the cluster worked |
| 4 | Browser says "Not secure" | Argo CD uses a self-signed certificate | Safe on a local port-forward. Production needs Ingress with real TLS. |

How I found the real cause of error 2:
```bash
aws autoscaling describe-scaling-activities --region ap-south-1 --max-items 5 --query "Activities[].[StatusCode,StatusMessage]" --output text
```
Message: `InvalidParameterCombination - The specified instance type is not eligible for Free Tier`.

Allowed types:
```bash
aws ec2 describe-instance-types --region ap-south-1 --filters Name=free-tier-eligible,Values=true --query "InstanceTypes[].InstanceType" --output text
```
Result: c7i-flex.large, m7i-flex.large, t3.small, t3.micro, t4g.small, t4g.micro, t8i.small, t8i.micro.

Fix:
```bash
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
sed -i 's/t3.medium/c7i-flex.large/' cluster/eksctl-cluster.yaml
eksctl create cluster -f cluster/eksctl-cluster.yaml
```
Lesson: when a create step waits too long, read the Auto Scaling and CloudFormation events before deleting anything.

**Cost:** the EKS control plane costs $0.10 per hour, plus the servers and a NAT gateway. I delete the cluster at the end of each session (see the Cleanup routine below).

---

## Step 2: Deploy petapp from Git (EAG-4)

**Goal:** deploy an app from Git with Argo CD. First through the UI, then with a hand-written Application YAML.

**Theory**

| Word | Meaning |
|---|---|
| Application | Argo CD object: take files from this Git place and put them in that cluster place |
| Source | Repo URL, branch and folder |
| Destination | Cluster and namespace |
| Sync | Make the cluster match Git |
| Synced / OutOfSync | Cluster matches Git / cluster differs from Git |
| Healthy | The pods are running well |
| Manual sync | I press Sync myself |

**What I deployed:** `petapp`, the course sample Flask backend. Image `jhansi977/petapp-backend:v1` (a copy of the course image in my Docker Hub). Namespace `petapp`. Service type LoadBalancer.

**Commands**

1. Copy the sample image to my Docker Hub (I used a Docker Hub personal access token with Read and Write as the password):
```bash
export DH_USER=jhansi977
docker login -u $DH_USER
docker pull ankit1111/python-backedn:v1
docker tag ankit1111/python-backedn:v1 $DH_USER/petapp-backend:v1
docker push $DH_USER/petapp-backend:v1
```

2. Manifests with my names. `petapp/deployment.yml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: petapp-backend
  labels:
    app: petapp-backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: petapp-backend
  template:
    metadata:
      labels:
        app: petapp-backend
    spec:
      containers:
        - name: petapp-backend
          image: jhansi977/petapp-backend:v1
          ports:
            - containerPort: 5000
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
```
`petapp/service.yml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: petapp-backend
  labels:
    app: petapp-backend
spec:
  type: LoadBalancer
  selector:
    app: petapp-backend
  ports:
    - port: 80
      targetPort: 5000
```
```bash
git rm -q --ignore-unmatch petapp/ingress.yml
git add petapp
git commit -m "EAG-4: rename petapp resources, own image, LoadBalancer service"
git push
```

3. Deploy from the Argo CD UI: **+ NEW APP**, name `petapp`, project `default`, sync policy Manual, option Auto-Create Namespace, repo `https://github.com/Jhansi-112/eks-argocd-gitops.git`, revision `main`, path `petapp`, cluster `https://kubernetes.default.svc`, namespace `petapp`.
- After **CREATE** the app showed **OutOfSync**. This is correct: Git has the files, the cluster does not.
- **SYNC, SYNCHRONIZE** made it **Synced** and **Healthy** with 3 pods.
```bash
kubectl get all -n petapp
kubectl get svc -n petapp
```
Kubernetes asked AWS for a load balancer, and the service got an `EXTERNAL-IP` ending in `elb.amazonaws.com`.

4. Delete the UI app (DELETE, type the name, Foreground). Argo CD removed the pods, the service and the load balancer:
```bash
kubectl get all -n petapp
```
Result: `No resources found`.

5. Deploy again from a hand-written YAML, `applications/petapp.yaml`:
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
```bash
kubectl apply -f applications/petapp.yaml
argocd login localhost:8080 --username admin --insecure
argocd app sync petapp
argocd app get petapp
kubectl get svc -n petapp
git add applications
git commit -m "EAG-4: add petapp Argo CD Application manifest"
git push
```
Result: `Synced` and `Healthy`. The new load balancer answered `Hello from Backend API`.

Traffic path: `Browser, AWS load balancer, worker node, Service petapp-backend, 3 pods (port 5000)`.

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | Docker login failed: `malformed HTTP Authorization header`, then `repository name must be lowercase` | I ran the command with the placeholder `YOUR_DOCKERHUB_USERNAME` | Set `export DH_USER=jhansi977`, check with `echo $DH_USER`, then login, tag and push again |
| 2 | `error: lost connection to pod`, `localhost:8080` did not open | A port-forward can drop after some time | Run the port-forward again in its terminal |
| 3 | Argo CD showed Synced and Healthy, but the load balancer address showed `ERR_EMPTY_RESPONSE` | The app listens on port **5000**, but the Deployment and Service used **8080** | Fixed in Git (below) |
| 4 | `argocd login` asked for a password in the middle of a pasted block | Many commands pasted at once | Type the password, then run the rest one by one |

How I found error 3:
```bash
kubectl logs -n petapp deploy/petapp-backend --tail=30
```
The log said `Running on http://0.0.0.0:5000`.

Fix, the GitOps way (in Git, not with kubectl):
```bash
sed -i 's/containerPort: 8080/containerPort: 5000/' petapp/deployment.yml
sed -i 's/targetPort: 8080/targetPort: 5000/' petapp/service.yml
git add petapp
git commit -m "EAG-4: fix petapp port, app listens on 5000"
git push
```
In the UI: REFRESH (OutOfSync), then SYNC. The page then answered.
Lesson: Synced and Healthy do not prove the app works. Check the logs and the real URL.

**AWS check:** EC2 then Load Balancers shows the load balancer for the Service. EC2 then Instances shows the 2 worker nodes behind it.

---

## Step 3: Drift drill and self-heal (EAG-5)

**Goal:** show what Argo CD does when someone changes the cluster by hand.

**Theory**
- Git is the truth. Argo CD compares Git with the cluster.
- **Drift** is a change made by hand in the cluster, for example `kubectl scale`.
- **Manual sync:** Argo CD only shows OutOfSync. A person must click Sync.
- **Auto-sync:** Argo CD syncs by itself when Git changes.
- **Self-heal:** Argo CD also undoes changes made in the cluster. It puts back what Git says.
- **Prune** stayed OFF in this step (it is Step 4).

**Commands and results**

1. Start: `petapp` Synced and Healthy, Git says 3 replicas, cluster has 3 pods. The DIFF button was grey because there was nothing to compare.

2. Create drift:
```bash
kubectl scale deployment petapp-backend -n petapp --replicas=5
```
The cluster had 5 pods, Git said 3. Argo CD showed **OutOfSync**. DIFF showed `replicas: 3` (Git) against `replicas: 5` (cluster).

3. Turn on self-heal in the UI: DETAILS, SYNC POLICY, tick ENABLE AUTO-SYNC and SELF HEAL, leave PRUNE OFF. The app went back to 3 pods. This first fix came from auto-sync, because the app was already OutOfSync. It was not yet the proof of self-heal.

4. The real proof:
```bash
kubectl scale deployment petapp-backend -n petapp --replicas=5
kubectl get pods -n petapp -w
kubectl get deploy petapp-backend -n petapp
```
Result: 2 new pods appeared, and within about 2 seconds they went to `Terminating`. 3 pods stayed Running (`3/3`). I did not click Sync. Argo CD fixed it by itself.

5. Save the setting in Git. The UI setting lives only in the cluster, so I wrote it in `applications/petapp.yaml`:
```yaml
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
```bash
kubectl apply -f applications/petapp.yaml
git add applications/petapp.yaml
git commit -m "EAG-5: enable self-heal on petapp Application"
git push
```
`kubectl apply` said `unchanged`, which is correct (the UI setting and the YAML were the same). Commit `6aaf4be`.

6. Extra test: I deleted the Deployment. It came back by itself (`3/3`).

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | DIFF button was grey | App was Synced, nothing to compare | Made drift first with `kubectl scale`. Then DIFF worked. |
| 2 | Old pods showed `Error` status after scale-down | Flask exits with a non-zero code when stopped | Harmless. Final state was 3 pods Running. |
| 3 | Typed `--replicas=5=5` by mistake | Typing mistake | It still worked. Use `--replicas=5`. |
| 4 | Many `Handling connection for 8080` lines | Normal log of the port-forward | No fix. Keep that terminal open. |
| 5 | Red X on the GitHub commit: SonarCloud Quality Gate failed | SonarCloud scans the whole repo, including the trainer's copied files | Ignored. It does not touch Argo CD or the cluster. Decide at the end whether to turn it off. |

**What I learned:** OutOfSync is a signal. With manual sync, drift stays until a person syncs. With self-heal, Argo CD removes drift in seconds. Changes made by hand do not last. To change anything, change Git.

---

## Step 4: Prune drill (EAG-6)

**Goal:** show what Argo CD does when a file is deleted from Git, with prune OFF and prune ON.

**Theory**
- In Step 3, someone changed the cluster by hand. In Step 4, someone removes a file from Git, so an item is left behind in the cluster.
- **Prune OFF:** the item stays in the cluster. The app shows OutOfSync.
- **Prune ON:** Argo CD deletes the item. The app goes back to Synced.
- Prune is OFF by default because it is dangerous. If someone deletes `service.yml` by mistake, the AWS load balancer is deleted too.
- A resource can be protected with the annotation `argocd.argoproj.io/sync-options: Prune=false`.

**Start of the day:** the cluster had been deleted the night before, so I rebuilt it (see the Rebuild routine) and then ran `kubectl apply -f applications/petapp.yaml`. Argo CD deployed petapp again from Git by itself.

**Commands and results**

1. Add a test ConfigMap:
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
git commit -m "EAG-6: add petapp-config ConfigMap for prune test"
git push
```
Commit `ccf27a0`. After REFRESH, `kubectl get configmap petapp-config -n petapp` showed the ConfigMap.

2. Delete the file with prune OFF. First check prune is OFF:
```bash
kubectl get application petapp -n argocd -o jsonpath='{.spec.syncPolicy}'; echo
```
Result: `{"automated":{"prune":false,"selfHeal":true},"syncOptions":["CreateNamespace=true"]}`
```bash
git rm petapp/configmap.yml
git commit -m "EAG-6: remove petapp-config ConfigMap from Git"
git push
```
Commit `0f24435`. Result: the app showed **OutOfSync**, and the ConfigMap was **still in the cluster** (an orange trash sign in the tree).

3. Turn prune ON in the UI (DETAILS, SYNC POLICY, tick PRUNE RESOURCES). Within seconds the ConfigMap box disappeared and the app went **Synced**. Auto-sync did the delete.

4. Repeat with prune ON:
```bash
git add petapp/configmap.yml
git commit -m "EAG-6: add ConfigMap again for prune ON test"
git push
git rm petapp/configmap.yml
git commit -m "EAG-6: remove ConfigMap again with prune ON"
git push
```
Commits `3d6935d` and `0d2f86b`. The ConfigMap was created, then deleted by Argo CD by itself. The app stayed Synced. `kubectl get configmap petapp-config -n petapp` gave `NotFound`.

5. Save prune ON in Git:
```bash
sed -i 's/prune: false/prune: true/' applications/petapp.yaml
kubectl apply -f applications/petapp.yaml
git add applications/petapp.yaml
git commit -m "EAG-6: enable prune on petapp Application"
git push
```
Commit `f68246d`. `kubectl apply` said `configured`, not `unchanged`, because kubectl compares with the file it applied last time (which had `prune: false`). The cluster already had prune ON, so nothing really changed. Final: `{"automated":{"prune":true,"selfHeal":true},"syncOptions":["CreateNamespace=true"]}`.

**Compare**

| | Prune OFF | Prune ON |
|---|---|---|
| File deleted from Git | ConfigMap stays in cluster | ConfigMap deleted by Argo CD |
| App status | OutOfSync | Synced |
| Risk | Leftover items | A wrong delete in Git deletes the real item |

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | I clicked DELETE on petapp in the UI by mistake | Mixed up the DELETE and REFRESH buttons | Delete removed the app, pods and load balancer. I ran `kubectl apply -f applications/petapp.yaml` and Argo CD rebuilt everything from Git. The load balancer address changed. Use only REFRESH. |
| 2 | `kubectl get configmap` showed `NotFound` (after add) or the ConfigMap still there (after delete), right after `git push` | Argo CD checks Git only about every 3 minutes | Click REFRESH, wait 20 seconds, check again |
| 3 | Port-forward died: `lost connection to pod`, `Timeout occurred` | The port-forward connection drops now and then | Restart it, or use the self-restarting loop: `while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done` |
| 4 | UI showed old data (old commit, "Refreshing") | The port-forward was dead | Restarted it and reloaded the page (F5) |
| 5 | `kubectl apply` said `configured`, not `unchanged` | kubectl compares with the last applied file | Harmless |
| 6 | A stray empty file named `main` in the repo folder | A typing slip in a paste | `rm main`. It was never committed. |

**What I learned:** with prune OFF a deleted file leaves the item behind. With prune ON Argo CD cleans up. Prune is powerful, so be careful with deletes in Git. REFRESH makes Argo CD look at Git now.

---

## Step 5: Kustomize overlays for dev, staging and prod (EAG-7)

**Goal:** deploy the same app to 3 environments with Kustomize and Argo CD, and prove that a change in one overlay changes only that environment.

**Theory**
- Problem: the same app needs different settings in dev, staging and prod. Copying the YAML 3 times is risky, because a fix must be made in 3 places.
- **Kustomize** keeps one common copy and a small file per environment with only the differences. It is plain YAML (no template language) and it is built into kubectl.
- **Base:** the full app, written once. **Overlay:** a folder per environment that points to the base and changes a few things (namespace, replicas, image tag).
- **Preview:** `kubectl kustomize <folder>` prints the final YAML and changes nothing in the cluster.
- Argo CD understands Kustomize by itself. In the Application, `path` points to an overlay folder.
- Dev and staging deploy by themselves (auto-sync). Prod is manual.

**Start of the day:** cluster rebuilt (see the Rebuild routine). I did not deploy the old `petapp` app that day.

**Commands and results**

1. Look at the trainer's `base/` and `overlays/` (read only):
```bash
ls base
ls overlays
find base overlays -type f | head -50
find base overlays -name "kustomization.y*ml" -exec sh -c 'echo "=== $1 ==="; cat "$1"' _ {} \;
```
Finding: it is a Caddy web server app with an Ingress and only one overlay. It is a different app, with no dev, staging and prod. Decision: use the same pattern (base plus overlays) with my own petapp files in a new folder. The trainer's folders stay untouched.

Service type: I chose LoadBalancer so each environment gets its own address. Cost: 3 AWS load balancers, deleted at the end of the day before the cluster.

2. Build base and overlays:
```bash
mkdir -p kustomize/petapp/base kustomize/petapp/overlays/dev kustomize/petapp/overlays/staging kustomize/petapp/overlays/prod
cp petapp/deployment.yml kustomize/petapp/base/deployment.yaml
cp petapp/service.yml kustomize/petapp/base/service.yaml
```
`kustomize/petapp/base/kustomization.yaml`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```
`kustomize/petapp/overlays/dev/kustomization.yaml`:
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
Staging is the same with `namespace: petapp-staging` and `count: 2`. Prod is the same with `namespace: petapp-prod` and `count: 3`.

What the fields do: `namespace` puts everything in that namespace. `resources: ../../base` starts from the base. `replicas` sets the pod count. `images ... newTag` chooses the image tag (in Step 7 only this line changes).

3. Preview each overlay:
```bash
kubectl kustomize kustomize/petapp/overlays/dev | grep -E "namespace:|replicas:|type:|image:"
kubectl kustomize kustomize/petapp/overlays/staging | grep -E "namespace:|replicas:|type:|image:"
kubectl kustomize kustomize/petapp/overlays/prod | grep -E "namespace:|replicas:|type:|image:"
```

| | namespace | replicas | type | image |
|---|---|---|---|---|
| dev | petapp-dev | 1 | LoadBalancer | jhansi977/petapp-backend:v1 |
| staging | petapp-staging | 2 | LoadBalancer | jhansi977/petapp-backend:v1 |
| prod | petapp-prod | 3 | LoadBalancer | jhansi977/petapp-backend:v1 |

4. Push the overlays (Argo CD reads from GitHub, so the files must be pushed first):
```bash
git add kustomize/
git commit -m "EAG-7: add petapp kustomize base and dev/staging/prod overlays"
git push
```
Commit `0758aac`.

5. Argo CD applications: `applications/petapp-dev.yaml` (staging and prod are the same with their own names, paths and namespaces):
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: petapp-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Jhansi-112/eks-argocd-gitops.git
    targetRevision: main
    path: kustomize/petapp/overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: petapp-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
Prod has **no `automated` block**, so it is manual.
```bash
git add applications/petapp-dev.yaml applications/petapp-staging.yaml applications/petapp-prod.yaml
git commit -m "EAG-7: add Argo CD applications for dev, staging and prod"
git push
kubectl apply -f applications/petapp-dev.yaml
kubectl apply -f applications/petapp-staging.yaml
kubectl apply -f applications/petapp-prod.yaml
kubectl get applications -n argocd
```
Commit `61c2bd0`. I applied the files one by one. I never run `kubectl apply -f applications/` (the whole folder), because it would also create the old `petapp` app and one more load balancer. Result: dev and staging Synced and Healthy. Prod OutOfSync and Missing, which is correct because prod is manual.

6. Check dev and staging:
```bash
kubectl get pods -n petapp-dev
kubectl get pods -n petapp-staging
kubectl get svc -A | grep petapp
kubectl get svc petapp-backend -n petapp-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'; echo
```
Dev had 1 pod, staging 2 pods. Each environment got its own load balancer address. The pages showed `Hello from Backend API` (open with `http://`, not https).

7. Deploy prod by hand: UI, petapp-prod, SYNC, SYNCHRONIZE. Result: 3 pods Running and a third load balancer. AWS Console showed 3 load balancers and 2 nodes.

8. Proof that one overlay changes only one environment:
```bash
sed -i 's/count: 3/count: 4/' kustomize/petapp/overlays/prod/kustomization.yaml
git add kustomize/petapp/overlays/prod/kustomization.yaml
git commit -m "EAG-7: scale prod overlay to 4 replicas"
git push
```
Commit `3d2aa1d`. After REFRESH: dev and staging stayed Synced, prod became **OutOfSync** (DIFF showed 3 against 4), and prod still had 3 pods because nobody pressed Sync. After SYNC, prod had 4 pods, dev 1, staging 2. Then I put it back:
```bash
sed -i 's/count: 4/count: 3/' kustomize/petapp/overlays/prod/kustomization.yaml
git add kustomize/petapp/overlays/prod/kustomization.yaml
git commit -m "EAG-7: set prod overlay back to 3 replicas"
git push
```
Commit `24df1c5`. After REFRESH and a manual sync, prod went back to 3 pods.

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | The preview showed `type: ClusterIP` in all 3 overlays | An earlier `sed` command had changed the base service from LoadBalancer to ClusterIP | Only files were changed, nothing was in the cluster. I copied the original again: `cp petapp/service.yml kustomize/petapp/base/service.yaml` |
| 2 | The trainer's `base/` and `overlays/` were not usable for 3 environments | Caddy app, Ingress, only one overlay | Used the same pattern with my own petapp files in `kustomize/` |
| 3 | petapp-prod showed OutOfSync and Missing after creation | No `automated` policy, so nothing deploys until a person syncs | Expected. Synced by hand. |
| 4 | LoadBalancer address did not open at first, or showed `<pending>` | AWS needs 1 to 3 minutes to create the load balancer and its DNS name | Waited, and used `http://` |
| 5 | Risk: applying the whole `applications/` folder | It also holds the old `petapp.yaml`, so a 4th app and load balancer would be created | Applied the 3 files one by one |
| 6 | After the prod change in Git, nothing changed in the cluster | Prod is manual by design | Clicked SYNC |

**What I learned:** one base and small overlays, so a change in one overlay affects only that environment. `kubectl kustomize` previews the final YAML. Argo CD builds the overlay folder by itself. Each LoadBalancer Service creates a paid AWS load balancer, so delete the apps before the cluster.

---

## Step 6: One ApplicationSet for all 3 environments (EAG-8)

**Goal:** replace the 3 separate Application files with ONE ApplicationSet. Dev and staging auto-sync, prod stays manual.

**Theory**
- Problem: in Step 5 I had 3 app files. A 4th environment would need a 4th file, and files can drift apart.
- An **ApplicationSet** has two parts. The **generator** says what to make (mine is a list: dev, staging, prod). The **template** is the Application written once, with blanks like `{{.env}}`.
- Each list item has an `autoSync` flag. A `templatePatch` adds the `automated` block only when the flag is "true". Prod has "false", so it stays manual.
- The ApplicationSet **owns** its apps. If someone deletes an app, it is created again. If the ApplicationSet is deleted, its apps go too.
- The **finalizer** `resources-finalizer.argocd.argoproj.io` makes Argo CD delete the pods and load balancer when the app is deleted. Without it they stay behind and cost money.

**Commands and results**

1. Remove the 3 Step 5 apps first (the names would clash):
```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete petapp-dev --cascade -y
argocd app delete petapp-staging --cascade -y
argocd app delete petapp-prod --cascade -y
kubectl get applications -n argocd
kubectl get svc -A | grep LoadBalancer
```
`--cascade` also deletes the pods and load balancers. Result: `No resources found`, and no LoadBalancer. A plain `kubectl delete application` would leave the pods and load balancers, because those apps had no finalizer.

2. `applicationsets/petapp.yaml` (42 lines):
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
- `goTemplate: true` lets me use `{{.env}}` blanks. `missingkey=error` stops the file if a blank has no value.
- `path: kustomize/petapp/overlays/{{.env}}` uses my Step 5 overlays, so nothing else had to change.

3. Check without creating anything:
```bash
wc -l applicationsets/petapp.yaml
kubectl apply --dry-run=server -f applicationsets/petapp.yaml
```
Result: 42 lines, and `applicationset.argoproj.io/petapp created (server dry run)`.

4. Push and create:
```bash
git add applicationsets/
git commit -m "EAG-8: add petapp ApplicationSet for dev, staging and prod"
git push
kubectl apply -f applicationsets/petapp.yaml
kubectl get applicationset -n argocd
kubectl get applications -n argocd
kubectl describe applicationset petapp -n argocd | tail -20
```
Commit `9d0e0ea`. The ApplicationSet created the 3 apps at the same moment (Resources Count: 3). Dev and staging were Progressing, then Synced and Healthy after 1 to 2 minutes. `petapp-prod` was OutOfSync and Missing, which is correct.

5. Deploy prod by hand:
```bash
argocd app sync petapp-prod
kubectl get applications -n argocd
kubectl get pods -A | grep petapp
```
Prod showed `Sync Policy: Manual`. Result: all 3 apps Synced and Healthy, pods dev 1, staging 2, prod 3.

6. Proof that the ApplicationSet owns the apps:
```bash
kubectl delete application petapp-dev -n argocd
kubectl get applications -n argocd
kubectl get pods -A | grep petapp
kubectl get svc -A | grep LoadBalancer
```
I deleted `petapp-dev` by hand and the ApplicationSet created it again by itself. The dev pod and dev load balancer were rebuilt (new address). Staging and prod were not touched.

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | Risk: same app names as Step 5 | The ApplicationSet makes `petapp-dev`, `petapp-staging`, `petapp-prod` too | Deleted the 3 old apps first with `argocd app delete --cascade`, and checked no app and no load balancer was left |
| 2 | `kubectl delete application` would leave pods and load balancers | The Step 5 apps had no finalizer | Used `argocd app delete --cascade`. The ApplicationSet template now has the finalizer. |
| 3 | `broken pipe` and `Unhandled Error` lines in Terminal 1 | Normal noise when a browser tab reconnects | Ignored. The loop keeps running. |
| 4 | Dev and staging were Progressing right after creation | Pods and load balancers need 1 to 2 minutes | Waited |

**What I learned:** one ApplicationSet file replaces many app files, and a new environment is one more list line. `templatePatch` turns auto-sync on or off per environment. The finalizer removes pods and load balancers with the app. The old files `applications/petapp-dev.yaml`, `petapp-staging.yaml` and `petapp-prod.yaml` stay in Git as history. Never apply them together with the ApplicationSet, because the names clash.

---

## Step 7: Promote an image tag with Pull Requests (EAG-9)

**Goal:** release a new version (v2) through dev, then staging, then prod, with a Pull Request (PR) for each.

**Theory**
- **Promotion** means moving the same new version through the environments in order, with a check at each stage.
- The image tag is one line in each overlay: `newTag: v1`. To release v2, I change that line in Git. Argo CD does the rest.
- **Why a PR?** Someone can review it, GitHub keeps the history, a bad release can be undone with `git revert`, and nobody changes prod directly.
- **Why a fixed tag (v2) and not "latest"?** Git shows exactly which version runs in each environment.
- **Two gates for prod:** a person merges the PR, and a person clicks Sync in Argo CD.
- **Rolling update:** Kubernetes starts new pods and stops old pods one by one, so the app stays up.

**Commands and results**

1. The petapp source code was not on my computer (a search found nothing), so I read it from the image:
```bash
grep -rl "Hello from Backend API" ~/projects --include=*.py 2>/dev/null
docker inspect jhansi977/petapp-backend:v1 --format 'Workdir: {{.Config.WorkingDir}} | Entrypoint: {{.Config.Entrypoint}} | Cmd: {{.Config.Cmd}}'
docker run --rm --entrypoint sh jhansi977/petapp-backend:v1 -c "pwd; ls -la; head -40 *.py"
```
Result: the app is `/app/app.py` (Flask, 178 bytes). It returns `Hello from Backend API` on port 5000 and starts with `python /app/app.py`.

2. Build v2 from the v1 image. A 2-line Dockerfile replaces only `app.py`:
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
Result: `Hello from Backend API v2`. I used port 5001 so it did not clash with the Argo CD port-forward on 8080.

3. Push the image and save the source:
```bash
docker push jhansi977/petapp-backend:v2
git add app/
git commit -m "EAG-9: add petapp v2 source (Dockerfile and app.py)"
git push
```
Only 3 new layers were uploaded.

4. Promote to dev (PR #1):
```bash
git checkout -b promote-dev-v2
sed -i 's/newTag: v1/newTag: v2/' kustomize/petapp/overlays/dev/kustomization.yaml
git diff
git add kustomize/petapp/overlays/dev/kustomization.yaml
git commit -m "EAG-9: promote petapp v2 to dev"
git push -u origin promote-dev-v2
```
On GitHub: Create pull request, Merge pull request, Confirm merge. Then:
```bash
git checkout main
git pull
```
Dev ran v2 by itself (nobody clicked Sync). Staging and prod were still v1. Check:
```bash
for e in dev staging prod; do echo -n "$e: "; kubectl get deployment petapp-backend -n petapp-$e -o jsonpath='{.spec.template.spec.containers[0].image}'; echo; done
for e in dev staging prod; do echo -n "$e: "; curl -s http://$(kubectl get svc petapp-backend -n petapp-$e -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo; done
```
Dev page: `Hello from Backend API v2`. Staging and prod: `Hello from Backend API`.

5. Promote to staging (PR #2): the same steps with branch `promote-staging-v2` and the file `kustomize/petapp/overlays/staging/kustomization.yaml`, commit message `EAG-9: promote petapp v2 to staging`. Staging ran v2 by itself (rolling update, 2 pods). Prod was still v1.

6. Promote to prod (PR #3): the same steps with branch `promote-prod-v2` and the file `kustomize/petapp/overlays/prod/kustomization.yaml`, commit message `EAG-9: promote petapp v2 to prod`. After the merge:
```bash
git checkout main
git pull
kubectl get applications -n argocd
```
`petapp-prod` was **OutOfSync** and Healthy, and prod still ran v1 (Git said v2, the cluster said v1). I synced by hand in the UI (or `argocd app diff petapp-prod` and `argocd app sync petapp-prod`).

7. Final check:
```bash
kubectl get applications -n argocd
kubectl get pods -n petapp-prod
for e in dev staging prod; do echo -n "$e: "; curl -s http://$(kubectl get svc petapp-backend -n petapp-$e -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo; done
```
All 3 apps Synced and Healthy, prod 3 new pods Running, and all 3 pages say `Hello from Backend API v2`.

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | The search for the app source found nothing | The Flask source was never on this computer, only inside the Docker image | Read the app from the image with `docker run --rm --entrypoint sh ...`, then built v2 from the v1 image |
| 2 | I opened GitHub "Compare changes" and saw no PR | The prod PR already existed (#3) | Opened it directly: `https://github.com/Jhansi-112/eks-argocd-gitops/pull/3` |
| 3 | Red X next to commits on `main` | SonarCloud scans the trainer's copied code | Not related to promotion. Decide at the end whether to switch it off. |
| 4 | After the prod merge, prod did not change | Prod is manual by design | Synced by hand in Argo CD |
| 5 | Dev did not change right after the merge | Argo CD checks Git about every 3 minutes | Pressed REFRESH, or waited |

**What I learned:** releasing means changing one line (`newTag`) in Git. A problem is found in dev or staging before real users see it. A PR gives review and history. Prod has two gates (merged PR and manual sync). A rollback is a `git revert` of the PR plus a sync. A real team would protect the `main` branch (I did not set that up).

---

## Step 8: Canary and blue/green with Argo Rollouts (EAG-10)

**Goal:** release a new version safely with Argo Rollouts, managed by Argo CD from Git.

**Theory**
- A normal Deployment replaces pods slowly. You cannot pause it or test the new version first.
- **Argo Rollouts** adds a new object called `Rollout`. It works like a Deployment, but with safer release steps. It has 3 parts: the controller (in the cluster), the Rollout CRD, and the `kubectl argo rollouts` plugin (my remote control).
- Argo CD still deploys from Git. Argo Rollouts decides HOW the new version goes live.
- **Canary:** send a small part of the traffic to the new version first. Without a traffic router, the split is by pod count (1 of 5 pods is about 20%).
- **Blue/green:** run the whole new version (green) next to the old one (blue). Users stay on blue. You test green in private. One promote moves all users to green.
- A paused Rollout shows as **Suspended** in Argo CD. This is normal.

**Files in Git**
- `rollouts/petapp-canary/rollout.yaml` (5 replicas)
- `rollouts/petapp-canary/service.yaml` (LoadBalancer, port 80 to 5000)
- `applications/petapp-canary.yaml` (auto sync, prune, selfHeal, CreateNamespace)
- `rollouts/petapp-bluegreen/rollout.yaml` (3 replicas)
- `rollouts/petapp-bluegreen/service.yaml` (active = LoadBalancer, preview = ClusterIP to save money)
- `applications/petapp-bluegreen.yaml`

`rollouts/petapp-canary/rollout.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: petapp-canary
spec:
  replicas: 5
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: petapp-canary
  template:
    metadata:
      labels:
        app: petapp-canary
    spec:
      containers:
        - name: petapp-backend
          image: jhansi977/petapp-backend:v1
          ports:
            - containerPort: 5000
  strategy:
    canary:
      steps:
        - setWeight: 20
        - pause: {}
        - setWeight: 60
        - pause:
            duration: 30s
```
`rollouts/petapp-bluegreen/rollout.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: petapp-bluegreen
spec:
  replicas: 3
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: petapp-bluegreen
  template:
    metadata:
      labels:
        app: petapp-bluegreen
    spec:
      containers:
        - name: petapp-backend
          image: jhansi977/petapp-backend:v1
          ports:
            - containerPort: 5000
  strategy:
    blueGreen:
      activeService: petapp-bluegreen-active
      previewService: petapp-bluegreen-preview
      autoPromotionEnabled: false
```
The canary Service is named `petapp-canary` (LoadBalancer, selector `app: petapp-canary`, port 80 to 5000). The blue/green file has 2 Services in one file: `petapp-bluegreen-active` (LoadBalancer) and `petapp-bluegreen-preview` (ClusterIP), both with selector `app: petapp-bluegreen`.

### Part A: rebuild the cluster and install the tools
The cluster was rebuilt first (see the Rebuild routine below). Then I installed Argo Rollouts.

Controller:
```bash
helm install argo-rollouts argo/argo-rollouts -n argo-rollouts --create-namespace
kubectl get pods -n argo-rollouts
kubectl get crd | grep rollouts
```
Result: 2 controller pods `1/1 Running`, and the CRD `rollouts.argoproj.io`.

Plugin (the file was downloaded to /tmp):
```bash
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
```
The `sudo` step failed (I do not remember my WSL password, see error 2). So I moved it to a folder that needs no sudo:
```bash
mkdir -p ~/.local/bin
mv /tmp/kubectl-argo-rollouts-linux-amd64 ~/.local/bin/kubectl-argo-rollouts
chmod +x ~/.local/bin/kubectl-argo-rollouts
export PATH=$HOME/.local/bin:$PATH
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
kubectl argo rollouts version
```
Result: v1.11.0.

### Part B: canary
Create the 3 files, then:
```bash
git add rollouts/petapp-canary applications/petapp-canary.yaml
git commit -m "EAG-10: add petapp canary rollout, service and Argo CD app"
git push
kubectl apply -f applications/petapp-canary.yaml
```
Live view (Terminal 3):
```bash
kubectl argo rollouts get rollout petapp-canary -n petapp-canary --watch
```
Result (commit `5f82d55`): Synced and Healthy, 5 pods on v1, Step 4/4.

Release v2:
```bash
sed -i 's#petapp-backend:v1#petapp-backend:v2#' rollouts/petapp-canary/rollout.yaml
git add rollouts/petapp-canary/rollout.yaml
git commit -m "EAG-10: release petapp v2 to canary rollout"
git push
```
Result (commit `e831102`): Paused at step 1/4, weight 20, 1 canary pod (v2) and 4 stable pods (v1). Argo CD health: Suspended.

Check the split:
```bash
URL=$(kubectl get svc petapp-canary -n petapp-canary -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
for i in $(seq 1 20); do curl -s $URL; echo; done | sort | uniq -c
```
Result: 14 answers v1 and 6 answers v2 out of 20. It is not exactly 1 in 5 because the load balancer picks pods at random.

Promote:
```bash
kubectl argo rollouts promote petapp-canary -n petapp-canary
```
Result: 60% (3 new pods, 2 old), wait 30 seconds, then 100%. Final: Healthy, image v2 (stable), 5 of 5 pods, 10 of 10 answers v2. Argo CD Synced and Healthy.

### Part C: bad release, abort and fix
Release a tag that does not exist (like a typo in a real release):
```bash
sed -i 's#petapp-backend:v2#petapp-backend:v3#' rollouts/petapp-canary/rollout.yaml
git diff
git add rollouts/petapp-canary/rollout.yaml
git commit -m "EAG-10: release bad image v3 to canary rollout (abort demo)"
git push
```
Result (commit `87a6dae`): the canary pod went to `ErrImagePull` then `ImagePullBackOff` (0/1 ready). 4 stable pods stayed Running. Status Progressing. 20 of 20 test answers were still v2. The bad pod never got traffic.

Abort:
```bash
kubectl argo rollouts abort petapp-canary -n petapp-canary
```
Result: the canary went to 0, stable went back to 5 pods, status `Degraded` (normal after an abort). 10 of 10 answers v2. Argo CD showed Degraded but **Synced**, because Git still said v3. `abort` only changes the cluster, not Git.

Fix Git:
```bash
git log --oneline -3
git revert HEAD --no-edit
git push
grep "image:" rollouts/petapp-canary/rollout.yaml
```
Result (revert commit `6a5b366`): the image is back to v2, the rollout is Healthy (Step 4/4, weight 100), and Argo CD is Healthy and Synced.

### Part D: blue/green
Create `rollouts/petapp-bluegreen/` (rollout.yaml at v1, service.yaml) and `applications/petapp-bluegreen.yaml`, then:
```bash
git add rollouts/petapp-bluegreen applications/petapp-bluegreen.yaml
git commit -m "EAG-10: add petapp blue/green rollout, services and Argo CD app"
git push
kubectl apply -f applications/petapp-bluegreen.yaml
kubectl argo rollouts get rollout petapp-bluegreen -n petapp-bluegreen --watch
```
Result (commit `0396d10`): Strategy BlueGreen, v1 stable and active, 3 of 3 pods, Healthy.

Release v2 (green):
```bash
sed -i 's#petapp-backend:v1#petapp-backend:v2#' rollouts/petapp-bluegreen/rollout.yaml
git diff rollouts/petapp-bluegreen/rollout.yaml
git add rollouts/petapp-bluegreen/rollout.yaml
git commit -m "EAG-10: release v2 to blue/green rollout"
git push
```
Result (commit `b814296`): 2 ReplicaSets. The old one (v1) is `stable, active`. The new one (v2) is `preview` with 3 pods Running. Status Paused (BlueGreenPause). Argo CD: Suspended.

Test both versions:
```bash
URL2=$(kubectl get svc petapp-bluegreen-active -n petapp-bluegreen -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
for i in $(seq 1 10); do curl -s $URL2; echo; done | sort | uniq -c
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -n petapp-bluegreen -- curl -s http://petapp-bluegreen-preview
```
Result: users (active) got 10 of 10 `Hello from Backend API` (v1). The preview answered `Hello from Backend API v2`.

Promote:
```bash
kubectl argo rollouts promote petapp-bluegreen -n petapp-bluegreen
for i in $(seq 1 10); do curl -s $URL2; echo; done | sort | uniq -c
```
Result: v2 became `stable, active`. The old v1 ReplicaSet was `ScaledDown` after about 30 seconds. 10 of 10 answers v2. Argo CD Healthy and Synced.

**Errors and fixes**

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `unknown command "argo"` for kubectl | The plugin was not installed (the Helm chart only installs the controller) | Downloaded the plugin binary and put it in a folder on PATH |
| 2 | `sudo` password failed 3 times when installing the plugin | I do not remember my WSL Ubuntu password | Ctrl+C, then installed into `~/.local/bin` (no sudo) and added it to PATH in `~/.bashrc` |
| 3 | Lost my terminals after opening a new VS Code terminal by mistake | A new terminal replaced my view | Used the terminal list to switch, or opened 3 fresh ones. Terminal 1 = port-forward, Terminal 2 = commands, Terminal 3 = live rollout view |
| 4 | Argo CD showed **Suspended** during a canary pause | A paused Rollout is waiting on purpose | Not an error. Promote to continue. |
| 5 | Argo CD showed **Degraded** after abort, but Synced | `abort` only changes the cluster. Git still had the bad image v3. | `git revert` so Git matches what is running |
| 6 | The word `clear` got typed into `applications/petapp-canary.yaml`. `git status` showed `M` and `git diff` showed `clearapiVersion` | Typed into the open editor by mistake | `git checkout -- applications/petapp-canary.yaml`. It was never committed. |
| 7 | Preview test showed: `couldn't attach to pod/curl-test, falling back to streaming logs` | Harmless. It is how the temporary pod prints its answer. | The answer v2 was correct |
| 8 | The Argo CD port-forward drops now and then | Normal for kubectl port-forward | Run it in a loop so it restarts itself |
| 9 | A check right after `git push` shows the old state | Argo CD checks Git about every 3 minutes | Press REFRESH |

**What I learned:** canary releases in small steps, and pods that are not ready get no traffic, so users are protected. Abort stops the release but does not touch Git, so always fix Git too with `git revert`. Blue/green lets me test the new version in private and switch all users with one promote.

---

## Rebuild routine (used at the start of Steps 4, 5, 6, 7 and 8)

The cluster is deleted every night to save cost. Everything is in Git, so I rebuild it.

Terminal 2:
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
```
Terminal 1 (keep it running, it restarts the port-forward if it drops):
```bash
while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done
```
Terminal 2 (login and new password):
```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --insecure
argocd account update-password
kubectl delete secret argocd-initial-admin-secret -n argocd
```
Passwords are typed alone at the prompt, never pasted together with other commands.

## Cleanup routine (every night, so nothing costs money)

Delete the apps first. This also removes the AWS load balancers. If the cluster is deleted first, load balancers can stay behind and keep costing money.

```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete <app-name> --cascade -y
kubectl get applications -n argocd
kubectl get pods -A | grep petapp
kubectl get svc -A | grep LoadBalancer
```
All three checks must print nothing. In AWS Console, EC2 then Load Balancers must be empty. Stop the port-forward (Ctrl+C in Terminal 1), then:
```bash
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
```
It takes 10 to 15 minutes and ends with `all cluster resources were deleted`. Then check AWS:
```bash
aws eks list-clusters --region ap-south-1
aws elbv2 describe-load-balancers --region ap-south-1 --query 'LoadBalancers[].LoadBalancerName'
aws ec2 describe-instances --region ap-south-1 --filters Name=instance-state-name,Values=running,pending --query 'Reservations[].Instances[].InstanceId'
```
Final result on 2026-12-11: clusters `[]`, load balancers `[]`, instances `[]`.

## Common problems at a glance

| Problem | Where | Short fix |
|---|---|---|
| Cluster create fails, nodes never start | Step 1 | Free tier type problem. Read Auto Scaling events and use `c7i-flex.large` |
| Docker login with a placeholder name | Step 2 | Set `DH_USER` and check it with `echo` |
| `ERR_EMPTY_RESPONSE` but Synced and Healthy | Step 2 | Port mismatch. Read pod logs, fix the port in Git |
| Port-forward drops | Steps 2 to 8 | Use the `while true` loop in Terminal 1 |
| Check right after `git push` shows old state | Steps 4 to 8 | REFRESH in Argo CD (it polls about every 3 minutes) |
| Deleted the app in the UI by mistake | Step 4 | `kubectl apply -f` the Application file, Git rebuilds it |
| Preview showed ClusterIP, not LoadBalancer | Step 5 | A `sed` changed the base. Copy the service file again |
| Prod stays OutOfSync after a Git change | Steps 5 to 7 | By design. Sync prod by hand |
| Name clash between old apps and the ApplicationSet | Step 6 | Delete old apps with `--cascade` first |
| `unknown command "argo"` | Step 8 | Install the `kubectl argo rollouts` plugin |
| `sudo` password unknown | Step 8 | Install to `~/.local/bin` without sudo |
| Degraded after abort but Synced | Step 8 | `git revert` so Git matches the cluster |

## Cost and security
- Delete the Argo CD apps before the cluster. Each LoadBalancer Service is a paid AWS load balancer.
- The EKS control plane costs $0.10 per hour while the cluster exists.
- No passwords or keys are stored in Git, Jira or the notes.
- At the end of the project: revoke the Docker Hub access token and delete the AWS IAM access key.
- SonarCloud shows a red X on commits because it scans the trainer's copied code. It does not affect Argo CD or the cluster. Decide at the end whether to turn it off.

## What I learned (summary)
- GitOps means Git is the truth, and Argo CD keeps the cluster the same as Git.
- Self-heal undoes manual changes. Prune removes what was deleted from Git.
- One base plus small overlays, and one ApplicationSet, keeps environments consistent.
- Pull Requests give review and history for every release. Prod has two gates (merge and manual sync).
- Canary and blue/green make releases safe, and a bad release can be aborted and rolled back.
- Synced and Healthy do not prove the app works. Always check the logs and the real URL.
- A cleanup routine matters, because cloud resources cost money every hour.

## Documentation
Detailed notes for every step are in the `docs/` folder (`step-00-setup.md` to `step-08-argo-rollouts.md`). Screenshots will be added to `screenshots/` with the portfolio.
