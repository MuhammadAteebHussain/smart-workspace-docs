# Event-Driven Design

Async communication plan using RabbitMQ. **Not yet implemented** — planned for Phase 6.

---

## Why events?

Some actions should not block the HTTP request:

| Action | Sync (HTTP) | Async (Event) |
|--------|-------------|---------------|
| Login | ✅ HTTP response | — |
| Register | ✅ HTTP response | ✅ `user.registered` → send welcome email |
| Create task | ✅ HTTP response | ✅ `task.created` → notify assignee |
| File uploaded | ✅ HTTP response | ✅ `file.uploaded` → virus scan |

---

## Planned infrastructure

```
smart-workspace-infra/
├── docker-compose.yml
└── rabbitmq:
      port 5672  (AMQP)
      port 15672 (Management UI)
```

---

## Event naming convention

```
{domain}.{action}
```

Examples:

| Event | Publisher | Consumer(s) |
|-------|-----------|-------------|
| `user.registered` | Auth Service | Notification, User Service |
| `user.updated` | User Service | Notification |
| `task.created` | Task Service | Notification, Automation |
| `task.completed` | Task Service | Notification, Automation |
| `file.uploaded` | File Service | Automation |
| `notification.send` | Any | Notification Service |

---

## Event envelope (planned)

```json
{
  "eventId": "uuid",
  "eventType": "user.registered",
  "timestamp": "2026-07-06T00:00:00.000Z",
  "source": "smart-workspace-auth-service",
  "payload": {
    "userId": "uuid",
    "email": "user@example.com"
  }
}
```

---

## Example flow — user registration

```
1. Client POST /api/v1/auth/register
2. Auth Service creates user
3. Auth Service returns 201 to client          ← sync, immediate
4. Auth Service publishes user.registered      ← async, background
5. Notification Service sends welcome email
6. User Service creates default profile
```

---

## NestJS integration (planned)

```typescript
// Publisher (auth-service)
await this.eventBus.publish('user.registered', { userId, email });

// Consumer (notification-service)
@EventPattern('user.registered')
handleUserRegistered(data: UserRegisteredPayload) {
  this.emailService.sendWelcome(data.email);
}
```

Using `@nestjs/microservices` with RabbitMQ transport.

---

## Exchange strategy (planned)

| Exchange | Type | Usage |
|----------|------|-------|
| `smart-workspace.events` | topic | All domain events |
| Routing key | `{domain}.{action}` | e.g. `user.registered` |

---

## When to implement

After:

- [ ] Phase 3 — User service
- [ ] Phase 4 — Infra with RabbitMQ in Docker Compose
- [ ] At least 2 services that need async communication

See [Roadmap](./ROADMAP.md).

---

## References

- [Adding a service](./ADDING-A-SERVICE.md) — include event publishers/consumers
- [Architecture](./ARCHITECTURE.md) — system overview
