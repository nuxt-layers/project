# Project public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/project` |
| Capability | `Project`; platform domain capability, headless with optional presentation |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

Project owns project identity, charter, plan, baselines and forecasts, milestone acceptance, programme and portfolio groupings, project role references, risk and issue decisions, evidence associations, progress observations and closure. It does not own accounts, permissions, task or process execution, working time, funds, actual costs, file content or publication, and it never changes another owner's record.

The words *must*, *must not* and *may* state requirements. Everything here is a requirement on the implementation unless it is stated as a consumer obligation.

## 1. Install

```json
"@nuxt-layers/project": "github:nuxt-layers/project#master"
```

| Import | Runs | Gives |
|---|---|---|
| `@nuxt-layers/project` | Nuxt layer | HTTP routes; pages and components when the GUI is enabled; `provideProject`, `useProject` |
| `@nuxt-layers/project/server` | Server | `composeProject`, `createProjectHttpHandler`, `createProjectProcedureSource`, `projectSettingDeclarations`, `projectPermissions` |
| `@nuxt-layers/project/contracts` | Any | Every type in this document, `PROJECT_ERRORS`, `PROJECT_LIMITS`. No framework import |
| `@nuxt-layers/project/client` | Any | `createProjectClient` |
| `@nuxt-layers/project/migrate` | Deployment only | `migrateProject` |
| `@nuxt-layers/project/messages` | Any | `projectMessages`, `ProjectMessageKey`, `projectHelpResources` |
| `@nuxt-layers/project/report-source` | Server | `createProjectReportSource` |
| `@nuxt-layers/project/search-source` | Server | `createProjectSearchSource` |
| `@nuxt-layers/project/testing` | Tests only | `createProjectSubstitute` |

Provision a PostgreSQL 18 database as described in `infrastructure-requirements.json`, then run `migrateProject({ pool })` with the migration identity before the host starts. The runtime identity must not own or alter the `project` schema.

```ts
// server/plugins/project.ts — the whole capability-specific composition
import { composeProject } from '@nuxt-layers/project/server'
import { provideProject } from '#imports'

export default defineNitroPlugin(async (nitroApp) => {
  const host = useHostProviders()          // the host's already composed providers
  const project = await composeProject({
    installationId: host.installationId,
    database: host.pools.project,
    iam: host.iam,
    clock: host.clock,
    configuration: host.configuration,
    policy: host.policy,
    audit: host.audit,
    workload: host.workload
  })
  provideProject(project)
  nitroApp.hooks.hook('close', () => project.stop())
})
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager', '@nuxt-layers/project'],
  project: { basePath: '/project', gui: true }
})
```

| Mode | Select |
|---|---|
| Headless, no Nuxt | `composeProject` and `createProjectHttpHandler(project)` from `/server` |
| Headless, Nuxt host | The layer with `project.gui: false`; UI and Theme Manager are not needed |
| Workspace | The layer with `gui: true`, UI and Theme Manager |

The factories, besides `composeProject` (§3):

```ts
import type { ConfigurationSettingDeclaration } from '@nuxt-layers/configuration/contracts'
import type { PermissionDefinition } from '@nuxt-layers/authorisation'
import type { ReportSource } from '@nuxt-layers/reporting/contracts'
import type { SearchSourceProvider } from '@nuxt-layers/search/server'

export declare function migrateProject(options: { pool: SqlPool }): Promise<{ version: number; applied: readonly string[] }>
export declare function createProjectHttpHandler<E>(project: ProjectComposition<E>):
  (event: E, request: { method: string; path: string; query: Readonly<Record<string, string | readonly string[]>>
    headers: Readonly<Record<string, string>>; body?: string }) =>
    Promise<{ status: number; headers: Readonly<Record<string, string>>; body: string }>
export declare function createProjectClient(options: { baseUrl: string; fetch?: typeof fetch }): ProjectClient
export declare function createProjectReportSource<E>(project: ProjectComposition<E>): ReportSource
export declare function createProjectSearchSource<E>(project: ProjectComposition<E>): SearchSourceProvider
export declare const projectSettingDeclarations: readonly ConfigurationSettingDeclaration[]
export declare const projectPermissions: readonly PermissionDefinition[]
export declare function provideProject<E>(project: ProjectComposition<E>): void     // Nuxt server
export declare function useProject<E>(): ProjectComposition<E>                      // Nuxt server
export declare class ProjectCompositionError extends Error {
  code: 'MISSING_PROVIDER' | 'INVALID_PROVIDER' | 'MISSING_FEATURE_PROVIDER' | 'SUBSTITUTE_REFUSED'
    | 'SCHEMA_INCOMPATIBLE' | 'RUNTIME_ROLE_MISMATCH' | 'INVALID_SETTINGS'
}
```

`composeProject` rejects with `ProjectCompositionError`, without starting, when a required option is missing (`MISSING_PROVIDER`), a provider lacks a function (`INVALID_PROVIDER`), a selected feature has no provider (`MISSING_FEATURE_PROVIDER`), a test substitute is offered in operation (`SUBSTITUTE_REFUSED`), the schema is absent or incompatible (`SCHEMA_INCOMPATIBLE`), the runtime identity owns the schema (`RUNTIME_ROLE_MISMATCH`) or a setting is invalid (`INVALID_SETTINGS`). The message names the option, never a value.

## 2. Settings

`projectSettingDeclarations` are registered with Configuration (owner `project`, version 1). Configuration owns values, precedence (installation, then tenant, then organisation, then personal, only within the scopes listed), revisions, change authority and the administration screen. Policy and legal constraints and the limits in §5.3 always prevail. Project holds no secrets.

| Key | Type and default | Configuration scopes | Rule and effect of a change |
|---|---|---|---|
| `project.default-zone` | IANA zone; `UTC` | platform, tenant, group, account | New drafts only |
| `project.require-funding` | boolean; `false` | platform, tenant, group | Cannot weaken a policy that requires funding; read at each decision |
| `project.source-max-age-seconds` | integer 60–86400; `3600` | platform, tenant, group | A shorter source expiry wins; applies at the next qualification |
| `project.reminder-offsets-days` | up to 10 unique integers 0–90; `[7,1,0]` | platform, tenant, group | An empty list turns reminders off where policy permits; schedules regenerate without duplicates |
| `project.archive-retention-days` | integer 1–36500; `2555` | platform, tenant | A qualified legal instruction overrides; reducing it purges nothing automatically |
| `project.draft-retention-days` | integer 1–3650; `90` | platform, tenant | Never-submitted, unreferenced, unheld drafts only |
| `project.max-projects` | integer 1–10000; `10000` | platform, tenant | Lowering it keeps existing records and refuses new ones |
| `project.gui-enabled` | boolean; `true` when the GUI is selected | platform | Deployment selection, not a permission; applies on recomposition |

Scope mapping: installation is `platform`, organisation is `group`, personal is `account`. Keys that allow `account` scope are declared `accountOperational` with `organisational` sensitivity. If a required value or revision cannot be read, affected changes are refused; reads continue. Recorded decisions keep the revision they used.

## 3. Host passes

```ts
import type { ScopedIAM } from '@nuxt-layers/iam-integration'
import type { ClockPort } from '@nuxt-layers/clock/core'
import type { getConfiguration } from '@nuxt-layers/configuration'
import type { PolicyService } from '@nuxt-layers/policy'
import type { Audit } from '@nuxt-layers/audit'
import type { WorkflowService, SourceBindingRegistration } from '@nuxt-layers/workflow'
import type { MqService } from '@nuxt-layers/message-queue/server'
import type { ProcessOperations } from '@nuxt-layers/process'
import type { AccountingService } from '@nuxt-layers/accounting/server'
import type { V1 as NotificationsV1 } from '@nuxt-layers/notifications'
import type { LoggingService } from '@nuxt-layers/logging'

export interface SqlClient {
  query(text: string, values?: unknown[]): Promise<{ rows: unknown[]; rowCount: number | null }>
  release(destroy?: boolean | Error): void
}
export interface SqlPool { connect(): Promise<SqlClient> }

export type ProcessConsumer<E> = Pick<ProcessOperations<E>,
  'startInstance' | 'getInstance' | 'getOutcome' | 'getReceipt' | 'submitSourceEvidence'>

export interface ProjectCompositionOptions<E> {
  installationId: string
  database: SqlPool
  iam: ScopedIAM<E>
  clock: ClockPort
  configuration: { getConfiguration: typeof getConfiguration }
  policy: Pick<PolicyService<E>, 'registerDefinitions' | 'evaluatePolicy' | 'qualifyEvaluation'>
  audit: Pick<Audit<E>, 'submit' | 'reconcileReceipt'>
  workload: (operation: ServerOnlyOperation) => Promise<E>   // trusted context for Project's own background work

  procedures?: Pick<WorkflowService<E>, 'requestApproval' | 'getOutcome' | 'withdrawCase'>
  procedureRoutes?: readonly ProjectProcedureRoute[]     // required with procedures (§3.3)
  processes?: ProcessConsumer<E>
  accounting?: Pick<AccountingService,
    'reserveBudget' | 'getCommitment' | 'listBudgets' | 'listRates' | 'queryFinancialReport'>
  notifications?: Pick<NotificationsV1.Notifications<E>, 'submitNotice'>
  logging?: Pick<LoggingService, 'submit'>
  sources?: readonly ProjectSourceReader<E>[]
  protection?: ProjectProtectionPort<E>
  events?: Pick<MqService<E>, 'handoff' | 'reconcileCustody'>
  signals?: ProjectSignalSink
  features?: readonly ProjectFeature[]     // selected gated features; each then requires its provider
}

export type ProjectFeature = 'procedures' | 'processes' | 'finance' | 'privacy' | 'legal-holds'
export type SourceOwner = 'task' | 'time-attendance' | 'storage' | 'publisher' | 'integrations' | (string & {})

/** Project-owned consumer port. One per source owner; a reader is read-only. */
export interface ProjectSourceReader<E> {
  readonly owner: SourceOwner
  read(context: E, input: { refs: readonly Ref[]; correlationId: string; signal: AbortSignal }):
    Promise<readonly SourceReading[]>          // one per ref; unknown refs are 'unavailable', never omitted
}
export interface SourceReading {
  ref: Ref
  status: 'current' | 'stale' | 'unavailable' | 'conflict' | 'withdrawn'
  coverage: 'complete' | 'partial' | 'unknown'
  effectiveAt?: Instant; observedAt: Instant; validUntil?: Instant
  digest?: string
  title?: string; resourceType?: string        // only what the caller may see
  condition?: 'accepted' | 'completed' | 'available' | 'not-met' | 'unknown'
  progressBasisPoints?: number                 // source measure, never Project acceptance
  effortMinutes?: number                       // Task effort or approved time, labelled by owner
}

/** Project-owned consumer port over Privacy and Legal Compliance (§3.4). */
export interface ProjectProtectionPort<E> {
  check(context: E, input: { resource: ResourceRef; scope: ProjectScope
    action: 'disclose' | 'change' | 'dispose'; purpose: string; correlationId: string }):
    Promise<{ outcome: 'clear' | 'restricted' | 'held' | 'unknown'; constraintRevision?: string
      dispositionAuthority?: Ref; validUntil?: Instant }>
  reserveDisposition(context: E, binding: DispositionBinding): Promise<ReservationAnswer>
  admitDisposition(context: E, input: { reservationId: string; binding: DispositionBinding }):
    Promise<ReservationAnswer>
  cancelDisposition(context: E, input: { reservationId: string; binding: DispositionBinding }):
    Promise<ReservationAnswer>
  recordDispositionReceipt(context: E, input: { reservationId: string; binding: DispositionBinding
    outcome: 'committed' | 'refused' | 'unknown' }): Promise<{ state: 'recorded' | 'duplicate' | 'gap' | 'unknown' }>
}
export interface DispositionBinding {
  target: Ref; targetRevision: string; constraintRevision: string; dispositionAuthority: Ref
  fenceId: string; action: 'archive' | 'correct' | 'erase'; requestId: string
}
export type ReservationAnswer =
  | { status: 'verified'; reservationId: string; expiresAt: Instant
      state: 'prepared' | 'admitted' | 'completed' | 'cancelled' | 'expired' | 'uncertain' }
  | { status: 'restricted' | 'unknown' | 'unavailable'; code: string }
export interface ProjectProcedureRoute {
  id: string                        // procedure ID declared in project.governed-operation
  route: Ref                        // active Workflow route: owner 'workflow', id = routeId, revision = version
  mandatoryStages: readonly string[]
}
export interface ProjectSignalSink {
  metric(name: string, value: number, labels: Readonly<Record<string, string>>): void   // never throws
}
```

