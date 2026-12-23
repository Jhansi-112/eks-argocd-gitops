# Step 7: Promote an image with Pull Requests

[← Back to README](../README.md) · [Architecture](architecture.md) · [Troubleshooting](troubleshooting.md)

**Goal:** Release v2 the GitOps way: dev first, then staging, then prod. Every move is a Pull Request.

## What I did (workflow)

1. Build image v2. The app source was not on my laptop, so I read it from the v1 image with `docker inspect` and `docker run`, then built v2 `FROM` v1.
2. Test v2 locally, push it to Docker Hub, add `app/` to Git.
3. PR #1: change `newTag` to v2 in the dev overlay. PR #2: staging. PR #3: prod.
4. After each merge, Argo CD updates that environment (rolling update). Prod stays `OutOfSync` until I press Sync.

## Commands (in order)

**Read the old app from the image**

```bash
grep -rl "Hello from Backend API" ~/projects --include=*.py 2>/dev/null
docker inspect jhansi977/petapp-backend:v1 --format 'Workdir: {{.Config.WorkingDir}} | Entrypoint: {{.Config.Entrypoint}} | Cmd: {{.Config.Cmd}}'
docker run --rm --entrypoint sh jhansi977/petapp-backend:v1 -c "pwd; ls -la; head -40 *.py"
```

**Build and test v2**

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

**Push the image and the source**

```bash
docker push jhansi977/petapp-backend:v2
git add app/
git commit -m "add petapp v2 source (Dockerfile and app.py)"
git push
```

**Promotion branch (dev). Same for staging and prod.**

```bash
git checkout -b promote-dev-v2
sed -i 's/newTag: v1/newTag: v2/' kustomize/petapp/overlays/dev/kustomization.yaml
git diff
git add kustomize/petapp/overlays/dev/kustomization.yaml
git commit -m "promote petapp v2 to dev"
git push -u origin promote-dev-v2
# open Pull Request on GitHub, review, merge
git checkout main
git pull
```

**Check each environment**

```bash
for e in dev staging prod; do echo -n "$e: "; kubectl get deployment petapp-backend -n petapp-$e -o jsonpath='{.spec.template.spec.containers[0].image}'; echo; done
for e in dev staging prod; do echo -n "$e: "; curl -s http://$(kubectl get svc petapp-backend -n petapp-$e -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo; done
kubectl get applications -n argocd
```

## Screenshots

> **How to read the screenshots:** 🟧 orange box = command, 🟥 red box = error, 🟩 green box = good result. Private text (email, account number, ticket keys) is blurred.

![Reading the v1 app source from the image.](../screenshots/step-07/01-read-app-source-from-image.png)

*Reading the v1 app source from the image.*

![Build v2, local test returns `Hello from Backend API v2`, `docker push`.](../screenshots/step-07/02-build-test-push-v2.png)

*Build v2, local test returns `Hello from Backend API v2`, `docker push`.*

![Branch `promote-dev-v2`, change the tag, push.](../screenshots/step-07/03-promote-dev-branch-and-push.png)

*Branch `promote-dev-v2`, change the tag, push.*

![After the merge: image tag per environment.](../screenshots/step-07/04-after-merge-check-images.png)

*After the merge: image tag per environment.*

![Prod is `OutOfSync` after the merge. Dev and staging are already on v2.](../screenshots/step-07/05-prod-outofsync-after-merge.png)

*Prod is `OutOfSync` after the merge. Dev and staging are already on v2.*

![Prod sync and the final check.](../screenshots/step-07/06-prod-sync-and-final-check.png)

*Prod sync and the final check.*

![Argo CD UI: prod `Synced` to the prod merge commit.](../screenshots/step-07/07-prod-synced-to-merge-commit.png)

*Argo CD UI: prod `Synced` to the prod merge commit.*

## Errors and how I fixed them

| Problem | How I found it | Fix |
|---|---|---|
| App source not on my laptop | Only the image had it. | Read it with `docker inspect` and `docker run`, then built v2 `FROM` v1. |
| Output glued to the container name in the terminal | `curl` output has no newline. | Display issue only, not an error. |
| PR compare page confusing | GitHub shows nothing to compare if the branch has no new commit. | Push the commit first, then open the PR. |
| Prod stayed on v1 after merge | Prod is manual by design. | The first Sync in the UI did the real rollout. Later CLI `argocd app diff` and `sync` changed nothing. |

## Result

v1 to v2 went dev, then staging, then prod, each with a reviewed PR. Git history shows who changed what and when.

**Next:** [Step 8](step-08-image-promotion.md)
