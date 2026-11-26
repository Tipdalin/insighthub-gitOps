# InsightHub DevOps

Kubernetes deployment configuration for InsightHub. Everything runs in the `insighthub-dev` namespace
(dev is the only environment), except cluster-wide components under `platform/`.

## Layout

```
.
├── ci/                         # Jenkinsfiles for the app repos (insighthub-api/, insighthub-frontend/) — see docs/ci-cd.md
├── backups/                    # Point-in-time backups before infra changes (<date>/<system>/), with restore steps
├── charts/                     # In-house Helm charts (one per app)
│   ├── insighthub-api/         #   Deployment + Service + HTTPRoute (/api/v1, /internal/ai/callbacks, signed file links)
│   └── insighthub-frontend/    #   Deployment + Service + HTTPRoute (/)
├── data/                       # Stateful backing services
│   ├── postgres/               #   service.yaml, statefulset.yaml
│   ├── redis/                  #   deployment.yaml, service.yaml
│   └── rustfs/                 #   values.yaml  (rustfs/rustfs Helm chart)
├── platform/                   # Cluster-wide components
│   ├── argocd/                 #   values.yaml (argo/argo-cd), applications/ (deploys charts/* from master)
│   ├── cert-manager/           #   values.yaml (jetstack/cert-manager), Let's Encrypt ClusterIssuers
│   ├── edge-proxy/             #   NGINX on worker2 :80/:443 + its TLS Certificate
│   ├── storage/                #   storageclass.yaml  (local-path-retain)
│   └── traefik/                #   values.yaml (traefik/traefik Helm chart), gateway.yaml
└── kubespray/                  # Cluster provisioning (upstream Kubespray + inventory/insighthub)
```

## Traffic flow

```
Visitor ─HTTPS─► Cloudflare (proxied DNS, insight-hub.kshrd.app → 34.87.186.36)
        ─HTTPS─► worker2 :443  edge-proxy (NGINX pod, Let's Encrypt cert, Cloudflare-only firewall)
        ─HTTP──► worker1 10.148.0.5:80  Traefik (Gateway API)
        ───────► HTTPRoutes: /api/v1 + /internal/ai/callbacks → insighthub-api:8080, /insighthub + /insighthub-derived (signed file links) → rustfs-svc:9000,  / → insighthub-frontend:3000
```

- GCP firewall `insighthub-allow-cloudflare-edge` allows 80/443 to tag `insighthub-edge` (worker2) from Cloudflare IPv4 ranges only.
- worker2's host `/etc/nginx` belongs to Kubespray's `nginx-proxy` (API server load balancer) — never install host NGINX there.
- Certificate renews automatically (cert-manager, 30 days before expiry); the edge-proxy reloads itself when it changes.

## Naming conventions

- Lowercase kebab-case for all files and folders; `.yaml` extension.
- One folder per component, named after the component (`postgres`, `traefik`, ...).
- Plain manifests: one resource per file, named after its Kubernetes kind (`service.yaml`, `statefulset.yaml`).
- Third-party Helm charts: the component folder contains only `values.yaml`.
- In-house charts: folder name = chart name = Helm release name (e.g. `insighthub-api`);
  configuration lives in the chart's own `values.yaml`.
- Image tags follow `dev-v<N>` (e.g. `dev-v5`).

## Deploy

```bash
NS=insighthub-dev

# 1. Platform (once per cluster)
kubectl apply -f platform/storage/
helm upgrade --install traefik traefik/traefik --version 42.3.0 -n traefik --create-namespace -f platform/traefik/values.yaml
kubectl apply -f platform/traefik/gateway.yaml

# 1b. TLS + public edge (order matters: the edge-proxy pod needs the certificate Secret)
helm upgrade --install cert-manager jetstack/cert-manager --version v1.21.3 -n cert-manager --create-namespace -f platform/cert-manager/values.yaml --wait
kubectl apply -f platform/cert-manager/clusterissuer-staging.yaml -f platform/cert-manager/clusterissuer-production.yaml
kubectl apply -f platform/edge-proxy/namespace.yaml
kubectl apply -f platform/edge-proxy/certificate.yaml
kubectl -n edge-proxy wait certificate/insight-hub-kshrd-app --for=condition=Ready --timeout=5m
kubectl apply -f platform/edge-proxy/configmap.yaml -f platform/edge-proxy/deployment.yaml
# Bootstrapping from scratch: the HTTP-01 challenge needs :80 served before the Secret exists.
# Temporarily run the edge-proxy without the :443 server/TLS volume, issue the cert, then apply the full config.

# 2. Data services
kubectl apply -f data/postgres/
kubectl apply -f data/redis/
helm upgrade --install rustfs rustfs/rustfs --version 1.0.4 -n $NS -f data/rustfs/values.yaml

# 3. Applications: deployed by Argo CD from this repo's master (docs/ci-cd.md)
helm upgrade --install argocd argo/argo-cd --version 10.20.0 -n argocd --create-namespace -f platform/argocd/values.yaml --wait
kubectl apply -f platform/argocd/applications/
```

### Release a new backend / frontend image

Push to `master` of the app repo. Jenkins tests and builds the app, pushes `dev-v<N+1>` and commits the new tag here.
Argo CD then deploys it. Don't run `helm upgrade` for the apps: Argo CD owns them and reverts manual changes.
Setup, rollback and troubleshooting: [docs/ci-cd.md](docs/ci-cd.md).

## Notifications (Firestore, keyless)

The backend stores notifications in Firestore (GCP project `insighthub-513116`, database `(default)`, asia-southeast1).
It has no service-account key: the org forbids them. The pod runs as Kubernetes service account `insighthub-api`,
whose projected token Google trusts through Workload Identity Federation (pool `insighthub-k8s`, provider
`insighthub-cluster`) to act as `insighthub-notifications@insighthub-513116.iam.gserviceaccount.com` (Firestore read/write only).
Settings live under `firebase:` in `charts/insighthub-api/values.yaml`. If the cluster is rebuilt or its
service-account signing key changes, re-upload the cluster's public key (command in that file).

## Required secrets (not stored in this repo)

| Secret | Namespace | Used by |
|---|---|---|
| `postgres-credentials` (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`) | insighthub-dev | postgres, insighthub-api |
| `insighthub-api-secrets` (`KEYCLOAK_AUTH_CLIENT_SECRET`, `KEYCLOAK_API_CLIENT_SECRET`, `AI_SERVICE_CLIENT_SECRET`) | insighthub-dev | insighthub-api |
| `rustfs-credentials` (`RUSTFS_ACCESS_KEY`, `RUSTFS_SECRET_KEY`) | insighthub-dev | rustfs, insighthub-api |
| `insighthub-frontend-secrets` (`KEYCLOAK_CLIENT_SECRET`) — optional, only if Keycloak client `insighthub-next` is confidential | insighthub-dev | insighthub-frontend |
