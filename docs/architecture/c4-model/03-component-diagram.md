# Level 3: Component Diagram

## Overview

The Component diagram shows how a container is made up of components, what each of those components are, their responsibilities, and the technology/implementation details.

This example focuses on the **API Application** container.

**Audience:** Software architects and developers

## API Application Components

```mermaid
graph TB
    subgraph "API Application Container"
        %% Controllers
        AUTH_CTRL[Authentication Controller<br/>------<br/>Handles auth requests]
        USER_CTRL[User Controller<br/>------<br/>User CRUD operations]
        ORDER_CTRL[Order Controller<br/>------<br/>Order management]

        %% Services
        AUTH_SVC[Authentication Service<br/>------<br/>Business logic for auth]
        USER_SVC[User Service<br/>------<br/>Business logic for users]
        ORDER_SVC[Order Service<br/>------<br/>Business logic for orders]
        PAYMENT_SVC[Payment Service<br/>------<br/>Payment integration]
        NOTIF_SVC[Notification Service<br/>------<br/>Event publishing]

        %% Repositories
        USER_REPO[User Repository<br/>------<br/>Data access for users]
        ORDER_REPO[Order Repository<br/>------<br/>Data access for orders]

        %% Middleware
        AUTH_MW[Auth Middleware<br/>------<br/>JWT verification]
        LOGGER_MW[Logger Middleware<br/>------<br/>Request logging]
        RATE_LIMIT_MW[Rate Limiter<br/>------<br/>Rate limiting]

        %% External Adapters
        CACHE_ADAPTER[Cache Adapter<br/>------<br/>Redis client wrapper]
        QUEUE_ADAPTER[Queue Adapter<br/>------<br/>RabbitMQ publisher]
        PAYMENT_ADAPTER[Payment Adapter<br/>------<br/>Stripe API client]
    end

    %% External Dependencies
    DB[(Database)]
    CACHE[(Redis)]
    QUEUE[RabbitMQ]
    STRIPE[Stripe API]

    %% Request Flow
    CLIENT[Client Request] -->|HTTP| LOGGER_MW
    LOGGER_MW --> RATE_LIMIT_MW
    RATE_LIMIT_MW --> AUTH_MW
    AUTH_MW --> AUTH_CTRL
    AUTH_MW --> USER_CTRL
    AUTH_MW --> ORDER_CTRL

    %% Controller to Service
    AUTH_CTRL --> AUTH_SVC
    USER_CTRL --> USER_SVC
    ORDER_CTRL --> ORDER_SVC

    %% Service to Service
    AUTH_SVC --> USER_SVC
    ORDER_SVC --> PAYMENT_SVC
    ORDER_SVC --> NOTIF_SVC

    %% Service to Repository
    USER_SVC --> USER_REPO
    ORDER_SVC --> ORDER_REPO
    AUTH_SVC --> USER_REPO

    %% Repository to Database
    USER_REPO --> DB
    ORDER_REPO --> DB

    %% Service to Adapters
    AUTH_SVC --> CACHE_ADAPTER
    USER_SVC --> CACHE_ADAPTER
    PAYMENT_SVC --> PAYMENT_ADAPTER
    NOTIF_SVC --> QUEUE_ADAPTER

    %% Adapters to External
    CACHE_ADAPTER --> CACHE
    QUEUE_ADAPTER --> QUEUE
    PAYMENT_ADAPTER --> STRIPE

    %% Styling
    classDef controller fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef service fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef repository fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef middleware fill:#68b5e5,stroke:#4a8bb0,color:#000000
    classDef adapter fill:#b5d6f0,stroke:#8bb0d6,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class AUTH_CTRL,USER_CTRL,ORDER_CTRL controller
    class AUTH_SVC,USER_SVC,ORDER_SVC,PAYMENT_SVC,NOTIF_SVC service
    class USER_REPO,ORDER_REPO repository
    class AUTH_MW,LOGGER_MW,RATE_LIMIT_MW middleware
    class CACHE_ADAPTER,QUEUE_ADAPTER,PAYMENT_ADAPTER adapter
    class DB,CACHE,QUEUE,STRIPE external
```

## Component Layers

### 1. Middleware Layer (Cross-Cutting Concerns)

#### Logger Middleware
- **Technology:** Winston + Morgan
- **Responsibilities:**
  - Log all incoming requests
  - Log response times and status codes
  - Generate request IDs for tracing
  - Sanitize sensitive data from logs
- **Location:** `src/middleware/logger.middleware.ts`

#### Rate Limiter
- **Technology:** Express Rate Limit + Redis
- **Responsibilities:**
  - Enforce rate limits per API key
  - Prevent abuse and DDoS
  - Return 429 when limits exceeded
  - Configurable limits per endpoint
- **Configuration:**
  - Default: 100 requests/minute
  - Premium: 1000 requests/minute
