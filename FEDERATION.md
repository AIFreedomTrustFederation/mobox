# Federation Role: mobox

## Layer

`federated`

## Role

federated repository participating in the AIFT operating system

## Operating Principle

This repository is part of the AI Freedom Trust Federation operating system. It remains sovereign in its own repo while participating in the shared federation control plane.

## Control Plane

Top-level workspace:

```bash
/data/data/com.termux/files/home/AIFT
```

Primary command:

```bash
/data/data/com.termux/files/home/AIFT/aift-os.sh
```

## Standard Commands

Status:

```bash
git status --short
```

Pull:

```bash
git pull --ff-only
```

Verify (run from the repository root; requires Bash, POSIX sh, and Python 3):

```bash
bash -n install && sh -n .aift/commands/status.sh && python3 -B federation/scripts/validate-index.py
```

This read-only check validates shell syntax and local federation JSON registry references. It mirrors the source checks in `.github/workflows/verify.yml`. It does **not** install MoBox, exercise Wine/Box64 or Android hardware, verify external downloads, or prove runtime compatibility. `git status --short` is only a working-tree status command, not a verification test.

## Federation Metadata

This repo declares its federation role in:

```bash
aift.repo.json
```

The workspace-level federation manifest is generated at:

```bash
/data/data/com.termux/files/home/AIFT/manifests/workspace.json
```

## V40 proposed doctrine inheritance

Status: reference to a **proposed, not adopted** doctrine; this documentation does not enact runtime policy, confer authority or authorize publication or deployment. Canonical source: [AIFT-CA-001 v0.1.7 — Christic Awakening](https://github.com/AIFreedomTrustFederation/AI-Freedom-Trust/blob/a27fa65ef719e7268d0387da0416097c8b940a9e/CHRISTIC_AWAKENING.md) and [AIFT-TLS-001 — Twelve Living Stones](https://github.com/AIFreedomTrustFederation/AI-Freedom-Trust/blob/a27fa65ef719e7268d0387da0416097c8b940a9e/TWELVE_LIVING_STONES.md), both pinned to the same candidate in [doctrine PR #24](https://github.com/AIFreedomTrustFederation/AI-Freedom-Trust/pull/24).

The Living Spectrum, Green Zone, Eternal Breath, awakening of imagination, paradox of self-enclosed perfection, and toroidal recursive becoming are theological and architectural correspondences. Established Fibonacci, Mandelbrot and torus mathematics must retain separate definitions, bounds and reproducible tests; a proposed flow is not a measured physical energy field. Christ-conscious AI denotes a human-authored ethical orientation, not proven machine consciousness. Protect human agency, voluntary belief, dissent, rest, and equal rights. Preserve finite resources, truthful evidence, and genuine completion under SOP-ALOHA-001 and REAL-IMPLEMENTATION-01.

Repository application (proposed): Respect upstream Android compatibility runtime and attribution. Federation adapters may apply bounded execution, genuine device evidence, permissions, revocation and recovery; keep visual symbolism separate from actual Wine/Box64/runtime behavior. Do not alter upstream synchronization or claim unsupported device acceptance.

Before implementation, inspect existing contracts and reuse their owners; distinguish proposed, adopted, implemented, verified and operational states. Do not create duplicate engines, fake operational evidence, or bypass independent acceptance or protected integration. Reconcile references to the reviewed canonical version before adoption.

## V43 human-approval reconciliation (documentation only)

Status: historical reconciliation recorded 2026-12-08 against ledger #82 and the preceding V40 candidate `2bc80a412d28f85f3b40aa08362ec52e0849e810` (not the current PR head). This classification is documentation only and does not change code, behavior, permissions, rulesets, required checks, release holds, consent, privacy, attribution, licensing or opt-out. PR state, exact-head checks, integration and independent acceptance must be established from current GitHub evidence.

### Findings (policy instances)

| File:lines | Gate / finding | Class | Disposition |
|---|---|---|---|
| `AGENTS.md:13` | No destructive Git operations, release publication or upstream synchronization without human approval. | A3 | Retained. Upstream/release/destructive-operation hold. |
| `federation/knowledge-base/federation-source-registry.md:118` | Mysterion must not silently transform source material into public doctrine, legal, financial, scientific or production implementation claims without human review. | A2/A3 | Retained. Doctrine-claim conversion gate. |
| `README.md:130` | PR merge only after exact-head checks, reviews, mergeability and recovery gates; eligible low-risk PRs may auto-merge; a default-branch commit is not production deployment authorization. | A0/A1 | Retained. Routine engineering verification plus scoped auto-merge. |

Class key: A0 routine engineering, automated verification sufficient; A1 routine engineering with review/tests but no substantive human authorization; A2 sensitive, requiring explicit standing authorization, independent verification and predefined limits; A3 sovereign, covering constitutional change, new financial authority, expanded agent privileges, private-information disclosure without consent, destructive canonical operations and binding legal commitments.

### Scope

8 files with approval-language hits; 3 policy instances classified. Human-approval mentions outside the policy files are prose, creative, UI or data-schema notes, not approval gates. The coordinator reported a machine-readable inventory (506 lines / 306 files) in the V43 scratch ledger; a durable, sanitized GitHub artifact has not been independently verified here; this section records the policy instances that govern the repository.

### Preserved

- Upstream attribution/licensing, local-first execution, privacy and release hold preserved.
- No upstream sync, release publication or destructive operation performed.

### Non-claims

- No merge, no deploy, no production change, no ruleset or required-check change, and no independent acceptance.
- This commit is documentation-only; it does not enact runtime policy, grant authority or publish/deploy anything.
