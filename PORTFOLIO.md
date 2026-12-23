# Portfolio: GitOps Continuous Delivery with Argo CD on AWS EKS

**Role:** DevOps / SRE project (hands-on, built by me)
**Stack:** AWS EKS, eksctl, Argo CD, Argo Rollouts, Helm, Kustomize, ApplicationSet, Docker, GitHub, Kubernetes 1.36
**Repo:** https://github.com/Jhansi-112/eks-argocd-gitops

## The problem

Deploying with `kubectl apply` from a laptop is risky. Nobody can see who changed what. Manual changes in the cluster stay hidden. Releases go to every user at once.

## My solution

I used **GitOps**. Git holds the wanted state. Argo CD runs inside the cluster, pulls from Git and keeps the cluster equal to Git. I added Kustomize for three environments, an ApplicationSet to manage them, Pull Requests for releases, and Argo Rollouts for canary and blue/green.

## Architecture

```mermaid
flowchart LR
    DEV["Me<br>git push / PR"] --> GH["GitHub<br>main"]
    GH -->|"Argo CD pulls"| ACD["Argo CD<br>in EKS"]
    ACD --> D["dev"]
    ACD --> S["staging"]
    ACD -->|"manual sync"| P["prod"]
    ACD --> R["Argo Rollouts<br>canary + blue/green"]
    U["Users"] --> LB["AWS load balancer"] --> P
```

More diagrams: [docs/architecture.md](docs/architecture.md)

## How it works (in simple words)

1. I change a file in Git and open a Pull Request.
2. After the merge, Argo CD sees the change (about every 3 minutes, or REFRESH).
3. Argo CD compares Git with the cluster. Different means `OutOfSync`.
4. Dev and staging sync by themselves. Prod waits for a human.
5. The Service and the AWS load balancer send users to healthy pods.
6. If someone changes the cluster by hand, self-heal puts it back.

## What I practised

- **Pull-based delivery:** Argo CD pulls, so no cluster credentials sit in a CI tool.
- **Drift control:** `selfHeal` and `prune` tested on purpose.
- **Environment design:** one base, three overlays, one ApplicationSet.
- **Safe release:** PR promotion, manual prod, canary, blue/green, abort and revert.
- **Troubleshooting:** every error found with a command, fixed in Git or config.
- **Cost control:** delete with `--cascade`, then the cluster, then check AWS.

## Steps

Each step has the key commands and proof here. The full page has every command and all screenshots.

> **Screenshots:** 🟧 orange = command, 🟥 red = error, 🟩 green = good result. Private text is blurred.


---

## Step 0: Setup

**Goal:** Get a clean laptop ready (WSL Ubuntu) and put the starting code in my own GitHub repo.

**What I did:**

1. Install and check the tools: Git, AWS CLI, kubectl, eksctl, Helm, Argo CD CLI.
2. Connect the AWS CLI to my AWS account with an IAM user.
3. Clone the trainer's `helm_argo` branch, remove its `.git` folder, start my own repo and push to GitHub.

**Key commands:**

*Check all tools*

```bash
git --version
aws --version
kubectl version --client
eksctl version
helm version
argocd version --client
```

*Connect to AWS*

```bash
aws configure
aws sts get-caller-identity
```

**Proof:**

![Installing the tools. The two highlighted AWS CLI messages are the errors I fixed (see below).](screenshots/step-00/01-install-tools-and-aws-cli-errors.png)

*Installing the tools. The two highlighted AWS CLI messages are the errors I fixed (see below).*

![All tools respond with their versions.](screenshots/step-00/02-tool-versions.png)

*All tools respond with their versions.*

![Clone, `git init -b main` and the first commit.](screenshots/step-00/03-clone-trainer-repo-and-first-commit.png)

*Clone, `git init -b main` and the first commit.*

**Errors solved:**

- **`unzip` asked `replace aws/README.md?`**: Answer `A` (replace all).
- **`Found preexisting AWS CLI installation`**: Run `sudo ./aws/install --update`.

