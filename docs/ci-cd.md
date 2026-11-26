# CI/CD (Jenkins + Argo CD)

A push to `master` of the backend or frontend repo builds, tests and deploys that app to `insighthub-dev`.
Other branches and pull requests are only tested and built (nothing is pushed or deployed).

```
git push master ─► GitHub webhook ─► Jenkins (AWS)
                                       1. test (in a JDK / Node container)
                                       2. next tag = current image.tag in this repo + 1   (dev-v6 → dev-v7)
                                       3. docker build + push tipdalin12/insighthub-<app>:dev-v7
                                       4. commit image.tag + appVersion to insighthub-devops master
                                                    │
Argo CD (in the cluster) polls insighthub-devops ◄──┘ every 60s ─► renders charts/<app> ─► rolling update
```

Jenkins never connects to the cluster. The API server stays private, and Argo CD only makes outbound calls to GitHub.
This repo is the single source of truth: **don't run `helm upgrade` for the apps any more.** Argo CD reverts manual changes (`selfHeal`).

| File | Purpose |
|---|---|
| `ci/insighthub-api/Jenkinsfile` | Copy to the backend repo root as `Jenkinsfile` |
| `ci/insighthub-frontend/Jenkinsfile` | Copy to the frontend repo root as `Jenkinsfile` |
| `platform/argocd/values.yaml` | Argo CD install (argo/argo-cd Helm chart) |
| `platform/argocd/applications/*.yaml` | One Argo CD Application per app chart |

## One-time setup

### Repositories

| Repo | Role |
|---|---|
| https://github.com/14th-Generation-Advanced-Course/insighthub-springboot-service | Backend source, Jenkins job `insighthub-api` |
| https://github.com/14th-Generation-Advanced-Course/insighthub-web-ui | Frontend source, Jenkins job `insighthub-frontend` |
| https://github.com/Tipdalin/insighthub-gitOps | This repo; Argo CD watches `master` |

Jenkins: http://47.131.146.184:30080/

### 1. Put this repo on GitHub

Push this folder to `Tipdalin/insighthub-gitOps` (private):

```bash
git init -b master
git status --ignored   # check: no *.pem, kubeconfig or kubespray/ staged
git add . && git commit -m "Initial import"
git remote add origin https://github.com/Tipdalin/insighthub-gitOps.git
git push -u origin master
```

`.gitignore` keeps out `*.pem`, kubeconfigs and `kubespray/`. Kubespray is an upstream clone with its own `.git`, and `inventory/insighthub/credentials/` holds cluster secrets.

### 2. GitHub tokens

Create fine-grained personal access tokens (Settings → Developer settings):

| Token | Repos | Permission | Used by |
|---|---|---|---|
| `jenkins-devops` | insighthub-gitOps | Contents: **Read and write** | Jenkins: commits new tags |
| `jenkins-apps` | insighthub-springboot-service + insighthub-web-ui (org repos: the org must allow fine-grained tokens, or use a classic token with `repo`) | Contents: Read, Webhooks: Read, Pull requests: Read | Jenkins: checks out code (skip if those repos are public) |
| `argocd-devops` | insighthub-gitOps | Contents: Read | Argo CD |

### 3. Argo CD (cluster)

Open the IAP tunnel to the control plane first, as for any `kubectl` work.

```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm search repo argo/argo-cd            # pin this version in the command below and in values.yaml's header
helm upgrade --install argocd argo/argo-cd --version <pin> -n argocd --create-namespace \
  -f platform/argocd/values.yaml --wait

# Read access to this (private) repo; the token is kept out of Git
kubectl -n argocd create secret generic insighthub-devops-repo \
  --from-literal=type=git \
  --from-literal=url=https://github.com/Tipdalin/insighthub-gitOps.git \
  --from-literal=username=Tipdalin \
  --from-literal=password=<argocd-devops token>
kubectl -n argocd label secret insighthub-devops-repo argocd.argoproj.io/secret-type=repository

kubectl apply -f platform/argocd/applications/
kubectl -n argocd get applications      # both should become Synced / Healthy
```

