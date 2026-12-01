# Plan: `autumn-plugin-crossplane`

Style: ASD-STE100. Short sentences. Active voice.

## 1. Problem

Autumn apps on Kubernetes increasingly store declarative control-plane state as Crossplane v2 Composite Resources (XRs) instead of maintaining a separate database. Today, every app re-implements the same Kubernetes plumbing: dynamic or typed `kube` watchers, lock-free snapshot caches, XRD establishment checks, `managementPolicies` (`Observe` vs. mutate) guards, finalizer cleanup rules, `status` condition patching, least-privilege RBAC, health indicators, and Prometheus metrics.

`autumn-plugin-kubernetes` handles pod identity, Lease leader election, ConfigMaps, and Pod Events. It explicitly leaves CRD and Crossplane XR controllers out of scope (`docs/plan.md` item 9). Apps need a sibling plugin that brings Crossplane v2 XRs and XRDs into `autumn-web` with the same verified core, in-memory fake, shared server contract, and zero-cluster local dev ergonomics.

## 2. Autumn footprint (sources)

| Autumn seam | Guide | Use in this plugin |
|---|---|---|
| `Plugin` | `extensibility` | Install `CrossplanePlugin` with one `.plugin(...)` call on `AppBuilder`. |
| `AppState` extensions | `extensibility` | Expose `CrossplaneRuntime`, `XrStore<T>`, and typed `XrSnapshot<T>` handles to route handlers. |
| `PluginCapability` | `jobs` | Gate active reconciliation tasks to worker or combined roles (`crossplane.reconcile`). |
| `HealthIndicator` | `health-indicators` | Report watched XRD establishment, informer sync state, and API reachability. Health-only by default; `/ready` opt-in. |
| `MetricsSource` | `metrics-sources` | Export bounded watch, reconciliation, condition, and error counters. |
| `config_section` | `extensibility` | Declare `[crossplane]` so strict config validation accepts it. |
| `autumn-plugin-kubernetes` | sibling plugin | Optional integration: reuse `kube::Client` and gate active reconcilers on `KUBERNETES_LEADER` when both plugins are installed. |

## 3. Crates

| Crate | Why |
|---|---|
| `autumn-web` 0.11 | Plugin trait, `AppBuilder`, `AppState`, `HealthIndicator`, `MetricsSource`, background tasks. |
| `kube` 4 (`client`, `runtime`, `rustls-tls`, `ring`, `http-proxy`) | Standard CNCF Kubernetes client and watcher runtime for Rust. Matches `autumn-plugin-kubernetes`. |
| `k8s-openapi` 0.28 | Typed Kubernetes metadata, conditions, and RBAC objects. No version feature in `[dependencies]`. |
| `arc-swap` 1 | Lock-free atomic snapshot reads for `XrStore<T>` on the request hot path. |
| `serde-saphyr` | Deterministic YAML emission for XRD, Composition, and RBAC manifests. Matches `autumn-plugin-kubernetes`. |
| `schemars` 1 | Structural OpenAPI v3 schema generation from Rust XR spec types. |
| `thiserror`, `serde`, `serde_json`, `tokio`, `tokio-util`, `tracing`, `toml` | Same dependency set as other Autumn plugins. |

## 4. Brainstorming (use cases)

