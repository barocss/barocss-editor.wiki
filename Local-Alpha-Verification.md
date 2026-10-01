# Local alpha verification and execution queue

Updated: 2026-10-01. Status: **incomplete; external alpha is not approved or deployed**. The acceptance tracker remains [#322](https://github.com/barocss/barocss-editor/issues/322). This page records inspected local evidence and current owner decisions; it does not replace any original product or release criterion.

## Operating decision

Development and serial integration use local Git until final release. GitHub holds Issues, Wiki and Discussions. Normal Issue work does not create remote code PRs or push product branches. Local development is integrated into the designated local `develop`; `main` remains the release baseline. Final release still requires the established protected PR, CI, security and approval gates.

Planner owns priorities, deduplicated new goal-aligned Issues, acceptance, Wiki/Discussion and release evidence. It maintains a small actionable queue without waiting for another owner request to identify missing work in the established goal. Splitting a tracker assigns implementation exclusively to its child and preserves the parent's original acceptance.

Execute owns one assigned Issue at a time: exact-baseline feature branch, implementation, focused verification, required `.nvmrc` Node/pnpm preflight, local commit, serial integration and affected integration verification. Author and committer are `easylogic <cyberuls@gmail.com>`. Valid unchanged-code evidence can be reused; tests expand when changed shared boundaries or release scope justify it.

The separate Review Work is retired from the current local workflow. Historical PR/Review/specialist instructions below or in older Issues do not create a current gate. Required tests and final-release protection remain. A task that actually stops before completion is resumed through its existing assignment after reconciling its live process/session handles. An observation timeout alone is not a reason to duplicate a run.

## Inspected Note milestones

These commits are **local-only development identities**, not published GitHub release tags or a designated release candidate.

### Durable save recovery

[#357](https://github.com/barocss/barocss-editor/issues/357) candidate `709de311d8f7d4d15c6ac42b7a350a02d47a3068` was integrated at local `develop` `2a7f9de6976987c28a11a9d8dd29ed2f19b9d4e9`.

The inspected exact integrated evidence is focused units16/16, mocked desktop auth/Note41/41 and real OIDC/API/private PostgreSQL4/4. Final candidate preflight exited0 under Node22.22.0/pnpm8.15.0. This milestone provides independent scoped drafts, deliberate recovery selection, fixed original request/body/key across reload, fresh permission checks and last-input protection when local storage fails.

Four real cases cover login/roles, account entry, one writer with a viewer and Note save/reopen. They do not prove two writers, full process restart or all fault/privacy schedules.

### Explicit local-to-server C-copy

Candidate `efcc775d1e06e2e2cb8d031341fd7d81c7977f3b` was integrated at local `develop` `cb3f8cc7e3f0d3994b519535b3328522635b8f1a`. Candidate and integration trees are identical; the integration checkout was clean at the audit.

Final candidate preflight exited0. Exact integrated focused units17/17, affected mocked desktop copy/recovery/account13/13 and real PostgreSQL Note/save/copy2/2 passed. Structured source selection retains the whole local IndexedDB row, uses new server document/page IDs and transforms self-reference, confirms through same-account server readback and shows residual source/request locations. No automatic local library upload or source deletion occurs.

The real structured fixture checks paragraph/self-reference/codeBlock. Mocked before/after-commit retry cases are useful evidence for request lineage, but do not count as real fault injection. Native full-schema and real matrix requirements remain. Runbooks in the integrated source are `docs/verification/note-durable-recovery-357.md` and `docs/verification/note-local-copy-357.md`.

## Active original acceptance

Execute continues **#357**, on the next isolated real-recovery matrix based on `cb3f8cc7`. Its test-private PostgreSQL lifetime must survive real API/browser OS-process restarts. A new tab, browser context or fresh database is insufficient proof.

The remaining evidence includes two actual writers and stale revision recovery; real viewer/cross-tenant request denials and unchanged effects; UI/API/DB canonical content, structure, head, revision and hashes; real request loss/acknowledgement loss, DB/network outage and one receipt/effect; immediate latest-input recovery and storage quota handling; migration destination failure/retry with unchanged originals; same-profile account A→B→A and stale callback isolation; exact locally integrated verification and reproducible preparation/start/stop.

The opt-in private Unix test controls preserve the test DB and use actual API children. They do not add product HTTP control routes. A draft harness or partially progressed matrix is not a passed test. Required matrix runs must actually enable the protected control descriptor and synthetic-account fixture; a smoke run that skips the matrix is not matrix acceptance.

Only test-owned synthetic data/services may be changed. Shared PostgreSQL, existing IdP accounts and customer data are not test targets. Tokens, passwords and protected fixture contents are not published in this Wiki, Issues or logs.

Physical local originals/drafts remain unencrypted. Account UI gating and a permission notice do not provide device confidentiality. Automatic retention/deletion and external shared-device support remain separate unresolved privacy/release decisions. Do not silently delete original data or redefine these limits as solved.

## Executable queue

Finish #357's full acceptance first. Then evaluate each child against the exact current local integration and actual dependencies:

1. [#405 Word snapshot workspace, save and recovery](https://github.com/barocss/barocss-editor/issues/405). Parent [#371](https://github.com/barocss/barocss-editor/issues/371) retains Word collaboration acceptance.
2. [#406 Slides snapshot workspace, save and recovery](https://github.com/barocss/barocss-editor/issues/406), after #405. Parent [#372](https://github.com/barocss/barocss-editor/issues/372) retains deck collaboration acceptance.
3. [#407 Site snapshot workspace and nested-content flush/recovery](https://github.com/barocss/barocss-editor/issues/407), after #406/#405. Parent [#373](https://github.com/barocss/barocss-editor/issues/373) retains Site collaboration acceptance.
4. [#408 tenant member directory identification/provenance](https://github.com/barocss/barocss-editor/issues/408), the separately scoped admin foundation required by [#377](https://github.com/barocss/barocss-editor/issues/377) and consumed by [#378](https://github.com/barocss/barocss-editor/issues/378). UUID-only identification does not authorize a human-targeted role-change UI. The bounded directory label is a company-approved label, not proof of legal identity or verified email; authorization stays with the verified identity and current membership.

Existing [#331](https://github.com/barocss/barocss-editor/issues/331), [#332](https://github.com/barocss/barocss-editor/issues/332) and [#343](https://github.com/barocss/barocss-editor/issues/343) are bounded core/UI fallbacks or later release cleanup. Their retained old group fixes differ from the current integration; branch existence or old isolated passes cannot close them. No parallel active assignment is created.

## Goal and release boundary

Yorkie upstream/parser work remains paused under the owner direction. Snapshot persistence can progress while it is paused, but is not realtime collaboration. [#366](https://github.com/barocss/barocss-editor/issues/366), [#367](https://github.com/barocss/barocss-editor/issues/367), [#368](https://github.com/barocss/barocss-editor/issues/368) and all four product collaboration parents keep their original requirements. Preserve all existing Note features and supported native content; a plain-text-only diagnostic does not satisfy alpha.

External alpha still requires actual local PostgreSQL/API/product UI/Yorkie integration and two authorized users for Note, Word, Slides and Site, including convergence, reconnect/restart, actor-safe undo, current ACL/revocation and protection against stale snapshot overwrite. Company admin and whole-service operator requirements remain separate. A liveness response or SDK demo does not prove the stack ready; current readiness, installation/recovery, privacy and final release evidence must be validated within their existing scope.

Close an Issue only after its own acceptance passes on a local integrated commit, recording exact local SHAs and verification. Keep partial foundations, full product parents and #322 open for their remaining requirements. Do not infer release/deployment authorization from local test success or this page.