The Applications have the same names as the old Helm releases, so Argo CD **adopts** the running Deployments, Services and HTTPRoutes.
Selectors stay the same, and pods are only replaced if Git differs from what's running.
Once both apps show `Synced`, remove the old Helm release records so nobody runs `helm upgrade` by accident.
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

### 4. Jenkins (AWS)

1. **Docker for the jenkins user:**
   `sudo usermod -aG docker jenkins && sudo systemctl restart jenkins`. Check with `sudo -u jenkins docker ps`.
   If Jenkins itself runs in a Docker container (with `/var/run/docker.sock` mounted), the `docker run -v "$PWD"` test stage mounts a *host* path.
   Mount the Jenkins home at the same path on host and container (e.g. `-v /var/jenkins_home:/var/jenkins_home`).
2. **Plugins** (Manage Jenkins → Plugins): Pipeline, Pipeline: Multibranch, Git, GitHub Branch Source, Credentials Binding, Timestamper, JUnit.
3. **Credentials** (Manage Jenkins → Credentials → Global, kind *Username with password*). The IDs must match exactly:

   | ID | Username | Password |
   |---|---|---|
   | `dockerhub` | `tipdalin12` | Docker Hub access token (Account settings → Personal access tokens, Read & Write) |
   | `github-devops` | GitHub username | `jenkins-devops` token |
   | `github-apps` | GitHub username | `jenkins-apps` token |

4. **Jobs:** New Item → *Multibranch Pipeline*, one per app (`insighthub-api`, `insighthub-frontend`):
   - Branch Sources → GitHub, credentials `github-apps`, repository URL of the app repo
   - Behaviours: Discover branches (all), Discover pull requests from origin
   - Build Configuration → by Jenkinsfile, path `Jenkinsfile`
5. **AWS security group:** allow TCP 30080 inbound from GitHub's webhook ranges (`hooks` in https://api.github.com/meta), plus your own IP for the UI.

### 5. App repos

In each app repo, on master:

- Add the Jenkinsfile (`ci/insighthub-api/Jenkinsfile` → backend `Jenkinsfile`, `ci/insighthub-frontend/Jenkinsfile` → frontend `Jenkinsfile`).
  `JAVA_IMAGE` (`eclipse-temurin:21-jdk`) and `NODE_IMAGE` (`node:24-alpine`) match the Dockerfiles; change them together.
- `.dockerignore`: both repos already exclude build caches (`.gradle`, `**/build`, `node_modules`, `.next`); keep it that way.
- Webhook (repo Settings → Webhooks → Add):
  - Payload URL `http://47.131.146.184:30080/github-webhook/`
  - Content type `application/json`
  - Events: *Pushes* and *Pull requests*

Push to master. The Jenkins job builds, pushes `dev-v<N+1>` and commits to this repo, and Argo CD rolls out within about a minute.

## Day to day

- **Release:** merge or push to master. Nothing else.
- **What's deployed:** `image.tag` in `charts/<app>/values.yaml` on master, or `kubectl -n argocd get applications`.
- **Rollback:** `git revert` the `ci(<app>): deploy dev-vN` commit in this repo and push. Argo CD redeploys the previous tag.
  The next CI build still picks the next number (based on the reverted value, so a tag can be rebuilt; it's overwritten on Docker Hub).
- **Chart/config changes** (values, templates): commit to this repo's master. Argo CD applies them too.
- **Pause auto-deploy** (e.g. while debugging):
  `kubectl -n argocd patch application insighthub-api --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'`.
  Re-apply `platform/argocd/applications/insighthub-api.yaml` to resume.
- Builds of one app never run in parallel (`disableConcurrentBuilds`), so two builds can't claim the same tag.
  The backend and frontend jobs may push to this repo at the same time; the Jenkinsfile rebases and retries.
