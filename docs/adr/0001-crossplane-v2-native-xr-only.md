# ADR 0001: Crossplane v2 native XRs only (no v1 Claims)

- Status: Accepted
- Date: 2026-11-30

## Context

Crossplane v1 used cluster-scoped Composite Resources (XRs) paired with namespace-scoped Claims (`claimNames`), requiring two CRDs and bidirectional mirroring per resource type. Crossplane v2 (`apiextensions.crossplane.io/v2`) introduces native namespaced and cluster-scoped XRs with no `claimNames`.

## Options

1. **Support both Crossplane v1 Claims and v2 native XRs.**
2. **Support Crossplane v2 native XRs only (`apiextensions.crossplane.io/v2`, `Cluster` and `Namespaced` scope, zero `claimNames`).**

## Decision

Option 2.

## Reasons

- Native v2 XRs remove Claim-to-XR duplication, half the CRD count, and eliminate sync races between Claim status and XR status.
- Both `Cluster` scope (for singleton trust anchors and cluster policy) and `Namespaced` scope (for tenant and workload resources) work through one `XrStore<T>` abstraction.
- Supporting v1 `claimNames` adds schema branching, dual RBAC generation, and extra contract tests for a deprecated model.

## Results

- Good: smaller API surface, simpler RBAC, cleaner `CrossplaneApi` contract, and direct alignment with Crossplane 2.x clusters.
- Bad: apps stuck on Crossplane v1 Claims cannot use the v0.1 XRD generator without upgrading to Crossplane v2.
