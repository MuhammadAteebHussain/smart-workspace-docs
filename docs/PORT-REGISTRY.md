# Port Registry

Official port assignments for local development and Docker Compose.

> **Rule:** Each service gets exactly one port. Document new services here before merging.

---

## Active services

| Service | Port | Local URL | Repository | Status |
|---------|------|-----------|------------|--------|
| API Gateway | **3000** | http://localhost:3000 | smart-workspace-gateway | ✅ Active |
| Auth | **3001** | http://localhost:3001 | smart-workspace-auth-service | ✅ Active |

---

## Planned services

| Service | Port | Repository | Status |
|---------|------|------------|--------|
| User | **3002** | smart-workspace-user-service | 🔜 Planned |
| Task | **3003** | smart-workspace-task-service | 🔜 Planned |
| Chat | **3004** | smart-workspace-chat-service | 🔜 Planned |
| Notification | **3005** | smart-workspace-notification-service | 🔜 Planned |
| File | **3006** | smart-workspace-file-service | 🔜 Planned |
| Automation | **3007** | smart-workspace-automation-service | 🔜 Planned |

---

## Infrastructure (planned — smart-workspace-infra)

| Component | Port | URL |
|-----------|------|-----|
| PostgreSQL | 5432 | `postgresql://localhost:5432/smartworkspace` |
| Redis | 6379 | `redis://localhost:6379` |
| RabbitMQ | 5672 | AMQP |
| RabbitMQ Management | 15672 | http://localhost:15672 |
| Consul | 8500 | http://localhost:8500 |
| Prometheus | 9090 | http://localhost:9090 |
| Grafana | 3008 | http://localhost:3008 |

> Note: Grafana uses **3008** to avoid conflict with gateway **3000**.

---

## Gateway environment mapping

```env
AUTH_SERVICE_URL=http://localhost:3001
USER_SERVICE_URL=http://localhost:3002      # future
TASK_SERVICE_URL=http://localhost:3003      # future
```

In Docker Compose (future):

```env
AUTH_SERVICE_URL=http://auth-service:3001
```

---

## Adding a new port

1. Pick the next available port in the 300x range
2. Add row to this table
3. Update `smart-workspace-service-template` README
4. Update gateway `configuration.ts` when proxy is added
5. Update `smart-workspace-infra` docker-compose

---

## Swagger URLs

| Service | Swagger |
|---------|---------|
| Gateway | http://localhost:3000/api/docs |
| Auth | http://localhost:3001/api/docs |
| User | http://localhost:3002/api/docs |
| … | http://localhost:{PORT}/api/docs |
