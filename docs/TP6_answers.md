# Lab sheet 6: Supply chain and measurement (Rebiai Yamina)

Repository: https://github.com/zahrawou/DevOps
Image I used (latest `main` at the time, lower case): `ghcr.io/zahrawou/devops:9a2eab13d2af97f4e2288e0282daa90f028250fa`
Digest of that image: `sha256:c732a837a4d2279d596114c6a9b28ddb8ddb49b8c70e5d2cb692f91cd0fd97b9`
Tools: syft 1.57.2, grype 0.122.1 (database built 2026-12-06), gh 2.106.1.

![jq, syft and grype installed](screenshots/tp6-01-tools-installed.png)

![gh logged in](screenshots/tp6-02-gh-login.png)

![grype database updated](screenshots/tp6-03-grype-database.png)

## Part A: what is in the image

```
$ jq '.packages | length' sbom.spdx.json
134
$ syft scan "$IMG" -o json | jq -r '.artifacts[].type' | sort | uniq -c
     16 binary
     92 deb
     25 python
$ grep -cvE '^\s*(#|$)' requirements.txt
7
```

![syft scan of the image and the SBOM file](screenshots/tp6-04-syft-scan.png)

![the three numbers: 134 entries, 16 binary / 92 deb / 25 python, 7 declared](screenshots/tp6-05-sbom-counts.png)

![SPDX entries by kind: 1 root entry, 16 binary, 92 deb, 25 python](screenshots/tp6-06-sbom-entries-by-kind.png)

### Exercise 1
(a) 134 entries in the SBOM (133 packages plus one root entry, `ghcr.io/zahrawou/devops`, which describes the image itself); by type 92 `deb`, 25 `python` and 16 `binary`; 7 packages declared in `requirements.txt`.

(b) The SBOM lists everything inside the image, not only what I declared.
- Python group (25): my 7 declared packages (fastapi, uvicorn, sqlalchemy, pyyaml, prometheus-client, python-multipart, requests), 15 transitive dependencies (annotated-doc, annotated-types, anyio, certifi, charset-normalizer, click, h11, idna, opentelemetry-api, pydantic, pydantic-core, starlette, typing-extensions, typing-inspection, urllib3), my own package `ctf-scoreboard`, and two copies of `pip`.
- Operating-system group: 92 Debian packages that come with the `python:3.12-slim` base image, which I never declared, plus 16 `binary` entries that syft recognised from executables (`bash`, `gzip`, `openssl`, `python` and 12 `Simple Launcher` entries).

(c) The `pip-audit` gate of lab sheet 2 read `requirements.txt`, so it could only see the Python group. It could not see the 92 Debian packages or the binaries.

## Part B: scan the list

```
$ grype sbom:./sbom.spdx.json --only-fixed --fail-on high; echo "exit=$?"
 ✘ Scan for vulnerabilities        [119 vulnerability matches]
ERROR discovered vulnerabilities at or above the severity threshold
exit=2
```

Counting the 119 rows of the table (`--only-fixed`): 44 High, 0 Critical, 58 Medium, 9 Low, 4 Negligible and 4 Unknown. The 44 High rows are 13 distinct CVEs, in `openssl` (18 rows), `libssl3t64` (9), `openssl-provider-legacy` (9), `gcc-14` (4) and `util-linux` (4).

![grype scan with --fail-on high](screenshots/tp6-07-grype-scan.png)

![exit=2 and the count of High rows, distinct CVEs and packages](screenshots/tp6-08-grype-exit-and-counts.png)

### Exercise 2
(a) Grype: 0 Critical and 44 High rows (13 distinct CVEs), in openssl, libssl3t64, openssl-provider-legacy, gcc-14 and util-linux. Trivy in lab sheet 3: 0 Critical and 2 High, both in `zlib1g`. The two lists do not share a single package. The images are also different builds: the lab 3 image was built in November, and this one is the latest image from `main`, scanned on 6 December with a newer database.

(b) Two scanners use different vulnerability databases and different matching rules, so they report different findings for the same software. Here, grype matched the same CVE both through the Debian package data and through the binaries that syft detected (`openssl` appears twice), and the two tools also use their own severity ratings.

(c) The stored `sbom.spdx.json` lists exactly what went into that build. When a new advisory is published months later, I can match the list against it and know on that day whether that release is affected, without needing the image and without having to rebuild it identically.

## Part C: prove where the image comes from

I added `id-token: write` and `attestations: write` to the permissions of the `image` job and a step `actions/attest@v4` after the build-push step (commit `fee4885`, merged by pull request). 
![the attest step added to ci.yml (git diff and YAML check)](screenshots/tp6-09-attest-step-diff.png)

![commit and push of the attestation change](screenshots/tp6-10-attest-commit-push.png)