`composeProject<E>(options: ProjectCompositionOptions<E>)` resolves to:

```ts
export interface ProjectComposition<E> {
  service: ProjectContractService<E>                // §4
  tasks: readonly ProjectTask[]                     // maintenance contributions for a scheduler
  health(context: E): Promise<QueryResult<ProjectHealth>>   // service.getHealth with no filter
  stop(): Promise<void>                             // stop admission, drain or checkpoint, release leases
}
export interface ProjectTask {
  name: 'project.reminders' | 'project.outbox' | 'project.reconcile' | 'project.disposition'
  every: string                                     // ISO 8601 duration
  run(occurrence: { occurrenceId: Uuid; dueAt: Instant; signal: AbortSignal }): Promise<MaintenanceReceipt>
}
```

A host that selects Scheduler registers `tasks` through Scheduler's own contract; without it an authorised operator calls `runMaintenance`. No request path depends on a timer.

### 3.1 Required providers

| Provider | What Project uses | When unavailable or unknown |
|---|---|---|
| IAM through `iam-integration` | `resolveScopedCaller`, `decideScoped` | Refuse (fail closed) |
| Clock | `ClockPort.now`; the Clock package's zone functions | `project.clock.unavailable` for time-sensitive changes; deadline status `unknown` |
| UUID Generator | `generateUuid` (package dependency; see *UUID Generator dependency binding*) | Refuse creation |
| Configuration | `getConfiguration`, setting declarations | Refuse affected changes |
| Policy | Definition `project.governed-operation` (§3.3); evaluate and qualify | Refuse (fail closed) |
| Audit | `submit`, `reconcileReceipt`; source `project` | Governed effects stay pending (§5.6) |
| Error Normalisation | `normaliseError` with `PROJECT_ERRORS` (package dependency) | Safe `project.operation.failed` |
| PostgreSQL | Schema `project` | Refuse readiness |

A personal scope is the person's IAM personal group (tenant and group). An installation-personal scope without a tenant cannot be represented by the IAM contract and is refused with `project.scope.denied`.

### 3.2 Optional providers

Absence disables exactly the named behaviour. Nothing else changes.

| Option | Provider and operation used | Absent | Selected but failing |
|---|---|---|---|
| `procedures` | Workflow `requestApproval`, `getOutcome`, `withdrawCase` (§3.3) | Native independent approval applies; if Policy requires a procedure, the change is held | Hold the gated action |
| `processes` | Process operations (see *Process outcome consumption*) | Native operation; a required gate holds | Pending or unknown; reconcile |
| `accounting` | Budget reservation, budgets, rates, actuals | Planned budget only; actuals and variance unknown; `requestAllocation` refused with `project.source.unavailable`; a funding gate holds | Funding pending; never retried blind |
| `notifications` | `submitNotice` for reminders | Deadlines shown in the workspace only | Retried per §5.6; never changes state |
| `sources` reader `task` | Task progress, completion, verification, effort | References stay informational; progress is self-reported | `unavailable` or `stale` |
| `sources` reader `time-attendance` | Approved time statements | Approved effort unknown | `unavailable` |
| `sources` reader `storage`, `publisher` | Delivery availability, publication revision | Reference shown as unavailable; nothing copied | `unavailable` |
| `protection` | Privacy restrictions and retention, Legal Compliance holds and disposition reservations (§3.4) | No external restriction is assumed; features `privacy` or `legal-holds` require it | `unknown` blocks affected disclosure, change or disposal |
| `events` | Message Queue `handoff`, `reconcileCustody`; Project implements the source claim port | Events stay in the outbox for later delivery | Pending until custody is accepted |
| `logging`, `signals` | Diagnostics, metrics | No diagnostics | No effect on outcomes |

Theme Manager and UI are required only for the workspace. Help, Reporting and Search consume Project contributions; Project never calls them.

Integrations delivers synchronised observations to `ingestObservation` under a registered workload; Project has no reader for it.

`sources`, `protection` and `signals` are Project-owned receiving ports. The host adapts them from each provider's published operations (§3.4); an adapter maps vocabulary only, decides nothing and passes every failure through.

### 3.3 Governed procedures

Project declares the Policy definition `project.governed-operation`, version 1, with facts `operation`, `state`, `amount`, `currency`, `evidence-status` and `role`, source operations equal to the mutating operation names of §4.3, and one procedure per `procedureRoutes` entry, whose string-list parameter `mandatory-stages` names the stages. When an evaluation returns `requiredProcedures`, Project opens the cases itself:

1. It commits the request without effect: a proposal for baseline, closure, cancellation, reopening and milestone submission, otherwise a `pending` receipt. The receipt has `pendingOn: ['procedure']`.
2. For each distinct required route it calls `requestApproval` with the workload identity and a `governed` admission: `requestId` is the originating `commandId`, `action` is `project.<operation>`, `subject` is the exact resource and revision, `evaluation` and `requirements` are Project records, and `binding.digest` is `sha256-v1` over Workflow's canonical source bytes of `{operation, subject, facts}`. Participants are the requester and the beneficiary and affected accountable subjects. One `commandId` is allocated and stored per request and route before the first call, so a retry never opens a second case. Workflow scopes are installation or tenant: a project's tenant scope maps to the tenant, with `ownerGroupId` where a group owns it; where the scope cannot be mapped without widening it, a required procedure holds the change.
3. A decision, or for other operations the reconciliation task, calls `getOutcome` with the same binding. Only `valid` qualification with `approved` disposition for every required route counts. Project rechecks authority, revision and policy, then commits. `rejected`, `expired`, `withdrawn` or `cancelled` refuses the request; `invalid`, `pending`, `contested` or `unavailable` holds it.
4. Superseding or withdrawing the request calls `withdrawCase`.

A required procedure adds to the independent `project:approve` decision where one exists; it never replaces it.

```ts
export declare function createProjectProcedureSource<E>(options: {
  installationId: string; database: SqlPool; workloadId: string
  policy: Pick<PolicyService<E>, 'qualifyEvaluation'>
  workload: ProjectCompositionOptions<E>['workload']
}): SourceBindingRegistration        // owner 'project'; pass it to Workflow's `sources`
```

It is read-only, uses only Project's database and Policy, and never depends on Workflow or `composeProject`, so the host composes it first. It answers `confirmed`, with policy revisions, provenance, `validUntil` and the requirements (`requirementId` from the Policy requirement, `revision` from the definition, `route` and `mandatoryStages` from the entry) only while the request, revision and evaluation are unchanged; otherwise `withdrawn` or `replace` transitions, `not-required`, `invalid` or `unavailable`. The host grants the workload Workflow's case request and outcome read permissions.

### 3.4 Binding the receiving ports

| Port member | Published or designed provider operation | Mapping |
|---|---|---|
| `sources` `task` | Task design `getTaskSummaries`, `getTask` (permission to view tasks) | State, qualification and progress; omitted or unauthorised IDs are `unavailable`; a withdrawn or contested outcome is never `accepted` or `completed` |
| `sources` `time-attendance` | Time and Attendance design `getApprovedTimeStatement` | Approved minutes and statement revision; superseded is `stale` |
| `sources` `storage` | Storage `head` | Present and eligible is `current`; anything else `unavailable`; no bytes are read |
| `sources` `publisher` | Publisher `getPublishedDocument` for the viewer | A rendered document is `current` with its revision; `null` is `unavailable` |
| `protection.check` | Privacy `resolveDisclosure`, `resolveRetention`; Legal Compliance `getQualifiedConstraints`, `listHolds` | The most restrictive answer wins; an active hold is `held`; anything not positively permitted or not applicable is `unknown` or `restricted` |
| `protection` disposition members | Legal Compliance `reserveDisposition`, `admitDisposition`, `cancelDisposition`, `recordDispositionReceipt` | Members carry unchanged; `rejected` authority or hold is `restricted`, a rejected receipt is `gap` |
| `signals.metric` | Observability signal intake | Name, value and tenant-free labels |

Task and Time and Attendance publish no contract signature for these operations yet, so their adapters are written when they do. Until then a host leaves the reader unbound, and a substitute reader implements `ProjectSourceReader` exactly.

## 4. Client and server functions

Server functions take the request event first. The client takes the same input without it. Commands always resolve to a `Receipt`; queries always resolve to a `QueryResult`. Neither throws for a business, permission or provider failure.