1. **Typed XR watch stores (`XrStore<T>`).** Watch Crossplane v2 native XRs (`apiextensions.crossplane.io/v2`) in either `Cluster` or `Namespaced` scope. Publish atomic `ArcSwap` snapshots so handlers read live state with zero database queries and zero lock contention.
2. **Verified reconciliation policy (`src/policy.rs` + `verus/policy.rs`).** Pure, formally verified rules for `managementPolicies` gating (`Observe`-only never mutates external systems), standard `Synced` / `Ready` plus custom conditions, `observedGeneration` tracking, and finalizer deletion safety.
3. **`CrossplaneApi` trait + public `MemoryCrossplaneApi` fake.** Isolate all Kubernetes API calls behind one trait. Provide a deterministic in-memory fake with fault injection, `resourceVersion` conflict checks, status-subresource separation, and finalizer deletion behavior. Verify both fake and real `kube-apiserver` against one shared contract.
4. **Status & condition patching.** Patch XR `/status` subresources safely without touching `.spec`, tracking `observedGeneration` and preserving unrelated conditions.
5. **Structural v2 XRD & RBAC manifest generation.** Emit valid `apiextensions.crossplane.io/v2` `CompositeResourceDefinition` YAML (structural OpenAPI v3, `x-kubernetes-validations` CEL rules, bounded `maxLength`/`maxItems`, zero `claimNames`), plus least-privilege `Role` / `ClusterRole` / `RoleBinding` manifests and a byte-for-byte drift check. Expose a `CrossplaneResource` trait so any crate can describe its own XR types cleanly.
6. **Starter XRD catalog (`presets` feature).** Ship four opt-in umbrella XRs under `autumn.foundation/v1alpha1` (`AutumnApp`, `HarvestShardPool`, `AutumnDatabase`, `AutumnStream`) so an Autumn app can declare its core stack and swap bare-metal, AWS, or Cloudflare Compositions without changing application code.
7. **Leader-gated active reconcilers.** Run active reconciliation loops only when the process holds leadership (via `autumn-plugin-kubernetes` `Leadership` or an injected gate), while every replica serves read-only `XrStore<T>` traffic.
8. **Health, metrics, and Events.** Report XRD establishment and initial list-watch completion on `/actuator/health` (opt-in `/ready`), export bounded Prometheus metrics, and emit redacted Kubernetes Events on reconcile transitions.
9. **Detached mode for local dev.** Default `required = false`. When no cluster is present, start detached with empty or fixture-seeded stores so local development works with zero cluster setup.
10. **Later (not in scope for v0.1):** Crossplane v2 Composition Function gRPC server (`fn.proto`), legacy Crossplane v1 Claims (`claimNames`), multi-cluster hub federation, Secret watching, admission webhook servers, and PRs adding `crossplane` features to sibling `autumn-plugin-*` repositories.

Selected scope for v0.1: items 1 to 9.

## 5. Reverse brainstorming (how to make it fail)

| How to fail | Counter-measure |
|---|---|
| An `Observe`-only XR triggers a create, update, or delete against an external system. | Pure `policy::allowed_actions` gates every external mutation on explicit `managementPolicies`. Verus proves `Observe`-only yields zero mutating actions. |
| A user runs `kubectl delete` on an active XR and orphans external resources. | Controller attaches a managed finalizer before first external mutation. Deletion blocks until cleanup verifies and removes the finalizer. Proven in Verus. |
| Status patching overwrites `.spec` or drops another controller's conditions. | Write conditions exclusively through the `/status` subresource with server-side merge or `resourceVersion` check, preserving unknown condition types. |
| Request handlers block on Kubernetes watch locks or stale Mutexes. | `XrStore<T>` swaps immutable `Arc<XrSnapshot<T>>` maps through `ArcSwap`. Readers never block writers. |
| A handler reads an empty store before initial list-watch completes. | Track `synced: bool` per watched kind. Expose `XrStore::wait_synced` and report `initializing` in health until initial list completes. |
| Two replicas run active external reconciliation at the same time. | Gate reconciler tasks behind `Leadership` (from `autumn-plugin-kubernetes`) or role capability `crossplane.reconcile`. Non-leaders serve reads only. |
| Generated XRD YAML fails Kubernetes structural schema or CEL cost budget checks. | Enforce structural OpenAPI v3 rules (no `$ref`, `$schema`, `oneOf`, `allOf`, or `additionalProperties` beside `properties`) and require explicit `maxItems` / `maxLength` on CEL-evaluated fields. Test against real `kube-apiserver` (`envtest`). |
| Generated XRD drifts from Rust spec structs. | Provide `verify_xrd_parity` byte-for-byte comparison helper for unit tests and CI. |
| Missing or unestablished XRD crashes the app on startup. | Check XRD `Established=True` condition. Fail startup only when `required = true`; otherwise report `DEGRADED` in health and retry watch with backoff. |
| Metric cardinality explodes from XR names, namespaces, or UIDs. | Metric labels use only configured XRD kind names (`group/kind`) and bounded error classes. Never label by XR name, namespace, or URL. |
| Health output or Kubernetes Events leak tokens, URLs, or PII. | Scrub error classes (`CrossplaneError::class`). Never include raw `kube` error bodies, URLs, credentials, or spec payloads in health or Events. |
| Library pins a `k8s-openapi` version feature and breaks consumer apps. | Keep `k8s-openapi` version features out of `[dependencies]`. CI checks `v1_32` through `v1_36`. |
| Fake API drifts from real `kube-apiserver` behavior (for example, `DELETE` with finalizers or status subresource writes). | Run one shared `tests/common/contract.rs` suite against both `MemoryCrossplaneApi` and real `kube-apiserver` via `scripts/envtest.sh`. |
| Local developer machine has no kubeconfig. | Default `required = false` runs detached cleanly. Misconfigured explicit `KUBECONFIG` still fails fast. |

