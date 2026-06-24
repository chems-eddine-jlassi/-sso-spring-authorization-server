# SSO System — Spring Authorization Server

Enterprise Single Sign-On platform built across 4 independent services.  
Full OAuth2 / PKCE authorization code flow running end-to-end.  
Built for production use at **Blue Jet Engineering**.

---

## Architecture

```
                        ┌─────────────────────────────────┐
                        │         Spring Gateway           │
                        │   (OAuth2 client — drives PKCE   │
  [Angular Client] ────►│    flow, relays tokens downstream)│
                        └────────────┬────────────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                    │                                 │
                    ▼                                 ▼
        ┌───────────────────────┐       ┌─────────────────────────┐
        │   Spring Auth Server  │       │   Spring Resource Server │
        │  Token issuance       │       │  Token introspection     │
        │  PKCE validation      │       │  Scope-based access      │
        │  Key rotation         │       │  Stateless — no session  │
        └───────────────────────┘       └─────────────────────────┘
                    │
                    ▼
              PostgreSQL
          (Flyway migrations)
```

**The Angular client never handles tokens directly.**  
The Gateway is the only OAuth2 client — it drives the full PKCE flow  
and relays tokens to downstream services on behalf of the frontend.

---

## Repositories

| Service | Description | Repo |
|---------|-------------|------|
| Auth Server | Spring Authorization Server — token issuance, PKCE, key rotation | [sso-auth-server](https://github.com/chems-eddine-jlassi/sso-auth-server) |
| Resource Server | Spring Security 6 — token introspection, scope-based access control | [sso-resource-server](https://github.com/chems-eddine-jlassi/sso-resource-server) |
| Gateway | Spring Cloud Gateway — OAuth2 client, token relay, rate limiting | [sso-gateway](https://github.com/chems-eddine-jlassi/sso-gateway) |
| Client | Angular 17 — frontend, PKCE flow handled entirely via gateway | [sso-client](https://github.com/chems-eddine-jlassi/sso-client) |

---

## Status

| Component | Status |
|-----------|--------|
| Auth Server | ✅ Working |
| Resource Server | ✅ Working |
| Gateway | ✅ Working |
| Angular Client | ✅ Working |
| MFA — Google Authenticator (TOTP) | 🔄 In progress |
| Docker Compose (one-command setup) | 📋 Planned |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Auth Server | Spring Authorization Server 1.x · Spring Boot 3 · Java 17 |
| Resource Server | Spring Security 6 · Spring Boot 3 · Java 17 |
| Gateway | Spring Cloud Gateway · Spring Boot 3 · Java 17 |
| Frontend | Angular 17 · TypeScript · RxJS |
| Database | PostgreSQL · Flyway |
| Build | Maven · GitLab CI/CD |

---

## Security Decisions

### Why PKCE?
The Angular client is a **public client** — it runs in the browser and
cannot safely store a client secret. PKCE replaces the secret with a
`code_verifier` / `code_challenge` pair generated fresh per request.
This eliminates authorization code interception attacks without requiring
any secret on the client side.

### Why opaque tokens over JWT?
Opaque tokens support **immediate revocation** at the auth server.
JWTs are self-contained and remain valid until expiry even after logout —
for systems handling sensitive data, the ability to invalidate a token
instantly matters more than the convenience of a self-contained payload.

### Why is the Gateway the only OAuth2 client?
Centralising the OAuth2 client logic in the Gateway means:
- The Angular frontend **never handles or stores tokens**
- Adding new backend services later requires **zero additional auth logic**
- The entire PKCE dance happens server-side, invisible to the browser

### Why token introspection at the Resource Server?
Rather than validating a JWT locally, the Resource Server calls the Auth
Server's introspection endpoint per request. This means a revoked token
is **rejected immediately** — no waiting for expiry.

---

## Run Locally

Clone all 4 repos and start each service:

```bash
# 1. Auth Server (port 9000)
git clone https://github.com/chems-eddine-jlassi/sso-auth-server
cd sso-auth-server
./mvnw spring-boot:run

# 2. Resource Server (port 8090)
git clone https://github.com/chems-eddine-jlassi/sso-resource-server
cd sso-resource-server
./mvnw spring-boot:run

# 3. Gateway (port 8080)
git clone https://github.com/chems-eddine-jlassi/sso-gateway
cd sso-gateway
./mvnw spring-boot:run

# 4. Angular Client (port 4200)
git clone https://github.com/chems-eddine-jlassi/sso-client
cd sso-client
npm install && ng serve
```

> **Prerequisites:** Java 17+, Node 18+, PostgreSQL running locally.  
> Docker Compose setup coming soon — will replace the above with a single command.

---

## Roadmap

- [ ] Wire up Google Authenticator MFA (TOTP — RFC 6238)
- [ ] Docker Compose for one-command local setup
- [ ] Automated key rotation schedule
- [ ] Distributed tracing with Micrometer + Zipkin
- [ ] Live deployed demo

---

## About This Project

Built while working as a **Fullstack Engineer — Security Architecture**  
at Blue Jet Engineering, Tunis.

This project reflects real production decisions made for a client  
requiring a secure, centralised authentication layer across multiple  
applications — with no shared client secrets and full token revocation  
capability.

**Stack:** Java 17 · Spring Boot 3 · Spring Security 6 ·  
Spring Authorization Server · Spring Cloud Gateway ·  
Angular 17 · PostgreSQL · Flyway · GitLab CI/CD

---

*Author: [Chamseddine Jlassi](https://linkedin.com/in/chams-jlassi)*  
*GitLab (full history): [gitlab.com/chamsi](https://gitlab.com/chamsi)*
