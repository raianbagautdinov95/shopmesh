# ShopMesh

> A nine-service e-commerce backend that demonstrates how a complete commerce flow is split, secured, observed, and run locally.

ShopMesh is a production-style FastAPI microservices system for identity, catalog, cart, order, payment, inventory, and notifications. An API gateway provides one client-facing surface, while Docker Compose supplies the data stores, messaging infrastructure, reverse proxy, and observability stack.

The repository goes beyond isolated CRUD examples: it includes a reproducible smoke script that exercises the application from registration and login through cart, order, payment intent, inventory, and notification APIs.

## Commerce flow

```text
Register -> Login -> Browse catalog -> Add to cart -> Create order
                                                       |
                                                       v
                          Payment intent <- Inventory check -> Notification
```

Run [`scripts/smoke_test.py`](scripts/smoke_test.py) against the local stack to exercise this flow through the gateway.

## Architecture

```text
Client
  |
  v
Nginx :8080
  |
  v
API Gateway :8000
  |
  +--> Auth :8001
  +--> User :8002
  +--> Catalog :8003
  +--> Cart :8004
  +--> Order :8005
  +--> Payment :8006
  +--> Inventory :8007
  +--> Notification :8008

Domain services --> PostgreSQL
Infrastructure --> Redis + RabbitMQ
Metrics --------> Prometheus --> Grafana
```

The gateway validates identity and proxies domain requests. Each service owns its API, models, repository/service layer, configuration, tests, and — for persisted domains — Alembic migration history.

## Services

| Service | Responsibility |
| --- | --- |
| `gateway` | Central routing, request IDs, authentication boundary, and aggregated service status |
| `auth-service` | Registration, login, access tokens, and refresh tokens |
| `user-service` | User profile persistence and retrieval |
| `catalog-service` | Categories and searchable/filterable products |
| `cart-service` | User cart and item lifecycle |
| `order-service` | Order creation, listing, status updates, and cancellation |
| `payment-service` | Payment-intent records and payment status flow |
| `inventory-service` | Inventory lookup, reservation, and release |
| `notification-service` | Notification creation and retrieval |

## What is implemented

- JWT access and refresh token flow
- Protected gateway routes and role-aware service dependencies
- Domain-separated FastAPI applications
- SQLAlchemy persistence and per-service Alembic version tables
- PostgreSQL, Redis, and RabbitMQ in the local stack
- Nginx reverse proxy
- Health endpoints for every service and aggregated gateway status
- Prometheus instrumentation and a provisioned Grafana data source
- Service-level tests plus an end-to-end smoke script
- Dockerfiles and one-command Docker Compose environment

## Quick start

Requirements: Docker, Docker Compose, and Python 3 for the smoke script.

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps
python scripts/smoke_test.py
```

On Windows PowerShell, create the environment file with:

```powershell
Copy-Item .env.example .env
```

Stop the stack with `docker compose down`. Add `-v` only when you also want to remove the local volumes.

## Local endpoints

| Component | URL |
| --- | --- |
| Nginx entrypoint | [http://localhost:8080](http://localhost:8080) |
| API Gateway docs | [http://localhost:8000/docs](http://localhost:8000/docs) |
| Aggregated status | [http://localhost:8000/api/status](http://localhost:8000/api/status) |
| Auth / User / Catalog / Cart docs | `http://localhost:8001/docs` through `:8004/docs` |
| Order / Payment / Inventory / Notification docs | `http://localhost:8005/docs` through `:8008/docs` |
| Prometheus | [http://localhost:9090](http://localhost:9090) |
| Grafana | [http://localhost:3000](http://localhost:3000) |
| RabbitMQ management | [http://localhost:15672](http://localhost:15672) |

## Database migrations

Persisted domain services keep separate Alembic migration environments and version tables even though the local stack currently shares one PostgreSQL instance.

```bash
cd services/catalog-service
python -m alembic upgrade head
python -m alembic current
```

The same pattern applies to user, cart, order, payment, inventory, and notification services.

## Repository map

```text
services/                  # nine independently runnable FastAPI services
shared/python/             # shared auth, database, events, logging, and health helpers
deploy/
├── docker/                # service images
├── nginx/                 # reverse proxy configuration
├── prometheus/            # scrape configuration
└── grafana/               # provisioned data source
scripts/
├── smoke_test.py          # gateway-level commerce workflow
├── bootstrap.sh
└── run-dev.sh
docs/                      # architecture, contracts, events, ERD, and roadmap
docker-compose.yml         # complete local environment
```

## Tests

Individual services include focused tests under `services/*/tests`. Run a service suite from that service directory after installing its development dependencies:

```bash
cd services/cart-service
pytest
```

Use the smoke script for the cross-service workflow:

```bash
python scripts/smoke_test.py
```

## Engineering highlights

- Clear domain boundaries behind a single gateway contract
- Authentication propagated across protected service calls
- Database migrations isolated by service
- Health, metrics, and dashboards included in the development stack
- Both focused service tests and a reproducible cross-service scenario
- Architecture and API contracts documented under [`docs/`](docs/)

## Current boundaries

ShopMesh is designed for local development and portfolio demonstration. Several services share one PostgreSQL instance, payment intents are an internal application flow rather than a live payment-provider integration, and stronger idempotency, retries, event-driven orchestration, distributed tracing, contract testing, and deployment manifests remain planned work.

## Author

Built by [Raian Bagautdinov](https://github.com/raianbagautdinov95) as a system-design and Python backend portfolio project.

