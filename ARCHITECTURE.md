# RapidKit and Workspai Architecture

This document defines the responsibilities and repository boundaries of the
Chistiq developer-tool ecosystem. It is an ownership guide; each implementation
repository remains authoritative for its released behavior.

## Product and Repository Map

| Area | Canonical responsibility | Repository |
| --- | --- | --- |
| Workspai CLI | Workspace setup, project adoption, Workspace Model, derived Graph, agent task context, diagnostics, verification, and integrations | [chistiq/workspai](https://github.com/chistiq/workspai) |
| Workspai for VS Code | Editor experience backed by the Workspai CLI and its workspace artifacts | [chistiq/rapidkit-vscode](https://github.com/chistiq/rapidkit-vscode) |
| RapidKit Core | Python project kits, generators, modules, and their runtime contracts | [chistiq/rapidkit-core](https://github.com/chistiq/rapidkit-core) |
| Examples | Reproducible project and integration examples | [chistiq/rapidkit-examples](https://github.com/chistiq/rapidkit-examples) |
| Ecosystem hub | Cross-repository positioning, ownership, contribution routing, and coordination | [Chistiq/rapidkit](https://github.com/chistiq/rapidkit) |

The rapidkit-npm package is a legacy compatibility surface. It is not the
canonical Workspace Intelligence CLI; the current CLI package is workspai,
maintained in chistiq/workspai.

## Workspace Intelligence Data Flow

Workspai uses observed software-system facts to build a canonical Workspace
Model. The Knowledge Graph is a derived, revision-bound representation used to
explore relationships and source evidence. Task context, change-impact results,
reports, agent instructions, and verification receipts are outputs scoped to
their source evidence and run.

A graph result helps locate evidence; it does not prove implementation behavior,
test execution, or completeness. Missing relationships remain unproven. The
model and reports preserve evidence limitations so consumers can decide what
additional inspection is needed.

## Project and Workspace Scope

A workspace can register several projects, including projects with different
languages, frameworks, runtimes, package managers, and checks. A project-scoped
task resolves one registered member and its own lifecycle commands. A
workspace-scoped task considers relationships across members and should be
selected explicitly when the request crosses project boundaries.

Project membership is defined by the workspace contract. A project path alone
does not imply that it belongs to a particular workspace; Workspai resolves
the binding from registered metadata and reports when selection or evidence is
incomplete.

## Agent Entry and Host Boundaries

Workspai can generate project and workspace instructions, prepare a
task-specific route, and integrate with documented host events. Portable
instructions depend on the host discovering and loading them. Optional native
hooks can gate entry into supported tools after installation, but configured
files do not prove host activation or model compliance.

The current pre-tool workflow gate is not a sandbox, does not cover every host
tool, and does not constrain every action after route preparation. Host-specific
coverage and failure behavior must be checked against the CLI's agent entry
documentation and the installed host version. A controlled runtime with
server-side tool authorization is required when bypass prevention is a hard
requirement.

## Change and Release Ownership

- The Workspai CLI owns its command surfaces, schemas, task routing, and
  workspace intelligence behavior.
- The VS Code extension owns editor UX and its integration with the CLI.
- RapidKit Core owns Python kit and module behavior, generated-project
  contracts, and Core-specific release requirements.
- The ecosystem hub owns cross-repository architecture and contribution
  routing, not application code.

For breaking or cross-repository changes, coordinate owner-reviewed contracts,
compatibility notes, migration guidance, and release documentation. Refer to
each repository's own release policy before promising support.
