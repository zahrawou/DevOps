# Lab sheet 5: GitOps, Error Budgets and a Canary. Answers and evidence

Repository: https://github.com/zahrawou/DevOps
Cluster: kind cluster `scoreboard` from lab sheet 4, Argo CD installed in the namespace `argocd`.
Shell: Git Bash on Windows with Docker Desktop.
All lab commits are on the branch `deploy`, which Argo CD watches.

## Part A: Install Argo CD and give it the cluster

### Step 1: the deploy branch

`deploy` is the branch that Argo CD watches. I recreated it from `main` so that it contains only the commits of this lab. The earlier copy of the branch is kept as `deploy-manel-backup`.

```bash
git fetch --all --prune
git branch -r | grep deploy
git log --format='%h %an %ad %s' --date=short -3 origin/deploy
```

![deploy branch](screenshots/tp5-01-deploy-branch.png)

![deploy branch on GitHub](screenshots/tp5-02-deploy-on-github.png)

### Step 2: Argo CD is running

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get pods
```

All 7 pods are `1/1 Running`.

![Argo CD pods](screenshots/tp5-03-argocd-pods.png)

### Step 3: the application file

`cluster/argocd-app.yaml` points Argo CD at the folder `k8s` of the branch `deploy`, with `prune` and `selfHeal` enabled.

![application file](screenshots/tp5-04-app-file.png)

### Step 4: commit and push it on deploy

```bash
git add cluster/argocd-app.yaml
git commit -m "deploy: add Argo CD application"
git push
```

![commit and push](screenshots/tp5-05-push-app-file.png)

### Step 5: apply it and wait for Synced and Healthy

```bash
kubectl apply -f cluster/argocd-app.yaml
kubectl -n argocd get application scoreboard -w
```

The application went from `OutOfSync` to `Synced`, then `Progressing`, then `Synced Healthy`.

![application synced](screenshots/tp5-06-app-synced.png)

### Exercise 1

**(a)** The connection goes from the inside of the cluster to GitHub. The repo-server of Argo CD runs in the cluster and pulls the repository over HTTPS, about every 3 minutes. GitHub never opens a connection to the cluster, so the cluster needs no public address.

**(b)** With Argo CD (pull), the repository is public, so no password is needed to read it. The powerful credential, the right to change the cluster, stays inside the cluster. With a GitHub Actions job that runs `kubectl apply` (push), the job needs a kubeconfig or a token with write rights on the cluster, stored as a GitHub secret. The API server of the cluster would also have to be reachable from the internet, which a kind cluster on a laptop is not.

**(c)** The pull method (Argo CD) is the smaller target. No cluster credential leaves the cluster and no inbound port is opened. In the push model, anyone who steals the GitHub secret gets write access to the cluster. With Argo CD the branch `deploy` becomes the sensitive point, because whoever can push there controls what runs.

## Part B: Try to change the cluster by hand

### Step 1: scale to 5 replicas by hand

```bash
kubectl -n scoreboard get deploy scoreboard
kubectl -n scoreboard scale deploy/scoreboard --replicas=5
sleep 20; kubectl -n scoreboard get deploy scoreboard
```

![scale and self-heal](screenshots/tp5-07-scale-selfheal.png)

### Step 2: the state of Argo CD and of the pods

```bash
kubectl -n argocd get application scoreboard
kubectl -n scoreboard get pods
```

![application and pods after self-heal](screenshots/tp5-08-pods-after-selfheal.png)

### Exercise 2

**(a)** There is 1 replica after 20 seconds (`READY 1/1`). The scale to 5 was undone.

**(b)** The setting is `selfHeal: true` in `syncPolicy.automated` of the Argo CD application. Argo CD compares the live cluster with Git. When they differ, selfHeal overwrites the cluster so that it matches Git again. The setting `prune: true` is the related one: it deletes resources that are no longer in Git.

**(c)** A repair done by hand in production does not last. Argo CD reverts what the engineer typed, because Git still contains the old value. The engineer may think the fix worked and then see it disappear.

**(d)** The engineer must make the fix in Git: commit the change on the branch that Argo CD watches (through a pull request or an agreed emergency process). Argo CD then applies it. Every production change leaves a commit that records who changed what and why, and it can be undone with `git revert`.

## Part C: Spend an error budget, then roll back with Git

### Step 1: add the error rate in the file

I added `- { name: ERROR_RATE, value: "0.2" }` to the env list of `k8s/deployment.yaml`. The diff shows one added line.

![diff of the error rate](screenshots/tp5-09-error-rate-diff.png)

### Step 2: commit and push

```bash
git commit -am "deploy: inject 20% errors on /scoreboard"
git push
refresh; kubectl -n scoreboard rollout status deploy/scoreboard
```

![error injection pushed](screenshots/tp5-10-error-injection-pushed.png)

### Step 3: check that the change reached the cluster

The new pod has the variable `ERROR_RATE` in its environment and the application is `Synced`.

![error rate live](screenshots/tp5-10b-error-rate-live.png)

### Step 4: measure 200 requests

```bash
ok=0; err=0
for i in $(seq 200); do
  if [ "$(curl -s -o /dev/null -w '%{http_code}' localhost:8080/scoreboard)" = 200 ]
  then ok=$((ok+1)); else err=$((err+1)); fi
