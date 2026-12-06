# EAG-4: Step 2 - Deploy petapp from Git using Argo CD (UI and YAML)

**Epic:** eks-argocd-gitops
**Repository:** https://github.com/Jhansi-112/eks-argocd-gitops
**Date:** 2026-12-06

## 1. Objective
Deploy an app from Git with Argo CD. First through the UI, then with a hand-written Application YAML.

## 2. Key ideas
| Word | Meaning |
|---|---|
| Application | Argo CD object: take files from this Git place and put them in that cluster place |
| Source | Repo URL, branch and folder |
| Destination | Cluster and namespace |
| Sync | Make the cluster match Git |
| Synced / OutOfSync | Cluster matches Git / cluster differs from Git |
| Healthy | The pods are running well |
| Manual sync | I press Sync myself. Auto-sync is turned on in Step 3. |

## 3. What I deployed
- App: `petapp` (the course sample backend app, a Python Flask app)
- Source: folder `petapp/` in my repo, branch `main`
- Namespace: `petapp`
- Argo CD Application name: `petapp`
- Image: `jhansi977/petapp-backend:v1` (a copy of the course sample image in my Docker Hub)
- Service type: LoadBalancer (AWS creates a public load balancer)

Final folder:
```
petapp/
  deployment.yml
  service.yml
applications/
  petapp.yaml
```
I removed `petapp/ingress.yml` because it only had comment lines.

## 4. Steps I did

### 4.1 Check the setup
```bash
kubectl get nodes
kubectl get pods -n argocd
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
2 nodes Ready, 7 Argo CD pods Running. The port-forward must stay running in its own terminal.

### 4.2 Copy the sample image to my Docker Hub
```bash
export DH_USER=jhansi977
docker login -u $DH_USER
docker pull ankit1111/python-backedn:v1
docker tag ankit1111/python-backedn:v1 $DH_USER/petapp-backend:v1
docker push $DH_USER/petapp-backend:v1
export IMAGE=$DH_USER/petapp-backend:v1
```
- I created a Docker Hub personal access token (Read & Write) and used it as the password.
- `docker tag` gives the image my name. `docker push` creates the repo in my account.
- Note: this is the course sample app image. I did not write the Python code.

### 4.3 Rewrite the manifests with my names
`petapp/deployment.yml`:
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
Commands:
```bash
git rm -q --ignore-unmatch petapp/ingress.yml
git add petapp
git commit -m "EAG-4: rename petapp resources, own image, LoadBalancer service"
git push
```
The port is 5000 because of the fix in section 6 (it started as 8080).

### 4.4 Deploy from the Argo CD UI
In `https://localhost:8080` I clicked **+ NEW APP** and filled in:

| Field | Value |
|---|---|
| Application Name | petapp |
| Project | default |
| Sync Policy | Manual |
| Sync Options | Auto-Create Namespace |
| Repository URL | https://github.com/Jhansi-112/eks-argocd-gitops.git |
| Revision | main |
| Path | petapp |
| Cluster URL | https://kubernetes.default.svc |
| Namespace | petapp |

- After **CREATE** the app showed **OutOfSync**. This is correct: Git has the files, the cluster does not.
- I clicked **SYNC → SYNCHRONIZE**. The app became **Synced** and **Healthy**, with 3 pods.
```bash
kubectl get all -n petapp
kubectl get svc -n petapp
```
Kubernetes asked AWS for a load balancer, and the service got an `EXTERNAL-IP` ending in `elb.amazonaws.com`.

### 4.5 Fix the port problem (see section 6) and sync again
I fixed the port in Git, then used **REFRESH → SYNC** in the UI. The browser then showed `Hello from Backend API`.

### 4.6 Delete the UI app
UI → `petapp` → **DELETE** → type the name → **Foreground**. Argo CD removed the pods, the service and the load balancer.
```bash
kubectl get all -n petapp
```
Result: `No resources found`.

