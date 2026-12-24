# Project — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/project/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers in the approved operating scope. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Process outcome consumption (target compatibility 1)

This optional owner-side integration uses only Process's published root target operations, not Process implementation or a new workflow engine. Actual source instance subject, scope, definition version, expected subject and source correlation are bound to the current owner resource. The owner retains all domain decisions; no Process progress, work, approval or receipt commits an order, payment, milestone, or other domain effect. An unknown/stale/contested outcome never qualifies a gate.

```ts
import type { ProcessOperations, Context, Ref, ProcessRef, StartRequest, InstanceSummary, Outcome, Read, Receipt } from '@nuxt-layers/process'
export type ProcessConsumer<E> = Pick<ProcessOperations<E>, 'startInstance' | 'getInstance' | 'getOutcome' | 'getReceipt' | 'submitSourceEvidence'>
```

Compose the optional provider only for selected scope/feature; use exact owner-controlled request facts, published Process definition/version and stable sourceCorrelationKey/commandId. Source service identity and explicit permission, no raw client actor. The provider is authoritative for progression; on pending/unknown reconcile by original receipt or query and do not start another instance. On outcome use getOutcome with the original expected subject reference, require a current qualification, exact resource/definition/revision scope and required disposition; independently re-evaluate the owner's own commitment rules and process invalidation when observed or on re-read. If unavailable, native operation that does not require a selected Process gate remains available; a required gate holds, never falls through. This is a bounded optional target binding, no mandatory reverse dependency or claim of whole-artefact acceptance.

Project maps the qualified source outcome to its existing ingestObservation or source reconciliation input for milestone/closure evidence. Preserve outcome ref, qualification, source revision, observed time and exact project or milestone subject; do not mutate the Project milestone from Process's event. Project applies its own acceptance procedure, scoped permissions and evidence gates. No link grants access or causes an automatic milestone decision.
