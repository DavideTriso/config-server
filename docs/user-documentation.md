# User documentation

This documentation is for people who run Config Server or call its GraphQL API. It does not require changing the code.

Config Server stores non-sensitive, user-specific application settings, such as UI preferences and personalized state, in MongoDB. Each configuration is identified by the combination of `userId` and `key`, and its `value` is any JSON value.

> Configuration `userId` values are supplied by API clients; they are not tied to the authorization token. Every valid token can access configurations for any user ID, so this service does not provide per-user access control.

## Pages

- [Installation and configuration](user-installation.md): requirements, environment variables, MongoDB, and starting the server.
- [Authorization and token management](user-authorization.md): bearer tokens and the `token-manager` commands.
- [GraphQL API](graphql-api.md): queries, mutations, validation rules, and errors.
- [Administrative commands](user-administrative-commands.md): deleting configurations from the command line and seeding development databases.
