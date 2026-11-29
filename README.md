# Tradex

Tradex is a trading project organized as a monorepo. It brings together web and admin applications, backend services, and shared TypeScript packages.

## Local development

Use Node.js 24 or later and the pnpm version pinned in [package.json](package.json). For Go development, use the version declared in [go.work](go.work).

From the repository root, install dependencies and start the web and admin apps.

```sh
pnpm install
pnpm dev
```

Open the web app at [localhost:3000](http://localhost:3000) and the admin app at [localhost:3001](http://localhost:3001). Run `pnpm dev:backend` in a separate terminal to start the NestJS backend in watch mode. It listens on port 4001 by default and accepts a `PORT` override.

## Repository layout

| Directory                | Contents                                                                 |
| ------------------------ | ------------------------------------------------------------------------ |
| [`apps/`](apps/)         | Next.js web and admin applications                                       |
| [`services/`](services/) | NestJS backend and Go service modules                                    |
| [`packages/`](packages/) | Shared UI components, ESLint configuration, and TypeScript configuration |

See the [contribution guide](CONTRIBUTION.md) for development checks and pull requests, and the [architecture guide](ARCHITECTURE.md) for workspace boundaries.

## License

Tradex is licensed under the [MIT License](LICENSE).
