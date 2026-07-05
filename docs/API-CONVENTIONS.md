# API Conventions

Standards every Smart Workspace service and the gateway must follow.

---

## URL structure

```
{baseUrl}/{apiPrefix}/v{version}/{domain}/{resource}
```

**Example:**

```
http://localhost:3000/api/v1/auth/login
│                      │   │  │    └── route
│                      │   │  └── domain module
│                      │   └── version (URI versioning)
│                      └── global prefix
└── host (gateway or service)
```

| Setting | Default | Env var |
|---------|---------|---------|
| Global prefix | `api` | `API_PREFIX` |
| Version | `1` | `API_VERSION` |

---

## Required endpoints (every microservice)

| Endpoint | Method | Response |
|----------|--------|----------|
| `/api/v1/health` | GET | `{ "status": "ok", "service": "..." }` |
| `/api/docs` | GET | Swagger UI |

---

## HTTP methods

| Method | Usage |
|--------|-------|
| GET | Read / list |
| POST | Create / actions (login, validate) |
| PUT | Full update |
| PATCH | Partial update |
| DELETE | Remove |

---

## Request headers

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type: application/json` | POST/PUT/PATCH | Request body format |
| `Authorization: Bearer <token>` | Protected routes | JWT from login |
| `x-user-id` | Set by gateway | User ID forwarded to services (after JWT validation) |
| `x-request-id` | Optional | Correlation ID for tracing (planned) |

---

## Response format

### Success

Return appropriate HTTP status with JSON body:

| Status | Usage |
|--------|-------|
| 200 | OK |
| 201 | Created (register) |
| 204 | No content (delete) |

### Error

NestJS default error shape:

```json
{
  "statusCode": 401,
  "message": "Invalid or expired token",
  "error": "Unauthorized"
}
```

Validation errors (400):

```json
{
  "statusCode": 400,
  "message": ["password must be longer than or equal to 8 characters"],
  "error": "Bad Request"
}
```

---

## Authentication

- Clients call **gateway only** in production
- Public routes: no `Authorization` header
- Protected routes: `Authorization: Bearer <accessToken>`
- Gateway validates token before forwarding

See [Authentication](./AUTHENTICATION.md).

---

## Swagger / OpenAPI

Every service exposes Swagger at:

```
http://localhost:{PORT}/api/docs
```

Gateway aggregates client-facing API at:

```
http://localhost:3000/api/docs
```

---

## Versioning policy

- URI versioning: `/api/v1/`, `/api/v2/`
- Breaking changes → new version
- Non-breaking changes → same version
- Gateway and services use the same version scheme

---

## Naming conventions

| Item | Convention | Example |
|------|------------|---------|
| Repo | `smart-workspace-{domain}-service` | `smart-workspace-user-service` |
| Route domain | plural noun | `/users`, `/tasks` |
| Env vars | `SCREAMING_SNAKE_CASE` | `AUTH_SERVICE_URL` |
| Health | always `/health` | not `/status` or `/ping` |

---

## DTO validation

All request bodies use `class-validator`:

```typescript
export class RegisterDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

Gateway and services run `ValidationPipe` globally.
