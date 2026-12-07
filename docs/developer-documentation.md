# Developer documentation

This documentation is for developers who change Config Server's code. Requirements, environment variables, and the basic start-up steps are shared with operators and live in [Installation and configuration](user-installation.md).

## Architecture

Config Server is a TypeScript GraphQL service built on Apollo Server and mongoose.

- `index.ts` imports `src/server.ts`, which connects to MongoDB and starts the Apollo standalone server.
- `src/graphql`: schema, resolvers, request context (`contextMiddleware`), and `handleError`.
- `src/model`: business logic, authorization (`TokenModel.checkAuthorization`), Zod validators, and error classes.
- `src/database`: mongoose schemas and models, and the `DatabaseConnection` singleton.
- `src/cli` and `src/seed`: administrative commands and seed data. They call `src/model` and use `DatabaseConnection` only to connect.

Dependencies point in one direction: `src/graphql` -> `src/model` -> `src/database`.

## npm scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Runs `index.ts` with `ts-node`. |
| `npm run build` | Compiles TypeScript with `tsc` into `dist/`. This is also the type check. |
| `npm start` | Runs `npm run build`, then `node dist/index.js`. |
| `npm run clean` | Removes `dist/`. |
| `npm test` | Runs the Jest test suite. |
| `npm run token-manager` | Token CLI (`src/cli/token-manager.ts`). |
| `npm run configuration-manager` | Configuration CLI (`src/cli/configuration-manager.ts`). |
| `npm run seeder` | Seeder CLI (`src/cli/seeder.ts`). |

The repository has no lint or format scripts.

## Pages

- [Installation and configuration](user-installation.md): requirements, `.env`, and environment variables (user page).
- [Development setup](developer-setup.md): running, building, and the Compose stack.
- [Testing](developer-testing.md): running tests, test layout, and CI.
- [Dependency overrides](dependency-overrides.md): temporary npm `overrides` and when to remove them.
- [Coding standard](coding-standard.md): rules for writing code in this repository.