```ts
import { createProjectClient } from '@nuxt-layers/project/client'

const project = createProjectClient({ baseUrl: '/api/project/v1' })
const receipt = await project.createProject({
  commandId: crypto.randomUUID(), scope: { kind: 'tenant', tenantId, groupId },
  code: 'HQ-REFIT', name: 'Headquarters refit', zone: 'Europe/London',
  charter: { objective: 'Refit the second floor.', scopeIn: '', scopeOut: '', successCriteria: [] }
})
if (receipt.state === 'committed') await project.getProject({ projectId: receipt.resource!.id })
```

### 4.1 Common types

```ts
export type Uuid = string            // canonical lowercase
export type Instant = string         // RFC 3339 UTC
export type LocalDate = string       // YYYY-MM-DD
export type Decimal = string         // non-negative unless stated, no exponent
export type Zone = string            // IANA name accepted by Clock

export interface Money { currency: string; amount: Decimal }     // ISO 4217; scale of the currency
export interface Period { start: LocalDate; end: LocalDate }     // inclusive start, exclusive end
export interface Ref { owner: string; type: string; id: string; revision?: string }
export interface SubjectRef { kind: 'principal' | 'group'; id: string }
export interface ResourceRef { type: ResourceType; id: string; projectId?: Uuid; revision: number }
export type ResourceType = 'project' | 'charter' | 'plan' | 'milestone' | 'forecast' | 'grouping'
  | 'membership' | 'role' | 'observation' | 'register-item' | 'evidence' | 'decision' | 'proposal'
  | 'export' | 'allocation-request'

export type ProjectScope =
  | { kind: 'personal'; tenantId: string; groupId: string; accountId: string }
  | { kind: 'organisation'; tenantId: string; groupId: string; organisationId: string }
  | { kind: 'tenant'; tenantId: string; groupId: string }
  | { kind: 'platform' }                        // only where policy explicitly governs it

export interface Command { commandId: Uuid }                          // client generated, one per intent
export interface Revised extends Command { expectedRevision: number } // of the object named in the input
export interface Reasoned { reason: string }                          // 1–2000 characters

export interface Receipt {
  commandId: Uuid
  operation: ProjectOperation
  state: 'pending' | 'committed' | 'refused' | 'uncertain'
  resource?: ResourceRef
  pendingOn?: readonly ('approval' | 'procedure' | 'audit' | 'funding' | 'source')[]
  invalid?: readonly { path: string; code: ProjectErrorCode; rule: string }[]
  omissions?: readonly Omission[]
  error?: ProjectError
  correlationId: string
  createdAt: Instant; completedAt?: Instant
}
export interface ProjectError {
  code: ProjectErrorCode                        // the codes of §9
  category: 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict'
    | 'throttled' | 'unavailable' | 'internal'
  messageKey: string
  retry: 'yes' | 'no' | 'conditional' | 'unknown'
  field?: string; retryAfterSeconds?: number; limit?: number
  requirement?: string; currentRevision?: number
}
export type QueryResult<T> =
  | { ok: true; value: T; asOf: Instant; coverage: Coverage; correlationId: string }
  | { ok: false; error: ProjectError; correlationId: string }
export interface Coverage {
  state: 'complete' | 'partial' | 'unknown'
  missing: readonly { owner: string; reason: 'unavailable' | 'stale' | 'conflict' | 'withdrawn' | 'redacted' }[]
}
export interface Omission { path: string; reason: 'permission' | 'restriction' | 'unsupported' | 'unavailable' }
export interface PageRequest { cursor?: string; limit?: number }        // 1–100, default 25
export interface Page<T> { items: readonly T[]; nextCursor?: string }
export interface SortRequest { sort?: 'name' | 'date' | 'status' | 'id'; direction?: 'asc' | 'desc' }
```

A cursor is bound to the filter, the caller's authority and a snapshot. An expired or mismatched cursor returns `project.request.invalid` with `field: 'cursor'`; restart without it. Ties break on ID and unknown values sort last. A field the caller may not see is never a sort or filter key.

### 4.2 Models

Every persisted model also carries `installationId`, owner scope, `revision` (positive, increasing), `createdAt`, `updatedAt` and `actorRef`. Data is classified restricted by default. Fields marked *money* are omitted without `project.finance:view`; fields marked *source* are omitted without `project.evidence:view`. An omitted field is absent, never zero or empty.

```ts
export type ProjectState =
  'draft' | 'approved' | 'active' | 'paused' | 'completed' | 'cancelled' | 'archived'
export type RevisionState = 'draft' | 'submitted' | 'approved' | 'rejected' | 'superseded'

export interface Project {
  id: Uuid; scope: ProjectScope; code: string; name: string; state: ProjectState; revision: number
  charterRevisionId: Uuid; baselineId?: Uuid; forecastId?: Uuid
  zone: Zone; sponsorRef?: SubjectRef; reviewRequired: boolean; priorState?: 'completed' | 'cancelled'
}
export interface CharterContent {
  objective: string; scopeIn: string; scopeOut: string
  successCriteria: readonly { id: Uuid; text: string }[]      // 1–100 at proposal
  sponsorRef?: SubjectRef
}
export interface CharterRevision extends CharterContent {
  id: Uuid; previousId?: Uuid; reason?: string; state: RevisionState; revision: number
}
export interface Deliverable {
  id: Uuid; parentId?: Uuid; name: string; description?: string
  start?: LocalDate; end?: LocalDate; weight?: number          // all leaves or none; 1–1000000
  criteria: readonly { id: Uuid; text: string }[]              // 1–100 at proposal
  ownerRef?: SubjectRef
}
export type Due = { kind: 'date'; date: LocalDate } | { kind: 'instant'; at: Instant; zone: Zone }
export interface Milestone {
  id: Uuid; title: string; deliverableIds: readonly Uuid[]     // 0–100; none means an independent outcome
  criteria: readonly { id: Uuid; text: string }[]              // 1–100
  due: Due; mandatory: boolean                                 // default true
  evidenceRequirements: readonly { criterionId: Uuid; sourceType: string }[]   // 0–100
}
export type MilestoneState = 'planned' | 'submitted' | 'accepted' | 'rejected' | 'waived'
export type LocalChild = { kind: 'deliverable' | 'milestone'; id: Uuid }
export type DependencyTarget =
  | LocalChild
  | { kind: 'project'; projectId: Uuid; child: LocalChild }
  | { kind: 'external'; source: Ref }
export interface Dependency {
  id: Uuid; from: LocalChild; to: DependencyTarget; strength: 'blocking' | 'advisory'
  condition: 'accepted' | 'completed' | 'available'
  effective?: Partial<Period>; sourceRevision?: string
}
export interface BudgetLine { id: Uuid; category: string; period: Period; planned: Money }   // money
export interface ResourceNeed {
  id: Uuid; name: string; quantity: Decimal; unit: string; period: Period; source?: Ref      // quantity > 0
}
export interface PlanContent {
  dates?: Partial<Period>
  deliverables: readonly Deliverable[]; milestones: readonly Milestone[]
  dependencies: readonly Dependency[]
  budgetLines?: readonly BudgetLine[]        // money; absent means "leave unchanged" (§5.4)
  needs: readonly ResourceNeed[]
}
export interface PlanRevision extends PlanContent {
  id: Uuid; priorBaselineId?: Uuid; charterRevisionId: Uuid; state: RevisionState
  revision: number; reason?: string
  complete: boolean                          // false for a filtered, paged or redacted projection
  omissions: readonly Omission[]
}
export interface ForecastContent {
  dates: readonly { child: LocalChild; start?: LocalDate; due?: Due }[]
  budgetLines?: readonly BudgetLine[]        // money
  assumptions: string
}
export interface Forecast extends ForecastContent {
  id: Uuid; baselineId: Uuid; predecessorId?: Uuid; reason: string; revision: number
}
export interface Grouping {
  id: Uuid; kind: 'programme' | 'portfolio'; name: string; scope: ProjectScope
  parentId?: Uuid; revision: number
}
export interface Membership {
  id: Uuid; groupingId: Uuid; projectId: Uuid; from: LocalDate; to?: LocalDate
}
export interface RoleAssignment {
  id: Uuid; role: 'sponsor' | 'manager' | 'contributor' | 'reviewer'; subject: SubjectRef
  from: LocalDate; to?: LocalDate; reason: string; revision: number
}
export interface Observation {
  id: Uuid; child: LocalChild; baselineId: Uuid; provenance: 'manual' | 'source'
  progressBasisPoints?: number               // integer 0–10000
  source?: Ref; observedAt: Instant; validity: 'current' | 'stale' | 'unverified' | 'conflict' | 'withdrawn'
  explanation: string
}
export interface RegisterContent {
  kind: 'risk' | 'issue' | 'decision' | 'change'; title: string; description: string
  severity: 'low' | 'medium' | 'high' | 'critical'; likelihood?: 'low' | 'medium' | 'high'   // risks only
  status: 'open' | 'in-treatment' | 'closed'; accountableRef: SubjectRef; due?: LocalDate
  response: string; disposition?: string; linked: readonly Ref[]
}
export interface RegisterItem extends RegisterContent { id: Uuid; revision: number }
export interface EvidenceAssociation {
  id: Uuid; source: Ref
  category: 'charter' | 'plan' | 'meeting' | 'deliverable' | 'proof' | 'other'
  child?: LocalChild; criterionIds: readonly Uuid[]
  title?: string; resourceType?: string      // source
  availability: 'available' | 'unavailable' | 'withdrawn' | 'unknown'
  verification: 'verified' | 'unverified' | 'stale' | 'conflict'
  reason: string; revision: number
}
export interface Decision {
  id: Uuid; kind: 'baseline' | 'milestone' | 'closure' | 'cancellation' | 'reopen' | 'correction'
  subjectRevisionId: Uuid; outcome: 'approve' | 'reject' | 'waive' | 'return' | 'withdraw'
  reason: string; reviewerRef?: SubjectRef; evidenceIds: readonly Uuid[]
  policyRef?: string; procedureRef?: string; auditRef?: string
  decidedAt: Instant; corrects?: Uuid
}
export interface Proposal {
  id: Uuid; kind: 'baseline' | 'closure' | 'cancellation' | 'reopen'
  subjectRevision: number; status: 'submitted' | 'approved' | 'rejected' | 'returned' | 'superseded'
  proposerRef?: SubjectRef; submittedAt: Instant
  required: 'independent-approval' | 'procedure'
  procedures: readonly { route: Ref; case?: Ref
    status: 'required' | 'pending' | 'approved' | 'refused' | 'unknown' }[]
  readiness: 'actionable' | 'blocked' | 'held' | 'decided'
}
```

