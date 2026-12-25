# Project

`@nuxt-layers/project` gives a host application an accountable way to plan, govern and close a defined body of work: charter, deliverables, milestones, approved baselines, forecasts, progress, risks and issues, evidence, budgets and closure, grouped into programmes and portfolios. It works headless or with a ready-made workspace.

This repository contains the target contract and declarations only, without implementation or release.

## What it owns

Project owns project information and the decisions made about it. Accounts and permissions, task and process execution, working time, funds and actual costs, and file content stay with their owners; Project refers to them and never changes them.

## Installation requirements

- Node.js and pnpm at the versions in [toolchain.json](toolchain.json).
- A PostgreSQL database, described in [infrastructure-requirements.json](infrastructure-requirements.json).
- Providers for identity and access, time, identifiers, configuration, policy, audit and error definitions.
- For the workspace, the shared UI and theme layers.

Workflow, Process, Task, Accounting and other source providers are optional; without them the related features are unavailable and native project work continues.

## Basic integration

Compose the capability once on the server and, for the workspace, add the layer to the host. The exact calls, types, settings and behaviour are in the [public contract](CONTRACT.md); they cannot be run until the package is implemented.

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Resources](RESOURCES.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
