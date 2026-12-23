# Step 2: Deploy my first app from Git (petapp)

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Deploy a small Flask app (`petapp-backend`) only from Git, using an Argo CD Application.

## What I did (workflow)

1. Push the trainer's image to my own Docker Hub: `jhansi977/petapp-backend:v1`.
2. Write `petapp/deployment.yml` (3 replicas) and `petapp/service.yml` (type LoadBalancer).
3. Create `applications/petapp.yaml` (the Argo CD Application) and apply it once with `kubectl`.
4. Open the AWS load balancer address in the browser and see the app answer.
5. The first page did not open. I read the logs, found the wrong port, fixed it in Git and Argo CD fixed the cluster by itself.

## Commands (in order)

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

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![Docker tag and push to my Docker Hub. The `lost connection to pod` line is the port-forward drop.](../screenshots/step-02/01-docker-login-tag-and-lost-connection.png)

*Docker tag and push to my Docker Hub. The `lost connection to pod` line is the port-forward drop.*

![Application created, `Synced`, and the LoadBalancer Service exists.](../screenshots/step-02/02-app-created-and-synced.png)

*Application created, `Synced`, and the LoadBalancer Service exists.*

![`sed` changes the ports to 5000, commit and push. New pods start.](../screenshots/step-02/03-fix-port-in-git.png)

*`sed` changes the ports to 5000, commit and push. New pods start.*

![Argo CD UI: `Healthy` and `Synced` to the fix commit `8a25ca5`.](../screenshots/step-02/04-argocd-synced-healthy.png)

*Argo CD UI: `Healthy` and `Synced` to the fix commit `8a25ca5`.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| `YOUR_DOCKERHUB_USERNAME` placeholder in the trainer files | Copy-paste kept the placeholder. | Set `export DH_USER=jhansi977` and use `$DH_USER`. |
| `ERR_EMPTY_RESPONSE` in the browser | I ran `kubectl logs` and saw the app listens on port 5000, but my manifests used 8080. | Changed `containerPort` and `targetPort` to 5000 in Git (commit `8a25ca5`). Argo CD applied it. |
| `lost connection to pod` on `port-forward` | Normal for a long-running port-forward. | Start it again. |
| `argocd login` took the password from my pasted block | I pasted many lines at once. | Run `argocd login` alone and type the password. |

## Result

The app answers `Hello from Backend API` through the AWS load balancer. Everything came from Git.

**Next:** [Step 3](step-03-first-app.md)