### 4.3 Operations

Routes are relative to `/api/project/v1`; `P` is `/projects/{projectId}` and `G` is `/groupings/{groupingId}`. Permissions are those of §6. Path identifiers are also input fields and must agree. The tables give routes and permissions; the interfaces after them give every input and result.

**`ProjectService`**

| Operation | HTTP | Permission |
|---|---|---|
| `listProjects` | `GET /projects` | `project:view` |
| `getProject` | `GET P` | `project:view` |
| `createProject` | `POST /projects` | `project:create` |
| `editCharter` | `PATCH P/charter` | `project:plan` |
| `activateProject` | `POST P/activate` | `project:manage` |
| `changeProjectState` | `POST P/state` | `project:manage`; decision `project:approve` |
| `deleteDraft` | `DELETE P` | `project:manage` |
| `listGroupings` | `GET /groupings` | `project:view` |
| `saveGrouping` | `PUT G` | `project:manage` |
| `setGroupingMembership` | `PUT G/members/{projectId}` | `project:manage` on both |
| `listRoles` | `GET P/roles` | `project:view` |
| `setRole` | `PUT P/roles/{roleId}` | `project:roles` |

**`ProjectPlanningService`**

| Operation | HTTP | Permission |
|---|---|---|
| `getPlan` | `GET P/plans/{planId}` | `project:view` |
| `savePlan` | `PUT P/plans/{planId}` | `project:plan` |
| `proposeBaseline` | `POST P/plans/{planId}/submit` | `project:plan` |
| `saveForecast` | `POST P/forecasts` | `project:plan` |
| `getProgress` | `GET P/progress` | `project:view` |
| `saveObservation` | `POST P/observations` | `project:contribute` |
| `listRegister` | `GET P/register` | `project:view` |
| `saveRegisterItem` | `PUT P/register/{itemId}` | `project:contribute` |
| `listEvidence` | `GET P/evidence` | `project.evidence:view` |
| `linkEvidence` | `POST P/evidence` | `project.evidence:manage` |
| `unlinkEvidence` | `DELETE P/evidence/{associationId}` | `project.evidence:manage` |
| `getFinance` | `GET P/finance` | `project.finance:view` |
| `requestAllocation` | `POST P/allocations` | `project.finance:manage` |

**`ProjectGovernanceService`**

| Operation | HTTP | Permission |
|---|---|---|
| `decideBaseline` | `POST P/plans/{planId}/decision` | `project:approve` |
| `submitMilestone` | `POST P/milestones/{milestoneId}/submit` | `project:contribute` |
| `decideMilestone` | `POST P/milestones/{milestoneId}/decision` | `project:approve` |
| `requestClose` | `POST P/closure` | `project:manage` |
| `decideClose` | `POST P/closure/decision` | `project:approve` |
| `reopenProject` | `POST P/reopen` | `project:manage`; decision `project:approve` |
| `importProject` | `POST /imports` | `project:import` and `project:create` |
| `exportProject` | `POST P/exports` | `project:export` |
| `withdrawCommand` | `POST /commands/{commandId}/withdraw` | `project.command:withdraw` |
| `reconcileSource` | `POST P/reconciliation` | `project.operations:reconcile` |

For `withdrawCommand` the path `{commandId}` is `targetCommandId`; `commandId` in the body identifies the withdrawal itself.

**`ProjectQueryService`**

| Operation | HTTP | Permission |
|---|---|---|
| `listHistory` | `GET P/history` | `project.history:view` |
| `getCommand` | `GET /commands/{commandId}` | `project.command:view` |
| `getReportSource` | `GET /report-source` | `project.report:view` |
| `getHealth` | `GET /health` | `project.operations:view` |

**`ProjectServerService`** (server only: no route; trusted composition calls these)

| Operation | Permission |
|---|---|
| `applyDisposition` | `project.custodian:manage` |
| `ingestObservation` | workload `project.source:ingest` |
| `runMaintenance` | workload or operator `project.operations:reconcile` |

