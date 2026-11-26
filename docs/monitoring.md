# InsightHub — Cluster Check & Monitoring Guide

Commands to check the health of the InsightHub deployment (Kubespray cluster in GCP project
`insighthub-513116`, namespace `insighthub-dev`). Everything here is read-only unless marked
**(change)**.

## Architecture at a glance

| Component | Where |
|---|---|
| Kubernetes nodes | `control-plane` (136.85.124.1), `worker1` (35.197.159.234), `worker2` (34.87.186.36) |
| App (namespace `insighthub-dev`) | `insighthub-api`, `insighthub-frontend`, `postgres-0`, `redis`, `rustfs` |
| Edge / routing | `edge-proxy` (NGINX + TLS, ns `edge-proxy`) → Traefik Gateway (ns `traefik`) |
| TLS certificates | cert-manager (ns `cert-manager`), certificate `insight-hub-kshrd-app` |
| AI service (live) | AWS EC2 54.169.85.161 — `https://ai-service-api-dev.insighthub.win` (teammate's server: do not change it) |
| AI callbacks | AWS → `http://35.197.159.234:30090` → Service `insighthub-api-callback` (firewall allows only the AWS IP) |
| AI service (standby) | GCP VM `insighthub-ai-service` (34.126.169.104) — not used by the app |
| Keycloak | External: `https://insighthubauth.ditarector.tech/realms/insighthub` |
| Notifications | Firestore (keyless Workload Identity) |

## 0. Connect

```bash
ssh -i insighthub.pem ubuntu@136.85.124.1      # control-plane
alias k='sudo kubectl -n insighthub-dev'       # shortcut for the app namespace
```

Helm is **not** installed on the control plane — run Helm from your laptop through the API tunnel:

```bash
ssh -N -L 127.0.0.1:16443:10.148.0.2:6443 insighthub-control   # keep open in another terminal
```

## 1. Quick health check (run first)

```bash
sudo kubectl get nodes                          # all 3 Ready
sudo kubectl get pods -A | grep -v Running      # anything listed (besides the header) = problem
k get pods                                      # api, frontend, postgres-0, redis, rustfs all 1/1 Running
k exec deploy/insighthub-api -- sh -c 'wget -qO- localhost:8080/actuator/health || curl -s localhost:8080/actuator/health'   # "status":"UP"
curl -s -o /dev/null -w "%{http_code}\n" https://insight-hub.kshrd.app     # 200 (frontend through Cloudflare)
curl -s https://ai-service-api-dev.insighthub.win/health                   # {"status":"ok"} (AI)
```

Note: the public `/api/v1/actuator/health` returns 401 (login required) — use the in-pod check above.

## 2. Nodes and resources

```bash
sudo kubectl get nodes -o wide                       # IPs, versions
sudo kubectl top nodes                               # CPU / memory per node
sudo kubectl top pods -A --sort-by=memory            # heaviest pods
sudo kubectl describe node worker1 | grep -A8 -E "Conditions|Allocated"   # pressure, allocation
df -h /                                              # disk on the current server (run on each node)
```

## 3. Application workloads

```bash
k get deploy,sts,svc,pvc                             # workloads, services, volumes
k get pods -o wide                                   # which node each pod runs on
k describe pod <pod-name>                            # why a pod is Pending / CrashLoopBackOff
k rollout status deploy/insighthub-api               # is a rollout finished
k get events --sort-by=.lastTimestamp | tail -20     # recent events
sudo kubectl get events -A --field-selector type=Warning | tail -20
```

## 4. Logs

```bash
k logs deploy/insighthub-api --tail=100                           # backend
k logs deploy/insighthub-api -f                                   # follow live
k logs deploy/insighthub-api --since=1h | grep -iE "error|exception" | grep -v DEBUG
k logs deploy/insighthub-frontend --tail=50                       # frontend
k logs postgres-0 --tail=50
k logs deploy/redis --tail=50
k logs deploy/rustfs --tail=50
k logs <pod-name> --previous                                      # logs before a crash/restart
sudo kubectl -n traefik logs deploy/traefik --tail=50             # gateway / routing
sudo kubectl -n edge-proxy logs deploy/edge-proxy --tail=50       # NGINX edge (TLS entry)
```

## 5. Routing and TLS

```bash
sudo kubectl get gateway -A                          # insighthub-gateway PROGRAMMED=True
k get httproute                                      # insighthub-backend, insighthub-frontend
sudo kubectl get certificate -A                      # insight-hub-kshrd-app READY=True
sudo kubectl -n edge-proxy describe certificate insight-hub-kshrd-app | grep -iE "not after|renewal"
echo | openssl s_client -connect insight-hub.kshrd.app:443 -servername insight-hub.kshrd.app 2>/dev/null | openssl x509 -noout -dates
```

## 6. Data services

```bash
k exec postgres-0 -- pg_isready                      # "accepting connections"
k exec postgres-0 -- sh -c 'psql -U $POSTGRES_USER -d ${POSTGRES_DB:-$POSTGRES_USER} -c "select count(*) from documents"'
k exec deploy/redis -- redis-cli ping                # PONG
k get pvc                                            # postgres-data, rustfs-data, rustfs-logs all Bound
sudo kubectl get pv                                  # underlying volumes
```

Never print secrets: do not run `kubectl get secret -o yaml` or decode secret values.

## 7. AI processing

The AI server is the teammate's AWS EC2 — check it **only** from the outside / cluster side.

```bash
curl -s https://ai-service-api-dev.insighthub.win/health      # AI up
k get svc insighthub-api-callback                             # NodePort 30090 for AI callbacks
k exec postgres-0 -- sh -c 'psql -U $POSTGRES_USER -d ${POSTGRES_DB:-$POSTGRES_USER} -c "select created_at, processing_status, ingest_error_code, ingest_callback_seq from documents where deleted_at is null order by created_at desc limit 10"'
```

`processing_status = READY` → processed. Documents stuck in a processing state or with an
`ingest_error_code` → AI or callback problem: check `k logs deploy/insighthub-api --since=30m`
and the firewall rule `insighthub-allow-ai-callback-aws`.

## 8. Helm releases (from your laptop, tunnel open)

```bash
helm list -A                                             # releases and revisions
helm -n insighthub-dev history insighthub-api            # past revisions
helm -n insighthub-dev get values insighthub-api         # current settings
helm -n insighthub-dev rollback insighthub-api <REV> --wait     # (change) roll back
```

Deploy changes always with `helm upgrade ... --reset-values --atomic` (see README).

## 9. Google Cloud (from your laptop)

```bash
gcloud compute instances list --project insighthub-513116          # all VMs RUNNING
gcloud compute firewall-rules list --project insighthub-513116     # open ports
gcloud compute ssh worker1 --zone asia-southeast1-c --tunnel-through-iap
```

## 10. Restart a component (change — only when needed)

```bash
k rollout restart deploy/insighthub-api        # backend
k rollout restart deploy/insighthub-frontend   # frontend
```

Do not restart `postgres-0` or `rustfs` without a clear reason — they hold the data.

## Daily routine

1. Section 1 (quick health check).
2. `k get events --sort-by=.lastTimestamp | tail` and `sudo kubectl top nodes`.
3. If anything is red → its logs (section 4) → describe the pod (section 3).
