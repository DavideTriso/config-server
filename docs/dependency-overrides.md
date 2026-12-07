# Dependency overrides

`package.json` contains temporary npm `overrides` that force patched versions of transitive dependencies to clear `npm audit` findings. Remove each one when upstream ships a fixed range, then run `npm install` and `npm audit` again.

| Override | Reason | Remove when |
| --- | --- | --- |
| `babel-plugin-istanbul` > `test-exclude` `^8.0.0`, `glob` `^14.0.6`, `minimatch` `^11.0.8` | Patched versions in the Jest coverage chain (development only). | `jest` / `babel-plugin-istanbul` depend on fixed versions. |
| `@graphql-tools/utils` `^12.0.2` | Fixes a prototype pollution advisory (GHSA-c4qx-w738-7hr3, CVE-2026-114604) at runtime. `@apollo/server` 5.5.2–5.5.4 restricts it to versions below 12.0.2. | `@apollo/server` allows `@graphql-tools/utils` 12.0.2 or later. |

The `@graphql-tools/utils` override is also why Node.js 22.15 or later is required: its patched versions depend on `@whatwg-node/promise-helpers` 2.x, which requires Node.js 22.15.