**Result:** Tools ready, AWS login works, my own repo `eks-argocd-gitops` is on GitHub (branch `main`).

Full steps, all commands and all screenshots: [docs/step-00-setup.md](docs/step-00-setup.md)


---

## Step 1: Create the EKS cluster and install Argo CD

**Goal:** Build a real Kubernetes cluster on AWS EKS with `eksctl`, then install Argo CD with Helm.

**What I did:**

1. Write the cluster file `cluster/eksctl-cluster.yaml` (ap-south-1, Kubernetes 1.36, 2 worker nodes).
2. Create the cluster with `eksctl`. First try failed because of the instance type. I found the reason in AWS and fixed it.
3. Install Argo CD with Helm in the `argocd` namespace.
4. Open the UI with `port-forward`, log in, change the admin password, delete the initial admin secret.

**Key commands:**

*Cluster file (key part)*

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

*Create the cluster*

```bash
aws sts get-caller-identity
eksctl get cluster --region ap-south-1
eksctl create cluster -f cluster/eksctl-cluster.yaml
kubectl get nodes
```

**Proof:**

![The create command fails after about 25 minutes. The `aws autoscaling` command shows the real reason.](screenshots/step-01/01-create-cluster-failed-free-tier.png)

*The create command fails after about 25 minutes. The `aws autoscaling` command shows the real reason.*

![List of free-tier instance types, then delete the half-built cluster.](screenshots/step-01/02-allowed-instance-types-and-delete.png)

*List of free-tier instance types, then delete the half-built cluster.*

![`sed` changes `t3.medium` to `c7i-flex.large`, then I create the cluster again.](screenshots/step-01/03-fix-instance-type-and-recreate.png)

*`sed` changes `t3.medium` to `c7i-flex.large`, then I create the cluster again.*

**Errors solved:**

- **`exceeded max wait time for StackCreateComplete waiter` after about 25 minutes**: `t3.medium` is not free-tier eligible on this account. I listed the allowed types with `aws ec2 describe-instance-types ... free-tier-eligible`, deleted the cluster (`eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait`), changed to `c7i-flex.large` and created it again.
- **Old cluster `eks-gitops-cluster` from earlier practice**: Deleted it first so nothing runs in the background and costs money.
- **Browser says `Not secure` on `https://localhost:8080`**: Safe for a local port-forward. I click Advanced and continue; the CLI uses `--insecure`.

**Result:** 2 worker nodes `Ready`, Argo CD running, admin password changed, initial secret deleted.

Full steps, all commands and all screenshots: [docs/step-01-install.md](docs/step-01-install.md)


---

## Step 2: Deploy my first app from Git (petapp)

**Goal:** Deploy a small Flask app (`petapp-backend`) only from Git, using an Argo CD Application.

**What I did:**

1. Push the trainer's image to my own Docker Hub: `jhansi977/petapp-backend:v1`.
2. Write `petapp/deployment.yml` (3 replicas) and `petapp/service.yml` (type LoadBalancer).
3. Create `applications/petapp.yaml` (the Argo CD Application) and apply it once with `kubectl`.
4. Open the AWS load balancer address in the browser and see the app answer.
5. The first page did not open. I read the logs, found the wrong port, fixed it in Git and Argo CD fixed the cluster by itself.

**Key commands:**

*Image to my Docker Hub*

```bash
export DH_USER=jhansi977
docker login -u $DH_USER
docker pull ankit1111/python-backedn:v1
docker tag ankit1111/python-backedn:v1 $DH_USER/petapp-backend:v1
docker push $DH_USER/petapp-backend:v1
```

*Push the manifests*

```bash
git rm -q --ignore-unmatch petapp/ingress.yml
git add petapp
git commit -m "rename petapp resources, own image, LoadBalancer service"
git push
```

**Proof:**

![Docker tag and push to my Docker Hub. The `lost connection to pod` line is the port-forward drop.](screenshots/step-02/01-docker-login-tag-and-lost-connection.png)