- **Location:** `src/middleware/rate-limit.middleware.ts`

#### Auth Middleware
- **Technology:** Passport.js + JWT
- **Responsibilities:**
  - Verify JWT tokens
  - Extract user from token
  - Check token expiration
  - Validate token signature
  - Attach user to request context
- **Location:** `src/middleware/auth.middleware.ts`

### 2. Controller Layer (HTTP Handlers)

Controllers handle HTTP requests, delegate to services, and return responses.

#### Authentication Controller
- **Route:** `/api/v1/auth/*`
- **Endpoints:**
  - `POST /auth/register` - User registration
  - `POST /auth/login` - User login
  - `POST /auth/refresh` - Refresh access token
  - `POST /auth/logout` - Logout user
  - `POST /auth/forgot-password` - Password reset request
- **Responsibilities:**
  - Request validation (using Joi)
  - Call authentication service
  - Set HTTP cookies for tokens
  - Return appropriate status codes
- **Location:** `src/controllers/auth.controller.ts`

#### User Controller
- **Route:** `/api/v1/users/*`
- **Endpoints:**
  - `GET /users` - List users (paginated)
  - `GET /users/:id` - Get user by ID
  - `PATCH /users/:id` - Update user
  - `DELETE /users/:id` - Delete user
  - `GET /users/me` - Get current user profile
- **Authorization:** Requires valid JWT
- **Location:** `src/controllers/user.controller.ts`

#### Order Controller
- **Route:** `/api/v1/orders/*`
- **Endpoints:**
  - `GET /orders` - List orders
  - `POST /orders` - Create order
  - `GET /orders/:id` - Get order details
  - `PATCH /orders/:id/cancel` - Cancel order
- **Authorization:** Requires valid JWT + ownership check
- **Location:** `src/controllers/order.controller.ts`

### 3. Service Layer (Business Logic)

Services contain business logic and orchestrate operations.

#### Authentication Service
- **Responsibilities:**
  - Hash passwords (bcrypt, 10 rounds)
  - Verify credentials
  - Generate JWT tokens (access + refresh)
  - Validate token claims
  - Handle password reset flow
- **Dependencies:** UserRepository, CacheAdapter
- **Location:** `src/services/auth.service.ts`
- **Key Methods:**
  ```typescript
  async register(email: string, password: string): Promise<User>
  async login(email: string, password: string): Promise<{ accessToken: string, refreshToken: string }>
  async verifyToken(token: string): Promise<User>
  async refreshToken(refreshToken: string): Promise<{ accessToken: string }>
  ```

#### User Service
- **Responsibilities:**
  - User CRUD operations
  - Profile updates
  - User search and filtering
  - Avatar upload coordination
  - Account deactivation
- **Dependencies:** UserRepository, CacheAdapter
- **Caching Strategy:**
  - Cache user profiles (TTL: 1 hour)
  - Invalidate on update/delete
- **Location:** `src/services/user.service.ts`
- **Key Methods:**
  ```typescript
  async findById(id: string): Promise<User>
  async update(id: string, data: Partial<User>): Promise<User>
  async search(query: SearchQuery): Promise<PaginatedResult<User>>
  ```

#### Order Service
- **Responsibilities:**
  - Order creation and validation
  - Inventory checks
  - Order state management (draft, confirmed, shipped, delivered, cancelled)
  - Coordination with payment service
  - Event publishing for order events
- **Dependencies:** OrderRepository, PaymentService, NotificationService
- **Business Rules:**
  - Cannot cancel shipped orders
  - Refund only for orders within 30 days
  - Inventory reservation on order creation
- **Location:** `src/services/order.service.ts`
- **State Machine:**
  ```
  draft → confirmed → processing → shipped → delivered
            ↓
        cancelled
  ```

#### Payment Service
- **Responsibilities:**
  - Create payment intents
  - Process payments via Stripe
  - Handle webhooks from Stripe
  - Refund processing
  - Payment failure handling
- **Dependencies:** PaymentAdapter (Stripe)
- **Error Handling:**
  - Retry on transient failures (3 attempts)
  - Dead letter queue for failures
- **Location:** `src/services/payment.service.ts`

#### Notification Service
- **Responsibilities:**
  - Publish events to message queue
  - Coordinate multi-channel notifications
  - Track notification status
- **Event Types:**
  - `user.registered`
  - `order.created`
  - `order.confirmed`
  - `payment.succeeded`
  - `payment.failed`
- **Location:** `src/services/notification.service.ts`

### 4. Repository Layer (Data Access)

Repositories encapsulate database access logic.

#### User Repository
- **Responsibilities:**
  - CRUD operations for users table
  - Query optimization
  - Transaction management
  - Soft deletes
- **Technology:** TypeORM
- **Table:** `users`
- **Indexes:**
  - Primary key on `id`
  - Unique index on `email`
  - Index on `created_at` for sorting
