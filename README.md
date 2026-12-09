# Multi-Tenant SaaS Usage & Quota Engine

<p align="center">
  <a href="https://github.com/Saivarshithgithub/Multi-Tenant-SaaS-Subscription-Billing-Engine/actions/workflows/ci.yml">
    <img alt="CI status" src="https://github.com/Saivarshithgithub/Multi-Tenant-SaaS-Subscription-Billing-Engine/actions/workflows/ci.yml/badge.svg">
  </a>
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Spring Boot 4.1.2" src="https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?logo=springboot&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white">
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/Saivarshithgithub/Multi-Tenant-SaaS-Subscription-Billing-Engine?logo=git&logoColor=white">
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen">
</p>

A Spring Boot service that turns "unlimited API access" into a billable, enforced limit.

Register a tenant, attach a plan, record usage against it. The moment a tenant crosses its allowance, the request is rejected with **HTTP 429** and nothing is written. That's the whole product in three verbs: **register, meter, enforce.**

This is the metering core of a SaaS billing system — the part that knows who the customer is, what they pay for, how much they've consumed, and exactly when to say *no*.

---

## The problem

Every SaaS sells the same product to many customers. Each customer is a **tenant**. They don't all buy the same capacity: one plan allows 1,000 API calls, another allows 100,000.

If the platform never checks that number, the limit on the invoice is a lie and the largest tenant silently consumes the infrastructure everyone else pays for. The quota check isn't a feature — it's the reason pricing works at all.

This service is where that decision lives.

---

## The three rules

| Verb | Endpoint | Behavior |
|---|---|---|
| **Register** | `POST /api/tenants/register` | Creates the tenant and an active subscription in one transaction. |
| **Meter** | `POST /api/usage/track` | Records a usage event only if the subscription is active **and** the new total fits inside the plan's `apiLimit`. |
| **Enforce** | — | Returns `429` when the next event would breach the limit, and writes nothing. |

The HTTP endpoints are the contract. The behavior that matters lives in `UsageService`, not in the tool you use to call it.

---

## Quick start

**Requirements:** JDK 25 and PostgreSQL on `localhost:5432`. Maven is not required — use the wrapper.

```bash
# 1. Create the database
psql -U postgres -c "CREATE DATABASE saasdb;"

# 2. Point the app at your Postgres credentials via environment variables
#    PowerShell:  $env:DB_PASSWORD = "your-local-password"
#    bash:        export DB_PASSWORD="your-local-password"

# 3. Run it
./mvnw spring-boot:run          # Linux / macOS
mvnw.cmd spring-boot:run        # Windows
```

The app listens on **:8080** and creates its tables on first boot (`ddl-auto=update`).

### Walk through the happy path

```bash
# Register a tenant — returns the tenant, including its `id`
curl -X POST "http://localhost:8080/api/tenants/register?name=Acme%20Inc&subdomain=acme&planName=PRO"

# Record usage under the limit
curl -X POST "http://localhost:8080/api/usage/track?tenantId=1&metricName=API_CALLS&quantity=10"

# Hit the ceiling — first call succeeds, second is rejected with 429
curl -i -X POST "http://localhost:8080/api/usage/track?tenantId=1&metricName=API_CALLS&quantity=1000"
curl -i -X POST "http://localhost:8080/api/usage/track?tenantId=1&metricName=API_CALLS&quantity=1"
```

The first plan you register with is created on the fly at **$29.99/mo with a 1,000-call limit**. Registering the same `planName` again reuses it. Registering the same `subdomain` twice fails — it's a unique column.

---

## API reference

### `POST /api/tenants/register`

| Query param | Meaning |
|---|---|
| `name` | Customer display name |
| `subdomain` | Unique tenant key, e.g. `acme` |
| `planName` | Plan to attach, e.g. `PRO` |

Runs in a single transaction:

1. Insert into `tenants` with status `ACTIVE`. `subdomain` is unique.
2. Load `subscription_plans` by `planName`; create it at `29.99 / 1000` if absent.
3. Insert a `subscriptions` row for that tenant + plan, `ACTIVE`, starting now, ending one month out.

Response is the saved tenant (`id`, `name`, `subdomain`, `status`, `createdAt`). Use `id` as `tenantId` for usage calls.

