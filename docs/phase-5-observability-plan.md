# Phase 5 — Observability plan (Prometheus + TimescaleDB), pulled forward

> Plan drafted 2026-07-27. Pulls Phase 5 forward so the owner can learn Prometheus and
> TimescaleDB now. **Status:** 5a (metrics core) being implemented; 5b (TimescaleDB) and
> 5c (logs) pending. Grounded in the live `asterin` cluster state at time of writing.

## 0. Ground truth (confirmed on the live cluster)

- **Headroom (the real constraint).** Allocatable `3950m CPU / ~6.96 GiB`. Current requests
  ~`1335m CPU (33%) / 1584Mi (22%)`. Free *request* budget ≈ **~2.6 CPU / ~5.5 GiB**. The new
  stack adds ~**1.3–1.5 CPU / ~3–3.5 GiB** of requests — survivable, leaving ~1 CPU / ~2 GiB.
  This is why retention and replica counts must stay disciplined.
- **Cilium metrics are OFF today** — `cilium-config` has empty `prometheus-serve-addr` and
  `hubble-metrics`; only the operator exposes `:9963`. Enabling them needs a `helm upgrade`,
  **after** the Prometheus Operator CRDs exist.
- **No Prometheus Operator CRDs yet** (clean slate — kube-prometheus-stack installs them).
- **PSA baseline enforced by default**; new namespaces inherit baseline.
- **Kyverno is an allowlist** (`kyverno-policy=enabled`), and its `generate` policy stamps a
  `default-deny-ingress` NetworkPolicy into opted-in namespaces — **Cilium enforces it for real**.
  This is a scraping landmine (see §7).

## 1. The honest recommendation: how Prometheus and TimescaleDB fit together

**Promscale is dead** (Timescale deprecated it April 2023; no maintained Prometheus `remote_write`
adapter). Do **not** wire Prometheus long-term storage into TimescaleDB — there is no supported
path. Live long-term-storage options are Thanos / Mimir / VictoriaMetrics (all want an object
store → Phase 7, overkill on one node). **For now Prometheus keeps its own local TSDB, short
retention.**

So "learn Prometheus AND TimescaleDB together" = run **both** and make **Grafana the meeting point
with two datasources**:
- **TimescaleDB as a monitored workload:** deploy it + **postgres_exporter** + a `ServiceMonitor`
  so Prometheus scrapes it; view Postgres/Timescale internals in Grafana (fed by Prometheus).
- **TimescaleDB as a native time-series store (NOT Prom storage):** add it to Grafana as a
  **PostgreSQL datasource with the TimescaleDB toggle**, create a hypertable, have a tiny generator
  write rows, chart it with `time_bucket()`.

Payoff: **the same DB seen through both lenses** on one dashboard next to real cluster metrics.

**Durability:** both Prometheus TSDB and the Timescale PVC live on local-path → the EPHEMERAL
`/var` partition, **wiped by `talosctl reset`/reinstall** (see `phase-3-storage.md`). Metrics are
disposable → fine. Timescale learning DB → accept-and-note now, add a `pg_dump` CronJob, make real
durability an explicit **Phase 7** item (CNPG → MinIO/S3 + PITR, Velero for PVs).

## 2. Phase restructuring

- **Phase 5a — Metrics core (DO NOW).** `kube-prometheus-stack` (Prometheus + Grafana +
  Alertmanager) + ServiceMonitors for what exists (kubelet/cAdvisor, node, kube-state-metrics free;
  then Cilium/Hubble, ingress-nginx, cert-manager, Kyverno). No TaskHub required. Depends only on
  Phase 3 (done).
- **Phase 5b — TimescaleDB (DO NOW, after 5a).** New slot. StatefulSet + postgres_exporter +
  Grafana datasource + generator. Durable form depends on Phase 7 CNPG (deferred).