After the run on `main` was green, I verified the image:

```
$ gh attestation verify "oci://$IMG" -R zahrawou/DevOps; echo "exit=$?"
Loaded digest sha256:c732a837a4d2279d596114c6a9b28ddb8ddb49b8c70e5d2cb692f91cd0fd97b9 for oci://ghcr.io/zahrawou/devops:9a2eab13d2af97f4e2288e0282daa90f028250fa
Loaded 1 attestation from GitHub API

The following policy criteria will be enforced:
- Predicate type must match:................ https://slsa.dev/provenance/v1
- Source Repository Owner URI must match:... https://github.com/zahrawou
- Source Repository URI must match:......... https://github.com/zahrawou/DevOps
- Subject Alternative Name must match regex: (?i)^https://github\.com/zahrawou/DevOps/
- OIDC Issuer must match:................... https://token.actions.githubusercontent.com

✓ Verification succeeded!

The following 1 attestation matched the policy criteria

- Attestation #1
  - Build repo:..... zahrawou/DevOps
  - Build workflow:. .github/workflows/ci.yml@refs/heads/main
  - Signer repo:.... zahrawou/DevOps
  - Signer workflow: .github/workflows/ci.yml@refs/heads/main

exit=0

$ gh attestation verify oci://docker.io/library/nginx:latest -R zahrawou/DevOps; echo "exit=$?"
Loaded digest sha256:6a3df739b6312289e87d70947d900669c1b3087474ece5814b9c01bbf2e6dde3 for oci://docker.io/library/nginx:latest
✗ Loading attestations from GitHub API failed

Error: HTTP 404: Not Found (https://api.github.com/repos/zahrawou/DevOps/attestations/sha256:6a3df739b6312289e87d70947d900669c1b3087474ece5814b9c01bbf2e6dde3?per_page=30&predicate_type=https%3A%2F%2Fslsa.dev%2Fprovenance%2Fv1)
exit=1
```

The certificate of the attestation (from `--format json`) also shows `githubWorkflowTrigger: push`, `githubWorkflowSHA` and `sourceRepositoryDigest` equal to `9a2eab13d2af97f4e2288e0282daa90f028250fa`, `runnerEnvironment: github-hosted`, and the run `https://github.com/zahrawou/DevOps/actions/runs/47691311716`.

![gh attestation verify: success for my image, 404 for nginx](screenshots/tp6-11-attestation-verify.png)

![certificate of the attestation (repository, workflow, commit)](screenshots/tp6-12-attestation-certificate.png)

### Exercise 3
(a) The attestation (type SLSA provenance v1) proves that this exact image digest was built from the repository `zahrawou/DevOps` (owner `zahrawou`, public), by the workflow `.github/workflows/ci.yml` (named `ci`) on `refs/heads/main`, triggered by a push, from the commit `9a2eab13d2af97f4e2288e0282daa90f028250fa`, on a GitHub-hosted runner, and that the signing certificate was issued for the OIDC issuer `https://token.actions.githubusercontent.com`.

(b) It does not prove that the image is secure or correct. It says where and how the image was built, not that the code or its dependencies are free of vulnerabilities (grype found 44 High rows in this very image) or of bugs.

(c) The permission `id-token: write` lets the job ask GitHub for a short-lived OIDC identity token that states which repository, workflow and commit it runs for. That token is exchanged for a short-lived signing certificate, the job signs the statement, and the temporary key is thrown away. So no long-lived private key exists that must be stored, protected or rotated, and the verifier checks the identity and the issuer in the certificate.

## Part D: deploy exactly this image

```
$ docker inspect --format '{{index .RepoDigests 0}}' "$IMG"
ghcr.io/zahrawou/devops@sha256:c732a837a4d2279d596114c6a9b28ddb8ddb49b8c70e5d2cb692f91cd0fd97b9
```

In `k8s/deployment.yaml` (commit `9f3e0b4`, branch `deploy-yamina`, the branch that my Argo CD follows):

```
image: ghcr.io/zahrawou/devops@sha256:c732a837a4d2279d596114c6a9b28ddb8ddb49b8c70e5d2cb692f91cd0fd97b9 # built from commit 9a2eab13d2af97f4e2288e0282daa90f028250fa, attested
```

Argo CD rolled it out (three new pods, Application `Synced Healthy`) and the running application reports the same commit:

```
$ curl -s localhost:8080/version
{"version":"1.0.0","commit":"9a2eab13d2af97f4e2288e0282daa90f028250fa","built":"unknown","environment":"local","scoring_mode":"decay"}
```

![digest pin in k8s/deployment.yaml (git diff)](screenshots/tp6-13-digest-pin-diff.png)

![commit, push and the rollout starting](screenshots/tp6-14-digest-commit-push.png)

