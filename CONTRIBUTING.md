# Contributing to the RapidKit Ecosystem Hub

Thank you for helping improve RapidKit and Workspai.

This repository is the ecosystem governance hub, not an implementation
repository. Use it for cross-project architecture, repository ownership,
public documentation, contribution routing, and ecosystem coordination.

## Choose the Repository That Owns the Change

- **Workspai CLI, Workspace Model, Graph, commands, task routing, or contracts:** [chistiq/workspai issues](https://github.com/chistiq/workspai/issues)
- **Workspai for VS Code editor experience or extension integration:** [rapidkit-vscode issues](https://github.com/chistiq/rapidkit-vscode/issues)
- **Python project generation, kits, modules, or Core runtime behavior:** [rapidkit-core issues](https://github.com/chistiq/rapidkit-core/issues)
- **Example application or integration scenario:** [rapidkit-examples issues](https://github.com/chistiq/rapidkit-examples/issues)
- **Cross-repository architecture or hub documentation:** [this repository](https://github.com/chistiq/rapidkit/issues)
- **Legacy RapidKit npm compatibility behavior:** [rapidkit-npm issues](https://github.com/chistiq/rapidkit-npm/issues)

The workspai package is the canonical CLI for Workspace Intelligence. The
rapidkit-npm package remains a legacy compatibility surface. Python generation
and module ownership remains with RapidKit Core.

## Read the Owning Project's Guidance

Before proposing implementation work, read the target repository's
contribution guide, security policy, supported-version policy, and relevant
contracts. The ecosystem hub does not replace those sources of truth.

- [Workspai CLI contribution guide](https://github.com/chistiq/workspai/blob/main/CONTRIBUTING.md)
- [Workspai for VS Code contribution guide](https://github.com/chistiq/rapidkit-vscode/blob/main/CONTRIBUTING.md)
- [RapidKit Core contributor documentation](https://github.com/chistiq/rapidkit-core/tree/main/docs/contributing)
- [Examples contribution guide](https://github.com/chistiq/rapidkit-examples/blob/main/CONTRIBUTING.md)

## Cross-Repository Proposals

For a proposal affecting multiple products, include:

1. The affected repositories and their owning contracts.
2. Compatibility and migration impact.
3. Security, privacy, and data-retention considerations.
4. Documentation and discoverability changes.
5. Validation evidence and release coordination needs.

Prefer a focused pull request with links to related issues or changes in other
repositories. Do not copy implementation details into this hub when a link to
the authoritative project documentation is sufficient.

## Collaboration

Keep contributions specific, reviewable, and evidence-based. Describe what
changed, why it is needed, and how the owning repository validates it.
