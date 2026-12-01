# autumn-plugin-crossplane

Crossplane v2 plugin for [autumn-web](https://autumn-web.app) 0.11.

> **Status:** Planning and ADRs (`v0.1` Lean scope). Runtime crate implementation follows `docs/plan.md`.

- **Typed XR stores (`XrStore<T>`).** Watch Crossplane v2 native XRs (`Cluster` or `Namespaced`) and read lock-free `ArcSwap` snapshots with zero database queries.
- **Verified reconciliation policy.** Pure `src/policy.rs` mirrored in `verus/policy.rs` proves `Observe`-only write gating, `observedGeneration` readiness, and finalizer deletion safety.
- **Public `MemoryCrossplaneApi` fake.** Deterministic fault-injecting test double verified against a real `kube-apiserver` via one shared contract (`tests/common/contract.rs`).
- **Structural v2 XRD & minimal RBAC manifests.** Emit Kubernetes-structural `apiextensions.crossplane.io/v2` XRD YAML (zero `claimNames`) and least-privilege RBAC from Rust types, with byte-for-byte drift checks.
- **Health indicator and Prometheus metrics.** Report XRD `Established=True` and informer sync state on `/actuator/health` (opt-in `/ready`) with bounded metric labels.

It builds on [`kube`](https://kube.rs) 4 and `k8s-openapi` 0.28, and integrates optionally with [`autumn-plugin-kubernetes`](https://github.com/autumn-foundation/autumn-plugin-kubernetes) for shared `kube::Client` and Lease leader gating.

## Architecture

```mermaid
flowchart LR
  subgraph Pod["Autumn App"]
    CP[CrossplanePlugin] --> S["XrStore&lt;T&gt; (ArcSwap)"]
    CP --> R[Reconciler loop]
    CP --> H[Health + metrics]
    R --> P[policy.rs verified core]
    Hnd[Axum route handlers] -->|lock-free read| S
  end
  K[KubernetesPlugin Leadership] -. optional gate .-> R
  S -->|list + watch XRs| API[(CrossplaneApi / K8s API)]
  R -->|patch /status + finalizers| API
  H -->|check XRD Established| API
```

## Planned config (`[crossplane]`)

```toml
[crossplane]
enabled = true          # false: detached no-op
required = false        # true: stop startup when no cluster or XRD answers
namespace = ""          # "": pod namespace, then client default
reconcile_capability = "crossplane.reconcile"
watch_backoff_secs = 2
resync_interval_secs = 300
```

## Documentation

- [Plan (`docs/plan.md`)](docs/plan.md) — problem, Autumn footprint, brainstorming, reverse brainstorming, six thinking hats, design, and acceptance criteria (`AC1`..`AC18`).
- [ADR 0001](docs/adr/0001-crossplane-v2-native-xr-only.md) — Crossplane v2 native XRs only (no v1 Claims).
- [ADR 0002](docs/adr/0002-crossplane-api-fake-and-contract.md) — `CrossplaneApi` trait, public fake, and shared server contract.
- [ADR 0003](docs/adr/0003-verified-reconcile-and-finalizer-policy.md) — Pure verified core (`policy.rs` + Verus).
- [ADR 0004](docs/adr/0004-structural-v2-xrd-manifests-and-rbac.md) — Structural v2 XRD emission and minimal RBAC.
- [CLAUDE.md](CLAUDE.md) — repository layout, commands, and engineering rules.
