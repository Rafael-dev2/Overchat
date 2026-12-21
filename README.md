# Overchat

> Real-time messaging built as a hands-on playground for distributed systems architecture: microservices, events, CQRS, resilience, observability, and continuous delivery.

**Overchat** is a 1:1 and group chat web application with read receipts, presence, and notifications for offline users. More than a product, it is a serious study in architecture from end to end — every technical choice solves a concrete distributed systems problem and can be observed, tested, and reproduced locally.

**Status:** under development — local environment and monorepo foundation are ready (Phase 0); the next step is the Phase 1 walking skeleton.

## Planned features

- Sign up and login with OAuth2/OIDC
- 1:1 and group conversations
- Real-time message sending and receiving
- Cursor-paginated history
- Unread counter and read receipts
- Push/email notifications for offline users

## Architecture

```mermaid
flowchart TD
    SPA[React SPA] --> GW[API Gateway - YARP]
    IDP[Identity - OAuth2/OIDC] -. JWT .-> GW
    GW --> USERS[Users]
    GW --> CMD[Chat command]
    GW --> QRY[Chat query]
    CMD -->|outbox| KAFKA[(Kafka)]
    KAFKA --> QRY
    KAFKA --> DLV[Delivery worker]
    DLV --> RMQ[(RabbitMQ)]
    RMQ --> RT[Realtime hub - SignalR]
    RMQ --> NTF[Notification worker]
    RT --> SPA
```

### Engineering highlights

- **Transactional outbox:** the message and the outbox record are written in the same transaction; a background publisher sends events to Kafka, avoiding dual-write.
- **Idempotency:** the client generates a `clientMessageId` and consumers deduplicate using an inbox table.
- **Ordering:** the `conversationId` partition key guarantees message order within each conversation.
- **CQRS with eventual consistency:** reads and writes live in separate models; the read model is fed by events and can be rebuilt by replaying Kafka.
- **Two brokers, each with a purpose:** Kafka as a log of facts and replay; RabbitMQ for delivery, retry, and DLQ.
- **Single trace:** `traceparent` is propagated in Kafka and RabbitMQ headers, linking the initial POST all the way to the WebSocket push.

## Stack

| Layer | Technology |
|---|---|
| Front end | React, Vite, TypeScript, TanStack Query, `react-oidc-context`, `@microsoft/signalr` |
| Gateway | YARP |
| Identity | Keycloak (OpenIddict as an alternative) |
| Services | .NET (ASP.NET Core), EF Core (writes), Dapper (reads) |
| Messaging | Kafka and RabbitMQ |
| Database | PostgreSQL |
| Resilience | `Microsoft.Extensions.Http.Resilience` (Polly v8) |
| Observability | OpenTelemetry, OTel Collector, Prometheus, Loki, Grafana, and Dynatrace |
| Containers | Docker, Kubernetes, Helm |
| IaC | Terraform |
| CI/CD | GitHub Actions and Argo CD |

## Repository structure

```text
overchat/
├─ src/
│  ├─ gateway/                # API Gateway (YARP)
│  ├─ services/
│  │  ├─ users/               # Profile, contacts, blocks
│  │  ├─ chat-command/        # Message writes + outbox
│  │  ├─ chat-query/          # Read model and history
│  │  ├─ delivery-worker/     # Kafka → RabbitMQ
│  │  ├─ realtime/            # SignalR (WebSocket)
│  │  └─ notifications/       # Push/email for offline users
│  └─ building-blocks/        # Outbox, inbox, messaging, resilience, observability
├─ web/                       # React front end
├─ tests/
│  ├─ contract/
│  ├─ e2e/
│  └─ load/                   # k6
├─ deploy/
│  ├─ helm/
│  ├─ argocd/
│  ├─ terraform/
│  └─ observability/          # Local OTel, Prometheus, and Grafana configs
├─ docs/adr/                  # Architecture Decision Records
├─ docker-compose.yml
└─ .github/workflows/         # CI/CD pipeline
```

## Running locally

### Prerequisites

- [.NET SDK 11](https://dotnet.microsoft.com/download)
- [Node.js LTS](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with the WSL2 backend

### Bringing up the environment

```bash
git clone <repository-url>
cd overchat
docker compose up -d
docker compose ps
```

Wait until every service is `healthy` (Keycloak may take a moment on the first run).

### Available services

| Service | Address | Credentials |
|---|---|---|
| PostgreSQL | `localhost:5432` | `overchat` / `overchat` |
| Kafka | `localhost:9092` | — |
| RabbitMQ | `localhost:5672` · UI `http://localhost:15672` | `overchat` / `overchat` |
| Keycloak | `http://localhost:8080` | `admin` / `admin` |
| OTel Collector | `localhost:4317` (gRPC) · `localhost:4318` (HTTP) | — |
| Prometheus | `http://localhost:9090` | — |
| Loki | `http://localhost:3100` | — |
| Grafana | `http://localhost:3000` | `admin` / `admin` |

To shut the environment down:

```bash
docker compose down
```

Data persists in Docker volumes. Use `docker compose down -v` if you want to start from scratch.

## Roadmap

| Phase | Focus | Verifiable outcome |
|---|---|---|
| 0 | Preparation | `docker compose up` brings up the local environment with green healthchecks |
| 1 | Walking skeleton + CI | Message from end to end and green pipeline |
| 2 | Identity (OAuth2/OIDC) | Correct 401/403 and login in React |
| 3 | Messaging + CQRS | Two browsers chat; replay rebuilds the read model |
| 4 | Resilience | Injected failures do not lose messages |
| 5 | Observability | Single trace, dashboards, and alerts |
| 6 | Cloud and CD | Merge to `main` deploys to staging automatically |
| 7 | Extras | Attachments, search, advanced presence, and end-to-end encryption |

## Architecture decisions

Relevant decisions are recorded as ADRs in [`docs/adr/`](docs/adr/):

- [0001 — Gateway with YARP](docs/adr/0001-gateway-yarp.md)
- [0002 — Identity with Keycloak](docs/adr/0002-identity-keycloak.md)
- [0003 — Mediator with Wolverine](docs/adr/0003-mediator-wolverine.md)
- [0004 — Kafka and RabbitMQ](docs/adr/0004-broker-kafka-rabbitmq.md)

## Contributing

Contributions, suggestions, and feedback are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE).
