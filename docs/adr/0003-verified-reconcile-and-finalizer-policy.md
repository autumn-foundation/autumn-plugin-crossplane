# ADR 0003: Pure verified core for `managementPolicies`, conditions, and finalizers

- Status: Accepted
- Date: 2026-11-30

## Context

The highest-risk bugs in a Crossplane control plane are silent mutations during `Observe`-only rollouts, premature deletion of an XR before external resources are cleaned up, and stale `Ready=True` status after a `.spec` generation bump.

## Options

1. **Encode `managementPolicies`, condition transitions, and finalizer checks inline in async reconciler code.**
2. **Place all decision rules in a pure `src/policy.rs` module mirrored in `verus/policy.rs`, checked by Verus proofs in CI and `proptest` in unit tests.**

## Decision

Option 2. Matches `autumn-plugin-kubernetes` ADR 0001.

## Reasons

- Pure decision functions (`allowed_actions`, `next_finalizer_action`, `evaluate_readiness`, `needs_reconcile`) have small state spaces that fit Verus cleanly.
- Verus proves three invariants unconditionally across all inputs:
  1. `lemma_observe_never_mutates`: an `Observe`-only policy never permits create, update, or delete actions.
  2. `lemma_finalizer_blocks_unverified_delete`: a deleting XR never drops its managed finalizer unless external cleanup verification succeeded.
  3. `lemma_ready_requires_current_generation`: an XR is never reported `Ready=True` for an `observedGeneration` behind `metadata.generation`.
- Async runtime code in `src/reconcile.rs` becomes thin plumbing around proven decisions.

## Results

- Good: safety properties are machine-checked on every PR; property tests keep the runtime copy in lockstep with `verus/policy.rs`.
- Bad: every change to `src/policy.rs` requires updating `verus/policy.rs` and running Verus.
