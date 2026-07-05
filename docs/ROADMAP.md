# Roadmap

Development phases for Smart Workspace.

---

## Completed

### Phase 1 — Gateway test routing ✅

- [x] NestJS gateway scaffold
- [x] Health + test routes
- [x] API versioning (`/api/v1`)
- [x] Swagger docs
- [x] HTTP logging interceptor

### Phase 2 — Authentication ✅

| Step | Description | Status |
|------|-------------|--------|
| 2.1 | Auth service NestJS setup (from template) | ✅ |
| 2.2 | Gateway static service discovery | ✅ |
| 2.3 | Auth: register + login | ✅ |
| 2.4 | Auth: JWT validate endpoint | ✅ |
| 2.5 | Gateway: auth proxy + JWT guard | ✅ |

### Platform tooling ✅

- [x] Service template repo
- [x] Port kill script on `start:dev`
- [x] Central documentation repo

---

## In progress / next

### Phase 3 — User service

- [ ] Scaffold from template (port 3002)
- [ ] User CRUD endpoints
- [ ] Postgres integration
- [ ] Gateway proxy `/users/*`
- [ ] Discovery includes user service

### Phase 4 — Infrastructure

- [ ] `smart-workspace-infra` repo
- [ ] Docker Compose (all services + Postgres + Redis + RabbitMQ)
- [ ] One-command local setup: `docker compose up`
- [ ] `LOCAL-SETUP.md` updated for Docker workflow
- [ ] Optional: Consul service discovery

### Phase 5 — More microservices

- [ ] Task service (3003)
- [ ] Chat service (3004)
- [ ] Notification service (3005)
- [ ] File service (3006)
- [ ] Automation service (3007)

### Phase 6 — Event-driven design

- [ ] RabbitMQ integration
- [ ] Event catalog (see [Event-driven design](./EVENT-DRIVEN.md))
- [ ] `user.registered` event on registration
- [ ] Notification service consumes events

### Phase 7 — Frontend

- [ ] Next.js app (smart-workspace-frontend)
- [ ] Login/register UI
- [ ] Dashboard, tasks, chat UI
- [ ] Calls gateway only

### Phase 8 — Production hardening

- [ ] Rate limiting on gateway
- [ ] Prometheus metrics (`/metrics`)
- [ ] Grafana dashboards
- [ ] Distributed tracing (OpenTelemetry)
- [ ] CI/CD pipelines per repo
- [ ] Postgres for auth (replace in-memory store)
- [ ] Refresh tokens + Redis

---

## Phase diagram

```
Phase 1   Gateway routing          ✅
Phase 2   Auth + JWT               ✅
Phase 3   User service             ← next
Phase 4   Infra (Docker Compose)
Phase 5   Task, Chat, Notification...
Phase 6   Event-driven (RabbitMQ)
Phase 7   Next.js frontend
Phase 8   Monitoring + production
```

---

## Portfolio goals

Skills demonstrated by completion:

| Skill | Where |
|-------|-------|
| Microservices | Multiple NestJS services |
| API Gateway | smart-workspace-gateway |
| JWT Auth | auth-service + gateway guard |
| Event-driven | RabbitMQ (Phase 6) |
| Docker | infra repo (Phase 4) |
| TypeScript | All services |
| Next.js | frontend (Phase 7) |
| Monitoring | Prometheus/Grafana (Phase 8) |
| Quality | E2E tests, Swagger, docs |
