# Authentication

How authentication works across Smart Workspace.

---

## Overview

| Responsibility | Service |
|----------------|---------|
| Register users | Auth Service |
| Login + issue JWT | Auth Service |
| Validate JWT | Auth Service |
| Protect routes | API Gateway |
| Proxy login/register | API Gateway |

The Gateway **never signs tokens** — it only forwards auth requests and asks Auth Service to validate tokens.

---

## Endpoints

### Via Gateway (client-facing)

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/auth/register` | Public | Create account |
| POST | `/api/v1/auth/login` | Public | Get JWT |
| GET | `/api/v1/test/secret` | JWT | Example protected route |

### Auth Service (internal + dev)

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/v1/auth/register` | Create user |
| POST | `/api/v1/auth/login` | Issue JWT |
| POST | `/api/v1/auth/validate` | Validate JWT (gateway uses this) |
| GET | `/api/v1/health` | Health check |

---

## Register

**Request:**

```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secret123"
}
```

**Response (201):**

```json
{
  "id": "uuid",
  "email": "user@example.com"
}
```

**Errors:**

| Status | Reason |
|--------|--------|
| 409 | Email already registered |
| 400 | Validation failed (password < 8 chars) |

---

## Login

**Request:**

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secret123"
}
```

**Response (200):**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

---

## Using the JWT

Send on every protected request:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

---

## Validation flow (Gateway)

```
┌────────┐    Bearer token     ┌─────────┐   POST /validate   ┌──────────────┐
│ Client │ ──────────────────► │ Gateway │ ─────────────────► │ Auth Service │
└────────┘                     │  Guard  │ ◄───────────────── └──────────────┘
                               └─────────┘   { valid, payload }
                                    │
                                    ▼
                              Allow or 401
```

**Validate request:**

```json
POST /api/v1/auth/validate
{ "token": "eyJhbG..." }
```

**Validate response (valid):**

```json
{
  "valid": true,
  "payload": {
    "sub": "user-uuid",
    "email": "user@example.com"
  }
}
```

**Validate response (invalid):**

```json
{
  "valid": false,
  "message": "Invalid or expired token"
}
```

---

## JWT payload

```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "iat": 1234567890,
  "exp": 1234571490
}
```

| Claim | Meaning |
|-------|---------|
| `sub` | User ID |
| `email` | User email |
| `exp` | Expiration (default 3600s) |

---

## Public vs protected routes (Gateway)

Routes marked with `@Public()` skip JWT validation:

| Route | Public? |
|-------|---------|
| `/api/v1/health` | ✅ |
| `/api/v1/health/services` | ✅ |
| `/api/v1/auth/login` | ✅ |
| `/api/v1/auth/register` | ✅ |
| `/api/v1/test/ping` | ✅ |
| `/api/v1/test/secret` | ❌ JWT required |
| All future domain routes | ❌ JWT required (default) |

---

## Security notes

- Passwords hashed with **bcrypt** (10 rounds)
- JWT secret from `JWT_SECRET` env var — **change in production**
- Users stored **in-memory** currently — resets on restart (Postgres planned)
- HTTPS required in production

---

## Environment variables

| Variable | Service | Description |
|----------|---------|-------------|
| `JWT_SECRET` | Auth | Signing key |
| `JWT_EXPIRES_IN_SECONDS` | Auth | Token TTL (default 3600) |
| `AUTH_SERVICE_URL` | Gateway | Auth service URL for proxy + validate |
