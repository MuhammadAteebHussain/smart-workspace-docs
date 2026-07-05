# Smart Workspace — Documentation

Central documentation for the **Smart Workspace** platform — a microservices-based team management system built with NestJS, Next.js, TypeScript, Docker, and event-driven patterns.

**Author:** [Muhammad Ateeb Hussain](https://github.com/MuhammadAteebHussain)

---

## Quick links

| Document | Description |
|----------|-------------|
| [Architecture](./docs/ARCHITECTURE.md) | System design, diagrams, data flow |
| [Local setup](./docs/LOCAL-SETUP.md) | Run the platform on your machine |
| [Authentication](./docs/AUTHENTICATION.md) | JWT flow, register, login, gateway guard |
| [API conventions](./docs/API-CONVENTIONS.md) | URLs, errors, headers, versioning |
| [Port registry](./docs/PORT-REGISTRY.md) | Service ports and URLs |
| [Adding a service](./docs/ADDING-A-SERVICE.md) | Step-by-step guide for new microservices |
| [Repositories](./docs/REPOSITORIES.md) | All GitHub repos and their roles |
| [Roadmap](./docs/ROADMAP.md) | What's done and what's next |
| [Monitoring](./docs/MONITORING.md) | Observability plan (Prometheus, Grafana) |
| [Event-driven design](./docs/EVENT-DRIVEN.md) | RabbitMQ events catalog (planned) |

---

## Platform overview

Smart Workspace is a **portfolio-grade microservices platform** demonstrating:

- API Gateway pattern
- JWT authentication across services
- Static service discovery (Consul planned for infra phase)
- NestJS microservices with shared template
- Docker-ready services
- Event-driven architecture (planned)

```
                    ┌─────────────────┐
                    │   Client / UI   │
                    │   (Next.js)     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  API Gateway    │  :3000
                    │  (NestJS)       │
                    └────────┬────────┘
         ┌───────────────────┼───────────────────┐
         │                   │                   │
  ┌──────▼──────┐    ┌───────▼───────┐   ┌──────▼──────┐
  │ Auth Service│    │ User Service  │   │ Task Service│  ...
  │   :3001     │    │    :3002      │   │   :3003     │
  └─────────────┘    └───────────────┘   └─────────────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
              ┌──────────────▼──────────────┐
              │  Postgres · Redis · RabbitMQ │
              │  (smart-workspace-infra)       │
              └───────────────────────────────┘
```

---

## Current status (Phase 2 complete)

| Component | Status | Repo |
|-----------|--------|------|
| API Gateway | ✅ Auth proxy + JWT guard | [smart-workspace-gateway](https://github.com/MuhammadAteebHussain/smart-workspace-gateway) |
| Auth Service | ✅ Register, login, validate | [smart-workspace-auth-service](https://github.com/MuhammadAteebHussain/smart-workspace-auth-service) |
| Service Template | ✅ | [smart-workspace-service-template](https://github.com/MuhammadAteebHussain/smart-workspace-service-template) |
| User / Task / Chat / … | 🔜 Planned | — |
| Frontend (Next.js) | 🔜 Planned | smart-workspace-frontend |
| Infra (Docker Compose) | 🔜 Planned | smart-workspace-infra |
| Documentation | ✅ You are here | smart-workspace-docs |

---

## 5-minute local start

```bash
# Clone repos (sibling folders)
git clone git@github.com:MuhammadAteebHussain/smart-workspace-auth-service.git
git clone git@github.com:MuhammadAteebHussain/smart-workspace-gateway.git

# Terminal 1 — Auth
cd smart-workspace-auth-service
npm install && cp .env.example .env
npm run start:dev

# Terminal 2 — Gateway
cd smart-workspace-gateway
npm install && cp .env.example .env
npm run start:dev
```

- Gateway Swagger: http://localhost:3000/api/docs  
- Auth Swagger: http://localhost:3001/api/docs  
- Discovery: http://localhost:3000/api/v1/health/services  

See [Local setup](./docs/LOCAL-SETUP.md) for full details.

---

## Contributing a new service

1. Copy [smart-workspace-service-template](https://github.com/MuhammadAteebHussain/smart-workspace-service-template)
2. Follow [Adding a service](./docs/ADDING-A-SERVICE.md)
3. Register port in [Port registry](./docs/PORT-REGISTRY.md)
4. Add gateway proxy route when client-facing

---

## License

Private / portfolio project — see individual repositories for license details.