## 6. Six thinking hats

- **White (facts):** Crossplane v2 (2.x) uses native `apiextensions.crossplane.io/v2` XRs (`Cluster` or `Namespaced`) with no `claimNames`. `autumn-web` 0.11 provides `Plugin`, `PluginCapability`, `HealthIndicator`, `MetricsSource`, and strict TOML config sections. `autumn-plugin-kubernetes` 0.4 already proves the `KubeApi` + `MemoryKubeApi` + `envtest` + Verus pattern on `kube` 4.2 and `k8s-openapi` 0.28.
- **Red (feelings):** Operators want zero-DB declarative services that never silently mutate in `Observe` mode, never drop finalizers early, and never break local dev when no cluster exists.
- **Black (risks):** `schemars` 1 emits `$schema` and `$defs`/`$ref` by default, which Kubernetes rejects in CRD/XRD OpenAPI v3 schemas. We must inline subschemas and strip unsupported keywords deterministically, then prove acceptance against real `kube-apiserver`. Also, dynamic informers for arbitrary user XR types must stay ergonomic without macro bloat.
- **Yellow (benefits):** Any Autumn app gains zero-DB Crossplane v2 state reads, verified reconciliation safety, tested XRD generation, and clean offline testing via `MemoryCrossplaneApi` with one `.plugin(CrossplanePlugin::new())` call.
- **Green (ideas):** Keep the `CrossplaneApi` trait clean so a future v0.2 crate or feature can add Crossplane v2 Composition Function gRPC (`fn.proto`) handlers on `autumn-plugin-grpc` without changing v0.1 types. Expose `CrossplaneResource` as a lightweight seam so sibling plugins (`autumn-plugin-nats`, `autumn-plugin-clickhouse`, `autumn-plugin-aletheiadb`, `autumn-plugin-otel`, `autumn-harvest`, etc.) can later opt in behind a `crossplane` Cargo feature to emit their own structural v2 XRDs and minimal RBAC (see ADR 0004).
- **Blue (process):** Spec pure policy rules in `verus/policy.rs` first. Write failing contract and unit tests. Implement modules in order (`policy`, `error`, `config`, `api`, `store`, `reconcile`, `manifest`, `health`, `metrics`, `plugin`). Verify against real `kube-apiserver` (`envtest`) and run up to three review rounds with mutation checks.

## 7. Design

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

```mermaid
stateDiagram-v2
  [*] --> Observing: managementPolicies = [Observe]
  Observing --> Observing: read-only diff (no external writes)
  [*] --> Reconciling: managementPolicies includes Create/Update
  Reconciling --> Ready: finalizer set + apply OK + read-back verified
  Ready --> Reconciling: spec generation changed
  Ready --> Deleting: metadata.deletionTimestamp set
  Reconciling --> Deleting: metadata.deletionTimestamp set
  Deleting --> Deleting: external cleanup pending (finalizer kept)
  Deleting --> [*]: cleanup verified -> remove finalizer
```

Modules:

- `policy` — pure verified rules: `managementPolicies` action gating, condition transitions, `observedGeneration`, finalizer deletion safety, and structural OpenAPI checks. Mirrored in `verus/policy.rs`.
- `error` — `CrossplaneError` with scrubbed `class()` strings for health and metrics.
- `config` — `[crossplane]` TOML config, profile files, `AUTUMN_CROSSPLANE__*` env overlay, and startup validation.
- `api` — `CrossplaneApi` trait, `KubeCrossplaneApi` (real `kube::Client`), and public `MemoryCrossplaneApi` (fake with fault injection).
- `store` — `XrStore<T>`, `XrSnapshot<T>`, and list-watch background task backed by `ArcSwap`.
- `reconcile` — `Reconciler` trait, leader-gated worker loop, finalizer lifecycle, and `/status` condition patching.
- `manifest` — `CrossplaneResource` trait, Crossplane v2 structural `CompositeResourceDefinition` YAML emitter, drift verifier, and minimal RBAC generator.
- `presets` (optional Cargo feature) — starter `autumn.foundation/v1alpha1` XRD catalog (`AutumnApp`, `HarvestShardPool`, `AutumnDatabase`, `AutumnStream`).
- `health`, `metrics` — `CrossplaneHealth` (`HealthIndicator`) and `CrossplaneMetrics` (`MetricsSource`).
- `plugin` — `CrossplanePlugin` and `CrossplaneRuntime`.

