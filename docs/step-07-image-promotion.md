# Step 7: Promote an image tag (dev, staging, prod)

Jira: EAG-9
Project: eks-argocd-gitops
Date: 10-12-2026

## 1. Goal
Release a new version (v2) of petapp through the 3 environments, in order:
1. Build and push image v2.
2. Promote to dev, then staging, then prod.
3. Every change goes through a Pull Request (PR).
4. Dev and staging deploy by themselves. Prod needs a manual sync.

## 2. Theory (plain words)
- **Promotion** means moving the same new version through the environments in order, with a check at each stage.
- The image tag is one line in each overlay: `newTag: v1`. To release v2, I change that line in Git. Argo CD does the rest.
- **Why a Pull Request?** Someone can review the change. GitHub keeps the history (who, when, why). A bad release can be undone with `git revert`. Nobody changes prod directly.
- **Why a fixed tag (v2) and not "latest"?** Git shows exactly which version runs in each environment.
- **Two gates for prod:** (1) a PR is merged by a person, (2) a person clicks Sync in Argo CD.
- **Rolling update:** Kubernetes starts new pods and stops old pods one by one, so the app stays up.

## 3. What I did

### 7.1 Find the app and build v2
The petapp source code was not on my computer (search found nothing), so I read it from the image:
```bash
grep -rl "Hello from Backend API" ~/projects --include=*.py 2>/dev/null
docker inspect jhansi977/petapp-backend:v1 --format 'Workdir: {{.Config.WorkingDir}} | Entrypoint: {{.Config.Entrypoint}} | Cmd: {{.Config.Cmd}}'
docker run --rm --entrypoint sh jhansi977/petapp-backend:v1 -c "pwd; ls -la; head -40 *.py"
```
Result: the app is `/app/app.py` (Flask, 178 bytes). It returns `Hello from Backend API` on port 5000. It starts with `python /app/app.py`.

I made a new folder `app/` in my repo:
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
```
The Dockerfile starts from the v1 image (Flask is already inside) and replaces only `app.py`. The page text now says v2.

```bash
docker build -t jhansi977/petapp-backend:v2 app/
docker run --rm -d -p 5001:5000 --name petapp-test jhansi977/petapp-backend:v2
sleep 3
curl http://localhost:5001
docker rm -f petapp-test
```
Result: `Hello from Backend API v2`. I used port 5001 so it did not clash with the Argo CD port-forward on 8080.

### 7.2 Push v2 and save the source
```bash
docker push jhansi977/petapp-backend:v2
git add app/
git commit -m "EAG-9: add petapp v2 source (Dockerfile and app.py)"
git push
```
Result: v2 pushed (digest sha256:5e366d9a...). Only 3 new layers were uploaded, the rest already existed.

### 7.3 Promote to dev (PR #1)
```bash
git checkout -b promote-dev-v2
sed -i 's/newTag: v1/newTag: v2/' kustomize/petapp/overlays/dev/kustomization.yaml
git diff
git add kustomize/petapp/overlays/dev/kustomization.yaml
git commit -m "EAG-9: promote petapp v2 to dev"
git push -u origin promote-dev-v2
```
Then on GitHub: Create pull request, Merge pull request, Confirm merge (PR #1, commit ea396ec).
```bash
git checkout main
git pull
```
Result: dev ran v2 (new pod). Dev synced by itself, nobody clicked Sync. Staging and prod were still v1.
Check from the terminal:
```bash
for e in dev staging prod; do echo -n "$e: "; kubectl get deployment petapp-backend -n petapp-$e -o jsonpath='{.spec.template.spec.containers[0].image}'; echo; done
for e in dev staging prod; do echo -n "$e: "; curl -s http://$(kubectl get svc petapp-backend -n petapp-$e -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo; done
```
Pages: dev `Hello from Backend API v2`, staging and prod `Hello from Backend API`.

### 7.4 Promote to staging (PR #2)
Same steps, with branch `promote-staging-v2` and the file `kustomize/petapp/overlays/staging/kustomization.yaml`. Commit message: `EAG-9: promote petapp v2 to staging`.
Result: staging ran v2 by itself. Both pods were replaced (rolling update, 2 pods Running). Prod was still v1.

### 7.5 Promote to prod (PR #3) and manual sync
Same steps, with branch `promote-prod-v2` and the file `kustomize/petapp/overlays/prod/kustomization.yaml`. Commit message: `EAG-9: promote petapp v2 to prod` (PR #3, merge commit 752aeba).
```bash
git checkout main
git pull
kubectl get applications -n argocd
```
Result after the merge: `petapp-prod` OutOfSync, Healthy. Prod still ran v1, because prod is manual. Git said v2, the cluster said v1.

Then I synced by hand in Argo CD (APP DIFF, then SYNC, SYNCHRONIZE). The same can be done with `argocd app diff petapp-prod` and `argocd app sync petapp-prod`.

Final check:
```bash
kubectl get applications -n argocd
kubectl get pods -n petapp-prod
for e in dev staging prod; do echo -n "$e: "; curl -s http://$(kubectl get svc petapp-backend -n petapp-$e -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo; done
```
Result: all 3 apps Synced and Healthy. Prod: 3 pods Running (new). All 3 pages say `Hello from Backend API v2`.

## 4. Errors and troubleshooting

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | Search for the app source found nothing | The Flask source was never on this computer, only inside the Docker image | Read the app from the image with `docker run --rm --entrypoint sh ... -c "ls; head -40 *.py"`, then built v2 from the v1 image with a 2-line Dockerfile. |
| 2 | I opened GitHub "Compare changes" and saw no PR | The PR for prod already existed (#3) | Opened the PR directly: `https://github.com/Jhansi-112/eks-argocd-gitops/pull/3`. |
| 3 | Red X next to commits on `main` | SonarCloud scans the trainer's copied code | Not related to the promotion. Decide at the end whether to switch it off. |
| 4 | After the prod merge, prod did not change | Prod is manual by design | Synced by hand in Argo CD. |
| 5 | Dev did not change right after the merge | Argo CD checks Git about every 3 minutes | Pressed REFRESH on the app, or waited. |

