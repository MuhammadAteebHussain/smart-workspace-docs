# Repositories

All GitHub repositories in the Smart Workspace ecosystem.

**Organization:** [MuhammadAteebHussain](https://github.com/MuhammadAteebHussain)

---

## Core platform

| Repository | Purpose | Port | Status |
|------------|---------|------|--------|
| [smart-workspace-gateway](https://github.com/MuhammadAteebHussain/smart-workspace-gateway) | API Gateway — routing, JWT guard, discovery | 3000 | ✅ Active |
| [smart-workspace-auth-service](https://github.com/MuhammadAteebHussain/smart-workspace-auth-service) | Authentication — register, login, JWT | 3001 | ✅ Active |
| [smart-workspace-service-template](https://github.com/MuhammadAteebHussain/smart-workspace-service-template) | Boilerplate for new NestJS microservices | — | ✅ Active |
| [smart-workspace-docs](https://github.com/MuhammadAteebHussain/smart-workspace-docs) | Central documentation (this repo) | — | ✅ Active |

---

## Microservices (planned)

| Repository | Purpose | Port |
|------------|---------|------|
| smart-workspace-user-service | User profiles and teams | 3002 |
| smart-workspace-task-service | Task management | 3003 |
| smart-workspace-chat-service | Team chat | 3004 |
| smart-workspace-notification-service | Email/push notifications | 3005 |
| smart-workspace-file-service | File uploads and storage | 3006 |
| smart-workspace-automation-service | Workflow automation | 3007 |

---

## Frontend & infrastructure

| Repository | Purpose | Status |
|------------|---------|--------|
| smart-workspace-frontend | Next.js web application | 🔜 Planned |
| smart-workspace-infra | Docker Compose, Postgres, Redis, RabbitMQ, monitoring | 🔜 Planned |

---

## Clone all (development)

```bash
mkdir smart-workspace && cd smart-workspace

repos=(
  smart-workspace-gateway
  smart-workspace-auth-service
  smart-workspace-service-template
  smart-workspace-docs
)

for repo in "${repos[@]}"; do
  git clone "git@github.com:MuhammadAteebHussain/${repo}.git"
done
```

---

## Dependency graph

```
smart-workspace-docs          (documentation)
smart-workspace-service-template
        │
        ├──► smart-workspace-auth-service
        ├──► smart-workspace-user-service     (future)
        └──► smart-workspace-task-service     (future)

smart-workspace-gateway
        │
        ├── depends on ──► auth-service (validate + proxy)
        ├── depends on ──► user-service     (future)
        └── depends on ──► task-service     (future)

smart-workspace-frontend      (future)
        │
        └── depends on ──► gateway only

smart-workspace-infra         (future)
        │
        └── orchestrates all services + databases
```

---

## Tech stack per repo

| Repo | Stack |
|------|-------|
| gateway | NestJS, TypeScript, Axios, Swagger |
| auth-service | NestJS, TypeScript, JWT, bcrypt, Swagger |
| service-template | NestJS, TypeScript, Swagger, Docker |
| frontend (planned) | Next.js, TypeScript, React |
| infra (planned) | Docker Compose, Postgres, Redis, RabbitMQ |