```ts
type Command_<E, I> = (context: E, input: I) => Promise<Receipt>
type Query_<E, I, O> = (context: E, input: I) => Promise<QueryResult<O>>
type InProject = { projectId: Uuid }
type Paged = InProject & PageRequest

export interface ProjectService<E> {
  listProjects: Query_<E, ListProjectsInput, Page<ProjectSummary>>
  getProject: Query_<E, InProject, ProjectDetail>
  createProject: Command_<E, Command & { scope: ProjectScope; code: string; name: string; zone?: Zone
    charter: CharterContent }>
  editCharter: Command_<E, Revised & InProject & { charter: Partial<CharterContent>; name?: string }>   // drafts only
  activateProject: Command_<E, Revised & InProject & { baselineId: Uuid }>
  changeProjectState: Command_<E, Revised & InProject & StateChange>
  deleteDraft: Command_<E, Revised & InProject>
  listGroupings: Query_<E, PageRequest & { scope: ProjectScope; kind?: Grouping['kind']; parentId?: Uuid
    text?: string }, Page<GroupingSummary>>
  saveGrouping: Command_<E, Command & { expectedRevision?: number; groupingId: Uuid; scope: ProjectScope
    kind: Grouping['kind']; name: string; parentId?: Uuid }>
  setGroupingMembership: Command_<E, Revised & InProject & { groupingId: Uuid; expectedProjectRevision: number
    action: 'add' | 'end'; effective: LocalDate }>
  listRoles: Query_<E, Paged & { role?: RoleAssignment['role'] }, Page<RoleAssignment>>
  setRole: Command_<E, Revised & Reasoned & InProject & { roleId: Uuid; action: 'assign' | 'end'
    role: RoleAssignment['role']; subject: SubjectRef; from: LocalDate; to?: LocalDate }>   // project revision
}

export interface ProjectPlanningService<E> {
  getPlan: Query_<E, Paged & { planId: Uuid; childId?: Uuid; parentId?: Uuid; from?: LocalDate
    to?: LocalDate; include?: 'dependencies' }, PlanPage>
  savePlan: Command_<E, Command & InProject & { expectedRevision?: number; planId: Uuid
    charter?: CharterContent; plan: PlanContent }>
  proposeBaseline: Command_<E, Revised & Reasoned & InProject & { planId: Uuid }>
  saveForecast: Command_<E, Revised & Reasoned & InProject & { forecast: ForecastContent }>
  getProgress: Query_<E, Paged & { baselineId?: Uuid; asOf?: Instant; childId?: Uuid; from?: LocalDate
    to?: LocalDate }, ProgressView>
  saveObservation: Command_<E, Revised & InProject & { child: LocalChild; progressBasisPoints: number
    explanation: string; observedAt: Instant }>
  listRegister: Query_<E, PageRequest & SortRequest & RegisterFilter, RegisterPage>
  saveRegisterItem: Command_<E, Command & InProject & { expectedRevision?: number; itemId: Uuid
    item: RegisterContent; reason?: string }>
  listEvidence: Query_<E, PageRequest & SortRequest & EvidenceFilter, Page<EvidenceAssociation>>
  linkEvidence: Command_<E, Revised & Reasoned & InProject & { source: Ref
    category: EvidenceAssociation['category']; child?: LocalChild; criterionIds?: readonly Uuid[] }>
  unlinkEvidence: Command_<E, Revised & Reasoned & InProject & { associationId: Uuid }>
  getFinance: Query_<E, Paged & { baselineId?: Uuid; currency?: string; category?: string; from?: LocalDate
    to?: LocalDate; bookId?: Uuid }, FinanceView>
  requestAllocation: Command_<E, AllocationInput>
}

export interface ProjectGovernanceService<E> {
  decideBaseline: Command_<E, Revised & Reasoned & DecisionRefs & InProject & { planId: Uuid
    outcome: 'approve' | 'reject' | 'return' }>
  submitMilestone: Command_<E, Revised & InProject & { milestoneId: Uuid; baselineId: Uuid
    evidenceIds: readonly Uuid[]; note?: string }>
  decideMilestone: Command_<E, Revised & Reasoned & DecisionRefs & InProject & { milestoneId: Uuid
    baselineId: Uuid; outcome: 'accept' | 'reject' | 'waive' | 'withdraw'; criterionIds: readonly Uuid[] }>
  requestClose: Command_<E, Revised & InProject & { summary: string; evidenceIds: readonly Uuid[]
    dispositions: readonly { itemId: Uuid; disposition: string }[] }>
  decideClose: Command_<E, Revised & Reasoned & DecisionRefs & InProject & { proposalId: Uuid
    outcome: 'approve' | 'reject' }>
  reopenProject: Command_<E, Revised & InProject & ReopenStep>
  importProject: Command_<E, Command & { scope: ProjectScope; document: ProjectExportV1; code?: string
    preview?: boolean }>
  exportProject: (context: E, input: Revised & InProject & { format: 'json' | 'csv'; planId?: Uuid
    include?: readonly ('register' | 'evidence' | 'history')[]; purpose: string }) =>
    Promise<Receipt & { download?: ExportFile }>
  withdrawCommand: Command_<E, Command & Reasoned & { targetCommandId: Uuid }>
  reconcileSource: Command_<E, Command & InProject & { source?: Ref; receiptCommandId?: Uuid }>
}

export interface ProjectQueryService<E> {
  listHistory: Query_<E, Paged & { from?: Instant; to?: Instant; type?: HistoryEntry['type']
    revision?: number }, Page<HistoryEntry>>
  getCommand: Query_<E, { commandId: Uuid }, Receipt>                       // own or delegated only
  getReportSource: Query_<E, PageRequest & { scope: ProjectScope; asOf?: Instant
    groupBy?: readonly ('owner' | 'grouping' | 'project' | 'state' | 'period' | 'currency')[]
    groupingId?: Uuid; projectId?: Uuid; state?: ProjectState; from?: LocalDate; to?: LocalDate
    currency?: string }, ReportMetrics>
  getHealth: Query_<E, PageRequest & { scope?: ProjectScope }, ProjectHealth>
}

export interface ProjectServerService<E> {
  applyDisposition: Command_<E, Command & { instruction: DispositionInstruction }>
  ingestObservation: Command_<E, Command & InProject & { child?: LocalChild; expectedRevision?: number
    reading: SourceReading; progressBasisPoints?: number; qualification?: string }>
  runMaintenance: (context: E, input: { task: ProjectTask['name']; occurrenceId: Uuid; dueAt: Instant
    limit?: number }) => Promise<MaintenanceReceipt>
}

export type ProjectContractService<E> = ProjectService<E> & ProjectPlanningService<E>
  & ProjectGovernanceService<E> & ProjectQueryService<E> & ProjectServerService<E>
export type ProjectClient = {          // returned by createProjectClient
  [K in Exclude<ProjectOperation, ServerOnlyOperation>]:
    ProjectContractService<unknown>[K] extends (context: unknown, input: infer I) => infer O
      ? (input: I) => O : never
}
export type ProjectOperation = keyof ProjectContractService<unknown>
export type ServerOnlyOperation = keyof ProjectServerService<unknown>

export type StateChange =
  | ({ target: 'paused' | 'active' | 'archived' } & Reasoned)          // project:manage
  | ({ target: 'cancelled'; phase: 'propose' } & Reasoned)             // project:manage
  | ({ target: 'cancelled'; phase: 'decide'; proposalId: Uuid; outcome: 'approve' | 'reject' }
      & Reasoned & DecisionRefs)                                       // project:approve
export type ReopenStep =
  | ({ phase: 'propose' } & Reasoned)                                  // project:manage
  | ({ phase: 'decide'; proposalId: Uuid; outcome: 'approve' | 'reject' } & Reasoned & DecisionRefs)
export interface DecisionRefs { evidenceIds?: readonly Uuid[]; procedureRef?: Ref }

export interface ListProjectsInput extends PageRequest {
  scope: ProjectScope; text?: string; state?: ProjectState[]; groupingId?: Uuid
  ownerRef?: SubjectRef; dueFrom?: LocalDate; dueTo?: LocalDate
  sort?: SortRequest['sort'] | 'progress' | 'overdue' | 'risk' | 'attention'; direction?: 'asc' | 'desc'
}
export interface ProjectSummary {
  id: Uuid; code: string; name: string; state: ProjectState; revision: number
  baselineId?: Uuid; baselineDates?: Partial<Period>; forecastDates?: Partial<Period>; sponsorRef?: SubjectRef
  progress: ProgressClasses
  milestones: { accepted: number; waived: number; outstanding: number; overdue: number | null }
  openHighRisks: number | null; pendingDecisions: number | null; reviewRequired: boolean
  asOf: Instant; qualification: Coverage['state']
}
export interface ProjectDetail {
  project: Project; charter: CharterRevision; currentPlanId?: Uuid; currentForecastId?: Uuid
  proposals: readonly Proposal[]; decisions: readonly Decision[]
  milestones: readonly { id: Uuid; state: MilestoneState; submittedAt?: Instant }[]
  closureGates: readonly ClosureGate[]
  permitted: readonly ProjectOperation[]      // advisory; every call is checked again
  nextAction?: ProjectOperation               // the next actionable gate the caller may take
}
export interface ClosureGate {
  gate: 'mandatory-milestones' | 'blocking-links' | 'mandatory-evidence' | 'funding' | 'register-disposition'
  status: 'met' | 'not-met' | 'unknown'; refs: readonly ResourceRef[]
}
export interface GroupingSummary extends Grouping { memberships: readonly Membership[] }
export interface PlanPage { plan: PlanRevision; nextCursor?: string }

export interface ProgressValue { basisPoints: number | null; knownWeight: number; totalWeight: number }
export type ProgressClasses =
  | { weighted: true; selfReported: ProgressValue; sourceVerified: ProgressValue
      accepted: ProgressValue & { waivedWeight: number } }
  | { weighted: false; accepted: number; waived: number; outstanding: number }
export interface ProgressNode {
  child: LocalChild; parentId?: Uuid; progress: ProgressClasses
  milestone?: { state: MilestoneState; readiness: 'ready' | 'blocked' | 'unknown' }
  overdue: 'yes' | 'no' | 'unknown'
  baselineDue?: Due; forecastDue?: Due; varianceDays?: number | null
  blockers: readonly Ref[]                   // visible references only
  observations: readonly Observation[]
}
export interface ProgressView extends Page<ProgressNode> {
  baselineId?: Uuid; totals: ProgressClasses
  criticalPath: { state: 'complete' | 'incomplete'; childIds: readonly Uuid[]; durationDays: number | null }
  externalEffort: readonly { owner: 'task' | 'time-attendance'; minutes: number | null }[]
}
export interface RegisterFilter {
  projectId: Uuid; kind?: RegisterContent['kind']; severity?: RegisterContent['severity']
  likelihood?: NonNullable<RegisterContent['likelihood']> | 'unclassified'
  status?: RegisterContent['status']; dueFrom?: LocalDate; dueTo?: LocalDate
  ownerRef?: SubjectRef; text?: string; matrix?: boolean
}
export interface RegisterPage extends Page<RegisterItem> {
  riskMatrix?: readonly { severity: RegisterContent['severity']
    likelihood: NonNullable<RegisterContent['likelihood']> | 'unclassified'; count: number }[]
}
export interface EvidenceFilter {
  projectId: Uuid; milestoneId?: Uuid; taskRef?: Ref; sourceOwner?: string
  category?: EvidenceAssociation['category']; from?: LocalDate; to?: LocalDate; text?: string
  verification?: EvidenceAssociation['verification']; availability?: EvidenceAssociation['availability']
}
export interface FinanceRow {
  category: string; currency: string; period: Period
  planned: Decimal | null; forecast: Decimal | null
  actual: Decimal | null; committed: Decimal | null
  variance: Decimal | null                   // actual − planned, may be negative; null when unknown
}
export interface FinanceView extends Page<FinanceRow> {
  totals: readonly Omit<FinanceRow, 'category' | 'period'>[]       // one per currency, never combined
  assumptions?: string; allocationRefs: readonly Ref[]
  funding: 'qualified' | 'not-required' | 'required-unmet' | 'unknown'
}
export interface AllocationInput extends Revised {
  projectId: Uuid; planId: Uuid; bookId: Uuid; allocationId: Uuid
  amount: Money; period: Period; purpose: string; mandateRef: string
  expiresAt?: Instant; rateId?: Uuid
}
export interface HistoryEntry {
  id: Uuid; type: ProjectEventType | 'revision' | 'source'; resource?: ResourceRef
  at: Instant; actorRef?: SubjectRef; decision?: Decision; source?: Ref
  omissions: readonly Omission[]
}
export interface ReportMetrics {
  rows: readonly { group: Readonly<Record<string, string>>; currency?: string
    metrics: Readonly<Partial<Record<ProjectMeasure, number | string | null>>> }[]
  nextCursor?: string; watermark: string; omissions: readonly Omission[]
}
export type ProjectMeasure = 'projects' | 'approvedBaselines' | 'plannedBudget' | 'forecastBudget'
  | 'variance' | 'milestones' | 'milestonesOverdue' | 'progressBasisPoints' | 'risksAndIssues' | 'closureSeconds'
export interface ProjectHealth {
  status: 'configured' | 'ready' | 'degraded' | 'unavailable'
  providers: readonly { name: string; status: 'ready' | 'degraded' | 'unavailable' | 'not-selected' }[]
  outboxOldestAgeSeconds: number | null; pendingCommands: number; auditHeld: number
  receipts?: readonly Uuid[]                  // only own or delegated, with project.command:view
}
export interface MaintenanceReceipt {
  occurrenceId: Uuid; status: 'completed' | 'partial' | 'duplicate' | 'refused'
  claimed: number; succeeded: number; unresolved: number
}
export interface DispositionInstruction {
  instructionId: Uuid; issuer: 'privacy' | 'legal-compliance'; source: Ref
  scope: ProjectScope; projectId: Uuid
  action: 'restrict' | 'release-restriction' | 'hold' | 'release-hold' | 'archive' | 'correct' | 'erase'
  reason: string; correction?: Readonly<Record<string, string>>; validUntil: Instant
}
export interface ExportFile { fileName: string; contentType: string; body: string; omissions: readonly Omission[] }
export interface ProjectExportV1 {
  format: 'nuxt-layers.project'; version: 1; exportedAt: Instant; asOf: Instant
  coverage: Coverage; omissions: readonly Omission[]
  project: {
    sourceId: string; sourceRevision: number; code: string; name: string; zone: Zone
    charter: CharterContent; plan?: PlanContent; register?: readonly RegisterContent[]
    evidence?: readonly { source: Ref; category: EvidenceAssociation['category'] }[]
    history?: readonly HistoryEntry[]         // provenance only; never imported
  }
}
```

`createProject` makes a `draft`; its plan is created by the first `savePlan`, with a client-chosen `planId`. A created `saveGrouping`, `savePlan` or `saveRegisterItem` omits `expectedRevision`; an existing object requires it.

`format: 'csv'` exports one row per deliverable and milestone with the columns `kind,id,parentId,name,start,end,due,state,weight`. A value beginning with `=`, `+`, `-`, `@`, tab or carriage return is prefixed with an apostrophe.

Import reads `ProjectExportV1` only. It creates one new draft atomically; it imports no roles, decisions, grants, accepted milestones or certified finance. `preview: true` validates and reports `invalid` and `omissions` without creating anything.

### 4.4 HTTP rules

- JSON UTF-8. Other media types or versions are refused. State-changing requests require `Content-Type: application/json`, the host's IAM session and a same-origin check.
- `Idempotency-Key` must equal `commandId`. `If-Match: "<revision>"` may carry `expectedRevision` instead of the body; if both are present they must agree. `DELETE` carries the remaining input as a JSON body.
- Query strings flatten `scope` to `scopeKind`, `tenantId`, `groupId`, `organisationId` and `accountId`, repeat keys for arrays and use `subjectKind` and `subjectId` for subject references.
- Commands return the `Receipt` with `201` for a committed creation, `200` for another committed command and `202` for `pending` or `uncertain`. A refused command returns its `Receipt` with the status in §9.
- Queries return the successful `QueryResult` with `200`, and the failed one with the status in §9. `getCommand` returns `200` whatever state the receipt is in.
- `GET` changes nothing. Certainty comes from the receipt, never from the status code.
- Direct, HTTP and component calls apply identical rules. Server-only operations have no route.

## 5. Behaviour

### 5.1 Lifecycle

