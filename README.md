# homelab

GitOps + declarative config for my bare-metal Kubernetes homelab — the Talos
cluster **`asterin`**, running on an old Dell i5 laptop. This repo is the
source of truth: the cluster should converge to what's committed here.

The learning plan lives in [`docs/roadmap.md`](docs/roadmap.md) (Talos → CNI →
storage → GitOps → observability → policy → day-2 ops). The resident workload
is **TaskHub**, which keeps its app code in its own repo (`~/Projects/taskhub`);
this repo only holds the cluster infra and the Argo `Application`s that point at
it — the standard config-repo / app-repo split.

## Layout

```
talos/           Phase 1 — machine configs for `asterin` (secrets gitignored until SOPS)
bootstrap/       Phase 2 — Helm-installed base (Cilium, ingress-nginx, cert-manager; later Argo CD)
infrastructure/  Phases 2–3,6 — Cilium LB-IPAM pool, storage, Kyverno
monitoring/      Phase 5 — kube-prometheus-stack, Loki
apps/            Phase 4+ — Argo Applications (app-of-apps), incl. TaskHub
docs/            roadmap + per-phase "what broke / what I learned" notes
```

Directories fill in one phase at a time. `talos/` is populated; the rest are
placeholders that grow as the roadmap progresses.

## ⚠️ Secrets

Nothing plaintext-secret is committed. `controlplane.yaml`, `worker.yaml`,
`talosconfig`, and `kubeconfig` are gitignored because they embed cluster CA
keys and client certs. To make them safely committable, set up `sops` + `age`
(see [`.sops.yaml`](.sops.yaml) and [`talos/README.md`](talos/README.md)) and
commit encrypted versions. **Before pushing this anywhere, also regenerate the
Talos client certs that leaked during first boot.**

## Status

- [x] Phase 1 — Talos single-node cluster up (`asterin`, k8s v1.36.2)
- [ ] Regenerate leaked client certs + set up SOPS/age
- [x] Phase 2 — Cilium + Hubble, Cilium LB-IPAM (192.168.29.240-250), ingress-nginx, cert-manager (self-signed CA); DNS via sslip.io for now. See [`docs/phase-2-networking.md`](docs/phase-2-networking.md)
- [x] Phase 3 — local-path storage (`local-path` default StorageClass, hostPath on `/var` via kubelet extraMount). See [`docs/phase-3-storage.md`](docs/phase-3-storage.md)
- [ ] Phase 4 — GHCR + Actions + Argo CD + SOPS → TaskHub on the homelab
- [ ] Phase 5 — Prometheus / Grafana / Loki
- [~] Phase 6 — Kyverno installed, policies in **audit** (validate/mutate/generate); PSA baseline already enforced. Enforce flip + Trivy + Falco + egress NetworkPolicies still TODO. See [`docs/phase-6-kyverno.md`](docs/phase-6-kyverno.md)
- [ ] Phase 7 — Velero + CloudNativePG + Renovate
- [ ] Phase 8 — more nodes → Longhorn / HA
