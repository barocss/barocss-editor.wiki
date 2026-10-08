# Agent ownership and implementation contracts

Owner: Execute Agent `01a11afc-7406-74b3-af37-53762d18b2a7`. First real implementation: [#498 authenticated MCP document-bundle read](https://github.com/barocss/barocss-editor/issues/498), under [#495](https://github.com/barocss/barocss-editor/issues/495). Creation follows the human's2026-10-08 directive to create needed implementation Executes and proceed. [Operating model](Wonffice-Operating-Model), [delivery map](Product-Delivery-Map).

## Responsibility and first scope

Agent-facing transport/tool/orchestration contracts and their exact new implementation/tests/manuals. Reuse current server authority/native/service contracts. The first task is a runnable real MCP entry/client read; source absence/SDK absence is static evidence, not executed product RED. Freeze protocol/version/transport/auth/file/API/dependencies before code, then implement and verify actual ready owned functionality rather than stop at documentation.

Workspace retains current server/browser/auth/storage files. Editor owns native model/consumer/history. Integration owns shared package/script/dependency/lock/config/policy/develop and serial actual API/privatePG/browser leases. Cross-file edits need one agreed owner; package names are not blanket leases. A required SDK change is a named Integration transaction, not speculative model/provider download or a second permission/store implementation.

## Preserve and verify

Current authenticated person/tenant/workspace/document-read policy and full registered selected/parent/dependency closure remain authority. Caller/body/tool-name/role labels grant nothing. Native/head/raw/hash/pins/definition texts remain exact; no latest substitution, partial bundles, executable installation or newly finalized public CAS hash contract. The first read does not silently enable register/adopt/preserve/write/copy/receipt tools.

Real independent MCP initialization/discovery/call/shutdown and actual compiled entry/client prove the transport. Full noeffects/current-ACL/denial/cleanup and exact final candidate/integrated checks prove the bounded scope. Controlled JWKS/privatePG, genuine accounts/product UI and model execution remain different evidence. A missing setup/import is not a product RED. Keep required Node22.22/pnpm8.15 unchanged-budget preflight, first failures and complete source bindings.

Accepted #494 already has installed-local-model/task evidence; do not reimplement it merely to populate this role. #493's complete Note flow and #273's broader generated/template contract are existing follow-ups, not blanket scope of #498. The original #495/Goal/alpha and all holds/release requirements stay incomplete until their own evidence passes.

## First read entry: operator and client contract

The first implementation under #498 is a compiled stdio MCP child. Its host supplies `SCHEMA_SERVER_MCP_BASE_URL` as an exact loopback HTTP origin and `SCHEMA_SERVER_MCP_BEARER_TOKEN` as a current OIDC access token in the child environment. Keep the token out of command arguments, Wiki, issues and logs. Run the existing authenticated schema-server HTTP process with its separate protected Note document policy first. The MCP child connects to that process; it does not open PostgreSQL or create another permission engine. A missing token returns `unauthorized`. The child must be restarted with a fresh token after expiry.

At the #498 read checkpoint, the only published tool was `get_schema_bundle(tenantId, documentId)`. Both arguments are lowercase UUIDs. Extra arguments, including role, workspace, approval or actor, are rejected. The tool reads the existing protected native2 document GET and schema-bundle GET. Each is independently authorized by the service. It checks the raw text hash against the head, validates exact selected pins and complete immutable definition closure, and compares revision, hash and bundle across both GETs. It returns one JSON text block containing `status: pinned`, the original document head, original `snapshotText`, revision/hash/native format and complete bundle. A changed document between GETs yields `inconsistent_document_read`; a caller may start a fresh read. There is no latest-version fallback.

The MCP host owns initialization, tool discovery, calls and child shutdown. The child allows up to 2 MiB per HTTP response and 10 seconds per GET. Redirects and non-loopback base URLs are refused. Denied, malformed, oversized, unavailable and cancelled requests return explicit errors without bearer disclosure. The result includes document content, so hosts must protect tool output as document data. Closing the MCP child leaves the HTTP server and database running.

The host command is `node /absolute/path/to/apps/schema-server/dist/mcp-main.js` after `pnpm --filter @barocss/schema-server build`. Set `SCHEMA_SERVER_MCP_BASE_URL=http://127.0.0.1:4101` and `SCHEMA_SERVER_MCP_BEARER_TOKEN` in that child's environment. Use the compiled Node command directly in a host: a package-manager wrapper may print a script banner to stdout, which is reserved for MCP frames. The normal HTTP schema-server process and protected Note document policy must already be active. A tool call has this argument shape:

```json
{"tenantId":"11111111-1111-4111-8111-111111111111","documentId":"55555555-5555-4555-8555-555555555555"}
```

The current independent SDK client check used server/client SDK 2.3.1 and observed protocol `2025-11-25` from the actual initialized connection. Other clients may negotiate another supported revision; do not infer it from the SDK package version. The controlled test also verifies that cancellation closes a held HTTP request and the child remains usable. This is a transport result, not actual account or PostgreSQL authorization.

The #498 checkpoint enabled no register, validate, adopt, preserve, update, copy, receipt or write tool. It did not install executable schemas, models or UI behavior. Its initial independent SDK client/protocol test used a controlled HTTP fixture. The source manual is `apps/schema-server/MCP.md`; exact read receipts belong in #498.

## Bounded registration entry: #500

[#500](https://github.com/barocss/barocss-editor/issues/500) adds `register_schema(tenantId, workspaceId, schemaId, version, definitionText, idempotencyKey)` to the same compiled stdio child. This is a separate Agent source candidate based on the integrated #498 read. It sends one PUT to the existing authenticated Schema Server HTTP registration route. The tool does not accept a token, actor, role, approval, permission or URL argument, and it does not open PostgreSQL. The HTTP service retains current OIDC, tenant membership, workspace policy, capability, immutable version and PostgreSQL receipt checks. Registration changes a definition; it does not change a document pin.

The caller retains the same key and exact definition bytes for a fixed retry. A changed draft uses a new key. The adapter checks the returned operation, key, exact attempted-byte request hash, canonical definition identity and digest, scope and full dependency closure before exposing a success receipt. The first stored raw definition text can be returned for a later new-key submission of the same canonical definition with different whitespace. Same-key changed bytes return `key_reuse`. Strict declarative parsing, the 64 KiB definition limit, bounded HTTP response, loopback origin, disabled redirects and timeout apply. The host protects the receipt and definition as private tool output. The adapter runs no submitted code.

The Agent source candidate is commit `9815333d8405cfd911a3420b7b710407a1d964ae`, with five exact paths and controlled compiled MCP SDK, 25 Schema Server unit tests, source typecheck and unchanged Node22.22/pnpm8.15 preflight passing. These checks do not prove current PostgreSQL authority or genuine login. Execute Integration alone owns the serial actual-service/private PostgreSQL/JWKS check and local develop integration. #500 remains open until that evidence passes. `validate_document/candidate` and `adopt_schema` remain separate #495 work; full #495, product UI, LLM and release are not accepted by this registration candidate. Exact source and Integration receipts belong in #500. The source manual remains `apps/schema-server/MCP.md`.