- **Phase 5c — Logs (DEFER).** Loki/Alloy — memory-hungry; best material is TaskHub JSON logs
  (don't exist yet). Wait for Phase 4 / after living with metrics.
- **Phase 4 unchanged (GitOps, later).** Values under `monitoring/` and `apps/` drop straight into
  Argo `Application`s. Nothing now is throwaway.

**Hard ordering inside 5a:** install kube-prometheus-stack **first** (creates ServiceMonitor/
PodMonitor/PrometheusRule CRDs), **then** `helm upgrade` Cilium / ingress-nginx / cert-manager /
Kyverno to enable their ServiceMonitors. Enabling a ServiceMonitor before the CRDs exist fails.

## 3. Step-by-step: metrics core (5a)

**Namespace, created explicitly BEFORE helm** (do not rely on `--create-namespace`): `monitoring`,
labeled `pod-security.kubernetes.io/enforce: baseline`, and deliberately **NOT** labeled
`kyverno-policy=enabled` (§7).

**Chart:** `prometheus-community/kube-prometheus-stack` (`https://prometheus-community.github.io/helm-charts`).
Pin to what `helm search repo` shows (mid-2026: ~v87.x line; Prometheus v3.x, Grafana ~12.x,
Alertmanager 0.28.x). New file: `monitoring/kube-prometheus-stack/values.yaml`.

**Key values (single-node tuned, with rationale):**
```yaml
prometheus:
  prometheusSpec:
    # kps only selects monitors labeled release=<name> by default; third-party
    # ServiceMonitors (Cilium/cert-manager/Kyverno) lack it. Nil-selector => select all.
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    probeSelectorNilUsesHelmValues: false
    scrapeInterval: 30s
    retention: 7d
    retentionSize: 8GB            # cap BELOW the PVC so disk never fills
    resources:
      requests: { cpu: 300m, memory: 1Gi }
      limits:   { cpu: "1",   memory: 2Gi }   # generous limit: OOM on compaction is the failure mode
    storageSpec:
      volumeClaimTemplate:
        spec:
          resources: { requests: { storage: 15Gi } }   # local-path default; 15Gi > 8GB cap
    replicas: 1
alertmanager:
  alertmanagerSpec:
    replicas: 1
    resources: { requests: { cpu: 20m, memory: 64Mi }, limits: { memory: 128Mi } }
    storage: { volumeClaimTemplate: { spec: { resources: { requests: { storage: 1Gi } } } } }
grafana:
  resources: { requests: { cpu: 50m, memory: 128Mi }, limits: { memory: 256Mi } }
  persistence: { enabled: true, size: 2Gi }
  ingress:
    enabled: true
    ingressClassName: nginx
    annotations: { cert-manager.io/cluster-issuer: asterin-ca }
    hosts: [ grafana.192-168-29-240.sslip.io ]
    tls: [ { secretName: grafana-tls, hosts: [ grafana.192-168-29-240.sslip.io ] } ]
prometheus-node-exporter:
  hostNetwork: false     # host namespaces violate PSA baseline; hostPath still works
  hostPID: false
  resources: { requests: { cpu: 20m, memory: 32Mi }, limits: { memory: 64Mi } }
kube-state-metrics:
  resources: { requests: { cpu: 20m, memory: 64Mi }, limits: { memory: 128Mi } }
prometheusOperator:
  resources: { requests: { cpu: 50m, memory: 128Mi }, limits: { memory: 256Mi } }
```

**PSA decision:** keep `monitoring` at baseline + node-exporter `hostNetwork/hostPID=false`
(hostPath allowed under baseline, so node metrics still export via `/host/*` + `--path.*`). Better
learning than blanket-privileging. Fallback if metrics missing: label the namespace `privileged`
(the `local-path-storage` precedent). **Verify empirically:** node-exporter DS DESIRED==READY and
its target `Up` in Prometheus. Failure signature: helm green but DS 0-ready, reason only in
`kubectl -n monitoring get events`.

**Then wire platform ServiceMonitors in (only after CRDs exist):**
1. **Cilium + Hubble** — `helm upgrade cilium` with additions to `bootstrap/cilium/values.yaml`
   (PRESERVE all existing KubePrism/kube-proxy-replacement values!): `prometheus.enabled`,
   `prometheus.serviceMonitor.enabled`, `operator.prometheus.*`, `hubble.metrics.enabled: [dns,
   drop, tcp, flow, port-distribution, icmp, httpV2]`, `hubble.metrics.serviceMonitor.enabled`.
2. **ingress-nginx** — `controller.metrics.enabled` + `controller.metrics.serviceMonitor.enabled`.
3. **cert-manager** — `prometheus.servicemonitor.enabled=true`.
4. **Kyverno** — enable its ServiceMonitor.

**What to look at (5a):** Prometheus UI → **Status → Targets** (all `Up` is the real proof, not
helm success). First PromQL: node CPU busy
`100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100)`; per-namespace CPU
`sum by (namespace)(rate(container_cpu_usage_seconds_total[5m]))`. Grafana → bundled Kubernetes
dashboards. Alertmanager → default Watchdog alert always firing (liveness heartbeat).

## 4. Step-by-step: TimescaleDB (5b)

**Deploy method — plain StatefulSet now, CNPG later.** CNPG-with-timescaledb is the right Phase 7
destination (operator pattern, real backups) but needs a custom image (CNPG ships vanilla Postgres).
The official `timescaledb-single` Helm chart is fading ("CNPG recommended"); `tobs` is discontinued.
So: a **hand-written single-replica StatefulSet** using `docker.io/timescale/timescaledb-ha`
(bundles the extension), transparent and baseline-PSA-compliant (runs as non-root `postgres`),
drops into `apps/` as an Argo directory-source in Phase 4.

**Namespace:** `timescaledb`, baseline. **Leave OUT of `kyverno-policy=enabled`** for the working
demo (§7). New dir `apps/timescaledb/` (+ `kustomization.yaml`):
- `StatefulSet` — `timescale/timescaledb-ha:pg17.x-ts2.x` (fully qualified for the registry
  allowlist), 1 replica, `volumeClaimTemplates` ~5–8Gi (local-path), env from Secret,
  `securityContext` runAsNonRoot + seccomp RuntimeDefault + `drop:[ALL]`, requests `250m/512Mi`,
  modest `shared_buffers` (~256MB).
- `Service` (headless + ClusterIP `timescaledb:5432`), `Secret` (plaintext now, SOPS in Phase 4).
- **postgres_exporter** (`quay.io/prometheuscommunity/postgres-exporter`) + `ServiceMonitor`.
- **Generator** CronJob inserting synthetic rows into a hypertable:
  ```sql
  CREATE EXTENSION IF NOT EXISTS timescaledb;
  CREATE TABLE sensor_data (time timestamptz NOT NULL, sensor text, value double precision);
  SELECT create_hypertable('sensor_data','time');
  ```

**Grafana datasource** (kps `grafana.additionalDataSources`): type `postgres`, url
`timescaledb.timescaledb.svc.cluster.local:5432`, `jsonData: { sslmode: disable, postgresVersion:
1700, timescaledb: true }`, password via `secureJsonData`.

**What you'll learn (5b):** hypertables & chunking (`timescaledb_information.chunks`), `time_bucket()`
vs raw `GROUP BY`, continuous aggregates + compression (stretch), and the **dual view** —
postgres_exporter metrics in Prometheus next to a panel querying `sensor_data` directly.

## 5. Single-node gotchas + mitigations

| Gotcha | Mitigation |
|---|---|
| **Prometheus OOM on compaction/query** | 7d retention, `retentionSize=8GB` under 15Gi PVC, 30s scrape; generous mem *limit* ≠ request. |
| **Sizing pressure** | 1 replica everywhere, no Thanos, **Loki deferred**; recheck `kubectl describe node` after rollout. |
| **Durability** (TSDB + Timescale on EPHEMERAL) | Metrics: accept. Timescale: `pg_dump` CronJob now; real story = Phase 7 (CNPG→S3, Velero). Prom long-term ≠ Timescale (Promscale dead). |
| **PSA blocks node-exporter** (host namespaces) | `hostNetwork/hostPID=false` (baseline-compliant); fallback: privileged namespace label. Verify DS READY + target Up. |
| **`--create-namespace` hides PSA rejection** | Pre-create `monitoring` with explicit labels; failure = helm green, DS 0-ready, reason in `get events`. |
| **kps ignores third-party ServiceMonitors** | `serviceMonitorSelectorNilUsesHelmValues: false` (+ pod/rule/probe). |
| **CRD ordering** | Install kps first; only then `helm upgrade` the platform charts. |
| **Grafana TLS/ingress** | Reuse the `whoami.yaml` recipe: `ingressClassName: nginx`, `cert-manager.io/cluster-issuer: asterin-ca`, `*.192-168-29-240.sslip.io`, per-host TLS secret. Import `asterin-root-ca`. |

## 6. End-to-end demo (proves all three legs)
1. **PromQL** — node busy `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100)`, then a
   Cilium one `sum(rate(hubble_drop_total[5m]))`. Empty unless Cilium metrics + selector wiring are
   both right → non-empty proves the wiring.
2. **Grafana meeting point** — one dashboard, two panels: (a) Prometheus postgres_exporter cache-hit
   ratio; (b) TimescaleDB straight from the DB:
   `SELECT time_bucket('1 minute', time) AS time, avg(value) FROM sensor_data WHERE $__timeFilter(time) GROUP BY 1 ORDER BY 1`.
3. **An alert firing** — `PrometheusRule` (`monitoring/rules/`) `up{job=~".*postgres.*"} == 0 for 2m`;
   trigger by scaling the exporter to 0; watch Pending→Firing in Alertmanager. Phone routing later.

## 7. The repo-specific landmine (call out explicitly)
Labeling a namespace `kyverno-policy=enabled` makes Kyverno `generate` auto-create a
`default-deny-ingress` NetworkPolicy — and **Cilium enforces it for real**. Prometheus (in
`monitoring`) scrapes postgres_exporter (in `timescaledb`) as **cross-namespace ingress**. So:
- **Do NOT label `monitoring` `kyverno-policy=enabled`** — it would drop a default-deny in front of
  Grafana's ingress and Prometheus's scrape paths.
- **Keep `timescaledb` OUT of the allowlist** for the working demo. To later "watch validate reports
  pass," pair the opt-in with an explicit `NetworkPolicy` allowing ingress from `monitoring` — and
  use the break (scrape → 0) → Hubble diagnose → fix as a Phase 6 lesson.

## 8. What should wait
- **Loki/logs (5c)** — memory + no TaskHub logs yet.
- **CNPG-with-timescaledb + real backups** — Phase 7 (custom image + MinIO).
- **Thanos/Mimir long-term metrics** — Phase 7+ (object store; pointless on one node).
- **Alert routing to phone, Argo-managing all this, SOPS for the Timescale Secret** — Phase 4.

## Sources
- Promscale DEPRECATED (github.com/timescale/promscale); Prometheus long-term storage backends
  (tigerdata.com); timescale/helm-charts; kube-prometheus-stack releases.
