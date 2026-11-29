# Tradex coding rules

## Architecture and reuse

1. Follow the repository's existing architecture and coding patterns first. Read [ARCHITECTURE.md](ARCHITECTURE.md) and inspect comparable code in the affected workspace before making changes.
2. Avoid duplicate code. Reuse existing functions, components, and types. When a new implementation has multiple consumers, extract the shared behavior at the narrowest scope that serves them.
3. Keep app- and service-specific code in its owning workspace. Put code shared across workspaces in an appropriate shared package and declare the dependency in each consumer.
4. Use clear names, focused functions and components, and explicit error handling. Avoid speculative abstractions and dependencies that duplicate existing capabilities.
5. Keep changes focused and preserve existing behavior unless the task calls for a change. Run the checks relevant to the affected workspace.

## TypeScript

- Do not use `any` or `unknown` in TypeScript types, generic arguments, or assertions. Enable or preserve strict type checking.
- Define or reuse precise types for domain models, component props, and API inputs and outputs. Use inference for straightforward local values and explicit contracts at public boundaries.
- Validate external data at runtime and narrow values with validation or type guards. Use discriminated unions where behavior depends on a finite set of states, and handle optional values explicitly.
- Do not bypass the type checker with unchecked assertions, double casts, non-null assertions used to silence errors, or TypeScript suppression directives. Fix the underlying type or control flow.

## Code comments

- Comment only when the code is genuinely difficult to understand. Explain the reason for a constraint, invariant, or non-obvious decision when the code alone cannot convey it.
- Do not add comments that restate basic operations, describe how the code used to work, or speculate about future changes. Use clear names and structure for ordinary logic.

<!-- BEGIN:turborepo-agent-rules -->

# This is NOT the Turborepo you know

Turborepo configuration, task behavior, and CLI commands can vary between installed versions and may differ from your training data. Resolve the `turbo` package from this file's directory or relevant workspace; in monorepos, it may not be visible from the repository root. For example, run `node -p "require.resolve('turbo/package.json')"` from a workspace that depends on `turbo`.

Read `docs/README.md` inside that installed package first, then read the relevant pages from its `docs/` directory before changing Turborepo configuration or commands. Heed deprecation notices. These bundled docs match the installed package version and are available without network access.

This block is written and re-added by `turbo` before repository-scoped commands when an AI agent is detected. In the Turborepo source repository, its template is defined in `crates/turborepo-cli/src/cli/agent_guidance.rs`. Removing the managed block while updates are enabled means a later qualifying invocation will add it again. Set `"agentGuidance": true` in the root `turbo.json` or `turbo.jsonc` to opt in; this does not remove an existing block. Keep the block committed with your work to avoid an uncommitted change on the next agent invocation.
<!-- END:turborepo-agent-rules -->
