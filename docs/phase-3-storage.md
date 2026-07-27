# Phase 3 — Storage (what I built, what broke, what I learned)

> Implemented 2026-07-22 on cluster `asterin` (Talos v1.13.5, single node, one 256 GB
> SSD). Goal: dynamic PersistentVolumes on bare metal for Postgres + uploads.

## What's running now

| Piece | Choice | Detail |
|-------|--------|--------|
| Provisioner | **Rancher local-path-provisioner v0.0.31** | external provisioner (`rancher.io/local-path`), *not* a CSI driver |
| StorageClass | **`local-path` (default)** | `Delete` reclaim, `WaitForFirstConsumer`, no volume expansion |
| Backing path | **`/var/local-path-provisioner`** | directories on the 254 GB EPHEMERAL partition (`sda4`) |
| Talos glue | **kubelet `extraMounts`** | bind-mounts that path into the kubelet with `rshared` so hostPath propagates |

Reproduce (manifests are the source of truth):

1. `talosctl -n 192.168.29.115 patch mc --mode=auto -p @talos/patches/phase3-local-path-storage.yaml`
2. Verify the mount is live: `talosctl -n 192.168.29.115 list /var/local-path-provisioner` (dir should exist) and `talosctl service kubelet` HEALTH `OK`.
3. `kubectl apply -k infrastructure/local-path-provisioner/`

## Decisions (as-built)

- **`extraMounts`, not the modern `UserVolumeConfig`.** Current Talos docs prefer a
  UserVolume mounted at `/var/mnt/<name>` — but that carves a *new partition* and needs
  free disk or a non-system disk. This node's single SSD is fully allocated to EPHEMERAL
  (`sda4`, 254 GB), so there's nothing to carve. Bind-mounting an existing `/var` path is
  the correct fallback and needs no free space.
- **Path on EPHEMERAL `/var`.** Writable and survives reboots. ⚠️ **But EPHEMERAL is wiped
  by `talosctl reset` / a reinstall** — so local-path PVs are *not* durable across a node
  rebuild. Fine for a learning cluster; the real durability story is Phase 7 backups
  (CloudNativePG → S3) and, at multi-node, replicated storage (Longhorn).
- **`Delete` reclaim, default SC.** Matches cloud defaults; TaskHub's Postgres PVC (Phase 4)
  will bind here with no `storageClassName` set.

## What broke / what I learned

- **Changing kubelet `extraMounts` restarts the kubelet.** Right after the patch,
  `talosctl service kubelet` showed `Preparing` / `HEALTH Fail` / "service not running" —
  alarming, but it's Talos recreating the kubelet with the new mount. It went back to
  `OK` within ~5s. `--mode=auto` applied it *without a full node reboot*.
- **Talos auto-creates the bind-mount source directory.** Before the patch,
  `/var/local-path-provisioner` didn't exist; after the kubelet came back, `talosctl list`
  showed it. So no manual `mkdir` (which Talos has no shell for anyway) was needed.
- **`talosctl get mounts` does NOT show kubelet bind-mounts.** It lists OS partitions
  (EPHEMERAL, STATE, …), not the kubelet container's internal mounts — so it's the wrong
  tool to confirm the mount. The right proof is at the data layer (below).
- **Prove hostPath propagation at the node, not just the pod.** A pod writing to its PVC
  and surviving a restart can pass even if host propagation is wrong (kubelet-namespace
  state). The real check: `talosctl read /var/local-path-provisioner/<pv>/hello.txt`
  returned the exact bytes the pod wrote — that's `rshared` actually working host↔kubelet.
- **`WaitForFirstConsumer` → a `Pending` PVC is correct, not broken.** The PV isn't
  provisioned until a pod that mounts it is scheduled. Don't debug a Pending PVC that has
  no consumer.
- **No online volume expansion.** `allowVolumeExpansion: false` — local-path/hostPath
  can't grow a volume in place. You learn the *concept* here by its absence; real CSI
  drivers (Longhorn, cloud EBS) are where expansion becomes real.
- **`Delete` reclaim is async via a helper pod.** Deleting the PVC left the PV `Released`
  briefly while local-path spawned a `helper-pod-delete-…` that `rm`'d the node directory;
  only then was the PV removed. Checking one second after `kubectl delete pvc` shows it
  "still there" — it isn't stuck, it's the teardown pod spinning up.

## Verified end-to-end

PVC (`Pending` → `Bound` on consumer) → pod wrote `/data/hello.txt` → `talosctl read`
confirmed the file on `sda4` → volume re-attached across a pod recreate → `kubectl delete
pvc` triggered the helper pod → node dir gone → PV auto-deleted. Full lifecycle green.

## Open threads for later

- **Durability:** EPHEMERAL is wiped on reset/reinstall — Phase 7 (CloudNativePG backups)
  is what makes Postgres data survivable.
- **Multi-node:** local-path pins a PV to the node that created it (RWO, node-affinity). A
  second node makes **Longhorn/OpenEBS** (replicated, CSI, expandable) the interesting
  upgrade — the roadmap's Phase 3 "later".
- **CSI vs this:** local-path is an *external provisioner*, not a CSI driver — no
  snapshots, no expansion, no topology beyond node affinity. Good first StorageClass;
  its limitations are the reason CSI exists.
