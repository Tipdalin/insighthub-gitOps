# CI/CD (Jenkins + Argo CD)

A push to `master` of the backend or frontend repo tests, scans, builds and deploys that app to `insighthub-dev`.

```
git push master ─► Jenkins (AWS; webhook, or poll every 5 min) on agent docker-builder
                     1. test (Gradle in JDK 21 / ESLint in Node 24, throwaway containers)
                     2. next tag = image.tag in this repo + 1   (dev-v6 → dev-v7)
                     3. Trivy source scan ─► docker build ─► Trivy image scan   (source: HIGH/CRITICAL = stop; image: report-only for now)
                     4. push tipdalin12/insighthub-<app>:dev-v7
                     5. commit image.tag + appVersion to insighthub-gitOps master
                                  │
Argo CD (in the cluster) polls ◄──┘ every 60s ─► renders charts/<app> ─► rolling update
```

Jenkins never connects to the cluster. The API server stays private, and Argo CD only makes outbound calls to GitHub.
This repo is the single source of truth: **don't run `helm upgrade` for the apps any more.** Argo CD reverts manual changes (`selfHeal`).

| File | Purpose |
|---|---|
| `ci/insighthub-api/Jenkinsfile` | Pipeline script of Jenkins job `insighthub-backend-ci` |
| `ci/insighthub-frontend/Jenkinsfile` | Pipeline script of Jenkins job `insighthub-frontend-ci` |
| `platform/argocd/values.yaml` | Argo CD install (argo/argo-cd Helm chart) |
| `platform/argocd/applications/*.yaml` | One Argo CD Application per app chart |

The Jenkinsfiles are the source of truth for the jobs' inline *Pipeline script*: edit them here, then paste them into the job.
Nothing is committed to the app repos.

## Jenkins (AWS, http://47.131.146.184:30080)

- Controller: systemd service `jenkins` on Ubuntu 24.04, 0 executors.
- Builds run on agent `insighthub-build-agent` (label `docker-builder`), which is SSH to `jenkins-agent@127.0.0.1`.
  That user is in the `docker` group; its home is `/opt/jenkins-agent`. Trivy is installed at `/usr/bin/trivy`.
- Credentials:

  | ID | Kind | Used for |
  |---|---|---|
  | `github-backend-ssh` | SSH key (deploy key, read) | clone insighthub-springboot-service |
  | `github-frontend-ssh` | SSH key (deploy key, read) | clone insighthub-web-ui |
  | `github-gitops-ssh` | SSH key (deploy key, **write**) | clone + push Tipdalin/insighthub-gitOps |
  | `dockerhub-credentials` | Username/password (`tipdalin12` + access token) | push images |
  | `jenkins-agent-ssh` | SSH key | controller → build agent |

- Trivy: the source scan fails the build on HIGH/CRITICAL findings. The image scan is **report-only for now** (`--exit-code 0`) until the dependency CVEs are fixed; set it back to `1` afterwards.

## Repositories

| Repo | Role |
|---|---|
| https://github.com/14th-Generation-Advanced-Course/insighthub-springboot-service | Backend source, job `insighthub-backend-ci` |
| https://github.com/14th-Generation-Advanced-Course/insighthub-web-ui | Frontend source, job `insighthub-frontend-ci` |
| https://github.com/Tipdalin/insighthub-gitOps | This repo; Argo CD watches `master` |

## One-time setup

### 1. Write access to the GitOps repo for Jenkins

On the Jenkins server, as the agent user:

```bash
sudo -u jenkins-agent ssh-keygen -t ed25519 -N '' -C jenkins-gitops -f /home/jenkins-agent/.ssh/github_gitops
sudo cat /home/jenkins-agent/.ssh/github_gitops.pub
```

- GitHub → Tipdalin/insighthub-gitOps → Settings → Deploy keys → Add: paste the `.pub`, and tick **Allow write access**.
- Jenkins → Manage Jenkins → Credentials → Global → Add:
  - Kind *SSH Username with private key*
  - ID `github-gitops-ssh`
  - Username `git`
  - Private key: paste `sudo cat /home/jenkins-agent/.ssh/github_gitops`

### 2. Read access to the GitOps repo for Argo CD

Argo CD has its own **read-only** deploy key on `Tipdalin/insighthub-gitOps`, titled "argocd (cluster, read-only)".
Its private half exists only in the cluster, as Secret `argocd/insighthub-gitops-repo`. To replace it:

```bash
ssh-keygen -t ed25519 -N '' -C argocd-insighthub-gitops -f ./argocd_key
gh api repos/Tipdalin/insighthub-gitOps/keys -f title="argocd (cluster, read-only)" -f key="$(cat argocd_key.pub)" -F read_only=true
kubectl -n argocd delete secret insighthub-gitops-repo --ignore-not-found
kubectl -n argocd create secret generic insighthub-gitops-repo --from-literal=type=git \
  --from-literal=url=git@github.com:Tipdalin/insighthub-gitOps.git --from-file=sshPrivateKey=argocd_key
kubectl -n argocd label secret insighthub-gitops-repo argocd.argoproj.io/secret-type=repository
rm -f argocd_key argocd_key.pub    # then delete the old key in GitHub → Settings → Deploy keys
```

