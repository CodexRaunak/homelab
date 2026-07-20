# Homelab Roadmap — Talos, TaskHub, and the DevOps Stack

> Personal learning roadmap, drafted 2026-07-19 with Claude Code after reviewing the TaskHub project (`~/Projects/taskhub`). Goal: turn an old laptop into a real Kubernetes homelab, running TaskHub as the resident workload, and use it to learn Talos, CNI networking, GitOps, observability, and policy engines (Kyverno etc.).

---

## Where you are today

TaskHub (Node/Express + Postgres + Redis) already runs on **kind** with genuinely good fundamentals: multi-stage Dockerfile, non-root user, read-only root filesystem, dropped capabilities, probes, resource limits, Kustomize, NetworkPolicies, and nginx ingress. That is exactly the app you want to carry to a homelab — small, stateful (Postgres + PVC + uploads), and already hardened.

**Yes — TaskHub should run on the homelab cluster.** That's the whole point: kind is a simulator; the homelab is where the same manifests meet real disks, real networking, and real failure modes. The migration itself (registry, storage, LoadBalancer, DNS, TLS, secrets) *is* the curriculum.

Known gaps to fix along the way:

- `k8s/secret.yaml` has real (base64, not encrypted) credentials committed to git → replaced by SOPS/sealed-secrets in Phase 4.
- `taskhub-api:latest` with `imagePullPolicy: IfNotPresent` only works because of `kind load` → needs a real registry + tags in Phase 4.
- Postgres runs as a plain Deployment + PVC → graduate to a StatefulSet or the CloudNativePG operator in Phase 7.
- NetworkPolicies may not even be enforced on your kind cluster (older kind/kindnet didn't implement NetworkPolicy; newer versions do via kube-network-policies) → on the homelab, Cilium enforces them for real and Hubble lets you *watch* them work.

---

## Phase 0 — Hardware prep (a weekend)

- Old laptop: wipe it, check it has ≥8 GB RAM (16 GB is comfortable) and an SSD. A laptop is actually a great first node — built-in UPS (battery) and screen.
- BIOS/UEFI: disable secure boot if it fights you, enable virtualization.
- OS-level: you won't have an OS — Talos *is* the OS. But before that: set a **DHCP reservation** (static IP) for the laptop's MAC on your router, and note your LAN subnet (e.g. `192.168.1.0/24`).
- Linux quirk to know: laptops suspend when the lid closes. On Talos you handle this with a kernel arg / machine config patch (or just leave the lid open); research `talos machine config` kernel parameters.
- Wired ethernet if at all possible. Wi-Fi on Talos is painful and flaky for a node.

**Skills:** networking basics (DHCP, subnets, MAC reservations), boot process.

## Phase 1 — Talos single-node cluster (1–2 weeks)

Talos Linux is the right call for learning: an immutable, API-only OS (no SSH, no shell, no package manager) purpose-built to run Kubernetes. Everything is declarative machine config — the same mindset as Kubernetes itself.

1. Flash the Talos ISO to USB, boot the laptop into maintenance mode.
2. From your Mac: `talosctl gen config`, patch the config, `talosctl apply-config`, `talosctl bootstrap`.
3. Single node = control plane must also run workloads: set `allowSchedulingOnControlPlanes: true`.
4. Get `kubeconfig` via `talosctl kubeconfig` and confirm `kubectl get nodes` from your Mac.
5. Learn the ops loop: `talosctl dashboard`, `talosctl logs`, `talosctl upgrade`, editing machine config patches and re-applying.

Fallback: if the laptop is too weak or Talos frustrates you early, **k3s** is the pragmatic alternative — but stick with Talos first; the declarative-OS lesson is the one worth learning.

**Skills:** immutable infrastructure, machine configs, PKI/bootstrap flow, kubeadm-free cluster lifecycle.

## Phase 2 — Networking layer: CNI, LoadBalancer, DNS (2–3 weeks)

This is your "plugins for networking" phase — and the deepest learning in the whole roadmap.

- **CNI — install Cilium.** Talos ships Flannel by default; disable it in machine config (`cni: none`, and set `kubeProxyReplacement` since Cilium can replace kube-proxy entirely). Cilium gives you eBPF datapath, real NetworkPolicy enforcement, and **Hubble** — a UI where you can literally watch your TaskHub NetworkPolicies allow/deny flows.
- **LoadBalancer — MetalLB (L2 mode) or Cilium's built-in LB-IPAM.** On clouds, `type: LoadBalancer` just works; on bare metal nothing implements it. Give it a small IP range from your LAN (e.g. `192.168.1.240–250`). Understanding *why* you need this is a core bare-metal lesson.
- **Ingress:** reinstall ingress-nginx (you know it from kind) — then later try the **Gateway API** (Cilium implements it) as the modern replacement.
- **DNS:** stop editing `/etc/hosts`. Options in increasing effort: router-level DNS entries → **Pi-hole/AdGuard** as LAN DNS → a real domain with split-horizon DNS. Aim for `taskhub.home.yourdomain.dev` style names.
- **TLS — cert-manager.** Self-signed CA first (import it on your machines), then if you buy a cheap domain, Let's Encrypt via **DNS-01 challenge** (works without exposing your lab to the internet).

**Skills:** CNI internals, eBPF, ARP/L2 vs BGP, kube-proxy vs replacement, Ingress vs Gateway API, DNS, PKI/TLS.

## Phase 3 — Storage (1 week)

- Start simple: **local-path-provisioner** (hostPath-backed dynamic PVs) — enough for Postgres + uploads on one node.
- Learn the concepts: StorageClass, dynamic provisioning, access modes, reclaim policies, volume expansion.
- Later (multi-node): **Longhorn** or OpenEBS for replicated storage — that's when storage gets genuinely interesting.

**Skills:** CSI, StorageClasses, stateful workloads on bare metal.

## Phase 4 — TaskHub lands on the homelab, via GitOps (2–3 weeks)

The migration milestone.

- **Registry:** push images to **GHCR** (free, simple) from GitHub Actions on every push to `main`. Tag with git SHA, never `latest`.
- **GitOps — Argo CD** (great UI for learning; Flux is the leaner alternative). The cluster pulls its desired state from a git repo; you stop running `kubectl apply` by hand.
- **Kustomize overlays:** restructure `k8s/` into `base/` + `overlays/kind/` + `overlays/homelab/` — different ingress hosts, storage classes, replica counts. You already use Kustomize, so this is a natural step.
- **Secrets done right:** replace the committed `secret.yaml` with **SOPS + age** (encrypted secrets live in git, Argo CD decrypts) or **sealed-secrets**. Rotate the JWT secret and Postgres password while you're at it.
- End state: `git push` → Actions builds & pushes image → GitOps repo updated → Argo syncs → TaskHub live at `https://taskhub.<your-lan-domain>` with valid TLS.

**Skills:** GitOps, CI/CD, image lifecycle, secret management, environment overlays.

## Phase 5 — Observability (2 weeks)

- **kube-prometheus-stack** (Prometheus + Grafana + Alertmanager) via Helm — also your first serious Helm experience.
- **Loki + Promtail/Alloy** for logs — TaskHub already logs JSON (pino/winston style), which Loki parses beautifully.
- Instrument TaskHub itself: add `prom-client`, expose `/metrics`, create a ServiceMonitor, build a Grafana dashboard (request rate, latency histogram, error rate, Redis cache hit ratio, Postgres pool stats — ties into your connection-pool reading).
- Alerts: Alertmanager → email or ntfy/Telegram. "Postgres down" firing on your phone is a rite of passage.

**Skills:** metrics/PromQL, logs, dashboards, alerting, SLO thinking.

## Phase 6 — Policy & security: Kyverno and friends (2 weeks)

- **Kyverno** in audit mode first, then enforce: require non-root, require resource limits, disallow `:latest`, require read-only rootfs, restrict registries. Satisfying moment: TaskHub already passes almost all of these because you hardened it — deploy a deliberately sloppy pod and watch Kyverno block it.
- **Pod Security Admission** (`restricted` profile) on the taskhub namespace — the built-in baseline Kyverno extends.
- **Trivy** in CI (image + IaC scanning) and optionally trivy-operator in-cluster.
- Revisit NetworkPolicies with Cilium: add egress policies (API can reach Postgres/Redis/DNS and nothing else) and verify in Hubble.
- Optional deep end: **Falco** for runtime detection.

**Skills:** admission control, policy-as-code, supply-chain scanning, defense in depth.

## Phase 7 — Day-2 operations (ongoing)

- **Backups: Velero** (cluster resources + PVs) plus a real Postgres backup story.
- **CloudNativePG operator:** replace the raw Postgres Deployment with a CNPG `Cluster` — automated backups to S3-compatible storage (MinIO in-cluster or Backblaze B2), PITR, and later replication. Best way to learn the **operator pattern**.
- **Renovate** on your repos to auto-PR image/chart updates — GitOps makes upgrades safe to practice.
- Talos upgrades (`talosctl upgrade`) and Kubernetes version upgrades — practice them; that's the skill.

**Skills:** operators/CRDs, backup/restore, upgrade discipline.

## Phase 8 — Scale out & the heavyweight stuff (when hardware allows)

- **Second/third node:** another old laptop, a used mini-PC (ThinkCentre/Optiplex Micro, ~cheap on eBay), or a Pi. Now you get real scheduling, node failure drills, replicated storage (Longhorn), and eventually an HA control plane (needs 3 CP nodes).
- **Virtualization option:** if you get one beefy box later, **Proxmox** hosting Talos VMs lets you simulate multi-node clusters and rebuild freely. (Bare-metal Talos on the laptop remains the better *first* step.)
- **OpenShift, realistically:** it's a commercial K8s distro, not an add-on, and it's hungry (SNO wants 8 vCPU / 16–32 GB for itself). Don't build the homelab on it. When you want the experience for a resume/job: try **OpenShift Local (CRC)** on a strong machine or **OKD** (community edition) in a VM. 90% of your Talos/Cilium/Argo/Kyverno knowledge transfers directly.
- Other electives once the base is solid: Vault (secrets), Keycloak + oauth2-proxy (SSO for your dashboards), KubeVirt (VMs on K8s), Cluster API, service mesh (Cilium mesh / Istio ambient), Crossplane.

---

## Suggested order of operations (TL;DR)

1. Talos on the laptop, single node, kubectl from the Mac.
2. Cilium + Hubble, MetalLB/LB-IPAM, ingress, LAN DNS, cert-manager.
3. local-path storage.
4. GHCR + GitHub Actions + Argo CD + SOPS → **TaskHub live on the homelab.**
5. Prometheus/Grafana/Loki + instrument TaskHub.
6. Kyverno + PSA + Trivy + egress NetworkPolicies.
7. Velero + CloudNativePG + Renovate.
8. More nodes → Longhorn/HA; OpenShift via CRC/OKD as a side-quest, not the foundation.

Rough rhythm: one phase at a time, each ends with a written "what broke and what I learned" note — those notes are ideal Foundry ingest material and future blog posts.
