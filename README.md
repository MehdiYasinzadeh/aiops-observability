# aiops-observability

Infrastructure and dashboards for the AIOps platform: one `docker compose up` gives you everything the [orchestrator](../aiops-orchestrator) needs to run and to be looked at.

| Service | Image | Port | Purpose |
|---|---|---|---|
| `postgres` | postgres:16-alpine | 5432 | incident storage (`aiops_db`, user `aiops_user`); the orchestrator's Liquibase creates the schema |
| `kafka` | apache/kafka:3.9.0 (KRaft) | 9092 | optional log intake, topic `aiops.logs.raw` |
| `loki` | grafana/loki:3.3.2 | 3100 | log storage written by the orchestrator |
| `grafana` | grafana/grafana:11.4.0 | 3000 | dashboards (user `admin`, password `admin` unless `GRAFANA_ADMIN_PASSWORD` is set) |

```bash
docker compose up -d
docker compose down            # data stays in ./data (git-ignored)
```

Set `KAFKA_ADVERTISED_HOST=<host-ip>` when producers outside this machine must reach Kafka. The credentials above are **development defaults**; change them for any shared environment.

## Grafana (provisioned automatically)

* Data sources with fixed UIDs: `aiops-loki` (Loki, default) and `aiops-postgres` (PostgreSQL, read access to the incidents table).
* Dashboard **AIOps - Incidents & AI Root Cause** (`uid: aiops-incidents`): open incidents, total occurrences, incidents awaiting root-cause analysis, affected services, error logs by category, top incidents, a table of incidents with the AI root cause and remediation, and a live log panel. Variables: `service`, `level`.
* Files live in [`config/grafana/provisioning`](config/grafana/provisioning); edit the JSON and restart Grafana to change the dashboard.

Note: log labels in Loki are lower-case service names; the `incidents.service_name` column keeps the name as sent, so a service with capital letters will not match across both panels (known issue).

## What is not here

The detector ([`aiops-laya-detector`](../aiops-laya-detector)), the LLM server (Ollama) and the orchestrator run outside this compose file. There is no TLS and no production hardening in this stack.
