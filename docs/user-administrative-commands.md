# Administrative commands

These commands connect directly to the MongoDB database specified by `MONGODB_URI` (see [Installation and configuration](user-installation.md)). Token commands are described in [Authorization and token management](user-authorization.md#token-management).

## Delete configurations

The configuration manager can delete configurations directly from the database without an API token. At least one filter is required; using only one filter deletes all configurations matching that key or user ID.

```sh
npm run configuration-manager -- delete --key theme --userId user123
npm run configuration-manager -- delete --key theme
npm run configuration-manager -- delete --userId user123
```

## Seed a development database

> Warning: the seeder deletes all existing tokens and configurations.

The seeder is intended for disposable development or test databases only. It deletes all existing tokens and configurations, then creates sample data and prints two new authorization tokens:

```sh
npm run seeder -- seed
```