*Docker tag and push to my Docker Hub. The `lost connection to pod` line is the port-forward drop.*

![Application created, `Synced`, and the LoadBalancer Service exists.](screenshots/step-02/02-app-created-and-synced.png)

*Application created, `Synced`, and the LoadBalancer Service exists.*

![`sed` changes the ports to 5000, commit and push. New pods start.](screenshots/step-02/03-fix-port-in-git.png)

*`sed` changes the ports to 5000, commit and push. New pods start.*

**Errors solved:**

- **`YOUR_DOCKERHUB_USERNAME` placeholder in the trainer files**: Set `export DH_USER=jhansi977` and use `$DH_USER`.
- **`ERR_EMPTY_RESPONSE` in the browser**: Changed `containerPort` and `targetPort` to 5000 in Git (commit `8a25ca5`). Argo CD applied it.
- **`lost connection to pod` on `port-forward`**: Start it again.

**Result:** The app answers `Hello from Backend API` through the AWS load balancer. Everything came from Git.

Full steps, all commands and all screenshots: [docs/step-02-first-app.md](docs/step-02-first-app.md)


---

## Step 3: Drift drill and self-heal

**Goal:** Show that Git is the source of truth: change the cluster by hand (drift), see Argo CD report it, then turn on self-heal.

**What I did:**

1. Scale the deployment from 3 to 5 with `kubectl` (a manual change).
2. Argo CD shows `OutOfSync`. Use `argocd app diff` to see exactly what is different.
3. Add `selfHeal: true` to the Application and apply it.
4. Scale to 5 again. Argo CD puts it back to 3 by itself.

**Key commands:**

*Make drift*

```bash
kubectl scale deployment petapp-backend -n petapp --replicas=5
kubectl get pods -n petapp -w
argocd app get petapp
argocd app diff petapp
```

*Turn on self-heal (in `applications/petapp.yaml`)*

