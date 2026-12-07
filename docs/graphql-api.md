# GraphQL API

Send GraphQL requests to the server endpoint (`http://localhost:4000/` by default; see [Installation and configuration](user-installation.md)). Configuration queries and mutations require the bearer token described in [Authorization and token management](user-authorization.md). The public `health` query does not require a token and does not check MongoDB readiness. The API provides two queries and two mutations.

## Query health

The health query confirms only that GraphQL can answer the request:

```graphql
query {
  health
}
```

Example response:

```json
{
  "data": {
    "health": "OK"
  }
}
```

## Query configurations

Pass `keys` to retrieve only selected configurations. Omit it to retrieve all configurations for the user:

```graphql
query {
  configurations(userId: "user123", keys: ["theme", "language"]) {
    userId
    key
    value
    createdOnDateTime
    lastUpdatedOnDateTime
  }
}
```

Example response:

```json
{
  "data": {
    "configurations": [
      {
        "userId": "user123",
        "key": "theme",
        "value": {
          "mode": "dark",
          "primaryColor": "#3b82f6"
        },
        "createdOnDateTime": "2025-01-01T12:00:00.000Z",
        "lastUpdatedOnDateTime": "2025-01-01T12:00:00.000Z"
      }
    ]
  }
}
```

## Create or update a configuration

`upsertConfiguration` creates the configuration if it does not exist, or replaces its value if it does. The `value` field accepts JSON:

```graphql
mutation {
  upsertConfiguration(
    userId: "user123"
    key: "theme"
    value: { mode: "dark", primaryColor: "#3b82f6" }
  ) {
    userId
    key
    value
    createdOnDateTime
    lastUpdatedOnDateTime
  }
}
```

## Delete a configuration

```graphql
mutation {
  deleteConfiguration(userId: "user123", key: "theme")
}
```

The mutation returns `true` when the request succeeds.

Configuration upserts validate keys and user IDs as 1–200 characters containing only letters, numbers, or these characters: `@ _ - / \ | & . : # $ [ ] { } ( )`. Serialized configuration values may contain at most 50,000 characters. Do not store sensitive information in configuration values.

## Errors

Failed requests return a GraphQL error whose `extensions` contain a `code` and an `httpCode`:

| `code` | `httpCode` | When |
| --- | --- | --- |
| `UNAUTHORIZED` | `401` | The bearer token is missing, invalid, or expired. |
| `INVALID_INPUT` | `400` | Input fails validation, for example an `upsertConfiguration` key with characters outside the allowed set. The error message describes the validation failure. |
| `INTERNAL_SERVER_ERROR` | `500` | Any unexpected error. |

Example of a validation failure:

```json
{
  "errors": [
    {
      "message": "<validation message>",
      "extensions": {
        "code": "INVALID_INPUT",
        "httpCode": "400"
      }
    }
  ]
}
```
