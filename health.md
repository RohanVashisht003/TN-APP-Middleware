# Health APIs

Source: `index.js`

These routes do **not** require the common `platform` / `lang` / `fv` headers.

## `GET /` and `GET /healthcheck`

Process liveness check.

**Response** includes uptime, timestamps, Node version, and env (`APP_ENV`, `NODE_ENV`, `ENV`).

`503` if the handler throws.

## `GET /checkapi`

Internal smoke test that rebuilds Kannada home data (`setHomeDataNew('kn', 1010)` + `setHomeData('kn')`).

Not for production clients.
