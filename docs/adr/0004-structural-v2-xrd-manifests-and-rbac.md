# ADR 0004: Structural Crossplane v2 XRD emission and minimal RBAC manifests

- Status: Accepted
- Date: 2026-11-30

## Context

Hand-written Crossplane XRD YAML drifts from Rust domain types and frequently fails Kubernetes admission due to non-structural OpenAPI v3 constructs (`$ref`, `$schema`, `oneOf`, `allOf`, `additionalProperties` beside `properties`) or unbounded arrays inside CEL `x-kubernetes-validations` rules.

## Options

1. **Require users to hand-maintain XRD YAML and RBAC outside Rust.**
2. **Generate structural `apiextensions.crossplane.io/v2` XRD YAML from Rust `schemars` types, validate structural rules in code, provide a byte-for-byte parity checker, and emit minimal RBAC from plugin config.**

## Decision

Option 2. Matches `autumn-plugin-kubernetes` ADR 0003.

## Reasons

- Generating XRD YAML from the same Rust structs watched by `XrStore<T>` eliminates schema drift.
- Inlining subschemas, stripping `$schema` and titles, and failing closed on unsupported OpenAPI junctors or unbounded CEL lists catches Kubernetes admission errors in unit tests before any cluster apply.
- Generating least-privilege `Role` / `ClusterRole` YAML directly from `[crossplane]` config guarantees read-only apps receive only `get`/`list`/`watch` and never receive mutating verbs on `.spec`.

## Results

- Good: single source of truth for XR schemas and RBAC; verified against real `kube-apiserver` dry-run and impersonated ServiceAccount checks in `envtest`.
- Bad: Rust spec types used for XRD generation must avoid enum encodings that produce `oneOf` or `anyOf` schemas unless explicitly flattened.

## Ecosystem seam (proposed)

The `manifest` module exposes a small `CrossplaneResource` trait alongside an opt-in `presets` feature containing four starter `autumn.foundation/v1alpha1` XRDs (`AutumnApp`, `HarvestShardPool`, `AutumnDatabase`, `AutumnStream`).

Sibling Foundation plugins (`autumn-plugin-nats`, `autumn-plugin-clickhouse`, `autumn-plugin-aletheiadb`, `autumn-plugin-cloudflare`, `autumn-plugin-otel`, `autumn-plugin-agent`, `autumn-harvest`, and SaaS connectors) can later implement `CrossplaneResource` behind an opt-in `crossplane` Cargo feature so each plugin owns its own structural v2 XRD and minimal RBAC without coupling `autumn-plugin-crossplane` to downstream plugin crates.
