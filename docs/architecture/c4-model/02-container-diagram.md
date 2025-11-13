# Level 2: Container Diagram

## Overview

The Container diagram shows the high-level shape of the software architecture and how responsibilities are distributed across it. It also shows the major technology choices and how the containers communicate with one another.

**Note:** "Container" in C4 means a separately runnable/deployable unit (e.g., web app, mobile app, database, file system) that executes code or stores data.

**Audience:** Technical stakeholders (developers, architects, operations)

## Container Diagram

```mermaid
graph TB
    %% External Users
    USER[User<br/>Web Browser/Mobile]
    DEV[API Consumer<br/>External Developer]

    %% Frontend Containers
    WEB[Web Application<br/>------<br/>Technology: React + TypeScript<br/>Provides UI for users]
    MOBILE[Mobile App<br/>------<br/>Technology: React Native<br/>iOS/Android native apps]

    %% Backend Containers
    API[API Application<br/>------<br/>Technology: Node.js + Express<br/>REST API and business logic]
    WORKER[Background Workers<br/>------<br/>Technology: Node.js + Bull<br/>Async job processing]

    %% Data Stores
    DB[(Primary Database<br/>------<br/>Technology: PostgreSQL<br/>Stores application data)]
    CACHE[(Cache<br/>------<br/>Technology: Redis<br/>Session and data cache)]
    STORAGE[(Object Storage<br/>------<br/>Technology: AWS S3<br/>Files and media)]

    %% Message Queue
    QUEUE[Message Queue<br/>------<br/>Technology: RabbitMQ<br/>Async messaging]

    %% External Systems
    PAYMENT[Payment Gateway]
    EMAIL[Email Service]
    AUTH[Identity Provider]

    %% User Interactions
    USER -->|HTTPS/WSS| WEB
    USER -->|HTTPS/WSS| MOBILE
    DEV -->|HTTPS| API

    %% Frontend to Backend
    WEB -->|JSON/HTTPS<br/>REST API| API
    MOBILE -->|JSON/HTTPS<br/>REST API| API

    %% Backend Internal
    API -->|Reads/Writes<br/>SQL| DB
    API -->|Reads/Writes<br/>Redis Protocol| CACHE
    API -->|Publishes Messages<br/>AMQP| QUEUE
    API -->|Stores Files<br/>S3 API| STORAGE

    QUEUE -->|Consumes Messages<br/>AMQP| WORKER
    WORKER -->|Reads/Writes<br/>SQL| DB
    WORKER -->|Stores Files<br/>S3 API| STORAGE

    %% External Integrations
    API -->|HTTPS/REST| PAYMENT
    WORKER -->|HTTPS/SMTP| EMAIL
    API -->|OAuth 2.0/OIDC| AUTH

    %% Styling
    classDef frontend fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef backend fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef database fill:#23a0db,stroke:#1a7db0,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class WEB,MOBILE frontend
    class API,WORKER,QUEUE backend
    class DB,CACHE,STORAGE database
    class PAYMENT,EMAIL,AUTH external
```

## Containers

### Frontend Containers

#### Web Application
- **Technology:** React 18, TypeScript, TailwindCSS
- **Purpose:** Single-Page Application (SPA) providing user interface
- **Responsibilities:**
  - Render UI components
  - Handle user interactions
  - Manage client-side routing
  - Call API endpoints
  - WebSocket connections for real-time updates
- **Deployment:** Static files hosted on CDN (CloudFront)
- **Scaling:** Automatic via CDN edge locations

#### Mobile Application
- **Technology:** React Native, TypeScript
- **Purpose:** Native mobile apps for iOS and Android
- **Responsibilities:**
  - Native mobile UI/UX
  - Offline-first data synchronization
  - Push notifications
  - Biometric authentication
  - Camera/GPS integrations
- **Deployment:** App Store (iOS) and Google Play (Android)
- **Scaling:** N/A (client-side app)

### Backend Containers

#### API Application
- **Technology:** Node.js 20 LTS, Express.js, TypeScript
- **Purpose:** REST API providing all business logic
- **Responsibilities:**
  - Request validation and authentication
  - Business logic execution
  - Database operations (via ORM)
  - External API integrations
  - Real-time features (WebSocket)
- **Deployment:** Docker containers in Kubernetes (EKS)
- **Scaling:** Horizontal auto-scaling (2-10 pods)
- **Endpoints:**
  - `GET /api/v1/users`
  - `POST /api/v1/orders`
  - `PATCH /api/v1/profile`
  - Full API reference in `/docs/api/`

#### Background Workers
- **Technology:** Node.js 20 LTS, Bull Queue
- **Purpose:** Process async jobs and scheduled tasks
- **Responsibilities:**
  - Email sending
  - Report generation
  - Data imports/exports
  - Scheduled cleanups
  - Webhook delivery
- **Deployment:** Docker containers in Kubernetes
- **Scaling:** Horizontal scaling based on queue depth
- **Job Types:**
  - `email.send` - Send transactional emails
  - `report.generate` - Generate PDF/CSV reports
  - `webhook.deliver` - Deliver webhooks to clients
  - `cleanup.old_data` - Scheduled data cleanup

### Data Stores

#### Primary Database (PostgreSQL)
- **Version:** PostgreSQL 15
- **Purpose:** Primary data store for all application data
- **Schema:**
  - `users` - User accounts and profiles
  - `orders` - Order transactions
  - `products` - Product catalog
  - `audit_logs` - Audit trail
