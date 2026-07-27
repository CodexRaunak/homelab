# Phase 6 (partial) — Kyverno policy engine (audit stage)

> Implemented 2026-07-26 on cluster `asterin`, pulled forward from Phase 6 for learning.
> Scope: **Kyverno only, audit stage** (validate policies report-only; mutate/generate act
> in an opt-in demo namespace). Trivy, Falco, and TaskHub egress NetworkPolicies remain
> in Phase 6 for later — and a second pass to watch **TaskHub** pass these reports waits
> until it lands in Phase 4, so this phase is not fully closed.

## What's running now

| Piece | Choice | Detail |
|-------|--------|--------|
| Engine | **Kyverno v1.18.2** (chart 3.8.2) | 4 controllers (admission/background/reports/cleanup), 1 replica each (single node) |
| Policies | 7 ClusterPolicies | 4 validate (Audit), 2 mutate, 1 generate |
| Scoping | **allowlist by namespace label** | only namespaces with `kyverno-policy=enabled` |
| Safety | `failureAction: Audit` + `failurePolicy: Ignore` | report-only, and fail-open if the webhook is down |

Reproduce:
1. `helm upgrade --install kyverno kyverno/kyverno --version 3.8.2 -n kyverno --create-namespace -f bootstrap/kyverno/values.yaml`
2. `kubectl apply -k infrastructure/kyverno-policies/`

## Why these choices (the crux)

- **Allowlist, not denylist.** Kyverno's default webhook only excludes `kube-system` /
  `kube-public` / `kube-node-lease` — **not** cert-manager, ingress-nginx, local-path-storage,
  cilium-secrets. Enforcing cluster-wide-minus-exclusions would rot silently as new platform
  components are added, and would break them on their next recreate. So every policy is scoped
  to `namespaceSelector: kyverno-policy=enabled` — platform namespaces are safe *by default*.
- **Audit before Enforce, and Enforce is a delayed foot-gun.** Flipping to Enforce does **not**
  touch running pods — it blocks the *next admission* (create/update). On a single node that
  reboots often, a too-broad Enforce policy breaks Cilium/ingress/local-path the next time
  they're recreated. Same failure shape as the CA-rotation incident. Enforce is deliberately
  **not** done in this pass.
- **`failurePolicy: Ignore`.** An admission controller is in the API hot path; on a one-node
  cluster a Kyverno outage with `failurePolicy: Fail` would freeze admission for matching
  resources. Fail-open is the right single-node default while learning.
- **Kyverno extends PSA, doesn't replace it.** The cluster already *enforces* the PSA
  `baseline` profile. Kyverno's value is what PSA can't do: **registry allowlists, require
  resource limits, mutation, and generation** — plus auditing the gap to `restricted`.

## The three policy types, demonstrated

- **generate** — labelling a namespace `kyverno-policy=enabled` made Kyverno auto-create a
  `default-deny-ingress` NetworkPolicy inside it (stamped `managed-by: kyverno`,
  `synchronize: true` re-creates it if deleted).
- **mutate** — a bare `nginx:latest` pod (no securityContext, no resources) came out with
  `securityContext.seccompProfile: RuntimeDefault`, container `allowPrivilegeEscalation: false`,
  and `resources` (25m/64Mi req, 128Mi mem limit) — none of which we set.
- **validate (Audit)** — the same pod produced a PolicyReport: **PASS 4 / FAIL 3**.

## The key lesson: admission order is mutate → validate

The bad pod **passed** `require-requests-limits` — because `add-default-resources` (mutate)
ran **first** and injected the resources, so the validate rule saw the already-fixed pod. It
**failed** `disallow-latest-tag`, `restrict-image-registries`, and `pod-security-restricted`
(needs `drop: ALL` + `runAsNonRoot`, the gap beyond baseline). Mutation fixes what it can;
validation reports the rest.

## Gotchas learned

- **Kyverno API moved (v1.18):** `spec.validationFailureAction` is deprecated — use per-rule
  `spec.rules[].validate.failureAction: Audit|Enforce`.
- **Mutate `+()` anchor placement matters.** `+(securityContext): {seccompProfile: …}` (wrap
  the whole block) did **not** inject seccomp; `securityContext: { +(seccompProfile): … }` (put
  `+()` on the leaf) did. Anchor the field you're conditionally adding, not its parent.
- **Registry allowlist checks the literal image string.** A short name like `nginx:latest`
  fails `docker.io/*` even though docker resolves it to `docker.io/library/nginx` — images must
  be fully qualified. Good audit signal, but know it flags short names.
- **mutate/generate have no Audit mode** — they act by design. Only *validate* has Audit/Enforce.
  That's why they're scoped to an opt-in namespace even in the "audit" pass.

## Update — image verification + scheduled cleanup (the other 2 policy types)

Added the remaining two Kyverno capabilities (`infrastructure/kyverno-policies/`):

- **`verify-image-signatures`** (`verifyImages`) — verifies a container image's cosign/Sigstore
  signature *at admission* (supply-chain security). Audit + allowlist-scoped; `mutateDigest:false`
  keeps it report-only. Demoed: an unsigned `busybox` → PolicyReport `fail` ("no signatures found").
  Gotchas: runs at admission only (`background:false`), needs registry + `rekor.sigstore.dev`
  egress, bumped `webhookTimeoutSeconds`.
- **`cleanup-labeled-demo-pods`** (`ClusterCleanupPolicy`) — the cleanup-controller deletes matched
  resources on a cron. **Double opt-in** (namespace label `kyverno-policy=enabled` AND pod label
  `cleanup=demo`). Demoed: a labelled pod auto-deleted in ~84s; an unlabelled one survived.
  Gotcha: the cleanup-controller has **no delete RBAC by default** — grant it via a ClusterRole
  labelled `rbac.kyverno.io/aggregate-to-cleanup-controller: "true"` (included in `cleanup-policy.yaml`).

Both use the classic CRDs for consistency; v1.18 also ships CEL-based `ImageValidatingPolicy` /
`DeletingPolicy` successors.

## Next (to close Phase 6 later)

- Flip validate policies to **Enforce** — but first prove exclusions by recreating a platform
  pod / rebooting with policies scoped, then flip only the opted-in namespaces.
- Trivy (CI image + IaC scanning, trivy-operator), Falco (runtime), and TaskHub egress
  NetworkPolicies verified in Hubble.
- Re-run these reports against **TaskHub** (Phase 4) — the roadmap's "watch it already pass".