![rollout finished, Application Synced Healthy, new pods, /version shows the commit](screenshots/tp6-15-rollout-and-version.png)

### Exercise 4
(a) A tag such as `:<sha>` is a label that anyone who can push to the registry package could move to a different image later, so the same name could point to different content on two different days. A digest is the hash of the image content itself: whoever changes the content changes the digest, so a name with a digest can only refer to exactly those bytes, and the registry owner cannot swap it silently. Here it is also the exact digest that `gh attestation verify` checked, so what Argo CD deploys is the attested image and nothing else.

(b) I kept it readable with a comment on the same line of `k8s/deployment.yaml`: `# built from commit 9a2eab13..., attested`. The commit message (`deploy: pin the attested image by digest`) records the reason.

## Part E: measure my team

```
$ git log origin/deploy --grep='^deploy:' --format='%ad' --date=short | sort | uniq -c
      4 2026-11-29
$ git log origin/deploy --format='%ad %s' --date=iso | grep -E 'deploy:|Revert'
2026-11-29 21:34:54 +0100 deploy: reject the canary
2026-11-29 21:27:06 +0100 deploy: canary with static scoring
2026-11-29 21:09:09 +0100 Revert "deploy: inject 20% errors on /scoreboard"
2026-11-29 20:53:23 +0100 deploy: inject 20% errors on /scoreboard
2026-11-29 19:20:47 +0100 deploy: add Argo CD application
2026-10-16 19:22:14 +0100 Revert "refactor(scoring): simplify the point total"
$ gh run list --workflow=ci.yml --branch=main --limit 50 --json conclusion --jq '.[].conclusion' | sort | uniq -c
      8 success
```

My own branch `origin/deploy-yamina` (same commands) has six `deploy:` commits plus one revert: add Argo CD application (2026-11-29 10:20:24), follow my own branch (11:03:02), inject 20% errors (22:00:46), Revert (22:09:55), canary (2026-12-01 13:50:14), reject the canary (13:54:39) and pin the attested image by digest (2026-12-06 21:04:29). (The `2026-10-16` revert comes from lab sheet 1 and is not a deployment.)

![the DORA commands and their output](screenshots/tp6-16-dora-commands.png)

### Exercise 5
(a) The four numbers for the team branch `origin/deploy`:

- **Deployment frequency:** 4 `deploy:` commits, all on 2026-11-29, so 4 deployments in one day (5 changes reached the cluster if the revert is counted, because it also changed the cluster). Source: `git log --grep='^deploy:' ... | uniq -c`. Assumption: every commit pushed to `deploy` is deployed by Argo CD (automated sync), and the prefix `deploy:` marks a deployment. One of the four is only the Argo CD setup, and this was a lab evening, not a normal cadence.
- **Lead time for changes:** it cannot be read from the log. Git only has commit times. The commit-to-running delay is at most the Argo CD polling interval (3 minutes) plus the rollout of the pods, and about a minute when I forced a refresh. Assumption: the push happens right after the commit. The time when the work started and the time when the pods actually changed are not recorded (on my cluster, the creation times of the ReplicaSets would give the second one).
- **Change failure rate:** 1 failed change out of 4 deployments = 25% (20% if the revert is counted as a deployment). Source: the injection commit (20:53:23) and its revert (21:09:09). Assumption: a failure is a deployment that had to be reverted. This failure was injected on purpose, so it is not a natural rate. The CI on `main` shows 8 successes and 0 failures, but that command only looks at `main`: it cannot see the deploy branch, and the injected change never went through the pipeline.
- **Time to restore:** 15 min 46 s on the team branch (20:53:23 to 21:09:09), and 9 min 9 s on my branch (22:00:46 to 22:09:55). Assumption: the commit times stand for the start of the failure and for the restoration. In my cluster the revert only took effect at 22:19 (the new pod was created at 21:19:08 UTC) because Argo CD could not reach its repo server during a DNS stall of the cluster, so the real time to restore was about 18 min 22 s. The commit time underestimates it.

(b) I cannot measure the lead time for changes honestly. I would need the time when the work started (first commit, or the pull request opened), the time it was merged, and the time Argo CD finished applying it (the sync history of the Application, or the creation time of the new ReplicaSet). The history is also not fully reliable: the team branch was force-pushed (the commit `deploy: add Argo CD application` is dated 19:20:47 on `origin/deploy` but 10:20:24 on my branch), so its timestamps changed. For the time to restore I should have recorded when the incident was noticed and when the service was healthy again.

(c) Two ways to deploy more often and make the software worse: (1) skip or weaken the checks, for example push straight to the deploy branch without review, tests or CI, which raises the frequency but also the failure rate; (2) split the work into many trivial deployments (comment changes, redeploying unchanged files) so the frequency number rises without delivering value, or deploy unfinished features and rely on rollbacks.
