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

## Completed Note snapshot acceptance and current Word work

Execute's **#357** recovery matrix candidate `e499df5368b0c49ff56862c6d9d1b7ca7ee46fbd` was integrated at `d30a6be23ca62c62d0f5ee94dec58796166ea15e`. Required preflight0, existing real smoke2/2 and exact integrated recovery/privacy/input4/4 passed with no skips. The unchanged evidence covers actual same-DB API/browser process restarts, before/after response loss, DB outage, two writers/stale revisions, ACL/cross-tenant denial, same-profile account/late-callback isolation, immediate-input recovery and quota handling.

The two destination identity/occupied fixed-key receipt schedules now also pass: candidate `15ae3a7d4f9fec68f76fe38daa818dc76eabcd74`, local develop `f16ce4a95ad63302d87d36a410fb1f66f0bfce72`, identical clean trees. Required preflight0 and exact integrated real7/7 (29.0s, no skips) include both new cases and five existing real-local regressions. Original rows, existing destination and immutable attempt/source/body/key are preserved; a mismatching receipt cannot confirm a save or rotate a key. These are snapshot proofs, not collaboration.

#357 is now **completed and closed** on local develop `ec918d77dd0c49acb346bde1972520d11335bdaf`, candidate `3ffcee09ddc03249396fb904911b615b998cc98e`, identical clean trees. Required preflight0 and exact integrated real2/2 (no skips) complete original criterion4 after successful and failed/retried migration. Actual IdP A→B switching, B's verified subject, direct full IndexedDB-original/raw pending equality and the existing A residual-location notice were inspected. B has no automatic A editor opening, copy POST, recovery control or confirmation. Unencrypted origin storage remains physically readable under B; this is documented exposure, not solved device confidentiality. [Planner's six-criterion closure](https://github.com/barocss/barocss-editor/issues/357#issuecomment-5924104957) binds the prior unchanged recovery/conflict evidence and final runbook. No broad rerun, encryption, source cleanup or release occurred. Execute has started #405 from the current local integration; full four-product/Yorkie/admin/privacy gates stay open.

The opt-in private Unix test controls preserve the test DB and use actual API children. They do not add product HTTP control routes. A draft harness or partially progressed matrix is not a passed test. Required matrix runs must actually enable the protected control descriptor and synthetic-account fixture; a smoke run that skips the matrix is not matrix acceptance.

Only test-owned synthetic data/services may be changed. Shared PostgreSQL, existing IdP accounts and customer data are not test targets. Tokens, passwords and protected fixture contents are not published in this Wiki, Issues or logs.

Physical local originals/drafts remain unencrypted. Account UI gating and a permission notice do not provide device confidentiality. Automatic retention/deletion and external shared-device support remain separate unresolved privacy/release decisions. Do not silently delete original data or redefine these limits as solved.

## Executable queue

Latest owner correction: **office-ui is already independent pure UI**. #410 kept visual design, existing component states, desktop usability and accessibility only, and is now closed with evidence. No adapter/model separation, editor/viewer integration or package extraction is assigned. Proposed [#411](https://github.com/barocss/barocss-editor/issues/411) was withdrawn as not planned before implementation; it is neither a ready queue item nor a completed feature.

The owner's pure UI priority [#410](https://github.com/barocss/barocss-editor/issues/410) is now completed on local integrated develop `89eb7bc93f0e029d9c4c56f18c55cca1776fc4e9`, candidate `548700f93d6e6ff9a40bf92575838a671e77545c`, identical trees and clean integration. Required preflight0 and exact integrated Office desktop21/21, Word3/3, shared tokens14/14 pass. Planner inspected source/logs, actual paired screenshots and light/dark contrast. [Closure evidence](https://github.com/barocss/barocss-editor/issues/410#issuecomment-5923824866). A legacy Word clipboard test fails on base and candidate; that debt is retained and not reported fixed.

