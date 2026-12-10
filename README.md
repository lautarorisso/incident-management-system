# Incident Management System

![CI](https://github.com/lautarorisso/incident-management-system/actions/workflows/ci.yml/badge.svg)

Microservices-based incident management system built with Spring Boot 3.5, Spring Cloud 2025, and Java 21.

> **Note**: A deliberately small but production-shaped microservices system — real patterns (transactional outbox, at-least-once delivery with dedup and dead-lettering, JWT resource servers with token relay) running against real infrastructure. Fully containerized: one `docker compose up` provisions everything, including the Keycloak realm, users and roles. Credentials are development defaults — this is a portfolio-grade reference, not a hardened production deployment.

## Architecture

```
                    ┌──────────────┐
                    │  api-gateway │ :8080
                    │  (Spring     │
                    │   Cloud GW)  │
                    └──────┬───────┘
                           │
           ┌────────────────┼────────────────┐
           │                │                │
┌─────────▼──────┐ ┌──────▼───────┐ ┌──────▼───────┐
│ incident-      │ │ notification-│ │ user-service │
│ service        │ │ service      │ │              │
│ :8081          │ │ :8083        │ │ :8082        │
└───────┬────────┘ └──────┬───────┘ └──────┬───────┘
        │                 │                │
   ┌────▼────┐      ┌────▼────┐     ┌────▼────┐
   │PostgreSQL│     │ MongoDB  │    │PostgreSQL│
   │incident_db│   │notification_db│ │ user_db  │
   └─────────┘     └─────────┘    └─────────┘
        │                 │
        └────────┬────────┘
            ┌────▼────┐
            │RabbitMQ │
            └─────────┘

┌──────────────────────────────────────────────────────┐
│ discovery-service (Eureka) :8761                      │
│ config-server :8888                                   │
│ PostgreSQL :5432 | MongoDB :27017 | RabbitMQ :5672    │
└──────────────────────────────────────────────────────┘
```

All domain services use a **layered architecture** (controller → service → repository), where the JPA entity serves as both the persistence and domain model. Cross-service DTOs and shared infrastructure beans live in the `services/shared` module.

## Why These Choices

Every microservice system is a chain of tradeoffs. These are the ones that shape this project — the problem each decision solves, and the price it pays.

### Each service owns its data

Two services sharing one database are only half a microservice: the coupling just moves into the schema. Here every service has its own database and no service reads another's tables. Incidents and users live in PostgreSQL because they are relational — state machines, constraints, joins. Notifications live in MongoDB because they are written-once, read-by-owner documents with no joins to do.

### The transactional outbox

Sending an event from inside the same transaction that changes the database risks losing the event if the transaction rolls back. Sending it after the commit risks the opposite: the event goes out but the change never happened. The outbox solves both — the incident change and an `OutboxEvent` row commit atomically, and a poller forwards the row to RabbitMQ a moment later. The price is a few seconds of latency; the reward is no lost events and no two-phase commit.

### At-least-once delivery, dedup, and a dead-letter queue

RabbitMQ does not deliver exactly once — that guarantee does not exist in the broker. The realistic contract is at-least-once: a message may arrive more than once, so consumers must be idempotent. The notification service records every processed event and skips duplicates. If a message keeps failing, it is retried a bounded number of times and then parked in a dead-letter queue, where a human can inspect and replay it — never silently dropped.

### One public door: the gateway

Nothing is exposed except the API Gateway. It validates every JWT, rate-limits per client IP, applies a circuit breaker per route, and logs every request with a correlation id. The services register only in Eureka and are reachable only inside the Docker network.

### Identity travels as a token, not a header

The cheap design lets the gateway authenticate and then forward the user id in a header like `X-User-Id`. The problem: every internal service trusts that header, so any service that can reach another can impersonate anyone. Instead, every service is itself a JWT resource server — it validates the token locally, and when it must call a sibling it relays the caller's original `Authorization` header through Feign. Slightly more setup per service; in return, identity is verified at every hop.

### Configuration lives in its own repository

The per-service YAML files — datasources, broker hosts, issuer URIs — are versioned in a separate GitHub repository and served by the Config Server. Environment-specific values stay out of the application code, and config changes get their own review history instead of hiding inside feature commits.

## Services

| Service | Port | Description |
|---------|------|-------------|
| api-gateway | 8080 | Routing, rate limiting, circuit breakers, request logging, JWT validation (Keycloak) |
| config-server | 8888 | Spring Cloud Config Server — central configuration for all services |
| discovery-service | 8761 | Eureka Service Discovery Server |
| incident-service | 8081 | Incident CRUD, self-validating domain model, outbox pattern, RabbitMQ events |
| notification-service | 8083 | Consumes incident events from RabbitMQ, persists and delivers notifications |
| user-service | 8082 | Read-only user profiles and teams |

## Prerequisites

- Docker with Docker Compose v2
- `git`, `curl` and `jq`

## Quick Start

The Config Server lives in its own repository, [`lautarorisso/config-server`](https://github.com/lautarorisso/config-server), and is part of this system: it is included as a Git submodule and Docker Compose builds and starts it with the other services. Clone with `--recurse-submodules` so it comes along, then run the single startup command:

```bash
git clone --recurse-submodules https://github.com/lautarorisso/incident-management-system.git
cd incident-management-system
./start-demo.sh
```

The script builds and starts all **11 containers** (**5 infrastructure + 6 application/platform services**), waits for service health, Keycloak, Eureka registration, and gateway routing, then exits successfully only when the API demo is ready. It reuses the same readiness gates as the E2E launcher and does not run the E2E suite.

> Already cloned without submodules? Run `git submodule update --init --recursive`; without it, `services/config-server` is empty and the Config Server image cannot be built.

| URL | What |
|-----|------|
| http://localhost:8080/scalar | Aggregated Scalar API reference (primary demo) |
| http://localhost:8761 | Eureka Dashboard |
| http://localhost:8888/actuator/health | Config Server Health |
| http://localhost:15672 | RabbitMQ Management UI (guest/guest) |
| http://localhost:8025 | Mailpit email inbox |

## Three-Step API Demo

1. Open [Scalar at the API Gateway](http://localhost:8080/scalar). Its gateway, incident, user, and notification OpenAPI specifications are public; business API requests still require a bearer token.
2. Obtain a demo token, select **Bearer authentication** in Scalar, paste the token, and call `GET /api/incidents` to inspect the preloaded incidents:
   ```bash
   curl -s http://localhost:18080/realms/ims/protocol/openid-connect/token -d grant_type=password -d client_id=ims-frontend -d username=lautaro -d password=admin1234 | jq -r .access_token
   ```
3. Import [`postman/incident-management-demo.postman_collection.json`](postman/incident-management-demo.postman_collection.json) into Postman and run the collection. It automatically obtains a token, then lists users, creates an incident, assigns it, transitions it to `IN_PROGRESS`, and lists notifications through the gateway. Notification delivery is asynchronous; rerun the final request after a few seconds if its first list is empty.

### Local Demo Data and Credentials

These credentials are intentionally visible, non-production defaults committed solely for the local demo. **Production systems must use external secret management, confidential clients or authorization code flow with PKCE, rotated credentials, and no seeded administrator password.**

| System | Username | Password | Access |
|--------|----------|----------|--------|
| Keycloak realm `ims` | `lautaro` | `admin1234` | `ims-admin` (used by the Postman collection) |
| Keycloak realm `ims` | `agente1` | `agente1234` | `ims-agent`; linked to the seeded user-service profile |
| Keycloak realm `ims` | `usuario1` | `usuario1234` | `ims-user` |
| Keycloak Admin Console | `admin` | `admin` | Local realm administration |
| RabbitMQ Management | `guest` | `guest` | Local broker administration |

Fresh database volumes contain **10 incidents** spanning `OPEN`, `IN_PROGRESS`, `RESOLVED`, and `CLOSED`, plus the active `agente1` user profile (`9f6a2d1e-0000-4000-8000-0000000000A1`). Keycloak imports all three accounts above. Database volumes persist between starts; use `docker compose down -v` only when you intentionally want to reset the demo data.

The Postman collection keeps hosts, credentials, tokens, and generated IDs as collection variables, so no separate environment file or duplicated secret configuration is required. Select the collection and use **Run collection** in its numbered order.

### Troubleshooting Stale Demo Databases

If startup reports a Flyway validation error after migrations changed, an older local Docker volume may still contain incompatible migration history. Reset the local demo databases, then run the documented startup command again:

```bash
docker compose down -v
```

> **Data loss warning:** `-v` permanently deletes this stack's PostgreSQL, MongoDB, and RabbitMQ volumes. The next startup recreates and re-seeds the demo data; do not run this command if those local volumes contain data you need.

## Running Tests

Tests require Java 21 and Maven locally (Docker builds don't run tests).

The user-service and incident-service tests use Testcontainers with a real PostgreSQL 16 container, so Docker must be running.

Run all tests from the project root:

```bash
./mvnw test
```

Run tests for a specific service:

```bash
./mvnw test -pl services/incident-service
./mvnw test -pl services/notification-service
./mvnw test -pl services/user-service
./mvnw test -pl services/api-gateway
./mvnw test -pl services/discovery-service
```

> `config-server` is no longer a module of this reactor — it is a git submodule.
> Test it from inside the submodule: `cd services/config-server && ./mvnw test`.

Run a specific test class:

```bash
./mvnw test -pl services/incident-service -Dtest=IncidentControllerTest
```

## Smoke Test

After starting all services with Docker, run the end-to-end smoke test:

```bash
./scripts/smoke-test.sh
```

The smoke test validates:
- Health checks for all 5 services
- Keycloak authentication (password grant against the `ims` realm)
- Create an incident (via API Gateway, with bearer token)
- Retrieve and list incidents
- Verify notification was created
- Check user service availability

To test against Docker deployments:

```bash
GATEWAY_URL=http://localhost:8080 ./scripts/smoke-test.sh
```

### Authentication (Keycloak)

The gateway is a JWT resource server: every `/api/**` request requires a
bearer token issued by a Keycloak `ims` realm. Realm roles map to authorities as
`ims-admin → ROLE_ADMIN`, `ims-agent → ROLE_AGENT`, `ims-user → ROLE_USER`.

> **Note**: JWT validation is configured via Config Server (`KEYCLOAK_ISSUER_URI`).
> In the Docker stack, Keycloak is provisioned automatically (realm, client,
> roles and seed users) and the issuer URI points at the internal `keycloak`
> host.

| Route | Required roles |
|-------|----------------|
| `POST /api/incidents` | ADMIN, AGENT or USER (any authenticated role) |
| `GET /api/incidents` (list) | ADMIN, AGENT (USER → 403) |
| `GET /api/incidents/{id}` | any authenticated role |
| `PUT /api/incidents/{id}/assign`, `PUT /api/incidents/{id}/transition` | ADMIN, AGENT |
| `GET /api/notifications?userId={id}` | owner (JWT `sub` == userId) or ADMIN — others → 403 |
| `GET /api/notifications/{id}`, `PATCH /api/notifications/{id}/read` | owner or ADMIN — non-owner → 403 |
| `/api/users/**`, `/api/teams/**` | ADMIN, AGENT |
| actuator, scalar, api-docs | public |

To obtain a token manually (dev client with direct access grants enabled):

```bash
curl -s http://localhost:18080/realms/ims/protocol/openid-connect/token \
  -d grant_type=password -d client_id=ims-frontend \
  -d username=agente1 -d password=agente1234 | jq -r .access_token

# then call the API through the gateway
curl -s http://localhost:8080/api/users -H "Authorization: Bearer $TOKEN"
```

Seed users provisioned in the `ims` realm (re-created on a fresh `docker compose up -d --build`):

| Username | Password | Realm role |
|----------|----------|------------|
| `agente1` | `agente1234` | `ims-agent` |
| `lautaro` | `admin1234` | `ims-admin` |
| `usuario1` | `usuario1234` | `ims-user` |

Smoke test auth knobs (all optional): `KEYCLOAK_URL`, `KEYCLOAK_REALM`,
`KEYCLOAK_CLIENT`, `SMOKE_USER`, `SMOKE_PASSWORD`.

## E2E Tests (REST Assured)

The repo ships a black-box E2E module (`e2e-tests/`) that drives the real
docker-compose stack over HTTP with REST Assured — no Spring context, no
project artifacts, no container internals. It is the formalized replacement
for the fragile manual paths of `scripts/smoke-test.sh`, with hard assertions
(status codes + response bodies) instead of curl + sed UUID fallbacks.

Run the full cycle with:

```bash
./scripts/e2e-test.sh
```

The launcher:
1. Brings up the stack: `docker compose up -d --build` (idempotent — no-op if already up)
2. Waits until all 5 services report `/actuator/health` (bounded ~180s, 5s interval; one restart-and-recheck recovery pass handles cold-start config/discovery races)
3. Routing-readiness gate: waits for all 4 application services to register in Eureka, then probes the gateway routes until they resolve — 3 consecutive clean rounds, no 000/5xx, so the circuit breakers cannot flip to open right after the gate passes (bounded 120s)
4. Runs the suite: `./mvnw -pl e2e-tests test -DskipE2E=false`
5. Leaves the stack running so `./scripts/smoke-test.sh` still works after (tear down with `docker compose down`)

The module participates in the reactor but **never runs in the fast suite**:
surefire is gated by the `skipE2E` property (default `true`), so
`./scripts/test.sh test` compiles it and executes zero E2E tests. Suite only
(stack must already be up):

```bash
./mvnw -pl e2e-tests test -DskipE2E=false
```

Tests:

| Class | Asserts |
|-------|---------|
| `AuthE2E` | Keycloak password grant returns 200 + non-empty `access_token` |
| `HealthE2E` | `/actuator/health` returns 200 + `status: UP` for the 5 services |
| `IncidentFlowE2E` | create incident (unique title) → retrieve (OPEN) → appears in list → assign to first real user → transition to `IN_PROGRESS` → poll notifications until the assignee has ≥1 (60s bound, 2s interval) |
| `GatewaySecurityE2E` | role matrix: USER creates incidents (200/201) but cannot list them or read the user directory (403); AGENT lists incidents + user directory (200); notification owner-checks ignore spoofed `X-User-Id` (403); `/eureka/**` is no longer exposed through the gateway (401/404) |

Config surface (all optional; same defaults as `docker-compose.yml` and the
smoke test): `GATEWAY_URL`, `INCIDENT_URL`, `NOTIFICATION_URL`, `USER_URL`,
`DISCOVERY_URL`, `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT`,
`E2E_USER`, `E2E_PASSWORD`.

## Per-Service Reference

### discovery-service

| Attribute | Value |
|-----------|-------|
| Port | 8761 |
| Package | `services/discovery-service` |
| Role | Eureka Service Registry — all services register here |
| Dependencies | None (standalone) |
| Test command | `./mvnw test -pl services/discovery-service` |
| Start command | `./mvnw spring-boot:run -pl services/discovery-service` |
| Health endpoint | http://localhost:8761/actuator/health |
| Dashboard | http://localhost:8761 |

**Key config** (`application.yaml`):
- `eureka.client.fetch-registry: false` — server mode
- `eureka.client.register-with-eureka: false` — does not self-register

---

### config-server

`services/config-server` is a **git submodule** pointing at
[`lautarorisso/config-server`](https://github.com/lautarorisso/config-server) —
a standalone Spring Boot project that owns its configuration. `docker compose`
builds it from this submodule via `docker/config-server.Dockerfile`.

| Attribute | Value |
|-----------|-------|
| Port | 8888 |
| Package | `services/config-server` (git submodule) |
| Role | Spring Cloud Config Server — serves centralized configuration to all services |
| Dependencies | `discovery-service` |
| Test command | `cd services/config-server && ./mvnw test` |
| Start command | `cd services/config-server && ./mvnw spring-boot:run` |
| Health endpoint | http://localhost:8888/actuator/health |

**Key config** (`application.properties`):
- `spring.profiles.active=native` — reads YAML files from filesystem
- `spring.cloud.config.server.native.search-locations=file:${CONFIG_DIR:./}` — config directory
- Config files live at the **root of the submodule** (`CONFIG_DIR=/app` in Docker)

**Config files** (served to other services):
| File | Service | Key settings |
|------|---------|-------------|
| `api-gateway.yaml` | api-gateway | Routes, JWT issuer URI, circuit breakers |
| `incident-service.yaml` | incident-service | PostgreSQL, RabbitMQ, Eureka |
| `notification-service.yaml` | notification-service | MongoDB, RabbitMQ, Eureka |
| `user-service.yaml` | user-service | PostgreSQL, Eureka |
| `discovery-service.yaml` | discovery-service | Eureka standalone config |

---

### api-gateway

| Attribute | Value |
|-----------|-------|
| Port | 8080 |
| Package | `services/api-gateway` |
| Role | Spring Cloud Gateway — routing, JWT validation (Keycloak `ims` realm), role-based authorization, rate limiting, circuit breakers |
| Dependencies | `discovery-service` |
| Test command | `./mvnw test -pl services/api-gateway` |
| Start command | `./mvnw spring-boot:run -pl services/api-gateway` |
| Health endpoint | http://localhost:8080/actuator/health |

**Routes** (via `application.yaml`):

| Route | Target | Circuit Breaker |
|-------|--------|-----------------|
| `/api/incidents/**` | `lb://incident-service` | `incident-service` |
| `/api/notifications/**` | `lb://notification-service` | `notification-service` |
| `/api/users/**` | `lb://user-service` | `user-service` |
| `/api/{svc}/v3/api-docs/**` | rewrites to `/{svc}/v3/api-docs/**` | — |

**Filters applied globally**:
- `CorrelationIdFilter` (order -100) — injects `X-Correlation-Id`
- `RequestLoggingFilter` (order -90) — logs method/path/status/duration
- `RateLimitFilter` (order -80) — token bucket per client IP

---

### incident-service

| Attribute | Value |
|-----------|-------|
| Port | 8081 |
| Package | `services/incident-service` |
| Role | Incident CRUD, state machine, outbox pattern, RabbitMQ events |
| Dependencies | `postgres`, `rabbitmq`, `discovery-service` |
| Test command | `./mvnw test -pl services/incident-service` |
| Start command | `./mvnw spring-boot:run -pl services/incident-service` |
| Health endpoint | http://localhost:8081/actuator/health |
| API docs | http://localhost:8081/scalar |

**Architecture**: Layered (controller → service → repository); the `Incident`
JPA entity is a **self-validating rich domain model** that owns its invariants
and mutation behavior (no public setters):
- `Incident.open(title, description, priority)` — blessed creation path (status `OPEN`)
- `assignTo(assigneeId, teamId)` — assignment
- `changeStatus(newStatus)` — lifecycle transition, validated against internal rules
- `controller/` — `IncidentController`, `GlobalExceptionHandler`
- `service/` — `IncidentService`, `OutboxPoller`
- `repository/` — Spring Data JPA repositories
- `entity/` — `Incident`, `OutboxEvent`
- `enums/` — `IncidentStatus`, `IncidentPriority`, `IncidentEvent`
- `messaging/` — `RabbitMqConfig`, `RabbitMqEventPublisher`
- `client/` — Feign client for the User Service

**Event flow**: mutations persist an `OutboxEvent` in the same transaction (transactional outbox) → `OutboxPoller` (every 5s) forwards unpublished events to RabbitMQ.

**State machine**: `OPEN → IN_PROGRESS → RESOLVED → CLOSED` (with `RESOLVED → OPEN` reopen). Enforced inside `Incident.changeStatus(...)` — invalid transitions throw `IllegalStateException`.

**Key config** (overridable via env vars):
| Env var | Default | Description |
|---------|---------|-------------|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/incident_db` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | `postgres` | DB username |
| `SPRING_DATASOURCE_PASSWORD` | `postgres` | DB password |
| `SPRING_RABBITMQ_HOST` | `localhost` | RabbitMQ host |
| `SPRING_RABBITMQ_PORT` | `5672` | RabbitMQ port |
| `SPRING_RABBITMQ_USERNAME` | `guest` | RabbitMQ username |
| `SPRING_RABBITMQ_PASSWORD` | `guest` | RabbitMQ password |
| `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` | `http://localhost:8761/eureka` | Eureka server URL |

**Database migrations**: Flyway (`V1__init_schema` … `V7__outbox_poison_handling`) — schema, indexes, helper SQL functions/procedures, CHECK constraints, demo seed data, and bounded outbox poison-event handling.

---

### notification-service

| Attribute | Value |
|-----------|-------|
| Port | 8083 |
| Package | `services/notification-service` |
| Role | Consume incident events from RabbitMQ, create and persist notifications |
| Dependencies | `mongo`, `rabbitmq`, `discovery-service` |
| Test command | `./mvnw test -pl services/notification-service` |
| Start command | `./mvnw spring-boot:run -pl services/notification-service` |
| Health endpoint | http://localhost:8083/actuator/health |
| API docs | http://localhost:8083/scalar |

**Architecture**: Layered (controller → service → repository)
- `controller/` — `NotificationController`, `GlobalExceptionHandler`
- `service/` — `NotificationService`, `NotificationRoutingService`
- `messaging/` — `IncidentEventListener` (@RabbitListener with idempotency), `RabbitMqConfig`
- `repository/` — Spring Data MongoDB repositories
- `entity/` — `Notification`, `ProcessedEvent`
- `enums/` — `NotificationDeliveryStatus`, `NotificationReadStatus`, `NotificationType`
- `notifier/` — `EmailNotificationSender`

**Event flow**: `IncidentEventListener` consumes → dedupes via `ProcessedEvent` → resolves targets via `NotificationRoutingService` → persists `Notification` → sends via `NotificationSender`.

**Key config** (overridable via env vars):
| Env var | Default | Description |
|---------|---------|-------------|
| `SPRING_DATA_MONGODB_URI` | `mongodb://localhost:27017/notification_db` | MongoDB connection URI |
| `SPRING_RABBITMQ_HOST` | `localhost` | RabbitMQ host |
| `notification.email.enabled` | `true` | Set `false` to log notifications instead of sending email |
| `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` | `http://localhost:8761/eureka` | Eureka server URL |

---

### user-service

| Attribute | Value |
|-----------|-------|
| Port | 8082 |
| Package | `services/user-service` |
| Role | Read-only user profiles and teams |
| Dependencies | `postgres`, `discovery-service` |
| Test command | `./mvnw test -pl services/user-service` |
| Start command | `./mvnw spring-boot:run -pl services/user-service` |
| Health endpoint | http://localhost:8082/actuator/health |
| API docs | http://localhost:8082/scalar |

**Architecture**: Layered (controller → service → repository)
- `controller/` — `UserController`
- `service/` — `UserService`, `TeamService`
- `repository/` — Spring Data JPA repositories
- `entity/` — `User`, `Team`

**API**:
- `GET /api/users` (optional `teamId` filter), `GET /api/users/{id}`
- `GET /api/teams/{id}`

**Key config** (overridable via env vars):
| Env var | Default | Description |
|---------|---------|-------------|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/user_db` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | `postgres` | DB username |
| `SPRING_DATASOURCE_PASSWORD` | `postgres` | DB password |
| `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` | `http://localhost:8761/eureka` | Eureka server URL |

---

### shared

| Attribute | Value |
|-----------|-------|
| Package | `services/shared` |
| Role | Cross-service DTOs (`UserDto`, `TeamDto`) and shared infrastructure beans (`SharedRabbitMqConfig`, `OpenApiConfigFactory`) |

## Useful Endpoints

| Endpoint | Description |
|----------|-------------|
| http://localhost:8080 | API Gateway |
| http://localhost:8761 | Eureka Dashboard |
| http://localhost:8888/actuator/health | Config Server Health |
| http://localhost:15672 | RabbitMQ Management UI |
| http://localhost:8025 | Mailpit email inbox |
| http://localhost:18080 | Keycloak Admin Console (realm `ims` → admin/admin) |
| http://localhost:8081/scalar | Incident Service API Docs |
| http://localhost:8083/scalar | Notification Service API Docs |
| http://localhost:8082/scalar | User Service API Docs |
| http://localhost:8080/scalar | Aggregated OpenAPI (via Gateway) |

## Infrastructure

| Component | Version | Internal Host | Port(s) | UI |
|-----------|---------|---------------|---------|-----|
| PostgreSQL | 16 | `postgres` | 5432 | — |
| MongoDB | 7 | `mongo` | 27017 | — |
| RabbitMQ | 3-management | `rabbitmq` | 5672, 15672 | http://localhost:15672 (guest/guest) |
| Mailpit | latest | `mailpit` | 1025, 8025 | http://localhost:8025 |
| Keycloak | 26 | `keycloak` | 18080 | http://localhost:18080 (admin/admin) |

## Environment Variables

`docker compose up` works out of the box with built-in defaults (see `docker-compose.yml`). To override, create a `.env` file in the project root:

```bash
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
RABBITMQ_USER=guest
RABBITMQ_PASS=guest
```

## Configuration

Services use `spring.config.import: "optional:configserver:"` with Eureka discovery to pull configuration from the Config Server. When the Config Server is available (Docker Compose), services receive centralized config from the YAML files at the root of the `services/config-server` submodule.

Environment variables in `docker-compose.yml` override Config Server values (Spring precedence: env var > config server > local `application.yaml`).

## Project Structure

```
incident-management-system/
├── docker-compose.yml          # Full local stack (clone & run)
├── Dockerfile                  # Multi-stage build for domain services
├── docker/
│   └── config-server.Dockerfile# Config Server build (from submodule)
├── .dockerignore               # Keeps build context lean
├── .gitmodules                 # Config Server submodule pointer
├── pom.xml                     # Parent Maven POM (multi-module)
├── mvnw                        # Maven wrapper
├── start-demo.sh               # Starts the stack and waits for demo readiness
├── postman/                    # Version-controlled API demo collection
├── e2e-tests/                  # Black-box E2E suite (REST Assured, gated by skipE2E)
├── scripts/
│   ├── e2e-test.sh             # E2E runner: stack up + health gates + suite
│   ├── init-db.sql             # Database initialization
│   └── smoke-test.sh           # End-to-end smoke test
└── services/
    ├── config-server/          # git submodule → Spring Cloud Config Server
    ├── api-gateway/            # Spring Cloud Gateway
    ├── discovery-service/      # Eureka Service Registry
    ├── incident-service/       # Incident domain (layered)
    ├── notification-service/   # Notification processing (layered)
    ├── shared/                 # Cross-service DTOs and shared config
    └── user-service/           # User profiles (layered)
```

## License

[MIT](LICENSE)