| From → to | Operation | Conditions |
|---|---|---|
| none → `draft` | `createProject`, `importProject` | Scope authorised, code unique in the scope, quota not reached |
| `draft` → `approved` | `decideBaseline` approve | Submitted revision, current predecessor and evidence, reviewer is not the proposer |
| `approved` → `active` | `activateProject` | Approved baseline, valid sponsor, funding qualified where required |
| `active` ↔ `paused` | `changeProjectState` | Reason |
| `draft`, `approved`, `active`, `paused` → `cancelled` | `changeProjectState`, two phases | Independent approval. Project reminders stop; external work is not cancelled |
| `active`, `paused` → `completed` | `requestClose`, then `decideClose` approve | Every closure gate `met` at decision time, independent reviewer |
| `completed`, `cancelled` → `archived` | `changeProjectState` | Reason |
| `completed`, `cancelled`, `archived` → `draft` | `reopenProject`, two phases | Independent approval. Earlier closure remains; a new baseline and activation are required |
| `draft` → removed | `deleteDraft` | Never submitted, unreferenced, not held |

Any other transition returns `project.state.invalid`. `archived` allows only export, disposition and reopen. `paused` allows monitoring and planning but no milestone submission or decision.

- **Baselines.** A project may hold several draft or submitted proposals and at most one effective baseline. Submission needs a complete charter and plan with a sponsor and qualified references, freezes the revision, computes the difference from the current baseline and supersedes the proposer's own earlier submission; it never rebases. Approval installs the baseline atomically, keeps `active` or `paused` state and supersedes the previous one. `return` puts the revision back to `draft`; the reviewed snapshot stays in history. Changes to approved scope, dates, acceptance criteria or budget always need a new proposal and independent approval.
- **Charter.** `editCharter` changes draft projects only. Later charter changes travel in `savePlan` and are approved with the plan.
- **Forecasts** need a current baseline in `active` or `paused`, never amend it and may overrun it (flagged).
- **Milestones** need `active` state and the current baseline. `planned` → `submitted` needs evidence meeting the criteria and every blocking dependency satisfied. `submitted` → `accepted` or `rejected`; a rejected milestone may be resubmitted. `waive` applies to a planned, submitted or rejected milestone and needs its own reason, independent approval and applicable policy. `withdraw` returns a submitted, accepted or waived milestone to `planned`. Withdrawing a decision records a `correction` that links the original; dependent acceptance is marked for review.
- **Independent decisions** need a different accountable subject from the proposer (`project.approval.required` otherwise). Where Policy requires a procedure, the decision also needs the qualified outcome of §3.3; `procedureRef`, when given, must be one of the request's cases. A stale, altered or unknown outcome never satisfies it.
- **Roles** describe duties and grant nothing. A sponsor is required from proposal onwards.
- **Register.** Allowed in `draft`, `approved`, `active` and `paused`. Closing needs a disposition; reopening needs a reason. A risk that materialises links a separately saved issue.
- **Source changes.** Withdrawn or conflicting evidence never rewrites history. It sets `reviewRequired`, and a closure cannot be presented as currently certified.

### 5.2 Plan rules

- Deliverable depth is at most 12; parents are in the same plan and acyclic. Programme nesting is acyclic.
- Weights: every leaf has one, or none does.
- A date range has `start` before `end`. A forecast may overrun a baseline.
- Dependencies have no self edge and no duplicate edge and condition. Blocking edges are acyclic across every Project-owned reachable endpoint, including other projects; concurrent edge changes are serialised. A cycle refusal never names a node the caller cannot see.
- An external blocking condition that is not known to be met blocks readiness. Advisory edges affect risk presentation only.
- Cross-project links and grouping memberships need authority at both ends.
- Child IDs are client-generated UUIDs, stable across revisions. Removed children stay in history.
- Drafts may be incomplete but must be internally valid.
- A resource need is never a booking, assignment or allocation.

### 5.3 Limits

`PROJECT_LIMITS` exports these. Oversize input is refused before any change with `project.limit.exceeded`; authoritative results are never silently truncated.

| Item | Limit |
|---|---|
| Name; code; description; rationale | 1–128; 1–48 ASCII without spaces; 0–4000; 1–2000 characters |
| Per plan | 10000 deliverables, 2000 milestones, 20000 dependencies, 2000 budget lines, 2000 needs |
| Active proposals per project | 100 |
| Reachable edges in graph validation | 50000 |
| Request body; import or export file; import rows | 1 MiB (import: 10 MiB); 10 MiB; 10000 |
| Page size; bulk items | 1–100 (default 25); 100 |

Text is plain: no markup is interpreted and no URL is fetched or executed. Unknown keys are refused.

### 5.4 Partial and redacted writes

`savePlan` replaces a whole plan from a `complete` projection. The server preserves fields the caller may not write, validates them with the submitted changes and refuses a change or removal that would affect them. An omitted `budgetLines` leaves budget unchanged; money changes additionally need `project.finance:manage`. A filtered, paged or redacted projection is never treated as deletion. Bulk editing is this replacement or an import; there are no bulk lifecycle transitions.

### 5.5 Progress, dates and finance

- Progress is integer basis points. With weights, each provenance class is the weighted mean of known leaf values rounded half-up, with `knownWeight` and `totalWeight`; missing is unknown, never zero, and classes are never mixed. Self-reported uses the latest manual observation, source-verified the latest current authenticated source observation.
- Accepted progress counts a leaf as 10000 when it has milestones and all are accepted, otherwise 0; leaves without milestones are not known. Waived leaves are reported in `waivedWeight` and are not accepted work. Without weights only milestone counts are given.
- A date-only target is met until the start of the following local day in the project zone, resolved through Clock. `varianceDays` is forecast minus baseline in calendar days.
- The critical path is the longest path of baseline durations over known internal blocking edges; it is `incomplete` when a needed duration, relation or external condition is unknown. It is a planning aid only.
- Totals stay within one currency. Conversion needs an Accounting rate with provenance and date. Actual and commitment are never added together. Missing, stale or incomplete actuals give `null` actual and variance. Actuals come from the Accounting book named by `bookId` and are attributed to a category or period only where Accounting's data permits.
- A planned budget or an approval grants no spending authority. `requestAllocation` calls Accounting `reserveBudget` with `idempotencyKey` = `commandId`, `sourceRef` = `{owner: 'project', type: 'project', id: projectId, version: planId}` and the caller's own authority; Accounting decides. An uncertain result stays `uncertain` and is reconciled by the same identity before any retry. Project posts nothing.

### 5.6 Idempotency, consistency and recovery

- Before irreversible work Project records `(installation, caller, commandId)` with a request fingerprint. The same identity and fingerprint returns the original receipt; a different fingerprint returns `project.command.conflict`. Command IDs are never reused.
- `expectedRevision` is mandatory for existing objects, including every affected object named with its own revision. A mismatch changes nothing.
- Records, indexes, receipt and outbox commit in one database transaction, with no network wait inside it.
- Where audit custody is required (role changes; baseline, milestone, closure, cancellation and reopen decisions; finance; disposal; exports), Project stages a non-effective proposal, obtains custody for that exact effect and revision, rechecks authority and source freshness, then commits once. A lost response leaves the receipt `uncertain` until reconciled. A pending command is visible, may be withdrawn and grants nothing.
- External calls time out after 5 s. Cancellation before commit changes nothing; after commit it has no effect.
- Background work claims bounded batches with leases. Transient failures back off from 5 s to 15 min for up to 24 h, then surface for an operator. Required evidence is never dropped. Occurrences are deduplicated by identity; missed reminders coalesce into one; reminders for closed, cancelled or superseded plans do nothing.
- After a restore, receipts, source revisions, the outbox and Audit are reconciled before affected writes resume. Recovery objective 4 h; recovery point at most 15 min.
- Custodial disposal under `legal-holds`: fence the target, obtain a current disposition authority from `check`, `reserveDisposition`, `admitDisposition` immediately before the irreversible step, act within `expiresAt`, then `recordDispositionReceipt`. An expired, mismatched or unadmitted reservation refuses the deletion. An unknown receipt is reconciled under the same reservation; no second deletion is issued to resolve it.
- Project caches only request-scoped authorised projections.

### 5.7 Performance

Reference host: 4 vCPU and 16 GiB with separate PostgreSQL, 100 concurrent users, 10000 projects and 1000000 observations and associations per tenant, 50 reads and 10 writes per second. p95: list and detail 500 ms; local command 750 ms excluding external waits; graph and portfolio 2 s.

## 6. Permissions

Project registers only its permission vocabulary and resource facts; IAM and Authorisation decide every request. Creator, sponsor, role reference, group membership, parent organisation and platform administration grant nothing. Every operation, record, field, list, export, task and direct call is checked server-side, and pending work is checked again before commit. Unknown is denied. A resource type equals the part of the permission name before the colon.

| Permission | Allows | Risk and effect | Extra conditions |
|---|---|---|---|
| `project:view` | Summaries, plans, groupings, progress, register, role references | low, view | Money and evidence fields need their own permissions |
| `project:create` | New draft | medium, change | |
| `project:plan` | Charter, plans, proposals, forecasts | medium, change | Money also needs `project.finance:manage` |
| `project:manage` | Activation, state, deletion, grouping, closure and reopen requests | high, change | Recent assurance for deletion |
| `project:approve` | Baseline, milestone, closure, cancellation and reopen decisions | high, change | Recent assurance; never the proposer |
| `project:roles` | Role references | high, change | Recent assurance; no IAM grant |
| `project:contribute` | Manual progress, milestone submission, register | low, change | No acceptance authority |
| `project.evidence:view` | Associations and qualified metadata | medium, view | Current access to the source |
| `project.evidence:manage` | Link and unlink | medium, change | Changes no source record |
| `project.finance:view` | Money and financial views | medium, view | |
| `project.finance:manage` | Money in plans and forecasts; allocation requests | high, change | Recent assurance for allocation |
| `project.history:view` | Revision and decision history | medium, view | Field restrictions still apply |
| `project.command:view` | Receipts | low, view | Own or delegated only |
| `project.command:withdraw` | Withdraw a pending command | medium, change | Own or delegated; never undoes a commit |
| `project:import` | Import as a new draft | medium, change | Also needs `project:create` |
| `project:export` | Export an authorised snapshot | high, view | Recent assurance, stated purpose, field checks |
| `project.report:view` | Report rows and metrics | medium, view | |
| `project.operations:view` | Redacted health | medium, view | No content |
| `project.operations:reconcile` | Reconciliation and maintenance | high, change | Bounded scope |
| `project.source:ingest` | Source facts | high, change | Registered workload with verified provenance |
| `project.custodian:manage` | Apply qualified dispositions | high, change | Verified Privacy or Legal Compliance authority |