Execute delivered the first [#415 representative modern controls](https://github.com/barocss/barocss-editor/issues/415) checkpoint on local integration `d40b585c4dc986b4a47783001f8b8745dccbb9c9`, candidate `0de0d676494b51351fcfc58d03b18a77778b4b16`. Actual integrated UI22/22, Word3/3 and token14/14 terminal results were inspected; paired actual light/dark screenshots are available in the [first implementation comparison](https://chatgpt.com/space/page_b1144d23059c8191b6ac8f6a7ea627ec). [Planner acceptance and closure](https://github.com/barocss/barocss-editor/issues/415#issuecomment-5924795695) are now recorded; #415 is CLOSED/COMPLETED for its representative first checkpoint. No owner approval for broad expansion is claimed. Preserve the #405 Word branch and uncommitted full-native work; resume its actual OIDC/API/PostgreSQL two-account and restart acceptance after design. The existing snapshot children proceed against then-current local integration and actual dependencies:

The existing sample is `apps/gallery`: `/` shows DesignSystem; `/?catalogue` shows the full inventory. Integrated Office provides `/design-system/index.html`. Do not create a duplicate gallery or redesign product editors first. #410 owns shared tokens/control styling, restrained visual hierarchy/density and minimal existing sample layout changes. Existing state, accessibility, keyboard/focus, input and downstream selection/save/undo contracts remain. Closure includes the actual local URL, before/after light/dark/focus screenshots, exact local SHAs and affected test/preflight evidence. The candidate preview was confirmed live at `http://127.0.0.1:5285/#buttons` after completion. This is a local design sample, not the authenticated Office service or an external release. Retained report: `wonffice-execute-410/report.md`.

1. [#405 Word snapshot workspace, save and recovery](https://github.com/barocss/barocss-editor/issues/405). Parent [#371](https://github.com/barocss/barocss-editor/issues/371) retains Word collaboration acceptance.
2. [#406 Slides snapshot workspace, save and recovery](https://github.com/barocss/barocss-editor/issues/406), after #405. Parent [#372](https://github.com/barocss/barocss-editor/issues/372) retains deck collaboration acceptance.
3. [#407 Site snapshot workspace and nested-content flush/recovery](https://github.com/barocss/barocss-editor/issues/407), after #406/#405. Parent [#373](https://github.com/barocss/barocss-editor/issues/373) retains Site collaboration acceptance.
4. [#408 tenant member directory identification/provenance](https://github.com/barocss/barocss-editor/issues/408), the separately scoped admin foundation required by [#377](https://github.com/barocss/barocss-editor/issues/377) and consumed by [#378](https://github.com/barocss/barocss-editor/issues/378). UUID-only identification does not authorize a human-targeted role-change UI. The bounded directory label is a company-approved label, not proof of legal identity or verified email; authorization stays with the verified identity and current membership.

5. [#412 private document assets](https://github.com/barocss/barocss-editor/issues/412), queued after the ready product/admin priorities. Current service explicitly excludes S3 bytes from its DB-only recovery; this bounded child owns private object bytes/metadata, fixed upload recovery and current document ACL with real local OIDC/PostgreSQL/S3-compatible evidence. Product-native asset consumption, sharing/publication, retention and complete backup remain open parent scope. No external storage provisioning or parallel implementation.

6. [#416 authenticated Site raster assets](https://github.com/barocss/barocss-editor/issues/416), WAIT_DEPENDENCY after #407/#412. This is the first bounded product image insertion/resolution/reopen/local-export binding, preserving originals, private document ACL, fixed retry and self-contained export. It reuses #412 backend assets, not a duplicate upload protocol. Other product media/public sharing/publication remain open scope.

7. [#414 local DB/private-asset recovery](https://github.com/barocss/barocss-editor/issues/414), exclusively after #412. A versioned recovery bundle and actual fresh-destination DB/object/hash/state/ACL verification are implementation prerequisites for existing release recovery. They do not complete Yorkie, IdP/key custody, scheduled retention or actual SaaS/internal-install disaster recovery. No production traffic switch is assigned.

Concrete product source handoffs are prepared for [#405 Word](https://github.com/barocss/barocss-editor/issues/405#issuecomment-5923758062), [#406 Slides](https://github.com/barocss/barocss-editor/issues/406#issuecomment-5924158349) and [#407 Site](https://github.com/barocss/barocss-editor/issues/407#issuecomment-5924193563). Their runtime/native-content/local-authority boundaries are source evidence, not passed integration tests. #405 remains the next product implementation after the representative design checkpoint; prior working unit results do not prove its actual two-account server acceptance.

The [#408 directory handoff](https://github.com/barocss/barocss-editor/issues/408#issuecomment-5924461437) maps current bounded member-list DTO, private owner provisioning, immutable migrations and transaction boundaries. Execute implements #408's directory contract first, then #377's actual stale-identification guard, then #378's visible confirmation and both administrator scopes. Reading a directory row before a separate role mutation does not prove a race-safe guard. No duplicate role API, invitation or parallel assignment is created.

[#413 semantic company-document research](https://github.com/barocss/barocss-editor/issues/413) is tracked separately as research intake. It is not an assigned implementation, new alpha gate or authorization for another data platform. Current product and backend priorities remain unchanged.

Existing [#331](https://github.com/barocss/barocss-editor/issues/331), [#332](https://github.com/barocss/barocss-editor/issues/332) and [#343](https://github.com/barocss/barocss-editor/issues/343) are bounded core/UI fallbacks or later release cleanup. Their retained old group fixes differ from the current integration; branch existence or old isolated passes cannot close them. No parallel active assignment is created.

## Goal and release boundary

Yorkie upstream/parser work remains paused under the owner direction. Snapshot persistence can progress while it is paused, but is not realtime collaboration. [#366](https://github.com/barocss/barocss-editor/issues/366), [#367](https://github.com/barocss/barocss-editor/issues/367), [#368](https://github.com/barocss/barocss-editor/issues/368) and all four product collaboration parents keep their original requirements. Preserve all existing Note features and supported native content; a plain-text-only diagnostic does not satisfy alpha.

External alpha still requires actual local PostgreSQL/API/product UI/Yorkie integration and two authorized users for Note, Word, Slides and Site, including convergence, reconnect/restart, actor-safe undo, current ACL/revocation and protection against stale snapshot overwrite. Company admin and whole-service operator requirements remain separate. A liveness response or SDK demo does not prove the stack ready; current readiness, installation/recovery, privacy and final release evidence must be validated within their existing scope.

Close an Issue only after its own acceptance passes on a local integrated commit, recording exact local SHAs and verification. Keep partial foundations, full product parents and #322 open for their remaining requirements. Do not infer release/deployment authorization from local test success or this page.

## Proactive queue maintenance

The owner requires Planner to discover missing goal-aligned implementation Issues without waiting for a repeated request. Compare exact integrated source with open/closed Issues, then define bounded scope, evidence, dependencies, priority, acceptance and verification. New children do not interrupt active work or count as completed requirements. Close only acceptance proven on local integration. #416 was deduplicated against210 existing Issues; its dependencies are still pending.

The [real Slides/Site test handoff](https://github.com/barocss/barocss-editor/issues/406#issuecomment-5924744500) identifies current Note-only integrated DB inspection and the preserved Word-only extension. #406/#407 must extend the same private test-owned product inspection, null pageId semantics and explicit real-test selection after #405 integrates. Actual DB/receipt/native hash/current ACL/same-DB restart evidence remains required; no extra privileged product API or new test platform is assigned.
