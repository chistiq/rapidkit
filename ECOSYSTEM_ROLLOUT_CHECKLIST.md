# Ecosystem Documentation and Discoverability Checklist

Use this checklist when a product, repository, or public profile changes.
It keeps product positioning accurate without forcing identical marketing copy
onto projects with different responsibilities.

## 1. Repository Identity

For each public repository, review its GitHub About fields separately from
its README:

- Name and one-sentence description match the repository's actual ownership.
- Website points to the product or documentation page for that repository.
- Topics use a small set of relevant search terms, such as workspace-intelligence,
  developer-tools, ai-agents, python, cli, or vscode-extension where applicable.
- The first README section states the product, audience, and primary job clearly.
- Release and installation links point to the owning package and current docs.

Do not claim a capability just because another repository in the ecosystem
provides it.

## 2. Accurate Product Boundaries

- Workspai is the current Workspace Intelligence CLI and owns workspace
  contracts, model and graph behavior, context routing, CLI checks, and agent
  integrations.
- Workspai for VS Code owns the editor experience and consumes supported CLI
  behavior.
- RapidKit Core owns Python project kits, generators, modules, and their
  contracts.
- rapidkit-npm is a legacy compatibility surface, not the current Workspai CLI.
- This repository coordinates the ecosystem; it does not own product runtime.

## 3. Architecture and Trust Claims

- Describe the Workspace Model as canonical and the Knowledge Graph as derived
  and revision-bound.
- State the project or workspace scope of screenshots, examples, and commands.
- Distinguish generated instructions from host-activated hooks.
- Never say that every model or editor is forced to obey generated guidance.
- Label missing or partial evidence; do not infer absence from an empty graph
  result.
- Link to the owning contract or documentation for details.

## 4. Search and Navigation

- Use human-readable headings that name the product and its use cases.
- Include natural terms users search for: software workspace, codebase context,
  software architecture, AI coding agent, change impact, project health, Python
  project generator, or VS Code extension as relevant.
- Keep one canonical destination for each product and avoid competing URLs.
- Check external links and image badges before release.
- Keep product-specific copy distinct; avoid duplicating a full README across
  organization, personal, and product profiles.

## 5. Review Evidence

Before publishing cross-repository documentation:

- Compare commands and claims with the owning repository's current command
  reference and release documentation.
- Confirm that commands state the required working directory and scope.
- Confirm that setup limitations, host dependencies, and evidence gaps are
  visible to readers.
- Record the review date in the pull request or release notes.
- Update GitHub organization, repository About fields, topics, pinned
  repositories, and website metadata separately; editing a README does not
  change those settings.