*Recent assurance* means phishing-resistant authentication within 10 minutes, or a stricter policy. Without it the result is `project.caller.unknown` with the requirement. `projectPermissions` exports these as IAM permission definitions with scopes `installation` and `tenant`, neither public nor guest eligible. There is no anonymous access.

Each decision request uses the descriptor `{ owner: 'project', type, id, scope }` with current facts: project scope and state, charter and baseline revision, amount and period where relevant, evidence status, role and requested action. Policy evaluation and Workflow completion add requirements and never remove a permission check. A denied or hidden resource returns `project.resource.missing` where its existence may not be disclosed, otherwise `project.scope.denied`.

## 7. Screens

| Component | Props | Events | Slots |
|---|---|---|---|
| `ProjectWorkspace` | `scope: ProjectScope`; `projectId?: Uuid`; `view?: ProjectView`; `locale?: string`; `client?: ProjectClient` | `navigate({ projectId?, view })`; `committed(receipt: Receipt)`; `dirty(value: boolean)` | `scope-switch`; `source-preview({ source: Ref })`; `source-picker({ select: (source: Ref) => void })` |

```ts
export type ProjectView = 'projects' | 'groupings' | 'overview' | 'plan' | 'governance'
  | 'finance' | 'evidence' | 'history' | 'operations'
```

```vue
<ProjectWorkspace :scope="scope" :project-id="id" view="plan" @navigate="go" />
```

With `gui: true` the layer adds these pages under `basePath`; the operations route takes precedence over a project ID.

| Route | View | Help contexts |
|---|---|---|
| `/` | Projects; Programmes and portfolios | `project.list`, `project.create`, `project.portfolio` |
| `/{projectId}` | Overview | `project.overview` |
| `/{projectId}/plan` | Plan | `project.plan`, `project.plan.timeline`, `project.plan.dependencies`, `project.plan.compare` |
| `/{projectId}/governance` | Approvals, Milestones, Register | `project.governance`, `project.governance.approvals`, `project.governance.risk` |
| `/{projectId}/finance` | Finance | `project.finance` |
| `/{projectId}/evidence` | Documents and evidence | `project.evidence` |
| `/{projectId}/history` | History and closure | `project.history`, `project.history.closure` |
| `/operations` | Operations | `project.operations` |

`project.error` is the help context of an error state. The workspace performs only the operations of §4.3, with the permissions of §6, and offers every one a person can call. Unauthorised destinations are omitted without revealing that they exist, and a direct link is checked again.

### 7.1 Composition

The host owns the shell, branding, mount and caller context. Each screen reads top to bottom as: scope breadcrumb, project code and name, state and as-of; one local navigation strip (Overview, Plan, Governance, Finance, Evidence, History; Projects and Programmes and portfolios on the dashboard); a toolbar with the heading, one primary action, filters, view switch and overflow; then the main work area with secondary panels for evidence, explanation and history. Destructive and decision actions sit apart from routine editing. Selecting a row, milestone or node opens a labelled detail panel beside the work, or a detail view when narrow, and returning restores scroll, selection, expansion, filters and focus. Modal dialogues are used only for consequential confirmation and name the effect, reason, resource and revision. Layout follows the container: two columns when wide, one with collapsible detail when medium, stacked with a labelled section selector when narrow, with no action lost.

### 7.2 Screen content

| Screen | Content | Actions |
|---|---|---|
| Projects | Scope, search, state, grouping, owner and date filters, sort; table and card views with the same facts: name, code, dates, owner, state, milestone counts, progress coverage, risk and approval attention, review required, page range and freshness | Create, import, open |
| Programmes and portfolios | Expandable grouping outline, member comparison table, baseline and forecast date bars on one scale, milestone state and coverage; counts are of returned, visible members only | Edit grouping; add or end membership after previewing both revisions. Removal never reads as deletion |
| Overview | Objective, state, baseline and revision; next actionable gate, upcoming and overdue milestones, progress by provenance; charter, date variance, source qualification, roles | Edit draft charter, set roles, activate, change state, delete draft, decide cancellation |
| Plan | Deliverable outline beside a timeline, with outline or table and dependency graph views; revision selector marking baseline, forecast and proposal; inspector for deliverables, milestones, criteria, needs and links | Edit draft, save, submit, save forecast, compare, decide |
| Governance | Approval queue (kind, revision, proposer, submitted, readiness, required procedure, outcome); milestone inspector (criteria, blockers, evidence coverage, provenance); register table with risk matrix | Save register item, record progress, submit and decide milestones, decide proposals |
| Finance | Currency and period selectors; comparison chart and exact-value table of plan, forecast, actual, commitment and variance; assumptions, source receipts, funding status | Edit plan or forecast amounts; request allocation |
| Evidence | Filters by category, milestone, source, date, verification and availability; list or cards with title, type, association, revision, as-of; detail with provenance and the `source-preview` slot | Link from the `source-picker` slot with criterion and category; unlink |
| History and closure | Ordered revisions and decisions with actor, state, time, corrections and source links; version comparison; each outstanding closure gate | Request and decide closure, propose and decide reopening, export with revision, format and field preview |
| Operations | Redacted health, readiness, source availability, pending and outbox counts and ages | Reconcile a source; view or withdraw own receipts; link to Configuration |

### 7.3 Visualisations

- **Progress** shows one track per named class with value, coverage and as-of. Classes are never stacked or merged into one percentage; unweighted plans show accepted, waived and outstanding counts. State, overdue mandatory milestones, high or critical risks and pending decisions are separate indicators; there is no composite health score. Unknown sorts last with a label. Aggregates come from `getReportSource` with `project.report:view`; page totals are labelled as page totals.
- **Timeline** keeps row labels frozen and aligned with bars; deliverables are bars, milestones diamonds, blocking and advisory links differ by line style and label; baseline and forecast bars are distinct; today and deadline markers name the zone. Zoom by day, week, month or quarter, previous and next range and fit change the view only. Undated items are listed apart. Hidden endpoints reveal nothing. Critical path is emphasised only when `complete`.
- **Plan editing** stages changes locally until Save draft. Reparenting, removal and linking validate first and list affected visible references. Dragging is optional; every change is possible through labelled date, parent and dependency fields. Nothing cascades or reschedules automatically. A baseline cannot be edited. Multi-selection edits parent, date or category through one previewed `savePlan`.
- **Comparison** aligns prior and proposed rows and labels added, removed and changed fields, dates, dependency direction and permitted money.
- **Risk matrix** is likelihood by severity, counting visible open and in-treatment risks, with unclassified listed apart and no score. A cell filters the register; the table gives the same information.
- **Finance charts** use one currency and period on a zero-based scale. Missing actuals are a labelled gap, never zero. Commitments are a separate series.
- **Approval inspector** shows scope and impact, then the frozen difference and evidence, then only the authorised decision buttons. A reason is required and each item is decided alone.

### 7.4 Flows and states

Creation steps through identity (scope, code, name, zone), objective, scope and criteria, sponsor and review, and may stop at an incomplete draft. Saving a draft is visibly different from submitting a baseline, and nothing implies activation, funding or access. Leaving unsaved changes offers stay, discard or save.

| Condition | Presentation |
|---|---|
| Loading or filter change | Stable skeleton, no invented counts, late responses ignored |
| Empty | Say what is absent and offer the next permitted action or filter reset; never used for denied or unavailable |
| Partial, stale or unavailable | Keep permitted local information with as-of and missing coverage; offer refresh or reconciliation |
| Validation | Message beside the labelled field, summary, focus on the first error, input kept |
| Denied, missing or revoked | Non-disclosing result, remove content and actions, return to an authorised scope |
| Revision conflict | Compare current with staged changes; reload and reapply deliberately |
| Held for decision, procedure or audit | Show submitted as distinct from effective, with the outstanding requirement |
| Pending or uncertain | Block a duplicate submit, show the command reference, check with `getCommand`, withdraw only before commit |
| Refused | Safe reason; retry offered only where meaningful; form state kept |
| Committed | Confirm the actual revision, refresh, announce and offer the next action |

### 7.5 Appearance and access

- Widths 320 to 1920 CSS pixels; WCAG 2.2 AA; full keyboard and touch use; no drag-only, hover-only or colour-only action. Every chart and graph has an equivalent table or outline.
- Visible focus, semantic tables with sort state, a tree that announces level and expansion, Escape to close non-destructive menus, explicit Save and Cancel; Ctrl or Cmd with S may save a focused draft and never submits or approves. Reduced motion and forced colours are respected. Locale, time zone and currency formatting follow the host; right-to-left and text expansion reflow.
- Only Theme Manager semantic roles. Status always has words and a symbol: draft or inactive neutral, active informational, awaiting decision attention, overdue, partial or stale warning, critical or refused error, accepted or completed success. Severity low, medium, high and critical use success, info, warning and error, always with words.
- A change of account, tenant, organisation, scope, authority or project cancels in-flight requests and clears protected local state. Protected drafts are not kept in browser storage.
- A disabled or hidden control is assistance, not security.
- Message keys: `project.screen.<screen>.<label>`, `project.action.<operation>`, `project.state.<state>`, `project.field.<model>.<field>`, `project.validation.<rule>`, `project.status.<qualification>`, `project.errors.<subject>.<reason>`, `project.help.<context>`, `project.chart.<view>.<label>`, `project.accessibility.<interaction>`, `project.empty.<view>`. `en-GB` is complete and is the fallback.
- Help is contributed as a native help resource (`namespace: 'project'`) in the package manifest. A host without Help omits the contextual button.
- To disable the workspace set `project.gui: false`; no behaviour is lost.

## 8. Headless surface

Everything in §4 works without the workspace. The host also gets the following.

### 8.1 Events

```ts
export type ProjectEventType =
  'ProjectCreated' | 'ProjectCharterRevised' | 'ProjectBaselineProposed' | 'ProjectBaselineApproved'
  | 'ProjectBaselineRejected' | 'ProjectActivated' | 'ProjectPaused' | 'ProjectResumed' | 'ProjectCancelled'
  | 'ProjectMilestoneSubmitted' | 'ProjectMilestoneAccepted' | 'ProjectMilestoneRejected'
  | 'ProjectMilestoneWaived' | 'ProjectDecisionCorrected' | 'ProjectRoleChanged' | 'ProjectGroupingChanged'
  | 'ProjectForecastChanged' | 'ProjectObservationRecorded' | 'ProjectRegisterChanged'
  | 'ProjectEvidenceChanged' | 'ProjectSourceReconciled' | 'ProjectAllocationQualified'
  | 'ProjectClosureRequested' | 'ProjectClosed' | 'ProjectReopened' | 'ProjectArchived'
  | 'ProjectDispositionApplied' | 'ProjectDraftDeleted'

export interface ProjectEvent {
  version: 1; eventId: Uuid; type: ProjectEventType
  installationId: string; scope: ProjectScope; projectId?: Uuid     // absent for grouping events
  resource: ResourceRef; revision: number; effectiveAt: Instant
  correlationId: string; causationId?: string
  changed: readonly string[]                  // field classes such as 'state', 'dates', 'returned'
  sourceRevision?: string
}
```

