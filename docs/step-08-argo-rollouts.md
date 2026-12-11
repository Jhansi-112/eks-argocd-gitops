# Step 8: Canary and blue/green with Argo Rollouts (EAG-10)

Date: 2026-12-11
Cluster: eks-argocd-gitops (ap-south-1), rebuilt today, deleted tonight.

## 1. Theory (plain English)

- A normal Deployment replaces pods slowly. You cannot pause it or test the new version first.
- Argo Rollouts adds a new object called Rollout. It works like a Deployment, but with safer release steps.
- Argo Rollouts has 3 parts: the controller (runs in the cluster), the Rollout CRD, and the kubectl argo rollouts plugin (our remote control).
- Argo CD still deploys from Git. Argo Rollouts decides HOW the new version goes live.
- Canary: send a small part of the traffic to the new version first. Without a traffic router, the split is by pod count (1 of 5 pods = about 20%).
- Blue/green: run the whole new version (green) next to the old one (blue). Users stay on blue. You test green in private. One promote moves all users to green.
- A paused Rollout shows as Suspended in Argo CD. This is normal.

## 2. Files in Git (my own repo, my own names)

- rollouts/petapp-canary/rollout.yaml (5 replicas, steps: 20%, pause, 60%, 30s, 100%)
- rollouts/petapp-canary/service.yaml (LoadBalancer, port 80 to 5000)
- applications/petapp-canary.yaml (Argo CD app, auto sync, prune, selfHeal, CreateNamespace)
- rollouts/petapp-bluegreen/rollout.yaml (3 replicas, activeService, previewService, autoPromotionEnabled: false)
- rollouts/petapp-bluegreen/service.yaml (active = LoadBalancer, preview = ClusterIP to save money)
- applications/petapp-bluegreen.yaml (Argo CD app)

Images: jhansi977/petapp-backend:v1 (answers "Hello from Backend API") and :v2 ("Hello from Backend API v2"). v3 does not exist (used on purpose for the failure test).

## 3. Part A: rebuild the cluster and install the tools

The cluster was deleted the night before to save cost, so I rebuilt it.

Terminal 2:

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

Terminal 1 (keep it running, it reopens the port-forward if it drops):

    while true; do kubectl port-forward svc/argocd-server -n argocd 8080:443; sleep 1; done

Terminal 2: login and change the password.

    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
    argocd login localhost:8080 --username admin --insecure
    argocd account update-password
    kubectl -n argocd delete secret argocd-initial-admin-secret

Install Argo Rollouts (controller):

    helm install argo-rollouts argo/argo-rollouts -n argo-rollouts --create-namespace
    kubectl get pods -n argo-rollouts
    kubectl get crd | grep rollouts

Result: 2 controller pods 1/1 Running, CRD rollouts.argoproj.io present.

Install the plugin (the file was downloaded to /tmp):

    curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
    chmod +x kubectl-argo-rollouts-linux-amd64
    sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts

The sudo step failed (I do not remember my WSL password, see error 2). So I moved it to a folder that needs no sudo:

    mkdir -p ~/.local/bin
    mv /tmp/kubectl-argo-rollouts-linux-amd64 ~/.local/bin/kubectl-argo-rollouts
    chmod +x ~/.local/bin/kubectl-argo-rollouts
    export PATH=$HOME/.local/bin:$PATH
    echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
    kubectl argo rollouts version

Result: v1.11.0.

## 4. Part B: canary

Create the files (rollout.yaml, service.yaml, applications/petapp-canary.yaml), push, then:

    git add rollouts/petapp-canary applications/petapp-canary.yaml
    git commit -m "EAG-10: add petapp canary rollout, service and Argo CD app"
    git push
    kubectl apply -f applications/petapp-canary.yaml

Live view (Terminal 3):

    kubectl argo rollouts get rollout petapp-canary -n petapp-canary --watch

Result: Synced and Healthy, 5 pods on v1, Step 4/4 (commit 5f82d55).

Release v2:

    sed -i 's#petapp-backend:v1#petapp-backend:v2#' rollouts/petapp-canary/rollout.yaml
    git add rollouts/petapp-canary/rollout.yaml
    git commit -m "EAG-10: release petapp v2 to canary rollout"
    git push

Result (commit e831102): Paused at step 1/4, weight 20, 1 canary pod (v2) and 4 stable pods (v1). Argo CD health: Suspended.

