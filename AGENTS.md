# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

**Purpose.** `@nuxt-layers/project` is the Platform capability that owns project charter, plan, baselines, forecasts, milestone acceptance, programme and portfolio groupings, role references, risk and issue decisions, evidence associations, progress observations and closure. It is headless, with an optional workspace.

**State.** The repository holds a target contract and declarations only. Build from [CONTRACT.md](CONTRACT.md) and the *Project conceptual design* entry in [RESOURCES.md](RESOURCES.md); no earlier conversation or implementation is needed or authoritative. Where the two differ, or either is incomplete, stop that part and raise it with the owner before writing code.

**Boundaries.**

- Own no accounts, membership, permissions, task or process execution, working time, funds, actual costs, ledger entries, file bytes or publication. Hold references and qualified facts only, and never write to another owner's record.
- Reach other artefacts only through the providers and ports in the contract. No cross-schema access, private imports, direct IAM suite calls or provider-specific logic in the domain core.
- The domain core has no Nuxt or Vue types. The Nuxt layer is an adapter; the workspace adds no behaviour the headless surface lacks.
- Do not add a document library, external-primary mode, task engine, finance ledger or public anonymous route.

**Implementation responsibilities.** Implement every export, type, operation, route, permission, setting, error, event, limit and screen in the contract; database migrations for the `project` schema; the test substitute; report and search sources; `en-GB` messages and help for every help context; lifecycle and maintenance handlers.

**Public contract obligations.** Change CONTRACT.md, capability.json, infrastructure-requirements.json and CHANGELOG.md in the same pull request as any public change. A change of responsibility, permission, dependency or meaning is made in the conceptual design first and approved. Keep the *UUID Generator dependency binding* and *Process outcome consumption* sections compatible. An item in §11.5 of the contract is closed only by the owning artefact's published contract, never by guessing its shape.

**Conventions.** TypeScript in strict mode; British English; error codes `project.<subject>.<reason>`; permissions and settings exactly as named in the contract; toolchain versions from toolchain.json. Fakes and substitutes are refused in operational configuration.

**Verification.** Contract §11.4 states what must be evidenced. Cover every operation's success, refusal, pending and uncertain paths, isolation and field redaction, concurrency and replay, each optional provider present and absent, and accessibility and widths for the workspace. Persistence is verified on real PostgreSQL. Substitute results are not evidence of provider or operational acceptance.