### 3. Argo CD (cluster)

Open the IAP tunnel to the control plane first, as for any `kubectl` work.

```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm upgrade --install argocd argo/argo-cd --version 10.20.0 -n argocd --create-namespace \
  -f platform/argocd/values.yaml --wait

# Repo access: the Secret from step 2

kubectl apply -f platform/argocd/applications/
kubectl -n argocd get applications      # both should become Synced / Healthy
```

The Applications have the same names as the old Helm releases, so Argo CD **adopts** the running Deployments, Services and HTTPRoutes.
Selectors stay the same, and pods are only replaced if Git differs from what's running.
Once both apps show `Synced`, remove the old Helm release records (done 2026-11-27; backup in `~/insighthub-backups/2026-11-27-helm-releases/`) so nobody runs `helm upgrade` by accident.
This deletes only Helm's bookkeeping Secrets, not the workloads:

```bash
kubectl -n insighthub-dev delete secret -l owner=helm,name=insighthub-api
kubectl -n insighthub-dev delete secret -l owner=helm,name=insighthub-frontend
```

UI (optional):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8081:80   # http://localhost:8081, user admin
```

### 4. Update the Jenkins jobs

For `insighthub-backend-ci` and `insighthub-frontend-ci`:

1. Jenkins → job → Configure → Pipeline (Definition stays *Pipeline script*).
2. Replace the script with `ci/insighthub-api/Jenkinsfile` or `ci/insighthub-frontend/Jenkinsfile` respectively.
3. Save, then Build Now.

### 5. Webhooks (set up 2026-11-27)

Both jobs have `githubPush()` (build on webhook) plus `pollSCM` every 15 minutes as a fallback. Each app repo has this webhook:

- Settings → Webhooks → Add
- Payload URL `http://47.131.146.184:30080/github-webhook/`
- Content type `application/json`
- Event: *Just the push event*

AWS security group `launch-wizard-1` must allow TCP 30080 from GitHub's webhook ranges (`gh api meta -q .hooks[]`).

## Pull request checks (GitHub Actions)

`ci/<app>/pr-checks.yml` is copied to each app repo as `.github/workflows/pr-checks.yml`.
On every pull request to `master` it runs the same checks as Jenkins, without pushing or deploying:

- backend: Gradle tests plus a Docker build
- frontend: lint plus a Docker build (which runs `next build`)

The result shows as ✅/❌ on the PR.
The repos are private on the free plan, so GitHub can't block a merge on a failed check. Check the result before merging.

## Day to day

- **Release:** merge or push to master. Nothing else. The image is deployed only if the tests and the Trivy source scan pass.
- **What's deployed:** `image.tag` in `charts/<app>/values.yaml` on master, or `kubectl -n argocd get applications`.
- **Rollback:** `git revert` the `ci(<app>): deploy dev-vN` commit in this repo and push. Argo CD redeploys the previous tag.
  The next CI build still picks the next number (based on the reverted value, so a tag can be rebuilt; it's overwritten on Docker Hub).
- **Chart/config changes** (values, templates): commit to this repo's master. Argo CD applies them too.
- **Pause auto-deploy** (e.g. while debugging):
  `kubectl -n argocd patch application insighthub-api --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'`.
  Re-apply `platform/argocd/applications/insighthub-api.yaml` to resume.
- Builds of one app never run in parallel (`disableConcurrentBuilds`), so two builds can't claim the same tag.
  The agent has one executor, so the backend and frontend builds also take turns.
  The backend and frontend jobs may push to this repo at the same time; the Jenkinsfile rebases and retries.

## Troubleshooting (seen during setup, 2026-11-27)

| Symptom | Cause / fix |
|---|---|
| `Load key "****": error in libcrypto` in *Prepare Image Tag* | `github-gitops-ssh` key was pasted incompletely. Re-paste the whole key, including the BEGIN/END lines and a final newline. |
| New pod `ImagePullBackOff`, `unexpected media type text/html` | The Docker Hub repo is private and the nodes have no login. Both image repos are now **public**; if one goes private, add an `imagePullSecret`. |
| Pod restarts, `Startup probe failed ... 401` | The backend must allow `/actuator/health/**` (liveness/readiness) without auth in `SecurityConfig.PUBLIC_URLS`. |
| Push to master doesn't start a build; `scm-polling.log` says `No ED25519 host key is known for github.com` | Polling uses the controller's `/var/lib/jenkins/.ssh/known_hosts`. It needs GitHub's host keys (verify against `gh api meta`). |