An event states a committed fact; refused requests produce none. `ProjectBaselineRejected` covers reject and return (`changed` includes `returned`). Events carry no text, amounts, personal data or source content. Delivery is at least once and may be reordered; order is per project revision. Deduplicate by `eventId`, then reread through an authorised query; a gap needs a refresh. Receiving an event grants nothing. Project ignores events it caused. Message Queue custody confirms handoff only; `project.outbox` reconciles unknown custody with the identical claim.

### 8.2 Audit, diagnostics and metrics

Audit event definitions are `project.<operation>.<outcome>` (`committed`, `refused`, `pending`, `uncertain`) for every mutation, export, significant denial and operator or disposition action, mapped to Audit outcomes `committed`, `denied` or `failed`, `pending` and `unconfirmed`. An audit failure never becomes approval.

Diagnostic codes: `project.validation.rejected` (info), `project.authority.denied` (warn), `project.revision.conflict` (info), `project.source.timeout` (warn), `project.source.conflict` (warn), `project.outbox.delayed` (warn), `project.audit.held` (warn), `project.recovery.required` (error), `project.operation.failed` (error), `project.lifecycle.ready` (info), `project.lifecycle.stopped` (info), `project.capacity.limited` (warn). They carry no charter text, personal data, money, secrets, source payloads or stacks. Metrics: request count and latency, error class, queue age, pending receipts, stale sources, retries, capacity and recovery state, without tenant labels.

### 8.3 Report and search sources

`createProjectReportSource(composition)` returns a Reporting `ReportSource` and `createProjectSearchSource(composition)` a Search `SearchSourceProvider`; register them through those artefacts' own composition. Neither package is a runtime dependency of the core.

- Report: source `project`, projection `project-portfolio`, the measures of `ProjectMeasure`, grouped by owner, grouping, project, state, period and currency. Counts are over distinct projects; no totals across currencies or incompatible coverage.
- Search: collection `projects`, resource type `project`; title is the name, summary the charter objective where permitted, attributes code and state. Removal and restriction are published. Project reauthorises every detail request.

### 8.4 Data ownership, retention and disposal

Project's tables are private; no consumer reads them. References and source facts keep their owner's authority and are never copied as content. Archived records are retained 7 years by default, abandoned drafts 90 days, command receipts at least 90 days and decision-linked receipts for the life of the record, unless a lawful instruction sets otherwise. Restriction overrides sharing and hold overrides purge. Erasure needs a qualified instruction, eligibility and no hold; it removes eligible fields, keeps minimal lawful evidence and never touches Audit custody or source content.

## 9. Errors

```ts
export type ProjectErrorCode =
  'project.request.invalid' | 'project.scope.denied' | 'project.caller.unknown' | 'project.resource.missing'
  | 'project.revision.conflict' | 'project.command.conflict' | 'project.state.invalid' | 'project.plan.invalid'
  | 'project.evidence.incomplete' | 'project.approval.required' | 'project.finance.unqualified'
  | 'project.source.unavailable' | 'project.source.conflict' | 'project.audit.pending'
  | 'project.clock.unavailable' | 'project.retention.held' | 'project.limit.exceeded'
  | 'project.operation.uncertain' | 'project.operation.failed'
```

`PROJECT_ERRORS` is the Error Normalisation catalogue (`source: 'project'`). Unrecognised failures become `project.operation.failed` with no provider detail. The message key is `project.errors.<subject>.<reason>`.

| Code | Category | HTTP | Meaning | Caller action |
|---|---|---|---|---|
| `project.request.invalid` | invalid | 400 | Format or validation | Correct the named field |
| `project.scope.denied` | forbidden | 403 | Scope or permission | Seek authority |
| `project.caller.unknown` | unauthenticated | 401 | No caller, or assurance too weak | Authenticate again |
| `project.resource.missing` | not_found | 404 | Absent or concealed | Do not retry |
| `project.revision.conflict` | conflict | 409 | Stale revision | Reload and reapply deliberately |
| `project.command.conflict` | conflict | 409 | Command ID reused with different content | Use a new ID for a new intent |
| `project.state.invalid` | conflict | 409 | Transition not allowed | Refresh state |
| `project.plan.invalid` | invalid | 422 | Hierarchy, cycle, dates, weights or references | Correct the plan |
| `project.evidence.incomplete` | conflict | 409 | Evidence missing, stale, withdrawn or unknown | Refresh evidence |
| `project.approval.required` | conflict | 409 | Self-approval or procedure incomplete | Obtain valid approval |
| `project.finance.unqualified` | conflict | 409 | Funding or actuals not qualified | Reconcile |
| `project.source.unavailable` | unavailable | 503 | Provider or version missing | Refresh later |
| `project.source.conflict` | conflict | 409 | Contradictory source | Reconcile |
| `project.audit.pending` | unavailable | 202 | Required custody absent or uncertain | Check the receipt |
| `project.clock.unavailable` | unavailable | 503 | Trusted time uncertain | Retry later |
| `project.retention.held` | conflict | 409 | Hold or retention prevents disposal | Qualified release only |
| `project.limit.exceeded` | invalid; throttled for rate | 413 or 422; 429 | Bound exceeded | Reduce size, or wait `retryAfterSeconds` |
| `project.operation.uncertain` | unavailable | 202 | Outcome unknown | `getCommand`; never retry blind |
| `project.operation.failed` | internal | 500 | Unexpected failure | Quote the correlation ID |

The catalogue maps `project.limit.exceeded` from two input codes, `limit.exceeded` (invalid) and `rate.exceeded` (throttled). A provider's own error code is never passed through.

## 10. You will hit this

- `200` is not success for a command: read `receipt.state`.
- Reuse the same `commandId` when retrying the same intent; a new one can create a duplicate.
- A sponsor or manager reference gives no access. Grant permissions in IAM.
- Approval does not activate, activation does not fund, and Task or Process completion accepts no milestone.
- Cancellation and reopening take two commands by two different people.
- `null` progress, actual or variance means unknown. Do not render it as zero.
- A plan you received with `complete: false` cannot be saved back.
- Draft deletion is refused after the first submission, even if it was rejected.
- Archive is not deletion, and disposal is server-only.

## 11. Substitutes, compatibility and verification

### 11.1 Test substitute

```ts
import { createProjectSubstitute } from '@nuxt-layers/project/testing'

interface TestEvent { caller: ProjectTestCaller | null }
const substitute = createProjectSubstitute<TestEvent>({
  testOnly: true,
  now: () => '2027-01-04T09:00:00Z',
  caller: (event) => event.caller,
  faults: { operations: { requestAllocation: 'uncertain' }, providers: { audit: 'unavailable' } }
})
// substitute.service: ProjectContractService<TestEvent>
// substitute.events(): readonly ProjectEvent[]
```

```ts
export interface ProjectTestCaller {
  subject: SubjectRef; scope: ProjectScope
  permissions: readonly string[]             // granted for that scope only
  recentAssurance?: boolean                  // default false
}
export interface ProjectSubstituteOptions<E> {
  testOnly: true
  now: () => Instant
  caller: (context: E) => ProjectTestCaller | null
  features?: readonly ProjectFeature[]
  faults?: {
    operations?: Partial<Record<ProjectOperation, 'refused' | 'pending' | 'uncertain'>>
    providers?: Partial<Record<string, 'unavailable' | 'refused' | 'uncertain'>>   // name as in ProjectHealth
  }
}
```

It implements this contract in memory: the lifecycle, two-phase and independent decisions, permissions and field redaction, scope isolation, revision and replay behaviour, pagination, limits, events, every error code and the provider faults. It is refused when `NODE_ENV=production`, without `testOnly: true`, and by `composeProject`. It is not evidence of persistence, performance, real authority or provider behaviour. Until it is published, a consumer's own test double implements the types and rules above and must not weaken them.

### 11.2 Consumer obligations

Use only the exports and routes here. Generate one `commandId` per intent, send the revision you displayed, treat every list as scoped to the caller, keep amounts as decimal strings with their currency, do not keep restricted fields longer than your own authority to read them, and never infer permission or state from a user interface affordance or an event.

### 11.3 Compatibility

Compatibility 1 allows new operations, optional fields, error `field` details and event `changed` classes. It does not remove, rename or narrow. Consumers ignore unknown response fields and treat an unknown enumeration value as unqualified, never as success. New event types, states or error codes, and any change to a route, meaning or permission, need a new compatibility number. Deprecations are announced in CHANGELOG.md and kept for at least one further minor contract version. Database upgrades are additive, checkpointed and verified; rollback only where data remains compatible.

### 11.4 Acceptance

An implementation is accepted against this contract when independent evidence shows that:

1. every operation, route, type, permission, error and event behaves as stated, on real PostgreSQL;
2. cross-installation, tenant, organisation, group and personal isolation, field redaction, self-approval, stale authority and hold bypass are refused, including by direct API;
3. concurrent revision, graph and replay conflicts are atomic, and audit, outbox and restore interruptions reconcile without invented outcomes;
4. each optional provider passes enabled and absent, and the core runs with none;
5. a consumer integrates from this document alone, with one composition call and at most 50 lines;
6. the workspace meets §7 across widths, themes, right-to-left and assistive use, with owner visual approval;
7. ASVS 5.0 level 2 (level 3 for high-risk controls) and the limits of §5 are evidenced.

No such evidence exists yet.

### 11.5 Dependencies on other owners

Everything Project itself defines is settled here. These depend on another owner and affect only the named optional behaviour; the core and every substitute are unaffected.

| Item | Position | Outstanding |
|---|---|---|
| Task and Time and Attendance readers | Port and mapping defined (§3.4) from their conceptual designs | Their published signatures |
| Accounting reservation | Uses published `reserveBudget` and `getCommitment`; recorded in the Accounting conceptual design | Accounting's contract consumer table |
| Provider acceptance | Bindings written against published target contracts | Verification with each accepted provider version |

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
