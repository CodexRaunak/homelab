# talos/ — cluster `asterin`

Machine configs and client credentials for the single-node Talos cluster.

| File | What it is | Tracked in git? |
|------|-----------|-----------------|
| `controlplane.yaml` | Control-plane machine config (embeds cluster CA keys, bootstrap token) | ❌ gitignored — **plaintext secrets** |
| `worker.yaml` | Worker machine config | ❌ gitignored |
| `talosconfig` | `talosctl` client credentials (mTLS certs) | ❌ gitignored |
| `kubeconfig` | `kubectl` client credentials | ❌ gitignored |
| `_backups/` | Stray earlier copies pulled in from `~` | ❌ gitignored |

The active configs the tools actually read still live at `~/.talos/config` and
`~/.kube/config` — the copies here are the source-of-truth machine configs to
version. They are **not** tracked yet because they hold plaintext secrets.

## Cluster facts

- Cluster: `asterin` · node `talos-1b9-bgw` · Kubernetes **v1.36.2**
- Node IP: `192.168.29.115` (DHCP — reservation still pending)
- Endpoint / node: `192.168.29.115:6443`

## Before this is a long-lived cluster — two open security items

1. **Regenerate the leaked client certs.** talosconfig/kubeconfig key material
   was pasted into a chat during first boot (base64 ≠ encryption). Rotate the
   Talos client certs before treating `asterin` as permanent.
2. **Encrypt these configs so they can go into git.** Install `sops` + `age`,
   fill in `.sops.yaml` with your age public key, then
   `sops --encrypt --in-place` the machine configs and un-ignore them.

## Common ops loop

```sh
talosctl --nodes 192.168.29.115 dashboard      # live TUI
talosctl --nodes 192.168.29.115 services       # OS-level services
talosctl --nodes 192.168.29.115 logs kubelet   # cross the layer boundary
kubectl get nodes                              # Kubernetes side
```
