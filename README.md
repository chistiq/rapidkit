<div align="center">

# RapidKit Ecosystem

## Open-source Python application engineering by Chistiq

RapidKit helps developers create and extend Python applications with supported
project kits, reusable modules, setup workflows, and engineering guidance.
Workspai is Chistiq’s separate Workspace Intelligence product for understanding
and operating on existing software systems.

[RapidKit](https://www.getrapidkit.com) · [Chistiq](https://chistiq.com) · [Workspai](https://www.workspai.com) · [RapidKit Core](https://github.com/chistiq/rapidkit-core) · [GitHub organization](https://github.com/chistiq)

</div>

---

## RapidKit and Workspai Have Clear Roles

RapidKit focuses on Python application engineering: supported project
generators, reusable modules, and workflows for adding capabilities to an
application.

Workspai focuses on Workspace Intelligence: a canonical model of registered
projects and their observed context, a derived Knowledge Graph, project and
workspace routing, diagnostics, and evidence-aware agent handoffs.

They are related products in the Chistiq ecosystem, but they have separate
responsibilities. Workspai does not claim that every model or editor must obey
its instructions. Host-specific hooks can gate supported tool entry points when
installed and activated; coverage and activation depend on the host.

## Projects in the Ecosystem

| Project | Responsibility | Start here |
| --- | --- | --- |
| **[RapidKit Core](https://github.com/chistiq/rapidkit-core)** | Python project kits, generators, modules, and related setup workflows | [Documentation](https://www.getrapidkit.com) |
| **[Workspai CLI](https://github.com/chistiq/workspai)** | Project adoption, workspace intelligence, graph evidence, task context, diagnostics, and verification | [npm package](https://www.npmjs.com/package/workspai) |
| **[Workspai for VS Code](https://github.com/chistiq/rapidkit-vscode)** | Workspace views and supported Workspai workflows in VS Code | [Marketplace](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) |
| **[Reference examples](https://github.com/chistiq/rapidkit-examples)** | Example projects and integration scenarios | [Browse examples](https://github.com/chistiq/rapidkit-examples) |

The older rapidkit-npm package is a legacy compatibility surface. Workspai is
the current CLI for Workspace Intelligence. Python project
generation and modules remain owned by RapidKit Core.

## Workspace Intelligence

Workspai distinguishes the canonical Workspace Model from its derived graph
and other output formats. It records project membership and uses available
evidence to prepare task context, change impact, diagnostics, and checks.
Reports and agent instructions reflect the evidence available at generation
time; missing evidence remains visible rather than being presented as certainty.

This architecture supports polyglot workspaces: individual projects may use
different languages, frameworks, runtimes, and package managers. Scope and
available project checks are resolved from the registered project and its
manifests, rather than assuming one workspace-wide technology stack.

## Try Workspai on an Existing Project

From the project directory:

    npx workspai adopt .

Then inspect the route for a specific request:

    printf '%s\n' 'Describe the task here.' > request.txt
    npx workspai agent context --project . --for-agent generic --task-stdin --view route < request.txt

Refresh workspace intelligence after relevant changes:

    npx workspai workspace intelligence run --for-agent generic --strict --json

The command output identifies the resolved workspace. For requests that span
multiple projects, confirm workspace membership and use workspace scope
explicitly.

## About This Repository

This repository is the RapidKit ecosystem governance hub, not a runnable
application. Use it for shared architecture, contribution routing, public
positioning, and cross-repository coordination. Feature requests and bug reports
belong in the repository that owns the affected behavior.

- [Architecture and repository ownership](ARCHITECTURE.md)
- [Roadmap](ROADMAP.md)
- [Contributing](CONTRIBUTING.md)
- [Ecosystem documentation checklist](ECOSYSTEM_ROLLOUT_CHECKLIST.md)

---

<div align="center">

Clear ownership. Evidence-aware workflows. Open-source engineering tools.

</div>