### 4.7 Deploy again from a hand-written YAML
`applications/petapp.yaml`:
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
```
- `source`: read the `petapp` folder, branch `main`, from my repo.
- `destination`: put it in namespace `petapp` of this cluster.
- `CreateNamespace=true`: make the namespace if it is missing.
- No `automated` block, so sync is manual.
- Result: `Sync Status: Synced`, `Health Status: Healthy`. The new load balancer answered `Hello from Backend API`.

### 4.8 Push the YAML
```bash
git add applications
git commit -m "EAG-4: add petapp Argo CD Application manifest"
git push
```

## 5. Flow
`Browser → AWS load balancer → worker node → Service petapp-backend → 3 pods (port 5000)`

Argo CD applied the Service from Git, and Kubernetes asked AWS for the load balancer.

## 6. Errors and troubleshooting

### Error 1: Docker login failed
- **Symptom:** `malformed HTTP Authorization header`, then `repository name must be lowercase`. Nothing appeared on Docker Hub.
- **Cause:** I ran the command with the placeholder `YOUR_DOCKERHUB_USERNAME` instead of my username.
- **Fix:**
```bash
export DH_USER=jhansi977
echo $DH_USER
docker login -u $DH_USER
docker tag ankit1111/python-backedn:v1 $DH_USER/petapp-backend:v1
docker push $DH_USER/petapp-backend:v1
```
The pull had worked, so the image did not need to be pulled again.

### Error 2: Argo CD port-forward stopped
- **Symptom:** `error: lost connection to pod`. `localhost:8080` did not open.
- **Cause:** A port-forward can drop after some time.
- **Fix:** Run it again in its terminal:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### Error 3: Browser showed ERR_EMPTY_RESPONSE (main issue)
- **Symptom:** Argo CD showed Synced and Healthy, but the load balancer address showed `ERR_EMPTY_RESPONSE`.
- **Cause:** The app listens on port **5000**, but the Deployment and Service used **8080**. Traffic reached the pod, but nobody was listening on that port.
- **How I found it:**
```bash
kubectl logs -n petapp deploy/petapp-backend --tail=30
```
The log said `Running on http://0.0.0.0:5000`.
- **Fix (the GitOps way, in Git, not with kubectl):**
```bash
sed -i 's/containerPort: 8080/containerPort: 5000/' petapp/deployment.yml
sed -i 's/targetPort: 8080/targetPort: 5000/' petapp/service.yml
git add petapp
git commit -m "EAG-4: fix petapp port, app listens on 5000"
git push
```
In the UI: **REFRESH** (status became OutOfSync) → **SYNC**. The pods restarted and the page answered.
- **Lesson:** Synced and Healthy do not prove the app works. Check the logs and the real URL.

### Note: pasting many lines at once
When I pasted several commands in one block, `argocd login` asked for a password in the middle. Fix: type the password, or run the remaining commands one by one.

## 7. Where to see it in AWS (region Mumbai)
- EC2 → Load Balancers: the load balancer created for the Service. Check the DNS name, the listener (port 80 to the NodePort) and the instances.
- EC2 → Instances: the 2 worker nodes behind it.

## 8. Cost and cleanup
The load balancer costs money while it exists. Before deleting the cluster, delete the app first, so the load balancer is removed:
```bash
argocd app delete petapp --cascade -y
kubectl get svc -A | grep LoadBalancer
eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait
```
The second command must show nothing. Then check EC2 → Load Balancers is empty.

## 9. Interview points
- I deployed an app from Git with Argo CD, first in the UI, then with an Application YAML saved in Git.
- Argo CD showed OutOfSync when Git and the cluster differed, and Synced after I synced.
- I found a port mismatch from the pod logs and fixed it in Git, not with kubectl.
- Kubernetes created an AWS load balancer from a `type: LoadBalancer` Service.
- Manual sync is used for now. Step 3 turns on self-heal.

## 10. Outcome
`petapp` is Synced and Healthy with 3 pods, reachable through an AWS load balancer, and defined by `applications/petapp.yaml` in Git. Next is Step 3: the drift drill.