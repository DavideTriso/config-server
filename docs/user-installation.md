# Installation and configuration

## Requirements

- Node.js 22.15 or later
- MongoDB, locally or remotely

## Getting started

1. Install dependencies and create a local environment file:

   ```sh
   npm ci
   cp .env.example .env
   ```

2. Set `APP_SECRET` in `.env` to a strong, private value. The example file includes a placeholder; replace it before using the API. Keep this secret stable because it is used to validate authorization tokens.

   `.env.example` also sets the default port and MongoDB connection string:

   | Variable | Purpose | Default |
   | --- | --- | --- |
   | `PORT` | HTTP port for the GraphQL server | `4000` |
   | `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017/config-server` |
   | `APP_SECRET` | Secret used to sign and verify authorization tokens | None; required |

3. Make sure MongoDB is running at the configured URI. To start the MongoDB service from the included Compose file:

   ```sh
   docker compose up -d db
   ```

4. Start the server:

   ```sh
   npm run dev
   ```

   The GraphQL endpoint is `http://localhost:4000/` by default. Use `PORT` to select another port.

For a compiled start, run `npm start`; this builds the TypeScript source and starts the server.

## Next steps

- Create a token: [Authorization and token management](user-authorization.md).
- Send requests: [GraphQL API](graphql-api.md).
