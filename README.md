# Authentication & Authorization in Microservices Architecture

A practical implementation example for authentication and authorization in microservices using Ory Hydra, Ory Kratos, and Go microservices.

📚 **For detailed explanation and theory, see [ARTICLE.md](doc/ARTICLE.md)**

## 🏗️ What This Demonstrates

Two approaches to microservices authorization:

1. **JWT-based approach** - Simple roles in JWT tokens
2. **Opaque tokens + introspection** - Flexible permissions with real-time validation

**Tech Stack:** Ory Kratos + Hydra, Go microservices, PostgreSQL

## 🚀 Quick Start

```bash
# 1. Start all services
docker-compose up -d

# 2. Add to /etc/hosts (required for demo)
echo "localhost	hydra" >> /etc/hosts

# 3. Register OAuth2 client
curl -X POST http://localhost:4445/admin/clients \
  -H 'Content-Type: application/json' \
  -d '{
      "client_id": "web",
      "client_secret": "web-secret",
      "grant_types": ["authorization_code", "refresh_token"],
      "response_types": ["code", "id_token"],
      "scope": "openid offline users:read products:read orders:read",
      "redirect_uris": ["http://hydra:4444/callback"]
  }'

# 4. Create user at http://localhost:4455
# 5. Get access token at http://localhost:3001
```

For gateway configuration and routes, see `../api_gateway/README.md`.

## 🛠️ Services

| Service          | Port | Description                            |
| ---------------- | ---- | -------------------------------------- |
| Kratos (Public)  | 4433 | Identity management API                |
| Kratos (Admin)   | 4434 | Admin API for identity management      |
| Kratos UI        | 4455 | Self-service UI for registration/login |
| Hydra (Public)   | 4444 | OAuth2/OIDC endpoints                  |
| Hydra (Admin)    | 4445 | Admin API for client management        |
| Token Demo App   | 3001 | OAuth2 flow demonstration              |
| Users Service    | 8081 | Direct access (bypass gateway)         |
| Products Service | 8082 | Direct access (bypass gateway)         |
| Orders Service   | 8083 | Direct access (bypass gateway)         |
| MailSlurper      | 4436 | Email testing interface                |

## 📋 Key Features

- **Dual authorization approaches** (JWT vs Opaque tokens)
- **OAuth2/OIDC flows** with Ory Hydra
- **Fine-grained permissions** in Go microservices
- **Complete Docker setup** for easy testing

## Quick start

Register client

```bash
curl -X POST http://localhost:4445/admin/clients \
  -H 'Content-Type: application/json' \
  -d '{
      "client_id": "web",
      "client_secret": "**web-secret**",
      "grant_types": ["authorization_code", "refresh_token"],
      "response_types": ["code", "id_token"],
      "scope": "openid offline users:read products:read orders:read",
      "redirect_uris": ["http://localhost:4455/callback"]
  }'
```

Create user

```bash
http://localhost:4455
```

Create role

```bash
curl -X PATCH http://localhost:4434/admin/identities/a3242b75-bdc9-491b-957c-a84ecd59e011 \
  -H 'Content-Type: application/json' \
  -d '[
  {
    "op": "add",
    "path": "/traits/roles/-",
    "value": "admin"
  }
]'
```

Login

```bash
http://localhost:3001
```

Check if token valid

```bash
curl http://localhost:4444/userinfo \
  -H "Authorization: Bearer ТОКЕН"
```

## 🔍 Testing Examples

```bash
# Check if services are ready
curl http://localhost:4444/health/ready

# Validate token
curl -X POST http://localhost:4445/oauth2/introspect \
     --user "web:web-secret" \
     --data-urlencode "token=YOUR_TOKEN"

```

## ⚠️ Production Notes

This is a **development setup**. For production:

- Use HTTPS everywhere
- Configure proper secrets
- Implement token caching
- Use internal DNS (not `/etc/hosts`)
- Add monitoring and logging

## 📚 Learn More

- [Detailed Article](doc/ARTICLE.md) - Complete explanation (Russian)
- [Ory Documentation](https://www.ory.sh/docs)