- **Location:** `src/repositories/user.repository.ts`
- **Key Methods:**
  ```typescript
  async create(data: CreateUserDto): Promise<User>
  async findById(id: string): Promise<User | null>
  async findByEmail(email: string): Promise<User | null>
  async update(id: string, data: Partial<User>): Promise<User>
  async delete(id: string): Promise<void>
  async findMany(query: QueryOptions): Promise<PaginatedResult<User>>
  ```

#### Order Repository
- **Responsibilities:**
  - CRUD operations for orders table
  - Complex queries (joins with products, users)
  - Transaction management
  - Optimistic locking for inventory
- **Technology:** TypeORM
- **Tables:** `orders`, `order_items`
- **Relationships:**
  - One-to-Many: Order → OrderItems
  - Many-to-One: Order → User
- **Location:** `src/repositories/order.repository.ts`

### 5. Adapter Layer (External Integrations)

Adapters wrap external services and provide clean interfaces.

#### Cache Adapter
- **Purpose:** Abstract Redis operations
- **Responsibilities:**
  - Get/Set/Delete operations
  - TTL management
  - Serialization/Deserialization (JSON)
  - Connection pooling
  - Error handling and retry logic
- **Technology:** ioredis
- **Location:** `src/adapters/cache.adapter.ts`
- **Interface:**
  ```typescript
  interface ICacheAdapter {
    get<T>(key: string): Promise<T | null>
    set<T>(key: string, value: T, ttl?: number): Promise<void>
    delete(key: string): Promise<void>
    exists(key: string): Promise<boolean>
  }
  ```

#### Queue Adapter
- **Purpose:** Abstract message queue operations
- **Responsibilities:**
  - Publish messages to exchanges
  - Connection management
  - Error handling
  - Message serialization
- **Technology:** amqplib
- **Location:** `src/adapters/queue.adapter.ts`
- **Interface:**
  ```typescript
  interface IQueueAdapter {
    publish(exchange: string, routingKey: string, message: any): Promise<void>
    connect(): Promise<void>
    disconnect(): Promise<void>
  }
  ```

#### Payment Adapter
- **Purpose:** Abstract payment gateway (Stripe)
- **Responsibilities:**
  - Create payment intents
  - Capture payments
  - Process refunds
  - Handle webhooks
  - Map Stripe errors to domain errors
- **Technology:** stripe npm package
- **Location:** `src/adapters/payment.adapter.ts`
- **Interface:**
  ```typescript
  interface IPaymentAdapter {
    createPaymentIntent(amount: number, currency: string): Promise<PaymentIntent>
    capturePayment(intentId: string): Promise<Payment>
    refund(paymentId: string, amount?: number): Promise<Refund>
  }
  ```

## Design Patterns Used

### 1. Dependency Injection
- All components use constructor injection
- Managed by TypeDI or NestJS DI container
- Enables testability and loose coupling

```typescript
@Service()
export class OrderService {
  constructor(
    private orderRepository: OrderRepository,
    private paymentService: PaymentService,
    private notificationService: NotificationService
  ) {}
}
```

### 2. Repository Pattern
- Abstracts data access
- Enables swapping databases without changing business logic
- Simplifies testing with mock repositories

### 3. Adapter Pattern
- Wraps external services
- Provides consistent interfaces
- Isolates external API changes

### 4. Chain of Responsibility
- Middleware pipeline
- Each middleware can process or pass to next

### 5. Strategy Pattern
- Payment providers (Stripe, PayPal)
- Notification channels (Email, SMS, Push)

## Error Handling Strategy

### Application Errors
```typescript
class ApplicationError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public code: string
  ) {}
}

// Usage
throw new ApplicationError(404, 'User not found', 'USER_NOT_FOUND');
```

### Error Middleware
- Catches all errors
- Logs to monitoring service
- Returns consistent error responses
- Sanitizes error messages in production

## Testing Strategy

### Unit Tests
- Test services in isolation
- Mock repositories and adapters
- Focus on business logic
- Target: 80%+ coverage

### Integration Tests
- Test controllers + services
- Use test database
- Mock external APIs
- Test error scenarios

### E2E Tests
- Test full request flow
- Use Docker containers
- Test critical user journeys

## Performance Considerations

### Caching Strategy
- Cache frequently accessed data (user profiles, product catalog)
- Invalidate on write operations
- Use cache-aside pattern

### Database Optimization
- Use indexes for frequent queries
- Implement pagination (cursor-based)
- Use connection pooling
- Read replicas for read-heavy operations

### Async Processing
- Offload heavy operations to workers
- Use message queue for event publishing
- Non-blocking I/O everywhere

---

**Last Updated:** 2025-01-15
**Maintained By:** Development Team
**Review Frequency:** Monthly or on major changes
