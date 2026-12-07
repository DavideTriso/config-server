# Authorization and token management

## Authorization

The configuration operations `configurations`, `upsertConfiguration`, and `deleteConfiguration` require a valid, unexpired token in the `Authorization` HTTP header. Set its authentication scheme to `Bearer` and provide the token value printed by the token manager:

```text
Authorization: Bearer <token>
```

The `health` query does not require a token. A request without a valid token for a configuration operation fails with the `UNAUTHORIZED` error code; see [Errors](graphql-api.md#errors).

Tokens are system-wide and have no user-specific permissions or scopes. Treat them as credentials: keep them private, do not expose them in client-side code, and do not commit them to source control.

Create a token with the token manager (the generated token is printed only once):

```sh
npm run token-manager -- create local-development
```

Use the printed value in the `Authorization` header. Token names must be unique and 3–30 characters long.

## Token management

The token manager connects to the MongoDB database specified by `MONGODB_URI` and supports:

```sh
npm run token-manager -- list
npm run token-manager -- create <name>
npm run token-manager -- expire <name>
npm run token-manager -- delete <name>
npm run token-manager -- delete-all-expired
```

- `list` shows token names and expiration status.
- `create` prints the authorization token once. Store it securely; it cannot be retrieved later.
- `expire` immediately makes a token unusable.
- `delete` permanently removes a token only after it has been expired.
- `delete-all-expired` permanently removes every expired token.

The token manager needs `APP_SECRET` to create tokens, and the server needs the same `APP_SECRET` to accept them. See [Installation and configuration](user-installation.md).
