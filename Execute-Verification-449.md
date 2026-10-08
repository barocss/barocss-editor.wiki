# Execute Verification: #449 Word result preservation

## Current scope

Owner: Execute Verification. This page records the implementation contract for [Issue #449](https://github.com/barocss/barocss-editor/issues/449). It does not approve a product release or close the issue.

The first bounded evaluator is `word-paragraph-preserved/v1`. A person authors the exact plain requirement sentence `Preserve the linked decision paragraph exactly as pinned.` and explicitly confirms that requirement and pinned decision context through the existing #428 confirmation path. The linked decision's uniquely bookmarked paragraph is the protected target. An arbitrary confirmed requirement cannot trigger this preservation check. A later deliberate check selects one Project work, result, attempt, and applied output. The check does not modify the document, confirm a criterion, accept a proposal, or apply a generated edit.

## Server contract

`POST /v1/tenants/:tenantId/documents/:documentId/criterion-verifications/work-results` accepts only:

```json
{
  "schemaVersion": 1,
  "projectId": "UUID",
  "workId": "UUID",
  "attemptId": "UUID",
  "resultId": "UUID",
  "confirmationId": "UUID",
  "expectedOutputRevision": 3,
  "expectedOutputHash": "64 lowercase hex characters",
  "authorityEpoch": "current server context value",
  "idempotencyKey": "caller-generated stable operation key",
  "evaluator": { "id": "word-paragraph-preserved", "version": 1, "definition": "registered server definition" }
}
```

The server validates the exact registered evaluator and rejects extra fields. It derives actor, time, input, output, comparison, outcome, and digest from current authorized records. The client cannot submit a pass flag, output text, actor, executor, or clock. The existing fictional button specimen path remains separate.

The service checks Project work/result/comment links, the stored attempt's `applied` phase and Word target, the original Project pin, the exact confirmed pre-work snapshot, and the current saved output revision and hash. It requires the stored expected output bytes to equal the saved document. It uses the existing tenant authority, advisory key lock, immutable verification table, retry key and private read path. A completed retry returns the same result under current authority; a reused key for another request is rejected.

The evaluator compares the complete uniquely bookmarked decision paragraph from the confirmed full native decision pin with the saved result. A change to its text, marks, attributes, child nodes or references fails. A pass also requires the same business identities and the Word pair reader's full native reference context. Missing or duplicate bookmarks, invalid native files, changed business identity, an unregistered condition and changed reference context are unsupported. This result proves only this declared preservation condition.

## Evidence and dependencies

The isolated source baseline is accepted local `a6151b1e6fbd55e0ebd743043495aab79415a8c6`. The seven-file source candidate is local `2d3fea156f97d24bb58b02d59db0ee638147f265`, authored and committed by easylogic. Correction: the prior statement that `ProjectExecutionStore` supports only Note was wrong. The accepted source, also present at current accepted develop `05ba7596220fee267160842e569a9af38ab505d8`, supports a Word comment target through native capture, expected full Word output, explicit acceptance, exact saved snapshot and `acknowledge` phase `applied`. Existing `project-execution.postgres.integration.mjs` contains a controlled Word path. This is static source and test existence, not a fresh #449 run, live provider, desktop UI, OIDC/PostgreSQL authority, restart or native-history proof. Controlled synthetic #449 attempt tests prove local evaluator and store refusal/record logic only.

On the exact candidate, Node 22.22.0 / pnpm 8.15.0 `pnpm preflight` finished exit 0 with unchanged debt budgets. The office API build finished exit 0. Focused service tests passed 18 and focused API tests passed 6, including the unchanged #431 tests. The first test invocation could not resolve unbuilt package exports; the dependency build resolved that setup error. The first new fixture mutated a nested historical pin; the fixture was corrected to change only current native content. The first full preflight then reported 17 new test TypeScript errors from unguarded JSON fixture fields; explicit object guards removed them, and the final full preflight passed. No assertion or budget was lowered.

Integration owns the shared registration, API/private PostgreSQL/browser checks and serial local develop. Reuse the existing Word producer; do not create another one. The exact Editor UI consumer and a real joined verification run remain pending. The original #449 acceptance remains pending until genuine author → confirm → apply → deliberate check → reopen, unchanged/changed native outcomes, current authority, recovery, and affected integrated checks run on exact accepted source. #431 fictional specimen behavior and evidence remain intact. #420 Apply stays unavailable; #434 and Yorkie stay paused; mobile and physical OS IME are separate.
