# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Project conceptual design | Responsibility, behaviour, operations, permissions, presentation and acceptance | [Capability record](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/project/capability-record.md) and [artefact descriptor](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/project/artefact.json) |
| Architectural standards | Capability, composition, security, privacy, identity, engineering, presentation and Nuxt layer rules | [Standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0001 to ADR-0009 | Installation, tenancy, data and integration decisions cited by the design | [Decisions](https://github.com/nuxt-layers/architecture/tree/master/docs/decisions) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and internationalisation | [Decisions](https://github.com/nuxt-layers/architecture/tree/master/docs/decisions) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 to ADR-0019 and ADR-0022 | Policy, procedure, presentation and related decisions cited by the design | [Decisions](https://github.com/nuxt-layers/architecture/tree/master/docs/decisions) |
| Infrastructure connection contract | Database provisioning, identities and consumer connection | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed public contracts

Normative for what this repository consumes. A link is not evidence that the provider is implemented.

| Entry | Use | Verified reference |
|---|---|---|
| Identity and access | Caller and access decision; decision types | [IAM Integration](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md), [Authorisation](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Foundations | Time, identifiers, settings, errors | [Clock](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md), [UUID Generator](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md), [Configuration](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md), [Error Normalisation](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Governance | Policy, custody and procedures | [Policy](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md), [Audit](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md), [Workflow](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md), [Privacy](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md), [Legal Compliance](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Work and finance sources | Optional qualified facts | [Process](https://github.com/nuxt-layers/process/blob/master/CONTRACT.md), [Task](https://github.com/nuxt-layers/task/blob/master/CONTRACT.md), [Accounting](https://github.com/nuxt-layers/accounting/blob/master/CONTRACT.md), [Storage](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md), [Publisher](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md), [Integrations](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| Time and Attendance design | Approved time statements; no public contract yet | [Conceptual record](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/time-attendance/capability-record.md) |
| Operational services | Optional dispatch, delivery and diagnostics | [Scheduler](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md), [Message Queue](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md), [Notifications](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md), [Logging](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md), [Observability](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Presentation and contributions | Workspace, help, report and search shapes | [UI](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md), [Theme Manager](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md), [Help](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md), [Reporting](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md), [Search](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, security reporting, Git, editor and Node configuration | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Toolchain catalogue | Approved versions and synchronisation | [Catalogue](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) and [contract](https://github.com/nuxt-layers-test/development-tools/blob/master/CONTRACT.md) |

## External standards and references

| Entry | Applicability | Status | Verified reference |
|---|---|---|---|
| WCAG 2.2 | Workspace accessibility, level AA | Normative | [W3C](https://www.w3.org/TR/WCAG22/) |
| ASVS 5.0 | Security verification, level 2 and level 3 for high-risk controls | Normative | [OWASP](https://owasp.org/www-project-application-security-verification-standard/) |
| RFC 9110 | HTTP semantics | Normative | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| RFC 3339 | Instants and dates | Normative | [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) |
| RFC 9562 | UUID format | Normative | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) |
| RFC 4180 | CSV quoting for export | Normative | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) |
| BCP 47 | Language tags | Normative | [RFC Editor](https://www.rfc-editor.org/info/bcp47) |
| IANA time zone database | Zone identifiers | Normative | [IANA](https://www.iana.org/time-zones) |
| ISO 4217 | Currency codes | Normative | [ISO](https://www.iso.org/iso-4217-currency-codes.html) |
| ISO 21502:2020 | Project management guidance; not a certification claim | Informative | [ISO](https://www.iso.org/standard/74947.html) |
| Nuxt, Vue, TypeScript, PostgreSQL | Framework and language documentation; versions from the catalogue | Informative | [Nuxt](https://nuxt.com/docs), [Vue](https://vuejs.org/), [TypeScript](https://www.typescriptlang.org/docs/), [PostgreSQL 18](https://www.postgresql.org/docs/18/) |
