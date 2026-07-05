# Local Setup

Guide for developers running Smart Workspace on a local machine.

---

## Prerequisites

| Tool | Version |
|------|---------|
| Node.js | 20+ (22 recommended) |
| npm | 10+ |
| Git | Latest |
| Docker | Optional (for infra phase) |

---

## Repository layout

Clone repos as **sibling folders**:

```
~/Projects/smart-workspace/
├── smart-workspace-gateway/
├── smart-workspace-auth-service/
├── smart-workspace-service-template/
├── smart-workspace-docs/
└── smart-workspace-infra/          (coming soon)
```

---

## Minimal setup (Gateway + Auth)

### 1. Clone repositories

```bash
mkdir smart-workspace && cd smart-workspace

git clone git@github.com:MuhammadAteebHussain/smart-workspace-auth-service.git
git clone git@github.com:MuhammadAteebHussain/smart-workspace-gateway.git
git clone git@github.com:MuhammadAteebHussain/smart-workspace-docs.git
```

### 2. Start Auth Service (port 3001)

```bash
cd smart-workspace-auth-service
npm install
cp .env.example .env
npm run start:dev
```

Verify:

```bash
curl http://localhost:3001/api/v1/health
```

Swagger: http://localhost:3001/api/docs

### 3. Start API Gateway (port 3000)

```bash
cd ../smart-workspace-gateway
npm install
cp .env.example .env
npm run start:dev
```

Verify:

```bash
curl http://localhost:3000/api/v1/health
curl http://localhost:3000/api/v1/health/services
```

Swagger: http://localhost:3000/api/docs

---

## Port conflicts

Each service runs `scripts/kill-port.js` before `start:dev` to free its port automatically.

Manual check:

```bash
lsof -nP -iTCP:3000 -sTCP:LISTEN
npm run kill-port   # inside any service repo
```

See [Port registry](./PORT-REGISTRY.md).

---

## End-to-end auth test

```bash
# Register (via gateway)
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"dev@smartworkspace.dev","password":"secret123"}'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"dev@smartworkspace.dev","password":"secret123"}'

# Save accessToken from response, then:
curl http://localhost:3000/api/v1/test/secret \
  -H "Authorization: Bearer <accessToken>"
```

Expected: `{ "message": "You are authenticated!" }`

Without token: `401 Unauthorized`

---

## Environment files

### Gateway (`.env`)

```env
PORT=3000
API_PREFIX=api
API_VERSION=1
AUTH_SERVICE_URL=http://localhost:3001
```

### Auth Service (`.env`)

```env
PORT=3001
API_PREFIX=api
API_VERSION=1
SERVICE_NAME=smart-workspace-auth-service
JWT_SECRET=dev-jwt-secret-change-in-production
JWT_EXPIRES_IN_SECONDS=3600
```

---

## Running tests

```bash
# In each repo
npm run test:e2e
npm run build
```

---

## Full platform (future)

When `smart-workspace-infra` is ready:

```bash
cd smart-workspace-infra
docker compose up -d
```

This will start Postgres, Redis, RabbitMQ, and all services with one command.

See [Roadmap](./ROADMAP.md).

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `EADDRINUSE` port 3000 | Run `npm run kill-port` or restart terminal |
| Auth shows `down` in discovery | Start auth service on 3001 first |
| `401` on login | Check email/password; user must register first |
| Swagger missing routes | Hard refresh browser; restart gateway |
| Old code running | Kill port and `npm run start:dev` again |
