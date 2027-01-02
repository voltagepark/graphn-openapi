# Changelog

All notable changes to the GraphN OpenAPI specification are documented in this
file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the spec adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries here are mirrored verbatim into the public
[`voltagepark/graphn-openapi`](https://github.com/voltagepark/graphn-openapi)
repo by `.github/workflows/release-openapi.yml` on each `openapi/v*` tag.

## How to release

One PR. In the same PR that changes the spec:

1. Edit `openapi.yaml`.
2. Bump `info.version` to the new `X.Y.Z`.
3. Replace the `## [Unreleased]` heading below with `## [X.Y.Z] - YYYY-MM-DD`
   (and add a fresh empty `## [Unreleased]` above it for the next round).

Merge to `main`. The `auto-tag` job in `release-openapi.yml` reads the new
`info.version` and creates `openapi/vX.Y.Z`. GitHub does not re-fire
workflows from a `GITHUB_TOKEN` tag push, so the public mirror still needs
**Actions → Release OpenAPI Spec → Run workflow** with `version=vX.Y.Z`
(unless you push the tag with a PAT). That job mirrors to
`voltagepark/graphn-openapi` and purges jsDelivr `@latest` so
[graphn.ai/api](https://graphn.ai/api) does not keep the previous spec
(jsDelivr caches that alias 12h at the edge / 7d in browsers).

No `web/public/openapi.yaml` to keep in sync.

## [Unreleased]

## [0.49.0] - 2027-01-01

### Changed

- `quantization: gguf` is refused with the reason when a custom model is created
  or validated, and so is an `s3_url` of a `.gguf` file there, or on adapter
  attach with `s3_presigned`. No such model could start; import the safetensors
  version instead.

## [0.48.0] - 2026-12-29

### Added

- `GET /v1/{workspaceId}/custom-models/s3-role-trust`: the principal,
  ExternalId and IAM path to create an `s3_assume_role` role with.

### Changed

- Creating a custom model with an `s3_external_id` and a role under the IAM path
  `/model-import/` is refused: the ExternalId for such a role is issued.

## [0.47.0] - 2026-12-29

### Changed

- `gpu_count` on custom model create accepts up to 8 (preview): 1, 2, 4 or 8
  GPUs per replica. Where multi-GPU serving is not enabled, the previous limit
  still applies.

## [0.46.0] - 2026-12-26

### Added

- `serverless` on custom model create and responses (preview): serves a LoRA
  adapter on shared GPUs, billed by token.
- `serverless_lora` on the custom model access response.

## [0.45.1] - 2026-12-21

### Changed

- `probeOnly` in the billing top-up schemas uses a one-value `enum` instead of
  `const`. The accepted values are unchanged.
- The first `GET /v1/{workspaceId}/inference-routers` page always includes the
  three platform routers (since 0.45.0), so `limit=1` still returns 3 items.

## [0.45.0] - 2026-12-11

### Added

- `auto:cost` and `auto:intelligence` are platform routers alongside `auto`,
  each with its own mode, models and revision history.
- Platform routers carry a `description`; workspace routers omit it.

## [0.44.0] - 2026-12-10

### Changed

- Inference routers take only `routing` (added in 0.43.0).
- `POST /v1/{workspaceId}/inference-routers/{routerId}/publish` returns `200`
  with the revision already active; routers are only `draft` or `active`.

### Removed

- The `preset`, `candidates` and `fallback_policy` router fields, the
  `pending_revision`, `shard_placements`, `manifest_hash` and `custom_lanes`
  revision fields, the analytics `shard_breakdown`, and the
  `/v1/{workspaceId}/inference-router-lanes` routes. Routes inside `routing`
  replace custom lanes.

## [0.43.0] - 2026-12-10

### Added

- Inference router revisions accept a `routing` object: a model list, a default
  model, a `mode` (`cost`, `balance`, `intelligence`), a `pin_scope`, an
  optional `max_price_per_1m_output` and plain-language `routes`. Create and
  update take either `routing` or the legacy `preset` and `candidates`, which
  are no longer required.

## [0.42.2] - 2026-12-03

### Changed

- A new shared LoRA base accepts 16 adapters at either `max_lora_rank`, up
  from 8. Existing bases keep the `max_adapters` they were created with.

## [0.42.1] - 2026-12-02

### Fixed

- `POST /v1/{workspaceId}/custom-models/{modelId}/wake` documents its `503`:
  while a newly deployed model is checked before its first start, wake
  returns `503 MODEL_WARMING_UP` with a `Retry-After` header instead of a
  generic `AF_ERROR`. Retry the wake; the model is not broken.

## [0.42.0] - 2026-12-01

### Added

- Auto-pay consent routes under billing: `GET`, `POST`, and `DELETE`
  `/v1/{orgId}/billing/auto-pay`, including terms-version mismatch and
  unavailable conflict payloads.

## [0.41.0] - 2026-11-27

### Added

- `Invoice.autoChargeFailed` on billing invoice list/detail responses, set when
  the latest automatic collection attempt failed and the invoice remains open.
- `AdminBillingState.billingMode`, `invoiceModeSince` and `prepaidFloorCents`, and
  `AdminBillingOverrides.billingMode` and `acknowledgeBalanceBelowFloor`, for
  switching an org between prepaid and invoice billing.

## [0.40.0] - 2026-11-18

### Added

- `Workspace.web_search_enabled` (read-only): true when gateway web search is in effect for the
  workspace. Clients that render model output should stop auto-loading remote images there. It
  is a rendering hint, not an authorization input, and reads false when the policy cannot be read.

## [0.39.1] - 2026-11-16

### Changed

- `CustomModelCreate.gpu_count` is now documented as 1–2. A value above 1 is refused with
  400, except 2 together with `disaggregated_pd`; so is a `tensor_parallel_size` above 1.
  Larger values were stored and shown while the model still ran on one GPU per replica.

## [0.39.0] - 2026-11-06

### Added

- `BillingEntitlements.topUpCents` and `topUpThresholdCents`: the org's settled
  top-ups and paid invoices since creation, and the amount that unlocks the
  one-time welcome credit.

## [0.38.0] - 2026-11-04

### Added

- `CustomModel.derived_capabilities`: the full, open-ended capability set,
  including values derived from the model's architecture such as
  `image_input`, `video_input` and `thinking`.

### Fixed

- `CustomModel.capabilities` again contains only `Capability` enum values.
  Since [#3655](https://github.com/voltagepark/takao/pull/3655) it had carried
  architecture-derived values, which generated SDKs rejected. `image_input` is
  now reported there as `vision` and `thinking` as `reasoning`.

## [0.37.0] - 2026-11-04

### Added

- Authenticated organization members can read the user and optional authorized
  workspace spend limits that apply to them through
  `GET /v1/{orgId}/billing/spend-limits/applicable`.

## [0.36.0] - 2026-11-04

### Added

- Spend-limit status reads now include `reservedMicros`, `availableMicros`, and
  `canAdmitNextRun` so clients can see reservation pressure and admission
  readiness, while keeping `remainingMicros` as limit minus settled spend.

### Changed

- Spend-limit reads always return `enforcementState` and
  `enforcementStartsAt`.
- Spend-limit GET permissions now allow members to read their own user limit
  and workspace limits for workspaces they belong to; writes remain admin-only.

## [0.35.0] - 2026-11-03

### Added

- `CustomModelCreate` and `CustomModel` accept and return `kv_cache_dtype`
  (`fp8`), which stores the deployment's KV cache in FP8.
- `CustomModelCreate.quantization` documents that `fp8` quantizes a
  full-precision checkpoint on load, while the other values require a
  checkpoint already quantized in that format.

## [0.34.0] - 2026-11-02

### Added

- `GET /v1/organizations` accepts `limit` (default and maximum 100) and
  `continue_token`, and returns `continue_token` when more organizations
  remain. Organizations are ordered by ID.

### Fixed

- `GET /v1/organizations` no longer silently stops at 10 organizations.

## [0.33.1] - 2026-10-29

### Changed

- `GET /v1/{workspaceId}/mcp-servers/{serverId}/tools` is now explicitly a
  cache-only metadata read. Removed the `refresh` query parameter; callers use
  the admission-controlled `POST .../refresh-tools` endpoint to execute tool
  discovery.
- Hosted MCP execution now rejects source bundles above 32 files or 1 MiB,
  discovery results above 128 tools, invalid or duplicate tool names,
  descriptions above 8 KiB, and schemas above 256 KiB or 32 levels deep.
- Inline MCP discovery and dry-run deployments use 128-bit SHA-256 identities
  instead of truncated 32-bit hashes.
- This identity change is a one-time migration for Takao-managed discovery
  functions; it is not shared with Agent Foundry's function-ID derivation.
  The first discovery for each existing source bundle uses a new function ID
  and may incur a cold start. Functions under the old IDs remain orphaned until
  FES expires them.
- Refresh and test now apply the hosted MCP source limits to legacy servers as
  well as newly created or updated servers. A legacy server whose stored files
  exceed those limits returns a validation error until its source is reduced.

## [0.33.0] - 2026-10-28

### Added

- Spend-limit responses expose the reset period, aligned period start, and
  deferred-enforcement state so clients can display hourly, daily, weekly,
  monthly, and privileged five-minute limits safely.

## [0.32.0] - 2026-10-28

### Added

- `GET /v1/{workspaceId}/executions` accepts `status` to filter by `pending`, `running`, `completed`, `failed`, or `cancelled`.

### Changed

- `GET /v1/{workspaceId}/executions` no longer requires `workflow_id`. Omit it to list every execution in the workspace, newest first. It was required, so `graphn exec list` without `--workflow` — the form its own help documents — could only return `400 workflow_id query parameter is required`.
- `limit` on the same operation is documented as capped at 100, matching the server's `page_size` bound.

## [0.31.0] - 2026-10-27

### Changed

- Spend-limit GET responses now include the current UTC month, strongly consistent committed journal spend, and the nonnegative remaining amount. Unlimited limits remain explicit as null.

## [0.30.0] - 2026-10-27

### Added

- Org admins can get, set, and delete UTC-monthly monetary spend limits for users and workspaces through the new `/v1/{orgId}/billing/spend-limits/*` endpoints. A null limit is unlimited; zero is an explicit zero-spend limit.

## [0.29.0] - 2026-10-27

### Added

- `AgentSpec.computer` (`AgentComputer`): an agent may be given a computer — a per-session Linux desktop with Chromium. Fields: `enabled`, `scope` (`step` | `execution`), `max_actions` (≤ 500), `display` (`width` 640–1920, `height` 480–1200), `coordinate_space` (`pixels` | `relative_1000`), `planner_model`, `grounding_model` and `planner_sees_screenshots`. Omitted when unset, so existing agent content hashes are unchanged. Invalid values are rejected with 400 `spec.computer.<field>`.

### Changed

- `POST /v1/{orgId}/billing/topups` rejects `amountCents` below 50. `amountCents` and `idempotencyKey` are required unless `probeOnly` is true, which runs a no-charge credential probe. `requireStripeTestMode` fails the call unless Stripe is in test mode. The operation documents 412 when Stripe is not in test mode and 503 when the probe is unavailable.

## [0.28.1] - 2026-10-26

### Changed

- `CustomModelCreate.lora_enabled` accepts `weight_source: s3_presigned`. The base's architecture is checked once its archive is downloaded, and a base that is not a supported dense model fails to import with the same reason create gives for other sources.

## [0.28.0] - 2026-10-26

### Added

- `POST /v1/organizations` returns `default_workspace` when the call also created the org's first workspace. A first signup previously had to issue a second, uncached request to discover a workspace the server had just created.

## [0.27.2] - 2026-10-26

### Changed

- `CustomModelCreate.lora_enabled` also accepts a dense Qwen3.5, Qwen3.6, Qwen3.8 or Gemma 4 base. Mixture-of-experts bases and Gemma 4 31B and 26B-A4B are still refused.

## [0.27.1] - 2026-10-26

### Changed

- `CustomModelCreate.lora_enabled` names the remaining restrictions: no `weight_source: s3_presigned`, and a Llama, Mistral, Qwen2 or Qwen3 base. A presigned shared base is now refused at create with 400 instead of failing after it.

## [0.27.0] - 2026-10-26

### Changed

- Inference router lanes: `vision` is replaced by `image` and `video`. Requests that name `vision` are rejected; routers stored with it still read back unchanged.

## [0.26.1] - 2026-10-24

### Changed

- Descriptions name what a caller sees instead of the components behind it. No schema changes.

## [0.26.0] - 2026-10-23

### Added

- `CustomModelAccess.shared_lora` (preview): `true` when the deployment admits shared LoRA bases and adapter attaches.
- `CustomModelAccess.reason`, which the endpoint already returned for `admin_disabled` and `purchase_required`.

## [0.25.0] - 2026-10-23

### Added

- Added the admin endpoint for CAS-replacing statement references on an existing billing invoice.

## [0.24.0] - 2026-10-22

### Added

- Separate customer and admin statement-list routes from invoice list/detail routes.
- Invoice detail includes invoice-owned weekly usage buckets and an optional Stripe PDF URL.

### Changed

- Admin invoice preview and creation use explicit UTC windows without statement membership.

## [0.23.1] - 2026-10-21

### Fixed

- Chat completions take a LoRA adapter's ID (`custom:<id>`), not its name; the
  attach, adapter `name` and `lora_adapter_name` descriptions said otherwise.
- Custom-model create refuses `max_adapters` with `400`. It was silently ignored;
  `max_lora_rank` fixes the cap.

## [0.23.0] - 2026-10-20

### Added

- Preview: `POST /v1/{workspaceId}/custom-models/{modelId}/wake` accepts a `ready` adapter
  and wakes its base, returning the adapter with its base's replica fields. It refuses with `409 NOT_SERVING` when
  the base would not serve the adapter and `403 OWNER_NOT_ACTIVE` when the base's owner is
  suspended or being deleted.
- Preview: `shared` and `parent_model_id` on `GET .../gpu-hours` for an adapter, whose
  `gpu_hours` are its base's.
- `402 PURCHASE_REQUIRED` and `403 CUSTOM_MODELS_DISABLED` on attaching an adapter, as on
  importing a model.
- Preview: adapter `error_message` reason codes (`ADAPTER_INVALID`,
  `ADAPTER_RANK_EXCEEDS_BASE`, `ADAPTER_BASE_MISMATCH`, `ADAPTER_LOAD_FAILED`,
  `WAITING_FOR_GPU_TIMEOUT`, `INFRASTRUCTURE_UNAVAILABLE`).

### Changed

- `POST .../refresh` refuses an adapter with `422 ADAPTER_REFRESH_UNSUPPORTED`.

## [0.22.0] - 2026-10-20

### Added

- Preview: `POST` and `GET /v1/{workspaceId}/custom-models/{modelId}/adapters` attach
  LoRA adapters to a shared LoRA base and list them. Attach is refused unless enabled for
  the deployment. Attach accepts `Idempotency-Key` and can refuse with `409 NOT_LORA_ENABLED`,
  `409 BASE_NOT_AVAILABLE`, `409 IDEMPOTENCY_KEY_REUSED` or `422 ADAPTER_LIMIT_EXCEEDED`.
- Preview: `include=adapters` on `GET /v1/{workspaceId}/custom-models`; adapters are
  omitted without it.
- Preview: `parent_model_id` and `adapter_digest` on custom-model responses for adapters.
- `409 CUSTOM_MODEL_IN_USE` on deleting an adapter an inference router lists.

### Changed

- `GET`, `PATCH` and `DELETE /v1/{workspaceId}/custom-models/{modelId}` accept an adapter.
  It reports its base's GPU and replica fields, accepts only `name` on `PATCH`, and reads
  `deleting` after `DELETE` until the base has unloaded it.

## [0.21.0] - 2026-10-20

### Added

- Preview: `lora_enabled` and `max_lora_rank` on custom-model create, for shared LoRA
  bases; refused unless enabled for the deployment. Responses for such a base carry
  `lora_enabled`, `max_lora_rank` and `max_adapters`.
- `409 HAS_ADAPTERS` on deleting a shared LoRA base that still has adapters.

## [0.20.3] - 2026-10-15

### Changed

- Custom-model `max_replicas` now accepts values up to 8 on create and update.

## [0.20.2] - 2026-10-14

### Changed

- `POST /v1/invitations/{token}/accept` and `/decline` require a signed-in
  user session whose verified email matches the invitation. API keys,
  builder-session tokens, anonymous sessions and unverified accounts get
  `403`; a mismatched email gets `404`.
- `GET /v1/invitations` applies the same verified-user rule and returns `403`
  to API keys, builder-session tokens, anonymous sessions and unverified
  accounts.

## [0.20.1] - 2026-10-13

### Added

- Admin paid-invoice import endpoints:
  - `GET /v1/admin/orgs/{orgId}/invoices/{invoiceId}/payment-preview`
  - `POST /v1/admin/orgs/{orgId}/invoices/{invoiceId}/record-payment`
- New admin billing contract schemas for paid-invoice preview and record-payment
  request/response payloads.

### Fixed

- Invoice list/detail responses now declare the linked Stripe invoice detail
  source marker and face-value fields already emitted by graphn-cp
  (`detailKind`, `amountTotalCents`, `invoiceAmountDueCents`, and
  `hostedInvoiceUrl`).

## [0.20.0] - 2026-10-13

### Added

- Admin statement summaries expose immutable statement identity and authoritative
  invoice membership for invoice-to-statement grouping.

### Changed

- **Breaking:** `Invoice.id` and `Invoice.number` are now statement-scoped for
  all rows (`id = periodStart`, `number = STM-YYYYMMDD`). Invoiced rows no
  longer switch to Stripe identity (`in_*` / `INV-*`); use `invoiceId` for the
  Stripe invoice id.

## [0.19.1] - 2026-10-05

### Fixed

- `GET /v1/blueprints` and `GET /v1/blueprints/{blueprintId}` declare
  `security: []`. They have always been served without a token.

## [0.19.0] - 2026-10-02

### Added

- `GET /v1/admin/orgs/{orgId}/invoices/revisions` lists immutable invoice
  revisions for a billing period.
- `POST /v1/admin/orgs/{orgId}/invoices/{invoiceId}/discount` applies an admin
  discount and replaces the invoice with a new revision.

## [0.18.0] - 2026-09-25

### Added

- Admin billing read/patch now includes `reserveEstCents` (nullable per-org
  override) and `reserveEstCentsDefault` (display mirror of the global default).

## [0.17.0] - 2026-09-24

### Added

- Platform admins can list, directly retrieve, preview, create, and void
  statement-backed postpaid invoices through graphn-cp's audited billing proxy.

## [0.16.0] - 2026-09-23

### Added

- Workspace custom router lanes: `/v1/{workspaceId}/inference-router-lanes`
  (create, list, get, update, delete). A lane is a list of literal phrases
  matched `any` or `all`, visible only in its own workspace, and referenced
  from a router candidate's `lanes` as `custom:lane_<id>`.
- Router revisions report `custom_lanes`, the lane definitions they were saved
  with.
### Changed

- Router candidate `lanes` and published decision lanes accept
  `custom:lane_<id>` in addition to the built-in lanes.

## [0.15.0] - 2026-09-16

### Added

- Inference-router analytics report `shard_breakdown`, attributing requests to
  the shard that served them so a single failing shard is distinguishable from
  the router itself failing.
- Inference-router analytics report `coverage_from`, `coverage_through`, and
  `complete` so callers can distinguish clipped history from genuine zeros.

## [0.14.0] - 2026-09-16

### Added

- Inference routers document `config.fallback_policy`, choosing between
  `fail_closed` and `degraded_general` when no shard can classify a request.
  Workspace routers default to `fail_closed`; Platform Auto always degrades.

### Changed

- Inference-router revisions expose `shard_placements` instead of a single
  `shard_assignment`, so a revision can sit on a second shard while it is
  migrated without losing the shard that is still serving it.

## [0.13.1] - 2026-09-08

### Added

- Knowledge-base listing now documents server-side query and status filters,
  cursor-consistent creation-time ordering, and first-page totals.

## [0.13.0] - 2026-08-29

### Changed

- `Invoice.invoicePreviewUrl` now surfaces billing-cp's inline-renderable
  statement preview URL, while `invoicePdf` remains the attachment/download URL.
- `Invoice.amountDue` is now omitted when billing-cp could not read statement
  figures; explicit `0` values are preserved when a real amount is known.

## [0.12.0] - 2026-08-26

### Added

- Blueprint deployment responses now include the exact agent, function, and MCP
  server IDs created by the deployment.

## [0.11.0] - 2026-08-25

### Removed

- `invoiceDocumentUrl` from `Invoice`; generated statements are PDF-only and
  continue to use the existing `invoicePdf` field.

## [0.10.1] - 2026-08-25

### Changed

- Documented that knowledge base searches containing a video in the vector
  top-K skip reranking and return vector-similarity scores.

## [0.10.0] - 2026-08-25

### Added

- **Managed connections** — catalog, create, authorization, reconnect, disconnect,
  and delete endpoints for OAuth-backed native integrations and remote MCP
  servers.
- **Gmail event triggers** — triggers can bind a `connection_id` and
  provider-defined `event_type` for managed event delivery.
- **Connection-backed MCP metadata** — MCP resources can identify their managed
  connection and preserve published version bindings during execution.

## [0.9.0] - 2026-08-20

### Added

Billing statements are moving from monthly to weekly, and the `Invoice`
response did not carry enough to render a week: it had only the net credit
figure, so a client could not show how the balance moved.

- **`Invoice.creditedCents` / `Invoice.debitedCents`** — gross credits and debits for the period. `creditsCents` is unchanged and remains net.
- **`Invoice.revision`** — statement revision. Corrections append a revision rather than rewriting the statement, so a client can tell it is holding a superseded copy.
- **`Invoice.usageByDay`** — per-UTC-day usage for the period, as `UsageDay` (`date`, `amountCents`). Omitted when empty.

### Changed

No field changed shape or meaning. Two existing fields gained descriptions,
because their names date from Stripe invoicing and mislead on a prepaid
statement:

- **`amountDue`** is the magnitude of a negative closing balance, not an unpaid bill.
- **`hostedInvoiceUrl`** is Stripe-only and is empty on a statement-backed response.

## [0.8.0] - 2026-08-20

### Added

- **Knowledge base document media** — `GET /v1/{workspaceId}/knowledgebases/{kbId}/documents/{docId}/media` mints a fresh playable URL. Search hits and document payloads now include `media_href`, `expires_at`, and `expires_in`.

## [0.7.0] - 2026-08-15

### Added

The public spec now covers the full CLI-reachable customer API, not just
custom-model import and inference. Generated clients in any language can
target the agent platform from this version.

- **Agents, functions, MCP servers, workflows** — CRUD, publish, run/test/dry-run, bundle, versions.
- **Executions** — list/get. `exec_` / `test_` ids on the control plane; UUID operation ids on the gateway.
- **Triggers** — workspace-scoped CRUD plus nested `/workflows/{id}/triggers`.
- **Knowledge bases** — CRUD, documents, search, batch, async ingest, embedding models. Paths are the customer CP form `/v1/{workspaceId}/knowledgebases/...`.
- **Imported models** — full workspace CRUD (discover/test remain on the inference host).
- **Organizations, workspaces, members, invitations, API keys**.
- **Blueprints** — catalog list/get and workspace deploy.
- **Connectors** — `GET /v1/connectors/catalog`.
- **Embed** — `POST /v1/{workspaceId}/embed`.
- **Storages (REST)** — `/v1/{workspaceId}/storages` overlay used by the UI/SDK.
- **Object storage (S3 overlay)** — `https://storage.graphn.ai/{bucket}/{key}` with MPU and presign query dispatch.
- **Gateway batch and async** — submit, poll, items, JSONL output, cancel.

### Changed

- `info.description` now describes the agent platform and four hosts
  (control plane, inference, gateway, storage).
- Per-operation `servers` overrides added for gateway and storage operations.

## [0.6.0] - 2026-08-11

### Added

- `POST /v1/{orgId}/billing/tour-grant` for claiming the one-time cardless
  onboarding-tour credit grant.

## [0.5.1] - 2026-08-09

### Added

- `invoiceDocumentUrl` on `Invoice` for non-PDF statement artifacts (currently
  HTML). This keeps `invoicePdf` literal so clients that assume PDF MIME /
  filenames are never handed HTML.

## [0.5.0] - 2026-08-08

### Added

- `GET /v1/{orgId}/billing/invoices/{periodStart}` returning one statement's
  detail.
- `periodStart`, `periodEnd`, `openingCents`, `usageCents`, `creditsCents` and
  `closingCents` on `Invoice`, so a client can show how a period reached its
  closing balance instead of a single amount due.
- `emptyReason` (`no_billing_history` | `statements_not_generated_yet`) on the
  list response, which separates an organization that has never transacted from
  one whose statements have not been cut yet. Both previously returned an empty
  list, so a client could not tell a new account from a pending snapshot.

### Changed

- **Breaking:** `Invoice.status` is now an enum of `closed` | `current`. It
  previously carried Stripe's invoice status verbatim.
- **Breaking:** `hostedInvoiceUrl` and `invoicePdf` are no longer required.
  Statements are assembled from the billing ledger rather than Stripe, so there
  is no hosted page or PDF for a statement to link. Both remain as optional
  properties for Stripe-era rows.
- The `billing/invoices` endpoints are documented as statements. Billing is
  prepaid credits, so a closed period is a usage statement, not a payable
  invoice. The paths keep the `invoices` name so client routing is unaffected.

## [0.4.0] - 2026-07-31

### Added

- `allowNegativeBalance` and `negativeLimitCents` on `BillingEntitlements`, so a
  client can tell an organization on invoice terms apart from one that is
  overdrawn and blocked.

## [0.3.0] - 2026-07-24

### Added

- Organization billing account, payment-method, invoice, entitlement,
  free-grant, usage, and top-up endpoints.
- Admin billing state, override, and credit-grant endpoints, including explicit
  billing-account existence and concrete OpenMeter grant IDs.

## [0.2.2] - 2026-05-26

### Added

- `ValidateModelRequest.weight_source` (`huggingface` default,
  `s3_assume_role` opt-in) plus `s3_url` / `s3_role_arn` /
  `s3_external_id` siblings. The `s3_assume_role` validate path
  unlocks pre-deploy architecture checks for BYOM imports without
  forcing a multi-minute download Job to surface a "this model
  isn't supported" error. AF chains the same two-hop AssumeRole
  the smart-loader uses and probes `<s3_url>config.json` directly.
  `s3_presigned` is intentionally not accepted: presigned URLs
  deliver a single archive object and architecture detection
  requires the full extract.
- `ValidateModelRequest.base_model_id`: LoRA base override / hint
  on the validate path, mirroring `CustomModelCreate.base_model_id`.
  Pre-existing in AF's Pydantic schema; codifying it here closes the
  contract drift the AF-side OpenAPI contract test was xfailing on.

### Changed

- `CustomModelCreate.s3_url` semantics for `weight_source=s3_assume_role`:
  the AF smart-loader's AssumeRole arm now uses `aws s3 sync`
  (raw-directory) instead of `aws s3 cp + tar/pigz/xz/zip` extract.
  The spec doesn't formally restrict the URL shape (still a free-form
  string up to 2048 chars) but AF returns 422 when the URL doesn't
  end with `/` on this weight source. Customers should point at the
  prefix containing `config.json` + safetensors in HuggingFace
  layout. tar.gz / zip uploads are unsupported on this path going
  forward.

## [0.2.1] - 2026-05-21

### Added

- `CustomModelCreate.base_model_id`: caller-supplied base for LoRA
  imports. For `weight_source=s3_*` this is the only way to classify
  the bundle as a LoRA adapter at create-time (omitting it routes
  the request through the base path and surfaces an actionable
  `failed` status if the bundle turns out to be a LoRA adapter). For
  `weight_source=huggingface` it **overrides**
  `adapter_config.json::base_model_name_or_path` from the upstream
  repo, which makes adapters trained against a local filesystem
  path (e.g. `C:/users/.../base`) usable without editing the
  adapter config. Must be in the platform's LoRA base allowlist.

### Changed

- `CustomModel.artifact_type` description rewritten to drop the
  "lazy detection on the roadmap" caveat; classification is eager
  for both `huggingface` (via `adapter_config.json` probe) and
  `s3_*` (via the new `base_model_id` field on `CustomModelCreate`).
- `CustomModel.base_model_id` description rewritten to call out
  the new override semantics for HuggingFace imports.

## [0.2.0] - 2026-05-20

### Removed (BREAKING)

- `WeightSource` enum loses the `lora_huggingface`, `lora_s3_presigned`,
  and `lora_s3_assume_role` values. Callers now always pass one of the
  three base values (`huggingface | s3_presigned | s3_assume_role`).
  Whether the import is a base checkpoint or a LoRA adapter is no
  longer declared on the wire; it's derived (eager for HuggingFace via
  `adapter_config.json`, lazy for S3) and surfaced on the model record
  via the new `artifact_type` field. Existing records with a legacy
  `weight_source` are silently translated on read.

### Added

- `CustomModel.artifact_type` (`base | lora | null`): explicit
  classification of the import. `null` means the platform has not yet
  classified the bundle (S3 imports until lazy detection lands).
- `CustomModel.base_model_id`, `CustomModel.lora_adapter_name`,
  `CustomModel.lora_rank`: previously implicit, now first-class
  read-only fields on the model record.

## [0.1.5] - 2026-05-18

### Added

- `ValidateModelResponse` gains three fields so the import UX can
  collapse its two-row "Base vs LoRA" picker into a single Source
  row: `artifact_type` (`base` | `lora`), `detected_base_model_id`,
  and `lora_rank`. AF sets them after probing `adapter_config.json`
  server-side; the `base` default means existing SDK callers see no
  behaviour change.
- `PATCH /v1/{workspaceId}/custom-models/{modelId}` (`updateCustomModel`)
  for in-place updates to a small whitelist of post-create-mutable
  fields: `name`, `min_replicas`, `max_replicas`, `cooldown_seconds`.
  The bounds fields are applied to the live KServe `InferenceService`
  with no rolling restart -- useful for pinning a hot model online
  before a traffic spike or widening the autoscaling ceiling.
- `CustomModelUpdate` schema for the new PATCH payload.

## [0.1.4] - 2026-05-08

Patch release. Re-introduces the `getSupportedArchitectures` operation
that was removed in `0.1.1` (this time backed by a real control-plane
proxy to AF), and adds the `model_size_gb` hint that AF's
`ValidateModelRequest` already accepts.

### Added

- `getSupportedArchitectures` (`GET /v1/{workspaceId}/custom-models/supported-architectures`)
  and the `SupportedArchitectures` / `ArchitectureInfo` component
  schemas. The control plane proxies to AF's `/v1/custom-models/supported-architectures`
  (registered in `app/custom_models/router.py`), so the endpoint now
  returns the real architecture catalog instead of 404.

  Re-adding the operation that `0.1.1` removed is a non-breaking
  superset for clients — a 404 path becomes a documented 200, and no
  existing consumer was relying on the absence.

- `ValidateModelRequest.model_size_gb` (integer, optional, 1–500). When
  the caller already knows the on-disk weights size, supplying this hint
  lets the platform size the model-weights PVC from the hint instead of
  waiting for a HuggingFace head-bytes probe — the probe still runs and
  wins when AF can resolve a real number, but providing this avoids the
  validate-time stall on very large models where the probe is slow.

  AF has accepted this field on the request since the `model_size_gb`
  PVC sizing landed (see `app/custom_models/schemas.py`); the spec now
  reflects what the live API has been silently honoring.

## [0.1.3] - 2026-05-08

Patch release. Tightens `CustomModelCreate.s3_role_arn` to require
the role name to start with `graphn-byom-`, matching the IAM scoping
the platform now enforces.

### Changed

- `CustomModelCreate.s3_role_arn` `pattern` tightened from
  `^arn:aws:iam::\d{12}:role/.+$` to require the role name (the
  segment after `:role/`) to start with `graphn-byom-` (e.g.
  `arn:aws:iam::123456789012:role/graphn-byom-s3-reader`). GraphN's
  platform IAM policy is now scoped to that prefix as a defense-in-
  depth boundary, and the customer-facing CloudFormation template
  enforces the same constraint at stack-create time, so callers using
  the Quick Create flow are unaffected. Manual integrations that
  named their role something else will need to recreate it under the
  `graphn-byom-` prefix; otherwise the API now returns 422 at
  create-model time instead of the deploy failing later with
  `AccessDenied` from STS.

## [0.1.2] - 2026-04-25

Patch release. Tightens `huggingface_model_id` requirement to all
weight sources (matching what the web UI has always sent), updates the
contact link, and scrubs `vLLM` / `--served-model-name` references
from customer-facing descriptions in favor of engine-agnostic phrasing.

### Fixed

- `info.contact.url` now points at the public OpenAPI repo's issue
  tracker (`github.com/voltagepark/graphn-openapi/issues`) instead of
  the placeholder `https://graphn.ai/support`, which never resolved to
  a real page (the SPA's catch-all route returned 200 for it). Same
  class of fix as the `docs.graphn.ai` removal in v0.1.1.

### Changed

- `CustomModelCreate.huggingface_model_id` is now **required for all
  `weight_source` values**, not just `huggingface`. It is the
  canonical model identifier the inference endpoint advertises and
  the value clients pass in `model` for chat completions, so without
  it S3 imports produced models that could never be addressed via
  inference (404). The web UI has always required this as the
  "Model ID" field; the spec and the control-plane validator now
  match that contract.

  This is a tightening of the schema, but matches the actual
  successful-deployment shape used by the web UI today, so existing
  S3 deployments that worked are unaffected. Callers that
  previously omitted `huggingface_model_id` for S3 sources will now
  receive a 422 at create time instead of silently producing an
  unreachable model.

- `s3_url` and `s3_role_arn` descriptions updated to call out that
  their conditional requirement is enforced by the control plane
  (and the Python SDK) rather than encoded via JSON Schema
  `if/then`, for OAS-3.0-tooling compatibility.

- `VALIDATION_ERROR` example updated to reflect the broadened
  `huggingface_model_id` requirement.

## [0.1.1] - 2026-04-25

Patch release. No new operations; small spec hygiene + docs fixes.

### Removed

- `getSupportedArchitectures` (`GET /v1/{workspaceId}/custom-models/supported-architectures`)
  and the `SupportedArchitectures` / `ArchitectureInfo` component schemas.
  This operation was declared in v0.1.0 but never implemented in the
  control plane (returned 404). Removed before any client could rely
  on it.

### Fixed

- Public mirror's `README.md` now points to the real docs host
  (`https://graphn.ai/docs` and `https://graphn.ai/api`) instead of
  the placeholder `docs.graphn.ai` subdomain that was never set up.

## [0.1.0] - 2026-04-24

### Added

- Initial public release of the GraphN OpenAPI 3.1 specification.
- Custom model lifecycle: `createCustomModel`, `listCustomModels`,
  `getCustomModel`, `refreshCustomModel`, `wakeCustomModel`,
  `deleteCustomModel`, `validateCustomModel`,
  `getCustomModelAccess`, `getGpuHours`.
- Workspace secrets: `createSecret`, `listSecrets`, `getSecret`,
  `updateSecret`, `deleteSecret`.
- OpenAI-compatible inference (`model.graphn.ai`):
  `createChatCompletion`, `listModels`, `createSpeech`, `listVoices`.
- Imported (BYO) model discovery: `listImportedModels`, `testImportedModel`.
- Per-operation `servers` overrides so generated clients route control-plane
  vs inference traffic correctly out of the box.
- Bearer (`gn_...`) API key auth scheme.
- Standard error envelope: `{ "code": "...", "message": "..." }`.