```yaml
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

**Proof:**

![First scale command with a typo in `--replicas`. Kubernetes rejects it.](screenshots/step-03/01-scale-and-replicas-typo.png)

*First scale command with a typo in `--replicas`. Kubernetes rejects it.*

![After scaling, `argocd app get petapp` says `OutOfSync` for the Deployment.](screenshots/step-03/02-argocd-app-get-outofsync.png)

*After scaling, `argocd app get petapp` says `OutOfSync` for the Deployment.*

![`argocd app diff` shows `replicas: 3` in Git and `5` in the cluster.](screenshots/step-03/03-argocd-app-diff.png)

*`argocd app diff` shows `replicas: 3` in Git and `5` in the cluster.*

**Errors solved:**

- **`--replicas` value error**: Wrote `--replicas=5` again.
- **`DIFF` button grey in the UI while `Synced`**: Expected. It becomes active when the app is `OutOfSync`.
- **Old pods show `Error` when scaled down**: Harmless. They disappear.

**Result:** Manual change is detected. With self-heal ON, the cluster goes back to what Git says. Git wins.

Full steps, all commands and all screenshots: [docs/step-03-drift-drill.md](docs/step-03-drift-drill.md)


---

## Step 4: Prune drill

**Goal:** Show what `prune` does: when a file is removed from Git, should Argo CD also delete the object in the cluster?

**What I did:**

1. Add a ConfigMap `petapp-config` in Git. Argo CD creates it.
2. With `prune: false`, remove the file from Git. The ConfigMap stays in the cluster and the app is `OutOfSync`.
3. Turn on `prune: true`. Remove the file again. The ConfigMap is deleted and the app is `Synced`.
4. At the start of the day I rebuilt the cluster (clusters are deleted every night to save money).

**Key commands:**

*Add the ConfigMap*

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

*Prune OFF test*

```bash
kubectl get application petapp -n argocd -o jsonpath='{.spec.syncPolicy}'; echo
git rm petapp/configmap.yml
git commit -m "remove petapp-config ConfigMap from Git"
git push
kubectl get configmap petapp-config -n petapp
```

**Proof:**

![New cluster: password change, delete initial secret, apply the Application, app answers.](screenshots/step-04/01-rebuild-login-and-redeploy.png)

*New cluster: password change, delete initial secret, apply the Application, app answers.*

![Prune OFF: `git rm`, push. The ConfigMap is still in the cluster (`kubectl get configmap`).](screenshots/step-04/02-git-rm-configmap.png)

*Prune OFF: `git rm`, push. The ConfigMap is still in the cluster (`kubectl get configmap`).*

![Argo CD shows `OutOfSync`. The ConfigMap is the extra object.](screenshots/step-04/03-prune-off-outofsync.png)

*Argo CD shows `OutOfSync`. The ConfigMap is the extra object.*

**Errors solved:**

- **I clicked DELETE on the app in the UI by mistake**: Rebuilt it in one line: `kubectl apply -f applications/petapp.yaml`. This is GitOps: the file in Git is the app.
- **Check after `git push` shows the old state**: Click REFRESH in the UI or wait.
- **Port-forward keeps dropping**: Loop: `while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done`

**Result:** With prune OFF, deleted files stay in the cluster. With prune ON, the cluster follows Git completely.

Full steps, all commands and all screenshots: [docs/step-04-prune-drill.md](docs/step-04-prune-drill.md)


---

## Step 5: Kustomize overlays for dev, staging and prod

**Goal:** One base, three environments. Same app, different replicas and namespaces.

**What I did:**

1. Look at the trainer's `base/` and `overlays/`. They are for a different app (Caddy), so I build my own.
2. Create `kustomize/petapp/base` and overlays `dev` (1 replica), `staging` (2) and `prod` (3).
3. Check each overlay with `kubectl kustomize` before pushing.
4. Create one Argo CD Application per environment. Dev and staging auto-sync. Prod is manual.
5. Change prod replicas to 4 in Git: prod becomes `OutOfSync` and waits for me. Change back to 3.

**Key commands:**

*Build the folders*

```bash
mkdir -p kustomize/petapp/base kustomize/petapp/overlays/dev kustomize/petapp/overlays/staging kustomize/petapp/overlays/prod
cp petapp/deployment.yml kustomize/petapp/base/deployment.yaml
cp petapp/service.yml kustomize/petapp/base/service.yaml
```

*Dev overlay `kustomization.yaml`*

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

**Proof:**

![`kubectl kustomize` preview: namespace, replicas, type and image per environment.](screenshots/step-05/01-kustomize-preview.png)

*`kubectl kustomize` preview: namespace, replicas, type and image per environment.*

![Three applications created. Dev and staging `Synced` and `Healthy`.](screenshots/step-05/02-three-applications-created.png)

*Three applications created. Dev and staging `Synced` and `Healthy`.*

![Prod `OutOfSync`: Git says 4, but prod is manual so it waits.](screenshots/step-05/03-prod-outofsync-after-git-change.png)

*Prod `OutOfSync`: Git says 4, but prod is manual so it waits.*

**Errors solved:**

- **Preview showed Service type `ClusterIP`**: `cp petapp/service.yml kustomize/petapp/base/service.yaml` (type LoadBalancer).
- **Trainer `base/` and `overlays/` do not fit petapp**: Built my own under `kustomize/petapp/`. The trainer folders stay untouched.
- **Prod `OutOfSync` / `Missing` at first**: Expected. Sync prod by hand.

**Result:** Three environments from one base. Prod needs a human to press Sync.

Full steps, all commands and all screenshots: [docs/step-05-kustomize-overlays.md](docs/step-05-kustomize-overlays.md)


---

## Step 6: One ApplicationSet for all three environments

**Goal:** Replace three Application files with one ApplicationSet.

**What I did:**

1. Delete the three Step 5 applications with `--cascade` so their resources and AWS load balancers are removed first.
2. Write `applicationsets/petapp.yaml` with a list generator (dev, staging, prod) and a `templatePatch`: dev and staging auto-sync, prod manual.
3. Test with `--dry-run=server`, then apply. Argo CD creates the 3 apps.
4. Sync prod by hand. Delete a child app on purpose and watch the ApplicationSet create it again.

**Key commands:**

*Remove the old apps*

```bash
argocd login localhost:8080 --username admin --insecure
argocd app delete petapp-dev --cascade -y
argocd app delete petapp-staging --cascade -y
argocd app delete petapp-prod --cascade -y
kubectl get applications -n argocd
kubectl get svc -A | grep LoadBalancer
```

*The ApplicationSet*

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

**Proof:**

![File check and server dry run.](screenshots/step-06/01-applicationset-dry-run.png)

*File check and server dry run.*

![`applicationset ... created` and three apps appear. Prod is `OutOfSync` / `Missing`.](screenshots/step-06/02-applicationset-creates-three-apps.png)

*`applicationset ... created` and three apps appear. Prod is `OutOfSync` / `Missing`.*

![`argocd app sync petapp-prod`.](screenshots/step-06/03-sync-prod-by-hand.png)

*`argocd app sync petapp-prod`.*

**Errors solved:**

- **Name clash with the old Step 5 apps**: Deleted the old apps first with `--cascade`, which also removes the AWS load balancers.
- **`broken pipe` lines in the port-forward terminal**: Not an error.
- **Deleted child app comes back**: Expected. To remove an environment, remove it from the generator list in Git.

**Result:** One file controls all environments. Dev and staging auto-sync. Prod stays manual.

Full steps, all commands and all screenshots: [docs/step-06-applicationset.md](docs/step-06-applicationset.md)


---

## Step 7: Promote an image with Pull Requests

**Goal:** Release v2 the GitOps way: dev first, then staging, then prod. Every move is a Pull Request.

**What I did:**

1. Build image v2. The app source was not on my laptop, so I read it from the v1 image with `docker inspect` and `docker run`, then built v2 `FROM` v1.
2. Test v2 locally, push it to Docker Hub, add `app/` to Git.
3. PR #1: change `newTag` to v2 in the dev overlay. PR #2: staging. PR #3: prod.
4. After each merge, Argo CD updates that environment (rolling update). Prod stays `OutOfSync` until I press Sync.

**Key commands:**

*Read the old app from the image*

```bash
grep -rl "Hello from Backend API" ~/projects --include=*.py 2>/dev/null
docker inspect jhansi977/petapp-backend:v1 --format 'Workdir: {{.Config.WorkingDir}} | Entrypoint: {{.Config.Entrypoint}} | Cmd: {{.Config.Cmd}}'
docker run --rm --entrypoint sh jhansi977/petapp-backend:v1 -c "pwd; ls -la; head -40 *.py"
```

*Build and test v2*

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

**Proof:**

![Reading the v1 app source from the image.](screenshots/step-07/01-read-app-source-from-image.png)

*Reading the v1 app source from the image.*

![Build v2, local test returns `Hello from Backend API v2`, `docker push`.](screenshots/step-07/02-build-test-push-v2.png)

*Build v2, local test returns `Hello from Backend API v2`, `docker push`.*

![Branch `promote-dev-v2`, change the tag, push.](screenshots/step-07/03-promote-dev-branch-and-push.png)

*Branch `promote-dev-v2`, change the tag, push.*

**Errors solved:**

- **App source not on my laptop**: Read it with `docker inspect` and `docker run`, then built v2 `FROM` v1.
- **Output glued to the container name in the terminal**: Display issue only, not an error.
- **PR compare page confusing**: Push the commit first, then open the PR.

**Result:** v1 to v2 went dev, then staging, then prod, each with a reviewed PR. Git history shows who changed what and when.

Full steps, all commands and all screenshots: [docs/step-07-image-promotion.md](docs/step-07-image-promotion.md)


---

## Step 8: Canary and blue/green with Argo Rollouts

**Goal:** Safer releases than a plain rolling update: canary (a small part of traffic first) and blue/green (a full copy, switch when ready). Includes a bad release that I stopped.

**What I did:**

1. Part A: new cluster, Argo CD with Helm, Argo Rollouts controller with Helm, `kubectl argo rollouts` plugin.
2. Part B: canary. Release v2 with steps `20%`, pause, `60%`, wait 30 s. Check the traffic split. Promote.
3. Part C: release a bad image `v3` (does not exist). Pods fail with `ImagePullBackOff`, but users still get v2. Abort the rollout, then fix Git with `git revert`.
4. Part D: blue/green. Active Service stays on v1, preview Service shows v2. Test preview, then promote.
5. Cleanup: delete apps with `--cascade`, delete the cluster, check that AWS has nothing left.

**Key commands:**

*Part A: install Rollouts*

```bash
helm install argo-rollouts argo/argo-rollouts -n argo-rollouts --create-namespace
kubectl get pods -n argo-rollouts
kubectl get crd | grep rollouts
```

*Part A: plugin (no sudo needed)*

```bash
mkdir -p ~/.local/bin
mv /tmp/kubectl-argo-rollouts-linux-amd64 ~/.local/bin/kubectl-argo-rollouts
chmod +x ~/.local/bin/kubectl-argo-rollouts
export PATH=$HOME/.local/bin:$PATH
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
kubectl argo rollouts version
```

**Proof:**

![Canary at step 1: the Rollout is `Paused` with 20% on the new version.](screenshots/step-08/05-canary-release-paused.png)

*Canary at step 1: the Rollout is `Paused` with 20% on the new version.*

![New pods fail with `ImagePullBackOff`. The image tag does not exist.](screenshots/step-08/10-imagepullbackoff.png)

*New pods fail with `ImagePullBackOff`. The image tag does not exist.*

![Argo CD: `Degraded` (rollout aborted) but `Synced`, because Git still has the bad image.](screenshots/step-08/13-argocd-degraded-but-synced.png)

*Argo CD: `Degraded` (rollout aborted) but `Synced`, because Git still has the bad image.*

![Preview Service answers v2. Active Service still answers v1.](screenshots/step-08/19-preview-v2-active-v1.png)

*Preview Service answers v2. Active Service still answers v1.*

**Errors solved:**

- **`unknown command "argo"` for kubectl**: Install it to `~/.local/bin` (no `sudo` needed) and add that folder to `PATH` in `~/.bashrc`.
- **Second port-forward: `address already in use` on 8080**: Use the one that runs, or stop it first.
- **Stray word `clear` typed into `applications/petapp-canary.yaml`**: `git checkout -- applications/petapp-canary.yaml`.

**Result:** Canary and blue/green both worked. A bad release was stopped with no user impact and fixed in Git. Cluster and AWS resources were deleted. Cost: zero.

Full steps, all commands and all screenshots: [docs/step-08-argo-rollouts.md](docs/step-08-argo-rollouts.md)


---

## Results

| Item | Result |
|---|---|
| Cluster | EKS in `ap-south-1`, 2 worker nodes, created and deleted several times |
| Environments | dev (1), staging (2), prod (3 replicas) from one base |
| Release path | v1 to v2 with 3 Pull Requests, prod by manual sync |
| Canary | 20% then 60%, then 100%, split checked with `curl` |
| Failed release | Bad image `v3` stopped; users stayed on v2 (20 of 20 requests) |
| Blue/green | Preview tested on v2 while active stayed on v1, then promoted |
| Cost | Cluster deleted; AWS check shows no cluster, no load balancer, no instance |

## What I would add in a real team

- CI to build and scan the image and write the new tag to Git
- Argo CD SSO and RBAC instead of the single admin user
- Sealed Secrets or External Secrets for secrets
- Analysis steps in Argo Rollouts (metrics check before promote)
- Notifications (Slack) for `OutOfSync` and `Degraded`

## Links

- [README](README.md) · [Architecture](docs/architecture.md) · [Troubleshooting](docs/troubleshooting.md)
