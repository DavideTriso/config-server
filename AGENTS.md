# AGENTS.md

## Project overview
TypeScript GraphQL service (Apollo Server 5, mongoose) that stores non-sensitive configurations per `userId` and `key`, protected by bearer tokens. CLI tools manage tokens, delete configurations, and seed development data. See [docs/developer-documentation.md](docs/developer-documentation.md) and [docs/user-documentation.md](docs/user-documentation.md) for setup, the API, and the CLI commands.

## Build and test
- Node.js `>=22.15.0` (`engines` in `package.json`). CI uses Node 24.
- Install: `npm ci`
- Build: `npm run build` (`tsc`, output in `dist/`). `npm run clean` removes `dist/`.
- Run: `npm run dev` (`ts-node index.ts`) or `npm start` (build, then `node dist/index.js`). Needs MongoDB (`docker compose up -d db`) and a `.env` copied from `.env.example`.
- Test: `npm test` (Jest with ts-jest, `jest.config.js`). Test suites set their own `APP_SECRET`. `mongodb-memory-server` downloads a MongoDB binary on the first run.
- No lint or format scripts exist. `npm run build` is the type check.
- CI (`.github/workflows/ci.yml`) runs `npm ci`, `npm run build`, `npm test`.

## Architecture
- `index.ts` → `src/server.ts`: starts Apollo Server and connects to MongoDB.
- `src/graphql`: schema (`gql` from `graphql-tag`), resolvers, request context (`contextMiddleware`), and `handleError`.
- `src/model`: business logic, authorization (`TokenModel.checkAuthorization`), Zod validators (`validators/`), and error classes (`errors/`, `validators/errors/`).
- `src/database`: mongoose schemas and models, and the `DatabaseConnection` singleton.
- `src/cli` and `src/seed`: admin tools. They call `src/model` and use `DatabaseConnection` only to connect.
- Dependency direction: `graphql` → `model` → `database`. Resolvers never use `src/database` directly.

## Conventions
Code you write must follow [docs/coding-standard.md](docs/coding-standard.md).
- One interface or type per file, in the nearest `types/` folder, as a default export named `*Interface` or `*Type`.
- Error classes implement `ErrorInterface` (`code`, `httpCode`, `message`). `handleError` maps them to GraphQL `extensions`; any other error becomes `INTERNAL_SERVER_ERROR`.
- Model methods take an explicit boolean such as `checkAuthorization` or `iAmAwareThisIsAnInternalMethod`. Resolvers pass `true`; internal callers (CLI, seeders, tests) pass the values that skip authorization.
- Tests live in `tests/` and mirror `src/`. Functional tests call `server.executeOperation` against an in-memory MongoDB.

## Rules

### Architecture
- Validate input in `src/model/validators` with Zod and throw the local `ValidationError` on failure.
- Throw only error classes that implement `ErrorInterface`, so clients get a defined error `code`.

### Process
- Keep the temporary npm `overrides` in `package.json` until upstream fixes land. [docs/dependency-overrides.md](docs/dependency-overrides.md) says when to remove each one.
