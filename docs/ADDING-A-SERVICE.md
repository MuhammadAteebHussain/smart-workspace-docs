# Adding a Service

Step-by-step guide for developers introducing a new microservice to Smart Workspace.

---

## Before you start

- [ ] Domain is defined (e.g. `user`, `task`, `chat`)
- [ ] Port assigned in [Port registry](./PORT-REGISTRY.md)
- [ ] GitHub repo created: `smart-workspace-{domain}-service`

---

## Step 1 — Scaffold from template

### Option A: GitHub template

1. Open [smart-workspace-service-template](https://github.com/MuhammadAteebHussain/smart-workspace-service-template)
2. Click **Use this template**
3. Name: `smart-workspace-{domain}-service`

### Option B: Local script

```bash
cd smart-workspace-service-template
chmod +x scripts/create-service.sh
./scripts/create-service.sh user 3002 ../smart-workspace-user-service
```

---

## Step 2 — Configure environment

```bash
cd smart-workspace-user-service
cp .env.example .env
```

```env
PORT=3002
SERVICE_NAME=smart-workspace-user-service
API_PREFIX=api
API_VERSION=1
```

---

## Step 3 — Replace example module

Rename `src/modules/example` → `src/modules/users` (or your domain).

Update `app.module.ts`:

```typescript
imports: [AppConfigModule, HealthModule, UsersModule],
```

Implement your domain controller and service.

---

## Step 4 — Required checklist

Every service **must** have:

- [ ] `GET /api/v1/health` returning `{ status: "ok", service: "..." }`
- [ ] Swagger at `/api/docs`
- [ ] `.env.example` with all variables
- [ ] `Dockerfile`
- [ ] `.gitignore` (include `node_modules`, `dist`, `.env`)
- [ ] `npm run start:dev` with auto port kill
- [ ] E2E test for health endpoint
- [ ] README with curl examples

---

## Step 5 — Register in gateway

When the service is client-facing:

### 5a. Add URL to gateway config

```typescript
// gateway/src/config/configuration.ts
services: {
  auth: process.env.AUTH_SERVICE_URL ?? 'http://localhost:3001',
  user: process.env.USER_SERVICE_URL ?? 'http://localhost:3002',
},
```

```env
# gateway/.env
USER_SERVICE_URL=http://localhost:3002
```

### 5b. Add HTTP client

```typescript
// gateway/src/clients/user-service.client.ts
@Injectable()
export class UserServiceClient {
  getBaseUrl(): string {
    return this.configService.get('services.user');
  }
}
```

### 5c. Add proxy module

```typescript
// gateway/src/modules/users/users.controller.ts
@ApiTags('Users')
@Controller({ path: 'users', version: '1' })
export class UsersController {
  // Proxy requests to user service
}
```

### 5d. Add to discovery

Update `DiscoveryService` to ping the new service health endpoint.

### 5e. Update gateway Swagger

Routes appear automatically via `@ApiTags` and `@ApiOperation`.

---

## Step 6 — Register in infra (when available)

```yaml
# smart-workspace-infra/docker-compose.yml
user-service:
  build: ../smart-workspace-user-service
  ports:
    - "3002:3002"
  environment:
    - PORT=3002
    - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/smartworkspace
  depends_on:
    - postgres
```

---

## Step 7 — Update documentation

- [ ] Add service to [Port registry](./PORT-REGISTRY.md)
- [ ] Add repo to [Repositories](./REPOSITORIES.md)
- [ ] Document API endpoints
- [ ] Update [Roadmap](./ROADMAP.md) status

---

## Step 8 — PR checklist

```markdown
- [ ] Health endpoint works
- [ ] Swagger documented
- [ ] E2E tests pass
- [ ] Port registered
- [ ] Gateway proxy added (if client-facing)
- [ ] Discovery updated
- [ ] Docs updated
```

---

## Do NOT

- ❌ Expose service directly to clients in production (use gateway)
- ❌ Reuse another service's port
- ❌ Skip the health endpoint
- ❌ Hardcode secrets in source code
- ❌ Skip `.env.example`

---

## Example: User Service (future)

```
smart-workspace-user-service/
├── src/
│   ├── modules/
│   │   ├── health/
│   │   └── users/
│   │       ├── users.controller.ts   # GET /users, GET /users/:id
│   │       ├── users.service.ts
│   │       └── users.module.ts
│   └── ...
├── Dockerfile
├── .env.example
└── README.md
```

Gateway route: `GET /api/v1/users/*` → `http://localhost:3002/api/v1/users/*`