done; echo "ok=$ok err=$err"
curl -s localhost:8080/metrics | grep 'requests_total{.*/scoreboard'
```

Result: `ok=149 err=51`. The metrics show 268 responses `2xx` and 86 responses `5xx` for the route `/scoreboard`.

![error ratio](screenshots/tp5-11-error-ratio.png)

### Step 5: roll back with git revert

```bash
git revert --no-edit HEAD && git push
refresh; kubectl -n scoreboard rollout status deploy/scoreboard
```

![revert pushed](screenshots/tp5-12-revert-pushed.png)

### Step 6: check the rollback in the cluster

`ERROR_RATE` is gone from the environment, a new pod is `1/1 Running` and the application is `Synced Healthy`. The Git log shows the revert commit on top of the injection commit.

![revert live](screenshots/tp5-13-revert-live.png)

### Exercise 3

**(a)** 30 days are 30 x 24 x 60 = 43200 minutes. The objective allows 0.5 % of failures, so the error budget is 43200 x 0.005 = 216 minutes (3.6 hours) of total failure.

**(b)** I measured 51 errors for 200 requests, so the error ratio is 51 / 200 = 0.255. The cumulative metrics give 86 / (268 + 86) = about 0.243. Both values are a little above the injected 0.2. With only 200 requests, a difference of a few points is normal, so the measure is consistent with 0.2.

**(c)** With a ratio of 0.255, the budget is used 0.255 / 0.005 = 51 times faster than allowed. The budget of the whole month (720 hours x 0.005 = 3.6 hours of total failure) is spent in 3.6 / 0.255 = about 14 hours. With exactly 0.2 it would be 18 hours.

**(d)** The metric is `scoreboard_http_requests_total`, with the labels `route` and `status`. The alert fires when the error ratio over 5 minutes is above the 0.5 % that the objective allows:

```
sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m]))
/
sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))
> 0.005
```

### Exercise 4

**(a)** `git revert` leaves a new commit in Git (`Revert "deploy: inject 20% errors on /scoreboard"`), with the author, the date and the message, pushed to GitHub. Anyone who reads the repository sees the mistake and its correction, and the cluster follows through Argo CD. `kubectl rollout undo` leaves only a new revision in the rollout history of the cluster, with `CHANGE-CAUSE <none>`: no commit, no author, and nothing in the repository.

**(b)** After `git revert`, the files of `main` and `deploy` have no `ERROR_RATE`, so applying `k8s/` from `main` would change nothing. If the files were different, Argo CD would overwrite the cluster again with the content of `deploy`, because of `selfHeal`. After `kubectl rollout undo`, the files in Git are unchanged. Applying them would put the bad version back if the bad version was in the files, because the rollback is written in no file.

## Part D: A canary that you can recognise

### Step 1: create the canary file

I copied `k8s/deployment.yaml` to `k8s/deployment-canary.yaml` and changed only four things: the name `scoreboard-canary`, the selector, the labels of the template (both with `track: canary`) and the extra variable `SCORING_MODE=static`. The label `app: scoreboard` is kept, so the Service also sends traffic to the canary.

```bash
diff --strip-trailing-cr k8s/deployment.yaml k8s/deployment-canary.yaml
```

![canary diff](screenshots/tp5-14-canary-diff.png)

### Step 2: three replicas for the main deployment

I wrote `replicas: 3` in `k8s/deployment.yaml`.

![replicas 3](screenshots/tp5-15-replicas-three.png)

### Step 3: commit and push

```bash
git add k8s/
git commit -m "deploy: canary with static scoring"
git push
refresh; sleep 30
kubectl -n scoreboard get pods -L track
```

![canary pushed](screenshots/tp5-16-canary-pushed.png)

There are 4 pods: 3 main pods and 1 canary pod, all `1/1 Running`.

![pods with the track label](screenshots/tp5-17-pods-track.png)

### Step 4: count the answers of /version

```bash
for i in $(seq 20); do
  curl -s localhost:8080/version | grep -o '"scoring_mode":"[a-z]*"'
