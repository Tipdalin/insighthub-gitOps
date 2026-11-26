# GCP firewall backup — 2026-11-20 (before tightening)

Rules as they were before the cleanup. Restore any one with the command below it.

Changes made: deleted `allow-postgres-temp`, `insighthub-allow-nodeport`, `allow-insighthub-frontend`,
`insighthub-allow-web`, `default-allow-rdp`, `insighthub-allow-traefik-dev`; removed tag `insighthub-ingress`
from worker1; restricted `allow-rustfs-console` from 0.0.0.0/0 to 119.13.157.114/32.

```bash
P=insighthub-513116

# allow-insighthub-frontend
gcloud compute firewall-rules create allow-insighthub-frontend --project $P --network default --direction INGRESS --priority 1000 --action ALLOW --rules tcp:30000 --source-ranges 0.0.0.0/0 --target-tags insighthub-node

# allow-postgres-temp
gcloud compute firewall-rules create allow-postgres-temp --project $P --network default --direction INGRESS --priority 1000 --action ALLOW --rules tcp:30432 --source-ranges 0.0.0.0/0 --target-tags insighthub-node --description "TEMPORARY PostgreSQL NodePort testing"

# allow-rustfs-console (was modified, not deleted) — restore original source range:
gcloud compute firewall-rules update allow-rustfs-console --project $P --source-ranges 0.0.0.0/0

# default-allow-rdp
gcloud compute firewall-rules create default-allow-rdp --project $P --network default --direction INGRESS --priority 65534 --action ALLOW --rules tcp:3389 --source-ranges 0.0.0.0/0 --description "Allow RDP from anywhere"

# insighthub-allow-nodeport
gcloud compute firewall-rules create insighthub-allow-nodeport --project $P --network default --direction INGRESS --priority 1000 --action ALLOW --rules tcp:30090 --source-ranges 0.0.0.0/0 --target-tags insighthub-node

# insighthub-allow-traefik-dev
gcloud compute firewall-rules create insighthub-allow-traefik-dev --project $P --network default --direction INGRESS --priority 1000 --action ALLOW --rules tcp:30080 --source-ranges 96.9.81.186/32 --target-tags insighthub-node --description "Allow InsightHub development HTTP access"

# insighthub-allow-web
gcloud compute firewall-rules create insighthub-allow-web --project $P --network default --direction INGRESS --priority 1000 --action ALLOW --rules tcp:80,tcp:443 --source-ranges 0.0.0.0/0 --target-tags insighthub-ingress

# worker1 tag (needed only if insighthub-allow-web is restored)
gcloud compute instances add-tags worker1 --zone asia-southeast1-c --project $P --tags=insighthub-ingress
```
