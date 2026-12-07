# Coding standard

Agents and developers follow these rules when they write code in this repository.

## Language and compiler

- Write TypeScript that compiles under `tsconfig.json` with `strict: true`; run `npm run build` as the type check.
- Declare parameter and return types on exported functions and on `src/model` and validator methods.
- Prefer `unknown` over `any`, and narrow it before use.

## Formatting

- Indent with 4 spaces.
- End statements with semicolons.

## Naming and files

- Name classes, interfaces, types, and enums in PascalCase, and name their files after them.
- Name interfaces `*Interface` and type aliases `*Type`.
- Name files that export a single function in camelCase after the function (for example `handleError.ts`).
- Name CLI entry files in kebab-case after the command (for example `token-manager.ts`).

## Modules and structure

- Put one interface or type per file, in the nearest `types/` folder, as a default export.
- Export each module's main class, function, or value as a default export.
- Keep the dependency direction `src/graphql` -> `src/model` -> `src/database`. Resolvers never import from `src/database`.
- Put business logic and authorization in `src/model`; keep resolvers thin.
- Let `src/cli` and `src/seed` call `src/model`, and use `DatabaseConnection` only to connect.

## Authorization and internal methods

- Give model methods that clients can reach an explicit `checkAuthorization` boolean and an `authorizationToken` parameter, and call `TokenModel.checkAuthorization` when the flag is `true`.
- Give internal-only model methods an explicit `iAmAwareThisIsAnInternalMethod` boolean and throw `InternalServerError` when it is `false`.
- Pass `true` for `checkAuthorization` from resolvers; pass the values that skip authorization only from CLI, seeders, and tests.

## Validation and errors

- Validate input in `src/model/validators` with Zod, and convert a `ZodError` into the local `ValidationError`.
- Throw only error classes that extend `Error` and implement `ErrorInterface` (`code`, `httpCode`, `message`), so clients get a defined error `code`.
- Put model error classes in `src/model/errors/` and validation errors in `src/model/validators/errors/`.
- In resolvers, catch errors and pass them to `handleError`, which maps them to GraphQL `extensions`.

## Tests

- Put tests in `tests/`, mirroring the `src/` path, with the suffix `.test.ts`.
- Use the in-memory MongoDB (`DatabaseConnection.enableTestMemoryServer()`) for tests that need a database.
- Test the GraphQL API with `server.executeOperation` and a context from `contextMiddleware`.