- **Deployment:** AWS RDS PostgreSQL Multi-AZ
- **Scaling:** Vertical scaling + read replicas
- **Backup:** Automated daily backups, 30-day retention
- **Access:** Only from API and Worker containers (private subnet)

#### Cache (Redis)
- **Version:** Redis 7
- **Purpose:** Session storage and data caching
- **Usage:**
  - User sessions (TTL: 24 hours)
  - API response cache (TTL: varies)
  - Rate limiting counters
  - Real-time pub/sub
- **Deployment:** AWS ElastiCache Redis Cluster
- **Scaling:** Cluster mode with sharding
- **Persistence:** AOF (Append-Only File) enabled

#### Object Storage (AWS S3)
- **Purpose:** Store files, images, and media
- **Buckets:**
  - `app-uploads` - User uploaded files
  - `app-static` - Static assets
  - `app-backups` - Database backups
- **Access:** Pre-signed URLs for temporary access
- **CDN:** CloudFront distribution for fast delivery
- **Lifecycle:** Auto-archive to Glacier after 90 days

### Messaging

#### Message Queue (RabbitMQ)
- **Version:** RabbitMQ 3.12
- **Purpose:** Decouple synchronous API from async processing
- **Exchanges:**
  - `events` - Domain events (fanout)
  - `tasks` - Background jobs (direct)
- **Queues:**
  - `email.queue` - Email sending jobs
  - `webhook.queue` - Webhook delivery
  - `reports.queue` - Report generation
- **Deployment:** RabbitMQ cluster (3 nodes)
- **Persistence:** Durable queues with disk persistence

## Communication Patterns

### Synchronous Communication

| From | To | Protocol | Format | Purpose |
|------|-----|----------|--------|---------|
| Web App | API | HTTPS | JSON | API requests |
| Mobile App | API | HTTPS | JSON | API requests |
| API | Database | TCP | SQL | Data persistence |
| API | Cache | TCP | Redis Protocol | Caching |
| API | Payment Gateway | HTTPS | JSON | Payment processing |
| API | Auth Provider | HTTPS | JWT/OIDC | Authentication |

### Asynchronous Communication

| From | To | Via | Purpose |
|------|-----|-----|---------|
| API | Worker | RabbitMQ | Background jobs |
| API | Worker | RabbitMQ | Domain events |
| Worker | Email Service | HTTPS | Email delivery |

### Real-Time Communication

| From | To | Protocol | Purpose |
|------|-----|----------|---------|
| Web App | API | WebSocket | Real-time notifications |
| Mobile App | API | WebSocket | Live updates |

## Data Flow Examples

### 1. User Registration Flow
```
User → Web App → API → Auth Provider → API → Database → Queue → Worker → Email Service
```

### 2. Order Placement Flow
```
User → Mobile App → API → Database → Payment Gateway → API → Queue → Worker → Email
```

### 3. File Upload Flow
```
User → Web App → API → S3 Bucket → API → Database (metadata) → User
```

## Technology Decisions

### Why Node.js for Backend?
- **Pros:** JavaScript everywhere, great ecosystem, async I/O
- **Cons:** CPU-intensive tasks require workers
- **Alternatives considered:** Python (Django), Java (Spring Boot), Go

### Why PostgreSQL for Database?
- **Pros:** ACID guarantees, JSON support, full-text search
- **Cons:** Vertical scaling limits
- **Alternatives considered:** MySQL, MongoDB, DynamoDB

### Why Redis for Caching?
- **Pros:** Fast, versatile data structures, pub/sub
- **Cons:** In-memory only (expensive for large data)
- **Alternatives considered:** Memcached, Hazelcast

### Why RabbitMQ for Messaging?
- **Pros:** Mature, feature-rich, great for complex routing
- **Cons:** Operational overhead
- **Alternatives considered:** AWS SQS, Kafka, Redis Streams

## Security Considerations

### Network Security
- All containers in private subnets (except load balancer)
- Security groups restrict traffic between containers
- TLS 1.3 for all external communication
- VPC peering for cross-account communication

### Authentication & Authorization
- JWT tokens for API authentication
- OAuth 2.0 for third-party integrations
- API keys for developer access
- Role-Based Access Control (RBAC)

### Data Security
- Encryption at rest (database, S3, cache)
- Encryption in transit (TLS everywhere)
- Secrets stored in AWS Secrets Manager
- Database credentials rotated monthly

## Performance Characteristics

| Container | Expected Load | Response Time | Scalability |
|-----------|--------------|---------------|-------------|
| API | 1000 req/sec | < 200ms p95 | Horizontal |
| Worker | 500 jobs/min | N/A | Horizontal |
| Database | 5000 queries/sec | < 10ms | Vertical + Replicas |
| Cache | 10000 ops/sec | < 1ms | Horizontal |

## Deployment Strategy

- **Blue-Green Deployment** for API containers
- **Canary Releases** for Web/Mobile apps
- **Zero-Downtime Updates** for all services
- **Automated Rollback** on health check failures

## Monitoring & Observability

- **Logging:** Centralized logging to CloudWatch
- **Metrics:** Prometheus + Grafana dashboards
- **Tracing:** Distributed tracing with Jaeger
- **Alerting:** PagerDuty for critical alerts

---

**Last Updated:** 2025-01-15
**Maintained By:** Architecture Team
**Review Frequency:** Monthly
