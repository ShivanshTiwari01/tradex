# Tradex architecture

Tradex uses a pnpm workspace for JavaScript and TypeScript projects and a Go workspace for Go modules. These workspaces share a repository and use their own toolchains.

## Components

| Component       | Location                                                | Role                                                                          |
| --------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Web             | [`apps/web`](apps/web/)                                 | User-facing Next.js application                                               |
| Admin           | [`apps/admin`](apps/admin/)                             | Administrative Next.js application                                            |
| Backend         | [`services/backend`](services/backend/)                 | NestJS HTTP service                                                           |
| API gateway     | [`services/api-gateway`](services/api-gateway/)         | Go module for the gateway                                                     |
| Exchange engine | [`services/exchange-engine`](services/exchange-engine/) | Go module for the exchange engine                                             |
| Shared packages | [`packages/`](packages/)                                | Reusable React components, ESLint configuration, and TypeScript configuration |

## Workspace boundaries

[`pnpm-workspace.yaml`](pnpm-workspace.yaml) defines the JavaScript workspace. Each member declares its own dependencies and scripts. [`turbo.json`](turbo.json) defines how root commands orchestrate package scripts. Build outputs are relative to each package, with `.next/` for Next.js and `dist/` for the NestJS backend.

[`go.work`](go.work) groups the Go service modules. Each module declares its dependencies in its own `go.mod`. The root Go scripts invoke the Go toolchain directly.

Keep application-specific code with its application or service. Put reusable UI and tooling in shared packages and declare dependencies on those packages in the consuming workspace member.
