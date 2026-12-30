# Deploy n8n on Render

A minimal Render Blueprint for running an n8n instance as a web service, with HTTPS webhook configuration suitable for integrations such as Telegram Trigger.

## What this repository contains

- `render.yaml` — Render Blueprint service and environment configuration.
- `package.json` — n8n dependency and start script.

## Deploy

1. Fork or use this repository in your GitHub account.
2. Open [Render Blueprints](https://render.com/blueprint).
3. Connect the repository and review the Blueprint before deploying.
4. In `render.yaml`, replace the sample `WEBHOOK_URL` with the public HTTPS URL Render assigns to your service. Keep the trailing slash.
5. Deploy the service.
6. Open the service's Environment page in Render and retrieve the generated `N8N_BASIC_AUTH_PASSWORD`. The default username configured by the Blueprint is `admin`.
7. Sign in to n8n and configure your integrations and credentials.

The Blueprint generates a password at deployment time. **There is no shared default password in this repository.** Keep the generated password private and rotate it if it is exposed.

## Important configuration

The Blueprint configures:

| Variable | Purpose |
|---|---|
| `WEBHOOK_URL` | Public HTTPS base URL used to construct webhook URLs |
| `N8N_HOST` | Bind address for the web service |
| `N8N_PORT` | Render web-service port |
| `N8N_PROTOCOL` | External protocol |
| `N8N_BASIC_AUTH_ACTIVE` | Enables basic authentication |
| `N8N_BASIC_AUTH_USER` | Login username (defaults to `admin`) |
| `N8N_BASIC_AUTH_PASSWORD` | Generated password |
| `TZ` | Workflow timezone (defaults to `Asia/Kolkata`) |

For webhook integrations, make sure `WEBHOOK_URL` exactly matches the deployed public URL. A placeholder URL will cause externally registered webhook URLs to be incorrect.

## Local start

With Node.js installed:

```bash
npm install
npm start
```

Set the required n8n authentication and webhook environment variables before exposing a local instance beyond your machine.

## Persistence and production use

This Blueprint does not configure a persistent disk or an external database. Do not rely on the service's local filesystem/database as durable storage across redeployments or instance replacement. For important workflows, credentials, and execution history, configure a supported persistent database and storage approach before production use.

Review Render's current plan, storage, and service limits before deploying. This repository is a starter deployment configuration, not a hardened production architecture.
