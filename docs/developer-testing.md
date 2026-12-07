# Testing

## Run the tests

Run the test suite with:

```sh
npm test
```

The tests do not need `APP_SECRET` in `.env` or the environment. Each suite that signs or checks HMACs (`tests/model/tokenModel.test.ts`, `tests/model/configurationModel.test.ts`, `tests/graphql/functional.test.ts`) sets its own test value in `beforeAll`. The tests start an in-memory MongoDB with `mongodb-memory-server`, which downloads a MongoDB binary on the first run and therefore needs network access.

## Test layout

- Jest runs with `ts-jest` (`jest.config.js`) and picks up `tests/**/*.test.ts`.
- `tests/setup.ts` sets the `mongodb-memory-server` version and platform before the tests start.
- `tests/` mirrors `src/`: model tests in `tests/model/`, validator tests in `tests/model/validators/`, and GraphQL functional tests in `tests/graphql/functional.test.ts`.
- Tests that need MongoDB call `DatabaseConnection.enableTestMemoryServer()` before connecting, so they use the in-memory MongoDB instead of `MONGODB_URI`.
- Functional tests create an `ApolloServer` with the real schema and resolvers and call `server.executeOperation`, passing the context built by `contextMiddleware`.

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request on Node.js 24. It runs `npm ci`, `npm run build`, and `npm test`. The workflow sets no `APP_SECRET` and has no `.env`; the test suites provide their own value.
