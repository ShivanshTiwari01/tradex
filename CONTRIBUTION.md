# Contributing to Tradex

Follow the [local development instructions](README.md#local-development), then create a branch for your change. Use the conventions of the app, service, or package you touch. Keep changes focused so reviewers can connect each edit to the problem it solves.

## Verify your change

Run the relevant checks from the repository root.

```sh
pnpm lint
pnpm check-types
pnpm build
```

For NestJS backend changes, run the unit and end-to-end tests.

```sh
pnpm --filter backend test
pnpm --filter backend test:e2e
```

For Go changes, format edited Go files with `gofmt` and run `go test ./...` from the affected module directory when it contains Go packages. Cover changed behavior with focused tests.

## Open a pull request

Describe the purpose of the change, the affected components, and the checks you ran. Include reproduction steps for bug fixes and screenshots for visible UI changes when they help reviewers. Update the relevant documentation when commands, configuration, or workspace boundaries change.

Keep credentials, local environment files, and generated build output out of commits. Include lockfile changes when dependencies change.
