# Federation Network V46 — repository integration

Status: documentation candidate only; no implementation, deployment, governance change or acceptance implied. Canonical infrastructure design: [V46 architecture (pinned)](https://github.com/AIFreedomTrustFederation/VPS/blob/d2a0b03fc21d631eb5a93170c9842f69fe441576/docs/federation-network-architecture.md). Coordination: [ledger #82](https://github.com/AIFreedomTrustFederation/www.aifreedomtrust.com/issues/82). Existing V45 authority, protected integration and release holds remain binding.

## Existing evidence

Main README identifies upstream Termux/Wine/Box64 environment; preserve upstream attribution and licenses. This is not proof of AIFT node management or hardened remote workload isolation.

## Repository responsibility and next acceptance

Provide optional, permission-scoped mobile management and app access to existing VPS/AIFT-OS node services. Expose enrollment, role permissions, health, resources, battery/thermal/storage limits, explicit stop, drain, revocation and offline status. No root or system-wide process-limit changes by default; no arbitrary remote code or public relays. P1/P7 physical Android acceptance and accessibility tests required. This technical note does not alter V40 doctrine proposal.

## Integration requirements

Use existing interfaces and avoid competing orchestration, identity or storage services. Signed scoped grants; least privilege; finite resource ceilings; independent acceptance at exact commit; negative tests; real physical-node proof before claiming distributed operation. No secrets, personal data or private topology in public evidence. Spending, incentives and reserved release decisions remain A3. No new PR or deploy authorized. Reconcile this note against the current branch before integration. Existing PR checks and reviews must be refreshed at the new head. Rollback: revert this documentation-only commit using the normal protected workflow.
