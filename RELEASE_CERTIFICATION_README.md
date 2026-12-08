# Release certification — DLT-RELEASE-CERT-v1

Owner-directed standard, 8 December 2026. Read [canonical immutable standard](https://github.com/karanzing1992/engagement-core/blob/71424c7c29f92aee4b91444354cb80e269620542/docs/RELEASE_CERTIFICATION_STANDARD_V1.md) before release planning. If inaccessible, use the local minimum below and request authorized access; do not share credentials.

- Risk R0 docs/cosmetic: targeted validation; R1 UI/minor: affected tests and smoke; R2 feature/API: regression, integration and staging E2E; R3 auth/data/migration: independent security/hosted/recovery review; R4 shared critical infrastructure: R3 plus recovery rehearsal, controlled rollout and live certification. Highest relevant risk and existing stricter requirements apply.
- Freeze candidate and acceptance graph; verify independent work in parallel on existing scoped runners; consolidate receipts; one independent review then delta-only; existing protected admission; controlled rollout; live readback and Master closure.
- Reuse only verified unchanged component/dependency/realm/environment/toolchain/policy fingerprints and fresh authentic receipts. Changed inputs invalidate affected dependency graph. Candidate-bound approvals remain candidate-specific. Never promote a synthetic result or REUSE_CANDIDATE into actual PASS.
- Preserve independent and owner authority, all active holds, tenant isolation, approved access, backups, rollback and bounded retries. No new paid tools, blanket authorization, automatic release, repeated refused operation or expanded monitoring enrollment. Report exact blockers. Measure reuse, retest duplication, review cycles, blocked time and scope drift.
- Shared planner is source-review-only; no deployment authority. Adopt by approved project-specific integration, never by bypassing existing release gates. Current branch is reviewable source distribution; default-branch merge and runtime acknowledgement are separate.

## Project profile
Website/booking UX, data isolation, responsive and staging E2E; protect guest information.
