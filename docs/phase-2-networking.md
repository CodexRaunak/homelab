# Phase 2 — Networking layer (what I built, what broke, what I learned)

> Implemented 2026-07-22 on cluster `asterin` (Talos v1.13.5, k8s v1.36.2, single
> node `talos-w84-9g1` @ 192.168.29.115). Companion to the forward-looking concept
> note in Foundry; this is the "what actually happened" record.

## What's running now

| Layer | Choice | Namespace | Version |
|-------|--------|-----------|---------|
| CNI + kube-proxy replacement | **Cilium** (eBPF, KubePrism) | kube-system | 1.19.6 |
| Observability | **Hubble** relay + UI | kube-system | (bundled) |
| LoadBalancer | **Cilium LB-IPAM + L2 announcements** | — | (bundled) |
| Ingress | **ingress-nginx** (LoadBalancer svc @ .240) | ingress-nginx | 4.15.1 |
| TLS | **cert-manager** + self-signed CA `asterin-ca` | cert-manager | v1.21.0 |
| DNS (for now) | **sslip.io** wildcard (no infra) | — | — |

Reproduce from scratch in this order (manifests are the source of truth):

1. `talosctl -n 192.168.29.115 patch mc --mode=auto -p @talos/patches/phase2-cilium-kubeproxyless.yaml`
2. `kubectl delete ds -n kube-system kube-flannel kube-proxy`  *(then, fast)*
3. `helm upgrade --install cilium cilium/cilium --version 1.19.6 -n kube-system -f bootstrap/cilium/values.yaml`
4. `talosctl -n 192.168.29.115 reboot --wait`  *(flush stale flannel/iptables)*
5. `kubectl apply -f infrastructure/cilium-lbipam/`
6. `helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx --version 4.15.1 -n ingress-nginx --create-namespace -f bootstrap/ingress-nginx/values.yaml`
7. `helm upgrade --install cert-manager jetstack/cert-manager --version v1.21.0 -n cert-manager --create-namespace --set crds.enabled=true`
8. `kubectl apply -f bootstrap/cert-manager/issuers/self-signed-ca.yaml`

> **Source-of-truth note:** the generated `talos/controlplane.yaml` is gitignored and
> now **stale** (it predates the `cni: none` / `proxy.disabled` change). The committed
> machine-config artifact is the **patch** in step 1 — always apply it on a rebuild, or
> a bare `apply-config controlplane.yaml` would silently re-enable Flannel + kube-proxy.

## Decisions (as-built)

- **LoadBalancer = Cilium LB-IPAM, not MetalLB.** One datapath, one controller
  answering ARP, nothing to conflict — the reason the concept note leaned this way.
- **IP pool `192.168.29.240-250`**, confirmed outside the router's DHCP range.
- **kube-proxy fully replaced**, not partial — KubePrism was already enabled on
  this Talos install (`localhost:7445`), so the classic chicken-and-egg never bit.
- **Self-signed CA (`asterin-ca`) first.** Real domain + Let's Encrypt DNS-01 deferred
  until a domain is bought. Export the root CA and import it on devices to kill
  browser warnings:
  `kubectl get secret asterin-root-ca -n cert-manager -o jsonpath='{.data.tls\.crt}' | base64 -d`

## What broke / what I learned

- **The reboot is the real test, not a cleanup afterthought.** Right after the CNI
  swap, `cilium-dbg status` still listed a stale `flannel.1` interface, and a
  ClusterIP/DNS probe run *before* rebooting failed intermittently. Deleting the
  kube-proxy DaemonSet does **not** flush its iptables rules, and Talos has no shell
  to flush them by hand — only a reboot clears them. After the reboot, `flannel.1`
  was gone and a fresh pod resolved DNS via the kube-dns ClusterIP and reached the
  apiserver ClusterIP — proving the eBPF service path, since nothing else could serve
  it. Lesson: `KubeProxyReplacement: True` + node Ready is **necessary but not
  sufficient**; only a post-reboot ClusterIP test proves it.
- **Cilium CRD apiVersions are not uniform.** `CiliumLoadBalancerIPPool` is served as
  both `v2` and `v2alpha1` in 1.19.6, but `CiliumL2AnnouncementPolicy` is **only
  `v2alpha1`**. Guessing `v2` for the L2 policy would have failed with "no matches for
  kind." Always read `kubectl get crd <name> -o jsonpath='{.spec.versions[*].name}'`
  before writing the manifest.
- **The `exclude-from-external-load-balancers` label did NOT block Cilium L2.** Talos
  stamps this label on control-plane nodes; it stops *cloud* LB controllers from
  using the node, but Cilium L2 announcements ignore it and answered ARP fine. No
  workaround needed on this single control-plane node.
- **Ping to a LoadBalancer VIP fails by design.** `ping 192.168.29.240` gets 100%
  loss even though everything works — no host *owns* the VIP, Cilium just answers ARP
  and DNATs L4 traffic. The right reachability check is the ARP table entry
  (`arp -n 192.168.29.240` → node's `enp1s0` MAC) plus an actual `curl`, not ICMP.
- **The ~10-minute CNI clock is real but forgiving.** Talos auto-reboots a node stuck
  without a CNI after ~10 min. Pre-staging (validated `helm template`, pinned version,
  DaemonSet deletes queued) meant Cilium was Running in ~2 min — never close to the
  limit. Backed up the live machineconfig first as the revert path.
- **`talosctl` is the safety net.** It rides the Talos API (independent of the pod
  network), so throughout the CNI swap and the reboot I never lost node access even
  while `kubectl` would have been useless. This is what makes the swap safe to do
  remotely.

## Verified end-to-end

A throwaway `whoami` app at `https://whoami.192-168-29-240.sslip.io` exercised the
whole stack in one request: sslip.io DNS → Cilium L2 VIP → eBPF DNAT → ingress-nginx
host routing → cert-manager cert from `asterin-ca` → whoami pod. `curl --cacert`
with the exported root CA returned **HTTP 200 with TLS verification passing**. Torn
down after; re-run any time with `kubectl apply -f apps/_test/whoami.yaml`.

## Open threads for later

- **Real LAN DNS.** Still on sslip.io. To get `*.home.<domain>` names: point a
  Pi-hole/AdGuard local DNS (AdGuard handles wildcards; Pi-hole needs a dnsmasq
  snippet) or the router at `192.168.29.240`. Then split-horizon + Let's Encrypt
  DNS-01 once a domain is bought.
- **Hubble UI** has no ingress yet — reach it with
  `kubectl port-forward -n kube-system svc/hubble-ui 12000:80` → http://localhost:12000.
- **Gateway API** (Cilium implements it) as the modern ingress successor — deferred.
- Egress NetworkPolicies for TaskHub + watching them in Hubble land in Phase 6.