### `POST /api/usage/track`

| Query param | Meaning |
|---|---|
| `tenantId` | Id returned by registration |
| `metricName` | What was consumed, e.g. `API_CALLS` |
| `quantity` | Units added by this event |

Runs in a single transaction:

1. Load the subscription for `tenantId`. Missing or non-`ACTIVE` → **400**.
2. Sum the tenant's existing usage.
3. If `total + quantity > apiLimit` → throw `QuotaExceededException`. **Nothing is saved. 429.**
4. Otherwise insert one `usage_records` row and return it.

Usage is cumulative across every stored row. The subscription's `endDate` is written at registration but not consulted during the check — the limit is what binds, not the calendar.

### Errors

`GlobalExceptionHandler` maps failures to JSON:

| Situation | Status | `error` field |
|---|---|---|
| New quantity would exceed `apiLimit` | `429` | `Quota Exceeded` |
| Any other `RuntimeException` (no subscription, inactive) | `400` | `Bad Request` |

```json
{
  "timestamp": "2026-10-27T11:00:00",
  "status": 429,
  "error": "Quota Exceeded",
  "message": "Quota exceeded! Plan limit is 1000. Current usage: 1000"
}
```

---

## Architecture

Controllers forward parameters and nothing else. Services own the rules and the transaction boundary. Repositories speak to PostgreSQL through Spring Data JPA. A `@RestControllerAdvice` turns domain exceptions into HTTP.

<p align="center">
  <img src="assets/flow.svg" alt="Animated request flow: client → controllers → services → PostgreSQL, with failures routed to GlobalExceptionHandler" width="100%">
</p>

The animated arrows trace the hot path: a request enters through a controller, a service runs the rules inside one transaction, and persistence lands in PostgreSQL. When a rule fails, `GlobalExceptionHandler` answers with `400` or `429`. `TenantContext` (a `ThreadLocal`) is wired for tenant resolution but not yet populated by a filter.

### Anatomy of a usage call

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant UC as UsageController
    participant US as UsageService
    participant DB as PostgreSQL
    participant EH as GlobalExceptionHandler

    Client->>UC: POST /api/usage/track
    UC->>US: trackUsage(tenantId, metricName, quantity)
    US->>DB: find subscription by tenantId
    alt no active subscription
        US-->>EH: RuntimeException
        EH-->>Client: 400 Bad Request
    else subscription is ACTIVE
        US->>DB: load usage rows for tenant
        US->>US: sum quantity and compare to apiLimit
        alt total + quantity is over the limit
            US-->>EH: QuotaExceededException
            EH-->>Client: 429 Quota Exceeded
        else within the limit
            US->>DB: insert usage_records row
            DB-->>US: saved row
            US-->>UC: UsageRecord
            UC-->>Client: 200 OK
        end
    end