ADRs: `docs/adr/0001` to `0004`.

## 8. Acceptance criteria

- **AC1** `CrossplanePlugin` implements `autumn_web::plugin::Plugin`. One call installs it. It declares `[crossplane]`.
- **AC2** The plugin connects in cluster, via kubeconfig, or by reusing an installed `kube::Client`. With no cluster and `required = false`, it runs detached. With `required = true`, startup fails.
- **AC3** `XrStore<T>` watches both `Cluster`-scoped and `Namespaced` Crossplane v2 XRs and serves lock-free `ArcSwap` snapshots to Autumn handlers with zero database calls.
- **AC4** `XrStore<T>` tracks initial list-watch completion (`is_synced` and `wait_synced`) and recovers automatically from watch disconnects and `410 Gone` relist events.
- **AC5** `policy::allowed_actions` enforces `managementPolicies`. Verus proves that `Observe`-only policies never permit create, update, or delete actions.
- **AC6** Condition and status transitions update `Synced`, `Ready`, and custom conditions solely through `/status`, track `observedGeneration`, and preserve unrelated conditions.
- **AC7** Finalizer deletion lifecycle: active managed XRs retain their finalizer while `deletionTimestamp` is set until cleanup succeeds; Verus proves a finalizer is never removed while cleanup is unverified.
- **AC8** Reconciler loops respect `PluginCapability` (`crossplane.reconcile`) and optional `Leadership` gating so only the leader mutates external state while all replicas serve `XrStore<T>` reads.
- **AC9** XRD manifest generator emits valid `apiextensions.crossplane.io/v2` structural OpenAPI v3 YAML (no `$ref`, `$schema`, `oneOf`, `allOf`, or `additionalProperties` beside `properties`; explicit bounds on CEL fields; zero `claimNames`). A real `kube-apiserver` accepts it via server-side dry-run.
- **AC10** `verify_xrd_parity` detects any byte-level drift between generated XRD YAML and committed files.
- **AC11** RBAC manifest generator emits minimal `Role` / `ClusterRole` rules matching only configured groups, plural resources, and verbs (`get`/`list`/`watch` for read-only stores; `patch`/`update` on `/status` and finalizers only for reconcilers). Verified on real `kube-apiserver` using an impersonated ServiceAccount.
- **AC12** Health indicator `crossplane` reports API reachability, mode, XRD `Established=True` status, and informer sync state. Health-only by default; `/ready` opt-in. Output contains no URLs, tokens, or raw error text.
- **AC13** Metrics source exports watch, reconcile, condition, and error counters using bounded labels (configured `group/kind` and error class only).
- **AC14** Config supports `[crossplane]`, profile files, and `AUTUMN_CROSSPLANE__*` env overlay, rejecting invalid watch intervals, empty groups/plurals, and malformed finalizer names at startup.
- **AC15** `MemoryCrossplaneApi` is public with fault injection and passes the exact same `tests/common/contract.rs` suite as `KubeCrossplaneApi`.
- **AC16** Integration tests run against a real `kube-apiserver` + `etcd` via `scripts/envtest.sh` (no containers) covering XRD establishment, XR CRUD, status subresource isolation, finalizer deletion, watch relist, and RBAC denial.
- **AC17** `cargo fmt`, `cargo clippy --all-targets -- -D warnings` (pedantic + nursery), zero `unwrap`/`expect` in `src/`, `k8s-openapi` build matrix `1.32`..`1.36`, unit + proptest + integration tests pass, line coverage `>= 85%`, and Verus proofs pass in CI.
- **AC18** `README.md` (with compilable `no_run` doctests and `tests/doc_snippets.rs`), `CLAUDE.md`, ADRs `0001`..`0004`, `docs/ac-evidence.md`, Mermaid diagrams, and runnable examples all follow ASD-STE100.
- **AC19** Optional `presets` Cargo feature ships four starter `autumn.foundation/v1alpha1` XRDs (`AutumnApp`, `HarvestShardPool`, `AutumnDatabase`, `AutumnStream`) implementing `CrossplaneResource`, all passing structural schema validation and real `kube-apiserver` server-side dry-run.
