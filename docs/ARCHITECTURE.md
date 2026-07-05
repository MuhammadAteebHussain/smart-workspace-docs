# Architecture

## Design principles

| Principle | Implementation |
|-----------|----------------|
| **Single entry point** | All client traffic goes through the API Gateway |
| **Service isolation** | Each domain has its own repo, port, and deploy unit |
| **Shared conventions** | Service template enforces health, versioning, Swagger |
| **Auth centralization** | Auth Service issues JWT; Gateway validates via `/auth/validate` |
| **Static discovery (dev)** | Gateway reads service URLs from `.env` |
| **Event-driven (planned)** | RabbitMQ for async cross-service communication |

---

## High-level architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                              │
│  Next.js Frontend (smart-workspace-frontend) — planned           │
└───────────────────────────────┬──────────────────────────────────┘
                                │ HTTPS
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│                      API GATEWAY (:3000)                          │
│  • Routing / proxying to microservices                           │
│  • JWT validation (via Auth Service)                             │
│  • Rate limiting (planned)                                       │
│  • Service discovery health check                                │
└───────┬──────────┬──────────┬──────────┬──────────┬────────────┘
        │          │          │          │          │
        ▼          ▼          ▼          ▼          ▼
     :3001      :3002      :3003      :3004      :3005 ...
     Auth       User       Task       Chat       Notification
        │          │          │          │          │
        └──────────┴──────────┴──────────┴──────────┘
                                │
                    ┌───────────▼───────────┐
                    │   smart-workspace-infra  │
                    │  Postgres · Redis · MQ   │
                    └─────────────────────────┘
```

---

## Request flow — authenticated API call

```
1. Client sends:
   GET /api/v1/test/secret
   Authorization: Bearer eyJhbG...

2. API Gateway — JwtAuthGuard
   • Route has no @Public() → require token
   • Extract Bearer token

3. Gateway → Auth Service
   POST /api/v1/auth/validate  { "token": "..." }
   ← { "valid": true, "payload": { "sub": "user-id", "email": "..." } }

4. Gateway attaches user to request (x-user-id header on proxy)

5. Gateway forwards to target service OR handles locally

6. Response returned to client
```

---

## Request flow — login (public)

```
1. Client → Gateway
   POST /api/v1/auth/login  { email, password }

2. Gateway proxies → Auth Service
   POST http://localhost:3001/api/v1/auth/login

3. Auth Service
   • Verify password (bcrypt)
   • Sign JWT
   ← { accessToken, user }

4. Gateway returns same response to client
```

---

## Service discovery (current)

**Static configuration** — no Consul/Eureka yet.

```env
# gateway/.env
AUTH_SERVICE_URL=http://localhost:3001
```

Gateway exposes discovery status:

```
GET /api/v1/health/services
```

```json
{
  "gateway": { "status": "ok", "service": "smart-workspace-gateway" },
  "services": {
    "auth": {
      "name": "auth",
      "url": "http://localhost:3001",
      "status": "up",
      "latencyMs": 8
    }
  }
}
```

**Future:** Consul in `smart-workspace-infra` with fallback to static URLs.

---

## Technology stack

| Layer | Technology |
|-------|------------|
| API Gateway | NestJS, TypeScript |
| Microservices | NestJS, TypeScript |
| Frontend | Next.js, TypeScript (planned) |
| Database | PostgreSQL (planned) |
| Cache | Redis (planned) |
| Message broker | RabbitMQ (planned) |
| Containers | Docker |
| Monitoring | Prometheus + Grafana (planned) |
| API docs | Swagger (OpenAPI) |

---

## Repository map

See [Repositories](./REPOSITORIES.md) for the full list.

---

## Security model

| Concern | Owner |
|---------|-------|
| Password hashing | Auth Service (bcrypt) |
| JWT signing | Auth Service |
| JWT validation | Auth Service (Gateway calls validate) |
| Route protection | Gateway (JwtAuthGuard) |
| Public routes | Gateway (`@Public()` decorator) |

Clients **never** call microservices directly in production — only the gateway.