```

---

## Data model

```mermaid
erDiagram
    TENANTS ||--o{ SUBSCRIPTIONS : has
    SUBSCRIPTION_PLANS ||--o{ SUBSCRIPTIONS : defines
    TENANTS ||--o{ USAGE_RECORDS : "referenced by tenantId"

    TENANTS {
        bigint id PK
        string name
        string subdomain UK
        string status
        timestamp created_at
    }

    SUBSCRIPTION_PLANS {
        bigint id PK
        string plan_name UK
        decimal monthly_price
        int api_limit
    }

    SUBSCRIPTIONS {
        bigint id PK
        bigint tenant_id FK
        bigint plan_id FK
        string status
        timestamp start_date
        timestamp end_date
    }

    USAGE_RECORDS {
        bigint id PK
        bigint tenant_id
        string metric_name
        bigint quantity
        timestamp recorded_at
    }
```

| Table | What a row means |
|---|---|
| `tenants` | One customer. `subdomain` is unique. Starts `ACTIVE`; `createdAt` set on insert. |
| `subscription_plans` | A sellable plan: name, monthly price, numeric API allowance. |
| `subscriptions` | The plan assigned to one tenant, with status and a start/end window. |
| `usage_records` | A single consumption event. `tenantId` stored as a number; `recordedAt` set on insert. |

Hibernate creates and updates these tables on startup.

---

## Design notes

A few decisions worth being explicit about — the kind that matter once this grows up.

- **The check is transactional.** Quota validation and insertion share one transaction, so a request that fails validation can never leave a partial write behind.
- **The limit is cumulative, not per-request.** Every event for a tenant is summed and compared to `apiLimit`. No rollups, no caching — at this scale, correctness beats cleverness.
- **`TenantContext` is wired but not yet trusted.** It's a `ThreadLocal` with a `clear()` method to prevent cross-request bleed on pooled threads. Today the tenant id comes from a query parameter; a future filter will resolve it from the request itself and populate this context.
- **Redis is present but not on the critical path.** It arrives transitively with the Spring AI vector-store starter. Its auto-configuration is excluded in `application.properties`. Quota state lives in PostgreSQL — deliberately.
- **`ddl-auto=update` is a development convenience, not a production strategy.** For real deployments, swap this for Flyway or Liquibase and versioned migrations.

---

## Tech stack

<p align="center">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Spring Boot 4.1.2" src="https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img alt="Spring Data JPA" src="https://img.shields.io/badge/Spring%20Data-JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
  <img alt="Hibernate" src="https://img.shields.io/badge/Hibernate-ORM-59666C?style=for-the-badge&logo=hibernate&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-optional-DC382D?style=for-the-badge&logo=redis&logoColor=white">
  <img alt="Apache Maven" src="https://img.shields.io/badge/Maven-build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white">
  <img alt="Lombok" src="https://img.shields.io/badge/Lombok-boilerplate-BC4521?style=for-the-badge">
  <img alt="JUnit 5" src="https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5&logoColor=white">
</p>

| Piece | Choice |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.1.2 |
| Web | `spring-boot-starter-webmvc` |
| Persistence | Spring Data JPA / Hibernate (`ddl-auto=update`) |
| Database | PostgreSQL (`saasdb` on `localhost:5432`) |
| Boilerplate | Lombok |
| Extras | Spring AI Redis vector store (disabled), H2 (runtime) |
| Build | Maven Wrapper (`mvnw`, `mvnw.cmd`) |

---

## Project layout

```text
src/main/java/com/example/demo
├── DemoApplication.java
├── context/TenantContext.java
├── controller
│   ├── TenantController.java
│   └── UsageController.java
├── service
│   ├── TenantService.java
│   └── UsageService.java
├── repository
│   ├── TenantRepository.java
│   ├── SubscriptionPlanRepository.java
│   ├── SubscriptionRepository.java
│   └── UsageRecordRepository.java
├── entity
│   ├── Tenant.java
│   ├── SubscriptionPlan.java
│   ├── Subscription.java
│   └── UsageRecord.java
└── exception
    ├── QuotaExceededException.java
    └── GlobalExceptionHandler.java
src/main/resources/application.properties
```

---

## Configuration

`src/main/resources/application.properties`:

```properties
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/saasdb
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD:}
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.show-sql=true

spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.autoconfigure.exclude=org.springframework.ai.vectorstore.redis.autoconfigure.RedisVectorStoreAutoConfiguration
```

| Property | Role |
|---|---|
| `server.port` | HTTP port (`8080`) |
| `spring.datasource.*` | PostgreSQL connection; username/password read from `DB_USERNAME` / `DB_PASSWORD` |
| `spring.jpa.hibernate.ddl-auto` | `update` — aligns tables with entities |
| `spring.jpa.show-sql` | Prints SQL during development |
| `spring.autoconfigure.exclude` | Disables Redis vector-store auto-configuration |

> **No secrets in the repo.** Database credentials are injected from `DB_USERNAME` (default `postgres`) and `DB_PASSWORD`. Never commit a real password — if one ever lands in history, rotate it.

---

## Tests

```bash
./mvnw test
```

`DemoApplicationTests` asserts the Spring context loads. The quota scenarios above are the behavioral contract for this version.

---

## Scope

**Built:** tenant registration, plan assignment, usage recording, and the `429` quota response.

**Not yet:** tenant resolution from the request (a filter to populate `TenantContext`), plan management endpoints, usage rollups, billing/invoicing, and a real migration story. The seams are in place — `TenantContext` is ready for the filter, and the services are the right place to extend the rules.


updated the readme file