## 5. Useful commands
```bash
docker build -t jhansi977/petapp-backend:v2 app/
docker push jhansi977/petapp-backend:v2
git checkout -b promote-<env>-v2
sed -i 's/newTag: v1/newTag: v2/' kustomize/petapp/overlays/<env>/kustomization.yaml
kubectl get applications -n argocd
for e in dev staging prod; do echo -n "$e: "; kubectl get deployment petapp-backend -n petapp-$e -o jsonpath='{.spec.template.spec.containers[0].image}'; echo; done
argocd app diff petapp-prod
argocd app sync petapp-prod
```

## 6. What I learned
- Releasing means changing one line (`newTag`) in Git. Argo CD does the deployment.
- The same image moves dev, then staging, then prod. A problem is found in dev or staging before real users see it.
- A Pull Request gives review and history for every release.
- Prod has two gates: a merged PR and a manual sync. After the merge, prod showed OutOfSync and kept running v1 until I synced.
- A rollback is a `git revert` of the PR, then a sync (theory, I did not need it).
- Kubernetes replaces pods one by one (rolling update), so the app keeps answering.
- A fixed image tag (v2) shows exactly what runs in each environment.
- A real team would protect the `main` branch (GitHub shows a banner for this). I did not set it up.

## 7. Screenshots
- screenshots/step-07-docker-hub-tags-v1-v2.png
- screenshots/step-07-pr1-dev-merged.png
- screenshots/step-07-dev-v2-staging-prod-old.png
- screenshots/step-07-pr2-staging-merged.png
- screenshots/step-07-pr3-prod-merged.png
- screenshots/step-07-prod-outofsync.png
- screenshots/step-07-prod-diff-and-sync.png
- screenshots/step-07-all-three-v2.png

## 8. Result
Image v2 was released to dev, then staging, then prod, with one Pull Request per environment. Dev and staging deployed by themselves. Prod waited for a manual sync. All 3 environments now run `jhansi977/petapp-backend:v2` and show `Hello from Backend API v2`.
