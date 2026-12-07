# Development setup

Install dependencies, create `.env`, and start MongoDB as described in [Installation and configuration](user-installation.md).

## Run and build

| Command | Use |
| --- | --- |
| `npm run dev` | Start the server from the TypeScript source with `ts-node`. |
| `npm run build` | Compile to `dist/` without starting the server. |
| `npm start` | Build, then start the compiled server from `dist/index.js`. |
| `npm run clean` | Remove `dist/`. |

The GraphQL endpoint is `http://localhost:4000/` by default; `PORT` changes it.

## Compose stack

`docker-compose.yaml` defines two services:

- `db`: MongoDB (`mongo:9.0`) on port `27017`, with a named volume `db_data`.
- `app`: a Node.js container (`node:26.14`) that mounts the repository, runs `npm install && npm run dev`, and listens on port `4000`. It sets `PORT` and `MONGODB_URI` and waits for `db` to be healthy.

Start only MongoDB with `docker compose up -d db`, or the full stack with:

```sh
docker compose up
```

The app service must be given `APP_SECRET` in its Compose environment before using token management or authenticated API requests.
