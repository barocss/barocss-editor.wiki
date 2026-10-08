# Workspace ownership and contracts

Owner: Execute Workspace. Operating authority: [Wonffice operating model](Wonffice-Operating-Model), [#496](https://github.com/barocss/barocss-editor/issues/496).

## Responsibility

Office shell/file tree/Project/My, authenticated current identity/permissions, API/PostgreSQL storage/recovery and schema-server transport. Default apps/office, office-api, office-service, schema-server and office-workspace. Exact per-Issue file ownership precedes edits. Shared schema/pending/native consumer interfaces are agreed with Editor; root/lock/config/local develop and shared verification remain Integration-owned.

## Contract to retain

One canonical native identity and content store; current actor/tenant/workspace permissions; immutable fixed operation/body/key/base and opaque receipt correlation; latest draft remains separate. Protect complete latest root/nested input before account exit without newly publishing/retrying. Scoped recovery is not encryption/profile privacy. Preserve native body/pins/definitions, same-revision CAS, unknown acknowledgement handling and named refusal/no-effects.

## Manuals and task record

Document actual setup/config KEYNAMES, authentication and document scope boundaries, API/current policy, supported persistence/recovery behavior and concrete accepted usage. Secrets/private fixture contents never enter public pages. Distinguish controlled signed JWKS/privatePG from actual current provider/two-account product UI. Link immutable native/current integrated evidence on Issues.

## Current #495 read bridge and next host interface

The eight-path authenticated native2 read bridge is locally integrated at `d62423aaf82b419f319372b747ac7ca5de4ab1e9` (tree `d244ce1199df6095a171fb7ee07733ff3bc7e9df`). Workspace owns seven Office source/test/manual files; Integration owns `apps/office/vite.config.ts` and local `develop`. The bridge permits explicit bodyless GET document and schema-bundle reads through the current Office login. It does not mount a native model or grant writes. Integration reran controlled owned units (9), source and compiled network routes (20 each), compiled host browser (1), fresh Node A1/B1 and exact-tree Node 22.22.0/pnpm 8.15.0 preflight. The [frozen receipt](https://github.com/barocss/barocss-editor/issues/495) identifies local `RESULT.json` SHA-256 `7e1912a6bc009a6ee0048f5667f16a0ac9cbf4bb758c1958a4722e543800752f`. These checks use controlled providers and fixtures. Actual two-account OIDC/API/private PostgreSQL product evidence remains unverified.

For the next bounded host connection, Workspace alone owns `apps/office/src/auth-app.tsx` and `apps/office/src/main.tsx` from exact local `d62423aa`; Editor alone owns the separate #497 Note host consumer and tests. The retained current user ID and existing `isAuthorized`, `authorityEpoch` and `subscribeAuthority` flow to Note. A Note-only `createNative2ReadLease()` callback creates the Office-private reader after a deliberate user action and retires it with host authority. Workspace committed this two-file source candidate at `3fdcfa6a8fd5191c7b81652735c8ca023e5dac90` (tree `52e61c2f274e2f7f23883384be619c882b286484`). On fixed source, Node 22.22.0/pnpm 8.15.0 preflight, 34 relevant Office units and Office Vite build passed. Editor separately committed its four-file Note consumer candidate at `660829adb64f9d553ef07645bb1ce73b537a9a28`; controlled Note-host tests passed 117/117 and its preflight passed per [#497](https://github.com/barocss/barocss-editor/issues/497). The [parent Issue record](https://github.com/barocss/barocss-editor/issues/495) links both local receipts and first setup/chronology failures. The two candidates have not been jointly integrated or verified in an actual browser/current provider/API/PostgreSQL flow. No ordinary native2 discovery, edit, save or adoption is activated.

The bounded [#498](https://github.com/barocss/barocss-editor/issues/498) Agent MCP document-bundle read is separately integrated in local `develop` at `fc5626b4200a3cf589807072817ec9c3ea5f13bd`. A compiled server, private PostgreSQL and controlled signed-JWKS client check passed 23/23, with the same authority/store and unchanged per-read DB audit. The #498 record links the exact receipt. This read alone does not prove registration, adoption or writing.

The bounded [#500](https://github.com/barocss/barocss-editor/issues/500) Agent MCP registration is separately integrated at local `ee2929571dc570df8e44b59f085d742278882e0e`. The compiled MCP client used the same HTTP/current controlled signed-JWT authority and private PostgreSQL service; integrated checks passed 30/30, Schema Server units passed 25/25 and exact-tree Node 22.22.0/pnpm 8.15.0 preflight passed. The #500 record links the frozen receipt. Its scoped criteria are closed. Genuine human login, LLM/product UI and native validation/adoption remain unverified.

[#495](https://github.com/barocss/barocss-editor/issues/495) and all eight original criteria remain incomplete. Catalog/native2 writes, genuine current authority, recovery, installation, backup, operator and release gates stay separate. Preserve the first OPTIONS 204 failure and the post-edit baseline chronology gap in the Issue record.
