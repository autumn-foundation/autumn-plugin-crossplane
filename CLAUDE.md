# CLAUDE.md

Crossplane v2 plugin for autumn-web 0.11. Style for all docs and comments: ASD-STE100.

## Layout

| Path | Contents |
|---|---|
| `src/policy.rs` | Verified core: `managementPolicies` gating, condition transitions, `observedGeneration`, finalizer deletion rules. Pure. |
| `verus/policy.rs` | Verus spec and proofs for `src/policy.rs`. Keep both in step. |
| `src/api/` | `CrossplaneApi` trait, `KubeCrossplaneApi` (`kube`), `MemoryCrossplaneApi` (fake). |
| `src/config.rs` | `[crossplane]` config, profile files, `AUTUMN_CROSSPLANE__*` env. |
| `src/error.rs` | `CrossplaneError` and scrubbed `class()` strings. |
| `src/store.rs` | `XrStore<T>`, `XrSnapshot<T>`, and list-watch task (`ArcSwap`). |
| `src/reconcile.rs` | `Reconciler` trait, leader-gated loop, finalizers, `/status` patching. |
| `src/manifest.rs` | `CrossplaneResource` trait, structural v2 XRD YAML emitter, drift verifier, minimal RBAC generator. |
| `src/presets/` | Opt-in `presets` feature: starter `autumn.foundation/v1alpha1` XRDs (`AutumnApp`, `HarvestShardPool`, `AutumnDatabase`, `AutumnStream`). |
| `src/health.rs`, `src/metrics.rs` | Actuator health and Prometheus metrics. |
| `src/plugin.rs` | `CrossplanePlugin`, `CrossplaneRuntime`. |
| `tests/` | `policy.rs`, `store.rs`, `reconcile.rs`, `manifest.rs`, `plugin.rs`, `contract.rs` (fake), `apiserver.rs` (real server), `doc_snippets.rs`. `common/contract.rs`: one contract for all `CrossplaneApi`s. |
| `scripts/envtest.sh` | Starts `etcd` and `kube-apiserver`. No containers. |
| `docs/` | `plan.md`, `ac-evidence.md`, ADRs `0001`..`0004`. |

## Commands

```bash
git config core.hooksPath .githooks   # pre-commit: fmt, clippy, test
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
# Real API server:
scripts/envtest.sh start              # prints export KUBE_IT_DIR=...
KUBE_IT_DIR=$PWD/target/envtest cargo test --test apiserver
scripts/envtest.sh stop
cargo build --examples
KUBE_IT_DIR=$PWD/target/envtest cargo llvm-cov --all-targets --fail-under-lines 85 --summary-only
verus verus/policy.rs
K8S_OPENAPI_ENABLED_VERSION=1.32 cargo check --lib   # each of 1.32..1.36
```

## Rules

- README Rust snippets are doctests. Make them compile; use `no_run`, not `ignore`.
  `tests/doc_snippets.rs` checks the TOML snippets and the version pins in the docs.
- Write the test first. See it fail. Then write the code.
- A change to `src/policy.rs` needs the same change in `verus/policy.rs`. Run Verus.
- Only `src/api/` calls Kubernetes. Other code uses `CrossplaneApi`.
- `MemoryCrossplaneApi` must pass `tests/common/contract.rs`. Add every new rule there first, and verify it on the real server.
- Do not turn on a `k8s-openapi` version feature in `[dependencies]`. Only in `[dev-dependencies]` and opt-in `latest` for apps.
- The library must build on `k8s-openapi` `v1_32` through `v1_36`.
- Metric labels use configured `group/kind` and error class only. Never an XR name, namespace, UID, or URL.
- Health output and Kubernetes Events contain no URLs, tokens, PII, or raw error text. Use `CrossplaneError::class`.
- No `unwrap` or `expect` in `src/` outside tests.
- `Observe`-only policies must never trigger external mutations. Never remove a managed finalizer before cleanup verifies.
- Time in tests: `#[tokio::test(start_paused = true)]`.
