# Booking System Backend (SaaS Starter)

API backend para un SaaS de reservas, construida con FastAPI, SQLAlchemy, PostgreSQL, Redis, Alembic y Stripe.

## Stack

- FastAPI
- SQLAlchemy 2.x
- PostgreSQL
- Redis (rate limit)
- Alembic
- JWT access + refresh tokens
- Stripe Billing
- Email transaccional (console/SMTP)
- Observabilidad con Sentry + metricas Prometheus
- Docker (dev/staging/prod)
- Pytest + GitHub Actions CI

## Funcionalidades actuales

- Registro y login de usuarios
- Password hashing con Argon2
- JWT access token + refresh token
- Rotacion de refresh token
- Forgot/reset password por token
- RBAC basico (user/admin)
- Multi-tenant por organizacion
- Invitaciones por organizacion con token de aceptacion
- Recursos y reservas aislados por organizacion
- Validacion de solapes por recurso
- Confirmacion/cancelacion de reservas por email
- Billing por suscripcion con Stripe (checkout, portal y webhooks)
- Feature gating por plan (limites de miembros, recursos y reservas activas)
- Observabilidad: request id, liveness/readiness y metricas HTTP
- Tests de integracion (auth, invites, gating, observabilidad)
- CI en GitHub Actions

## Variables de entorno

Configura `.env` con:

```env
ENV=development
DEBUG=false
DATABASE_URL=postgresql+psycopg2://postgres:postgres@db:5432/booking
SECRET_KEY=replace-with-a-strong-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
REDIS_URL=redis://redis:6379/0
ENABLE_RATE_LIMITER=true
ENABLE_METRICS=true
ENABLE_SENTRY=false
SENTRY_DSN=
SENTRY_TRACES_SAMPLE_RATE=0.1
SENTRY_PROFILES_SAMPLE_RATE=0.0
APP_BASE_URL=http://localhost:3000

EMAIL_ENABLED=false
EMAIL_PROVIDER=console
EMAIL_FROM=noreply@booking.local
SMTP_HOST=localhost
SMTP_PORT=587
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_USE_TLS=true
PASSWORD_RESET_EXPIRE_MINUTES=60
ORG_INVITE_EXPIRE_DAYS=7

STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
STRIPE_SUCCESS_URL=http://localhost:3000/billing/success
STRIPE_CANCEL_URL=http://localhost:3000/billing/cancel
STRIPE_PORTAL_RETURN_URL=http://localhost:3000/settings/billing

STRIPE_PRICE_ID_PRO=price_xxx
STRIPE_PRICE_ID_BUSINESS=price_xxx
BILLING_DEFAULT_PAID_PLAN=pro

FREE_MAX_MEMBERS=2
FREE_MAX_RESOURCES=2
FREE_MAX_ACTIVE_BOOKINGS=50

PRO_MAX_MEMBERS=25
PRO_MAX_RESOURCES=25
PRO_MAX_ACTIVE_BOOKINGS=2000

BUSINESS_MAX_MEMBERS=-1
BUSINESS_MAX_RESOURCES=-1
BUSINESS_MAX_ACTIVE_BOOKINGS=-1
```

## Desarrollo local

```bash
docker compose up --build
```

API: `http://localhost:8000`

## Deploy

- Guia operativa completa: [docs/deploy.md](docs/deploy.md)
- Staging compose: [docker-compose.staging.yml](docker-compose.staging.yml)
- Production compose: [docker-compose.prod.yml](docker-compose.prod.yml)
- Entrypoint (migraciones + arranque): [docker/entrypoint.sh](docker/entrypoint.sh)
- Templates de entorno:
  - [.env.staging.example](.env.staging.example)
  - [.env.production.example](.env.production.example)

Comandos rapidos:

```bash
# staging
docker compose -f docker-compose.staging.yml up -d --build

# production
docker compose -f docker-compose.prod.yml --env-file .env.production up -d

```

## Observabilidad

- `GET /health`: liveness con `uptime_seconds`.
- `GET /health/ready`: readiness de dependencias (DB + Redis).
- `GET /metrics`: metricas Prometheus (si `ENABLE_METRICS=true`).
- Sentry se habilita con `ENABLE_SENTRY=true` y `SENTRY_DSN`.
- Reglas base de alertas Prometheus: [docs/observability/prometheus-alerts.yml](docs/observability/prometheus-alerts.yml)

## Tests

```bash
pytest -q
```

- Config de tests: [pytest.ini](pytest.ini)
- Fixtures y DB de tests: [app/tests/conftest.py](app/tests/conftest.py)
- Suite de integracion: [app/tests/test_integration_flows.py](app/tests/test_integration_flows.py)
- Suite de observabilidad: [app/tests/test_observability.py](app/tests/test_observability.py)

## CI/CD

- CI tests: [.github/workflows/ci.yml](.github/workflows/ci.yml)
- Build/push Docker image (GHCR): [.github/workflows/docker-image.yml](.github/workflows/docker-image.yml)

## Multi-tenant (importante)

- `/resources` y `/bookings` se resuelven por organizacion.
- Puedes seleccionar organizacion con header `X-Organization-Id`.
- Si no envias el header, se usa la primera membresia activa del usuario.

## Endpoints principales

Auth:
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/forgot-password`
- `POST /auth/reset-password`
- `POST /auth/refresh`
- `POST /auth/logout`
- `GET /auth/me`

Health & Observability:
- `GET /health`
- `GET /health/ready`
- `GET /metrics` (cuando `ENABLE_METRICS=true`)

Organizations:
- `GET /organizations/me`
- `POST /organizations/`
- `GET /organizations/members` (owner/admin de la org actual)
- `POST /organizations/members` (owner/admin de la org actual)
- `GET /organizations/invites` (owner/admin de la org actual)
- `POST /organizations/invites` (owner/admin de la org actual)
- `POST /organizations/invites/accept` (usuario autenticado)

Resources:
- `GET /resources/`
- `GET /resources/{resource_id}`
- `POST /resources/` (admin de org, sujeto a limite de plan)
- `PATCH /resources/{resource_id}` (admin de org)
- `DELETE /resources/{resource_id}` (admin de org)

Bookings:
- `POST /bookings/` (sujeto a limite de plan)
- `GET /bookings/me`
- `GET /bookings/resource/{resource_id}` (admin de org)
- `PATCH /bookings/{booking_id}/cancel`

Billing:
- `GET /billing/subscription` (admin de org)
- `GET /billing/entitlements` (admin de org)
- `POST /billing/checkout-session` (admin de org)
- `POST /billing/customer-portal` (admin de org)
- `POST /billing/webhook` (Stripe)

## Estado del proyecto

Base backend de portfolio funcional con auth, multi-tenant, invitaciones, email transaccional, reservas, billing, feature gating, observabilidad, deploy base, tests y CI/CD.

## Siguiente fase recomendada

1. Dashboard frontend para billing + invites + reset.