done | sort | uniq -c
```

Result: 15 answers `decay` and 5 answers `static`.

![distribution of the answers](screenshots/tp5-18-version-distribution.png)

### Step 5: reject the canary with Git

```bash
git rm k8s/deployment-canary.yaml
git commit -m "deploy: reject the canary"
git push
refresh; sleep 20
kubectl -n scoreboard get pods -L track
```

![canary rejected](screenshots/tp5-19-canary-rejected.png)

Argo CD deleted the canary pod. Only the 3 main pods remain.

![pods after the rejection](screenshots/tp5-20-pods-after-reject.png)

### Step 6: final state

The application is `Synced Healthy`, the deployment is `3/3`, and the branch `deploy` contains the commits of this lab.

![final state](screenshots/tp5-21-final-state.png)

### Exercise 5

**(a)** 15 answers were `decay` and 5 answers were `static`.

**(b)** The number of pods behind the Service decided the ratio. The Service selects the pods with the label `app: scoreboard`. The 3 main pods and the canary pod all have it, so the Service has 4 endpoints and spreads the connections about evenly. The expected share of the canary is 1 / 4 = 25 %. I measured 5 / 20 = 25 %. With only 20 samples the result can vary, so it is not exact.

**(c)** To send about 10 % of the traffic to the canary, the canary must be 1 pod out of 10: for example `replicas: 9` in `k8s/deployment.yaml` and `replicas: 1` in the canary. This is only an approximation, because a Service does not split traffic by percentage. An exact split needs a tool with traffic weights, such as an ingress controller, a service mesh or Argo Rollouts.

**(d)** The canary file was in Git, so the real removal is to delete it from Git. With `kubectl delete`, the file would still be on `deploy` and Argo CD (with `selfHeal`) would see the difference and create the canary again. `kubectl delete` also leaves no commit, so nobody could see who rejected the canary or why. With `git rm`, the decision is recorded in a commit and the option `prune: true` of Argo CD deleted the pod.

**(e)** An automated canary analysis (Argo Rollouts and Flagger do this) compares the canary with the baseline on a metric. For this application, the metric is the error ratio computed from `scoreboard_http_requests_total` (the share of `5xx` answers). The rule: if the error ratio of the canary over a time window (for example 5 minutes) is higher than the baseline by a threshold (for example above 1 %, or twice the baseline), the tool rolls back automatically. If it stays below the threshold, the tool increases the share of the canary step by step until it is promoted. The latency (p99) is the usual second metric.

## What to hand in

- The branch `deploy` with `cluster/argocd-app.yaml`, the `deploy:` commits and the revert. They were merged into `main` with pull request #18.
- This file, `docs/TP5_answers.md`.
