# Monitoring

Observability plan for Smart Workspace. **Not yet implemented** — planned for Phase 8.

---

## Goals

- Know when a service is down
- Measure request latency and error rates
- Trace requests across gateway → microservices
- Dashboard for demo and production

---

## Planned stack

| Tool | Purpose | Port |
|------|---------|------|
| **Prometheus** | Metrics collection | 9090 |
| **Grafana** | Dashboards & alerts | 3008 |
| **OpenTelemetry** | Distributed tracing | — |
| **Jaeger** | Trace UI (optional) | 16686 |

All run via `smart-workspace-infra` Docker Compose.

---

## Metrics (planned)

Each service exposes:

```
GET /metrics    # Prometheus format
GET /api/v1/health
```

### Key metrics

| Metric | Description |
|--------|-------------|
| `http_requests_total` | Request count by method, route, status |
| `http_request_duration_seconds` | Latency histogram |
| `service_up` | 1 = healthy, 0 = down |

### Gateway-specific

| Metric | Description |
|--------|-------------|
| `gateway_proxy_duration_seconds` | Upstream latency per service |
| `gateway_auth_validation_total` | JWT validation count |
| `gateway_auth_validation_failures` | Failed validations |

---

## Logging (current)

All NestJS services include `LoggingInterceptor`:

```
GET /api/v1/health 200 - 3ms - ::1 - curl/8.x
```

**Planned improvements:**

- Structured JSON logs
- `x-request-id` correlation across services
- Log aggregation (Loki or similar)

---

## Health checks (current)

| Level | Endpoint | What it checks |
|-------|----------|----------------|
| Service | `GET /api/v1/health` | Process is running |
| Gateway | `GET /api/v1/health/services` | Downstream services reachable |

---

## Alerting (planned)

| Alert | Condition |
|-------|-----------|
| ServiceDown | `service_up == 0` for 1 minute |
| HighErrorRate | 5xx rate > 5% for 5 minutes |
| HighLatency | p95 latency > 2s for 5 minutes |

---

## Local setup (future)

```bash
cd smart-workspace-infra
docker compose -f docker-compose.yml -f docker-compose.observability.yml up -d
```

- Grafana: http://localhost:3008
- Prometheus: http://localhost:9090

---

## Phased rollout

| Phase | What |
|-------|------|
| Now | HTTP logging + `/health/services` discovery |
| Phase 4 | Docker healthchecks in Compose |
| Phase 8 | Prometheus + Grafana + `/metrics` endpoints |

See [Roadmap](./ROADMAP.md).
