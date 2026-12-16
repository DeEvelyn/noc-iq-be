# Backend Environment Variables

This reference covers the main environment variables read by `app/core/config.py`. Values shown here are the application defaults and are intended for local development only. Production deployments must override every secret, database, and network value.

## Core

| Variable | Default | Notes |
|---|---|---|
| `PROJECT_NAME` | `NOCIQ API` | Display name used by the API. |
| `VERSION` | `1.0.0` | Version reported by version endpoints. |
| `DEBUG` | `false` | Enables debug behavior; keep disabled outside local development. |
| `API_V1_PREFIX` | `/api/v1` | Prefix for v1 routes. |
| `API_V2_PREFIX` | `/api/v2` | Prefix for v2 routes. |
| `ALLOWED_ORIGINS` | localhost ports `3000` and `3001` | JSON list of browser origins allowed by CORS. |

## Database

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | local PostgreSQL URL with default password | **Security-sensitive.** Use a strong password in deployed environments. |
| `DB_TRANSACTION_ISOLATION_LEVEL` | `READ COMMITTED` | SQL isolation level applied to normal transactions. |
| `PAYMENT_DEDUP_ISOLATION_LEVEL` | `REPEATABLE READ` | Isolation level used for payment deduplication checks. |

## Authentication

| Variable | Default | Notes |
|---|---|---|
| `SECRET_KEY` | built-in development placeholder | **Security-sensitive.** Override with a random value of at least 32 characters. |
| `JWT_SECRET_KEY` | built-in development placeholder | **Security-sensitive.** Override with a random value of at least 32 characters. |
| `API_KEY` | built-in development placeholder | **Security-sensitive.** Do not keep the default outside local development. |
| `ALGORITHM` | `RS256` | JWT signing algorithm. |
| `AUTH_MAX_FAILED_ATTEMPTS` | `5` | Failed attempts before account lockout. |
| `AUTH_LOCKOUT_DURATION_MINUTES` | `15` | Lockout duration after repeated failures. |
| `AUTH_RATE_LIMIT_REQUESTS` | `10` | Requests allowed in the auth rate-limit window. |
| `AUTH_RATE_LIMIT_WINDOW_SECONDS` | `300` | Auth rate-limit window length. |

## Celery

| Variable | Default | Notes |
|---|---|---|
| `CELERY_BROKER_URL` | local Redis URL | Broker used for background tasks. |
| `CELERY_RESULT_BACKEND` | local Redis URL | Storage backend for task results. |
| `CELERY_TASK_ALWAYS_EAGER` | `true` | Executes tasks locally; disable when using workers. |
| `CELERY_TASK_SOFT_TIME_LIMIT` | `60` | Seconds before a task receives a graceful timeout. |
| `CELERY_TASK_TIME_LIMIT` | `120` | Hard timeout in seconds for tasks. |
| `CELERY_TASK_QUEUES` | `high_priority,default,bulk` | Comma-separated task queues. |
| `CELERY_REQUIRED_QUEUES` | empty | Queues that must be bound at startup. |
| `CELERY_QUEUE_PROBE_TIMEOUT_SECONDS` | `5.0` | Queue-binding probe timeout. |

## Stellar And Contracts

| Variable | Default | Notes |
|---|---|---|
| `STELLAR_NETWORK` | `testnet` | Network used for Stellar operations. |
| `CONTRACT_EXECUTION_MODE` | `local_adapter` | Selects the local adapter or Soroban RPC bridge. |
| `SLA_CONTRACT_ADDRESS` | `local-sla-calculator` | Contract address or local adapter identifier. |
| `XLM_PRICE_FEED_URL` | public price feed URL | External price feed used by settlement logic. |
| `PAYMENT_WEBHOOK_SECRET` | empty | **Security-sensitive.** shared secret for payment webhooks. |
| `STELLAR_KEY_ENCRYPTION_SCHEME` | `fernet` | Scheme used to encrypt stored operator keys. |
| `STELLAR_KEY_ENCRYPTION_KEY` | empty | **Security-sensitive.** Override in production. |
| `STELLAR_OPERATOR_SECRET_ENCRYPTED` | empty | **Security-sensitive.** Stores encrypted key material only. |

## Webhooks And CORS

| Variable | Default | Notes |
|---|---|---|
| `WEBHOOK_SECRET_GRACE_WINDOW_SECONDS` | `3600` | Grace window for rotated webhook secrets. |
| `WEBHOOK_SSRF_BLOCKED_CIDRS` | private and loopback ranges | Networks blocked for webhook delivery. |
| `WEBHOOK_SSRF_BLOCKED_HOSTNAMES` | localhost and metadata hosts | Hostnames blocked for webhook delivery. |
| `WEBHOOK_REDACTION_ENABLED` | `true` | Enables payload redaction for sensitive fields. |
| `WEBHOOK_REDACTED_FIELDS` | common secret and token field names | Fields masked in webhook payload logs. |
| `ALLOWED_ORIGINS` | localhost ports `3000` and `3001` | Origin allowlist enforced by CORS middleware. |

## Payload Guardrails

| Variable | Default | Notes |
|---|---|---|
| `MAX_REQUEST_BODY_SIZE_BYTES` | `10485760` | Maximum accepted request body size. |
| `MAX_FILE_UPLOAD_SIZE_BYTES` | `10485760` | Maximum accepted upload size. |
| `MAX_BULK_OUTAGES_COUNT` | `1000` | Maximum outages accepted in a bulk request. |

All placeholder and built-in secret defaults are development-only. Generate unique values for each environment and keep them out of version control.