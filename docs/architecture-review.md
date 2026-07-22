# Architecture review — `asterin` homelab repo

> Reviewed 2026-07-22, after Phase 2. Scope: is this repo declarative/reproducible,
> and what to improve against production-grade GitOps practice — **right-sized** for a
> single-node learning cluster on a deliberately phased roadmap. Verdict up front:
> the repo is in **good shape for where it is** (Phase 2 done, artifacts saved). The
> gaps below are mostly *known and correctly deferred*; a few are worth pulling forward
> because they directly serve reproducibility and public-repo safety.

## 1. Declarative or imperative?

**Declarative artifacts, imperatively applied.** Two layers, two answers:

| Layer | In git? | Reconciled? | State today |
|-------|---------|-------------|-------------|
| Talos machine config | Only a **partial patch** (overlay) | n/a | Real config lives on the node + a gitignored plaintext file |
| Kubernetes (Cilium, ingress, cert-manager, LB-IPAM) | Yes — manifests + Helm values | **No** — applied by hand | Git = documented inputs, not enforced desired state |

Nothing watches git and corrects drift. This is **imperative in practice**. It becomes
true GitOps at **Phase 4 (Argo CD)** — correctly planned; don't pull it forward, it *is*
the milestone that makes "git is the source of truth" real.

## 2. Reproducibility from a fresh clone: **partial**

A cloner **cannot** rebuild `asterin` as-is. The gaps:

1. **Machine config is an overlay, not the whole thing.** `talosctl gen config` + the
   committed patch would miss non-default, machine-specific settings that exist in the
   live config but not in git — most concretely `install.disk: /dev/sdb`, plus the
   cluster identity (CA, bootstrap/secretbox tokens, service-account key).
2. **No Talos secrets bundle committed.** `.sops.yaml` is a stub
   (`REPLACE_WITH_YOUR_AGE_PUBLIC_KEY`); nothing encrypted is tracked.
3. **Apply order is prose-only.** `docs/phase-2-networking.md` has the runbook, but no
   `Makefile`/`Taskfile`/Helmfile encodes it, and the **Helm repo URLs aren't recorded
   anywhere in the repo** (they were `helm repo add`-ed on the laptop).
4. What *does* reproduce: the Phase 2 k8s manifests/values — if the operator knows the
   order and repo URLs. A fresh CA on rebuild is fine.

> Why commit (encrypted) Talos secrets at all, if a fresh CA is fine? Not to "reproduce
> the shape" — it's **disaster recovery of the same cluster identity** (re-attach without
> re-issuing every client's kubeconfig/talosconfig) and **unattended rebuild**.

## 3. Improvements — prioritized

### 🔴 Now — cheap, high-value; serves reproducibility + public-repo safety

Ordered by priority. The repo is now **PUBLIC**, which raises the stakes on the first two.

1. **Rotate the leaked Talos client certs.** Flagged in `talos/README.md` since day one,
   still outstanding — and the kubeconfig/talosconfig key material that was pasted into a
   chat now sits next to a public repo. Rotate before `asterin` is treated as permanent.
2. **Make plaintext-secret commits impossible.** On a public repo this is the #1 CI gate,
   *ahead of* schema linting. Add a GitHub Actions job running **gitleaks** on every
   push/PR, plus a check that any path matched by `.sops.yaml` is actually SOPS-encrypted
   (fail if a `sops:` block is missing). Then activate SOPS for real: `age-keygen`, put the
   public key in `.sops.yaml`, un-ignore `*.sops.yaml`.
3. **Adopt `talhelper` — make the *complete* Talos config declarative.** A committed
   `talconfig.yaml` (full desired config, including `install.disk`) + a SOPS-encrypted
   `talsecret.sops.yaml` regenerates the whole machine config deterministically. This
   closes the overlay gap in §2.1 and gives you the DR/unattended-rebuild story. Your
   `talos/patches/` overlay folds into `talconfig.yaml`.
4. **Encode the runbook as code.** A `Taskfile.yml` (or `Makefile`/Helmfile) that pins
   chart versions, records the Helm **repo URLs**, and captures the apply order, so a
   clean clone runs `task bootstrap` instead of reading prose. Cheapest single win for
   reproducibility.
5. **Add a `kustomization.yaml` per directory** (`infrastructure/cilium-lbipam/`,
   `bootstrap/cert-manager/issuers/`, `apps/…`). Lets `kubectl apply -k` work and — more
   importantly — lets Phase 4's Argo point an Application at a directory cleanly.
6. **Fix the DHCP reservation.** The control-plane endpoint `192.168.29.115:6443` is baked
   into the machine config and every kubeconfig; a changed lease breaks everything. Pin the
   reservation (roadmap Phase 0 leftover).

### 🟡 Correctly deferred to Phase 4 — already in the roadmap, don't relitigate

- **Argo CD app-of-apps** is the real "declarative-in-git + reconciled" answer, and it's
  the Phase 4 milestone. It turns every §1 "No" into "Yes": auto-sync, self-heal, prune,
  drift detection.
- **Move `helm install` → declarative Helm** (Argo `Application` with a Helm source, or
  Flux `HelmRelease`) so chart repo/version/values live in git and Renovate can bump them.
  The values files you already wrote drop straight in.

### 🟢 Later — roadmap Phase 7+ or when hardware grows

- **Renovate** for automated chart/image PRs (roadmap Phase 7) — worth wiring as soon as
  charts are declarative (Phase 4), not waiting.
- **Backups**: Talos/etcd snapshots + Velero (Phase 7).
- **In-cluster secrets**: SOPS-in-Argo (KSOPS) or sealed-secrets — pairs with Phase 4.
- **HA / multi-node**: 3-node control plane, control-plane VIP, replicated storage — only
  when a second/third node arrives (Phase 8). Not a gap today; a single learning node is
  the right call.

### Structure nits (optional)

- `apps/_test/whoami.yaml` — the `_` prefix + a test app under `apps/` is a mild smell.
  Move to a `tests/` dir, or keep it but don't let Argo (Phase 4) auto-sync it into prod.
- If a second cluster ever appears, a `clusters/asterin/` root keeps per-cluster config
  separate. Not needed now.
- The `bootstrap/` vs `infrastructure/` vs `apps/` vs `monitoring/` split is good and
  mirrors common community templates (e.g. onedr0p/cluster-template) — keep it.

## 4. The one-line mental model

Today: **"git documents what I ran."** After Phase 4: **"git decides what runs, and Argo
makes it so."** The Now-list above is what makes the *Talos half* reproducible and the
*public repo* safe in the meantime — the k8s half gets its GitOps upgrade on schedule.