Check the split:

    URL=$(kubectl get svc petapp-canary -n petapp-canary -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
    for i in $(seq 1 20); do curl -s $URL; echo; done | sort | uniq -c

Result: 14 answers v1 and 6 answers v2 out of 20. Not exactly 1 in 5 because the load balancer picks pods at random.

Promote:

    kubectl argo rollouts promote petapp-canary -n petapp-canary

Result: 60% (3 new, 2 old), wait 30 s, then 100%. Final: Healthy, image v2 (stable), 5 of 5 pods, 10 of 10 answers v2, Argo CD Synced and Healthy.

## 5. Part C: bad release, abort and fix

Release a tag that does not exist:

    sed -i 's#petapp-backend:v2#petapp-backend:v3#' rollouts/petapp-canary/rollout.yaml
    git diff
    git add rollouts/petapp-canary/rollout.yaml
    git commit -m "EAG-10: release bad image v3 to canary rollout (abort demo)"
    git push

Result (commit 87a6dae): canary pod ErrImagePull then ImagePullBackOff (0/1 ready), 4 stable pods Running. Status Progressing. 20 of 20 answers still v2. The bad pod never got traffic.

Abort:

    kubectl argo rollouts abort petapp-canary -n petapp-canary

Result: canary scaled to 0, stable back to 5 pods, status Degraded (normal after abort). 10 of 10 answers v2. Argo CD showed Degraded but Synced, because Git still said v3.

Fix Git:

    git log --oneline -3
    git revert HEAD --no-edit
    git push
    grep "image:" rollouts/petapp-canary/rollout.yaml

Result (revert commit 6a5b366): image back to v2, rollout Healthy (Step 4/4, weight 100), Argo CD Healthy and Synced.

## 6. Part D: blue/green

Create rollouts/petapp-bluegreen/ (rollout.yaml at v1, service.yaml, applications/petapp-bluegreen.yaml), then:

    git add rollouts/petapp-bluegreen applications/petapp-bluegreen.yaml
    git commit -m "EAG-10: add petapp blue/green rollout, services and Argo CD app"
    git push
    kubectl apply -f applications/petapp-bluegreen.yaml
    kubectl argo rollouts get rollout petapp-bluegreen -n petapp-bluegreen --watch

Result (commit 0396d10): Strategy BlueGreen, v1 stable and active, 3 of 3 pods, Healthy.

Release v2 (green):

    sed -i 's#petapp-backend:v1#petapp-backend:v2#' rollouts/petapp-bluegreen/rollout.yaml
    git diff rollouts/petapp-bluegreen/rollout.yaml
    git add rollouts/petapp-bluegreen/rollout.yaml
    git commit -m "EAG-10: release v2 to blue/green rollout"
    git push

Result (commit b814296): 2 ReplicaSets. Old (v1) is stable and active. New (v2) is preview, 3 pods Running. Status Paused (BlueGreenPause). Argo CD: Suspended.

Test both versions:

    URL2=$(kubectl get svc petapp-bluegreen-active -n petapp-bluegreen -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
    for i in $(seq 1 10); do curl -s $URL2; echo; done | sort | uniq -c
    kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -n petapp-bluegreen -- curl -s http://petapp-bluegreen-preview

Result: users (active) got 10 of 10 "Hello from Backend API" (v1). Preview got "Hello from Backend API v2".

Promote:

    kubectl argo rollouts promote petapp-bluegreen -n petapp-bluegreen
    for i in $(seq 1 10); do curl -s $URL2; echo; done | sort | uniq -c

Result: v2 became stable and active. Old v1 ReplicaSet ScaledDown after about 30 s. 10 of 10 answers v2. Argo CD Healthy and Synced.

## 7. Part E: cleanup (so nothing costs money)

Delete the apps first. This also removes the AWS load balancers.

    argocd login localhost:8080 --username admin --insecure
    argocd app delete petapp-canary --cascade -y
    argocd app delete petapp-bluegreen --cascade -y
    kubectl get applications -n argocd
    kubectl get pods -A | grep petapp
    kubectl get svc -A | grep LoadBalancer

Result: all empty. Then stop the port-forward (Ctrl+C in Terminal 1) and delete the cluster:

    eksctl delete cluster --name eks-argocd-gitops --region ap-south-1 --wait

Result: "all cluster resources were deleted". Check AWS:

    aws eks list-clusters --region ap-south-1
    aws elbv2 describe-load-balancers --region ap-south-1 --query 'LoadBalancers[].LoadBalancerName'
    aws ec2 describe-instances --region ap-south-1 --filters Name=instance-state-name,Values=running,pending --query 'Reservations[].Instances[].InstanceId'

Result: clusters [], load balancers [], instances [].

## 8. Errors and issues I faced

1. unknown command "argo" for kubectl.
   Cause: the kubectl argo rollouts plugin was not installed (the Helm chart only installs the controller).
   Fix: download the plugin binary and put it in a folder on PATH.

2. sudo password failed 3 times when installing the plugin.
   Cause: I did not remember my WSL Ubuntu password.
   Fix: press Ctrl+C, then install into ~/.local/bin (no sudo needed) and add it to PATH in ~/.bashrc.

3. Lost my terminals after opening a new VS Code terminal by mistake.
   Fix: use the terminal list in the terminal panel to switch, or open 3 fresh terminals. Terminal 1 = port-forward, Terminal 2 = commands, Terminal 3 = live rollout view.

4. Argo CD showed Suspended during a canary pause.
   Cause: a paused Rollout is waiting on purpose. Not an error. Promote to continue.

5. Argo CD showed Degraded after abort, but Synced.
   Cause: abort only changes the cluster. Git still had the bad image v3. Fix: git revert so Git matches what is running.

6. The word "clear" got typed into applications/petapp-canary.yaml. git status showed M (modified) and git diff showed "clearapiVersion".
   Fix: git checkout -- applications/petapp-canary.yaml. It was never committed.

7. The preview test showed a warning: "couldn't attach to pod/curl-test, falling back to streaming logs".
   Cause: harmless, just how the temporary pod prints its answer. The answer v2 was correct.

8. Argo CD port-forward drops now and then.
   Fix: run it in a loop (Terminal 1) so it restarts itself.

9. Checks right after git push can show the old state.
   Cause: Argo CD checks Git about every 3 minutes. Press REFRESH to force it.

## 9. What I learned

- Canary: small steps, pause, promote. Users are protected by the pods that are not ready.
- Abort stops the release but does not touch Git. Always fix Git too (git revert).
- Blue/green: test the new version in private (preview), then switch all users with one promote.
- Delete the Argo CD apps before the cluster, or AWS load balancers can stay and cost money.

## 10. Screenshots (in screenshots/)

Screenshots are saved on my computer. I will add them when I build my portfolio.
