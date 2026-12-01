# ADR 0002: `CrossplaneApi` trait, a public fake, and one contract

- Status: Accepted
- Date: 2026-11-30

## Context

Crossplane controllers and XR stores fail in subtle ways: watch disconnects, `410 Gone` relists, `409 Conflict` on stale `resourceVersion`, accidental spec overwrites during status updates, and `DELETE` calls while finalizers remain attached. Testing these cases against a live cluster is slow and non-deterministic. An untested fake can drift from real `kube-apiserver` semantics.

## Options

1. **Call `kube::Api<DynamicObject>` directly from store and reconciler code; test only against kind.**
2. **Isolate all Kubernetes calls behind `CrossplaneApi` (`src/api/`), ship a public `MemoryCrossplaneApi` fake with fault injection, and verify both against one shared contract suite on a real `kube-apiserver` (`envtest`).**

## Decision

Option 2. Matches `autumn-plugin-kubernetes` ADR 0002.

## Reasons

- Consumer Autumn apps get a fast, deterministic, zero-cluster test double (`MemoryCrossplaneApi`) to test their handlers and reconcilers with `#[tokio::test(start_paused = true)]`.
- Fault injection (API outage, latency, `403 Forbidden`, `409 Conflict`, `410 Gone` watch reset) exercises error recovery deterministically.
- Running `tests/common/contract.rs` against both `MemoryCrossplaneApi` and `scripts/envtest.sh` (`etcd` + `kube-apiserver`, no containers) prevents fake drift on status subresources, finalizer deletion, and `resourceVersion` conflicts.

## Results

- Good: deterministic offline tests, no container runtime needed in CI, and high confidence that fake semantics match Kubernetes.
- Bad: `envtest` runs no Crossplane controller pod, so tests validate CRD/XRD schemas and XR API semantics directly rather than running Crossplane Composition pipelines.
