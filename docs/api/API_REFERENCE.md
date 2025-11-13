# API Reference

Complete reference for the Project Name REST API.

**Base URL:** `https://api.yourproject.com`

**Current Version:** v1

**API Status:** [https://status.yourproject.com](https://status.yourproject.com)

## Table of Contents

- [Authentication](#authentication)
- [Rate Limiting](#rate-limiting)
- [Pagination](#pagination)
- [Error Handling](#error-handling)
- [Webhooks](#webhooks)
- [Endpoints](#endpoints)
  - [Authentication](#authentication-endpoints)
  - [Users](#users)
  - [Orders](#orders)
  - [Products](#products)
  - [Payments](#payments)
- [SDKs](#sdks)
- [Changelog](#changelog)

## Authentication

All API requests require authentication using an API key or JWT token.

### API Key Authentication

Include your API key in the `Authorization` header:

```http
GET /api/v1/users HTTP/1.1
Host: api.yourproject.com
Authorization: Bearer sk_live_1234567890abcdef
Content-Type: application/json
```

### JWT Authentication

For user-specific requests, use JWT tokens obtained from the login endpoint:

```http
GET /api/v1/users/me HTTP/1.1
Host: api.yourproject.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

### Getting an API Key

1. Sign in to your [Dashboard](https://dashboard.yourproject.com)
2. Navigate to Settings → API Keys
3. Click "Create API Key"
4. Copy and securely store your key (it won't be shown again)

**Security:**
- Never share your API key
- Use environment variables, not hard-coded values
- Rotate keys periodically
- Use different keys for development and production

## Rate Limiting

API requests are rate-limited to ensure fair usage and system stability.

### Limits

| Tier | Requests per Minute | Requests per Hour |
|------|--------------------:|------------------:|
| Free | 60 | 1,000 |
| Basic | 120 | 5,000 |
| Pro | 600 | 30,000 |
| Enterprise | Custom | Custom |

### Rate Limit Headers

Every API response includes rate limit information:

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1609459200
```

- `X-RateLimit-Limit`: Total requests allowed in the time window
- `X-RateLimit-Remaining`: Requests remaining in current window
- `X-RateLimit-Reset`: Unix timestamp when the rate limit resets

### Handling Rate Limits

When you exceed the rate limit, you'll receive a `429 Too Many Requests` response:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 45 seconds.",
    "retry_after": 45
  }
}
```

**Best Practices:**
- Implement exponential backoff
- Cache responses when possible
- Use webhooks instead of polling
- Contact sales for higher limits

## Pagination

List endpoints return paginated results using cursor-based pagination.

### Request Parameters

```http
GET /api/v1/users?page=2&limit=20&sort=created_at:desc
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number (1-indexed) |
| `limit` | integer | 20 | Items per page (max: 100) |
| `sort` | string | `created_at:desc` | Sort field and direction |

### Response Format

```json
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 150,
    "pages": 8,
    "has_more": true,
    "next_page": 3,
    "prev_page": 1
  }
}
```

### Cursor-Based Pagination (Recommended)

For large datasets, use cursor-based pagination:

```http
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20
```

```json
{
  "data": [...],
  "pagination": {
    "cursor": "eyJpZCI6MTQ0fQ",
    "has_more": true,
    "limit": 20
  }
}
```

## Error Handling

### Error Response Format

All errors follow a consistent format:

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "User with ID 'usr_123' not found",
    "details": {
      "resource_type": "user",
      "resource_id": "usr_123"
    },
    "docs_url": "https://docs.yourproject.com/errors/resource-not-found"
  }
}
```

### HTTP Status Codes

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 204 | No Content | Request successful, no content to return |
| 400 | Bad Request | Invalid request parameters |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Request conflicts with current state |
| 422 | Unprocessable Entity | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service temporarily unavailable |

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Malformed request body or parameters |
| `VALIDATION_ERROR` | 422 | Request validation failed |
| `UNAUTHORIZED` | 401 | Invalid or missing authentication |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `RESOURCE_NOT_FOUND` | 404 | Requested resource doesn't exist |
| `RESOURCE_ALREADY_EXISTS` | 409 | Resource with same identifier exists |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

### Validation Errors

Validation errors include detailed information about each field:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "validation_errors": [
      {
        "field": "email",
        "message": "Invalid email format",
        "code": "INVALID_FORMAT"
      },
      {
        "field": "password",
        "message": "Password must be at least 8 characters",
        "code": "TOO_SHORT"
      }
    ]
  }
}
```

## Webhooks

Webhooks allow you to receive real-time notifications about events in your account.

### Setting Up Webhooks

1. Go to Dashboard → Settings → Webhooks
2. Click "Add Webhook Endpoint"
3. Enter your endpoint URL
4. Select events to subscribe to
5. Save and note your webhook secret

### Webhook Event Format

```json
{
  "id": "evt_1234567890",
  "type": "order.created",
  "created_at": "2025-01-15T10:30:00Z",
  "data": {
    "object": {
      "id": "ord_abc123",
      "status": "pending",
      "total": 99.99
    }
  }
}
```

### Verifying Webhook Signatures

```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}

// Express middleware
app.post('/webhooks', (req, res) => {
  const signature = req.headers['x-webhook-signature'];
  const payload = JSON.stringify(req.body);

  if (!verifyWebhookSignature(payload, signature, WEBHOOK_SECRET)) {
    return res.status(401).send('Invalid signature');
  }

  // Process webhook
  const event = req.body;
  console.log('Received event:', event.type);

  res.status(200).send('OK');
});
```

### Available Events

| Event | Description |
|-------|-------------|
| `user.created` | New user registered |
| `user.updated` | User profile updated |
| `user.deleted` | User account deleted |
| `order.created` | New order created |
| `order.confirmed` | Order confirmed and paid |
| `order.shipped` | Order shipped |
| `order.delivered` | Order delivered |
| `order.cancelled` | Order cancelled |
| `payment.succeeded` | Payment succeeded |
| `payment.failed` | Payment failed |

---

## Endpoints

## Authentication Endpoints

### Register

Create a new user account.

```http
POST /api/v1/auth/register
```

**Request Body:**

```json
{
  "email": "john@example.com",
  "password": "SecurePass123!",
  "name": "John Doe"
}
```

**Response:** `201 Created`

```json
{
  "user": {
    "id": "usr_1234567890",
    "email": "john@example.com",
    "name": "John Doe",
    "created_at": "2025-01-15T10:30:00Z"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "rt_1234567890abcdef",
  "expires_in": 3600
}
```

**Validation Rules:**
- `email`: Valid email format, unique
- `password`: Minimum 8 characters, at least one uppercase, lowercase, digit, special char
- `name`: 2-100 characters

---

### Login

Authenticate a user and obtain access tokens.

```http
POST /api/v1/auth/login
```

**Request Body:**

```json
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Response:** `200 OK`

```json
{
  "user": {
    "id": "usr_1234567890",
    "email": "john@example.com",
    "name": "John Doe"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "rt_1234567890abcdef",
  "expires_in": 3600
}
```

**Error Responses:**

- `401 Unauthorized` - Invalid credentials
- `422 Unprocessable Entity` - Validation error

---

### Refresh Token

Obtain a new access token using a refresh token.

```http
POST /api/v1/auth/refresh
```

**Request Body:**

```json
{
  "refresh_token": "rt_1234567890abcdef"
}
```

**Response:** `200 OK`

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600
}
```

---

### Logout

Invalidate the current session and tokens.

```http
POST /api/v1/auth/logout
Authorization: Bearer {access_token}
```

**Response:** `204 No Content`

---

## Users

### List Users

Retrieve a paginated list of users.

```http
GET /api/v1/users?page=1&limit=20&sort=created_at:desc
Authorization: Bearer {access_token}
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `limit` | integer | 20 | Items per page (max: 100) |
| `sort` | string | `created_at:desc` | Sort field:direction |
| `search` | string | - | Search by name or email |
| `role` | string | - | Filter by role (admin, user) |

**Response:** `200 OK`

```json
{
  "data": [
    {
      "id": "usr_1234567890",
      "email": "john@example.com",
      "name": "John Doe",
      "role": "user",
      "created_at": "2025-01-15T10:30:00Z",
      "updated_at": "2025-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8,
    "has_more": true
  }
}
```

---

### Get User

Retrieve a specific user by ID.

```http
GET /api/v1/users/{user_id}
Authorization: Bearer {access_token}
```

**Path Parameters:**

- `user_id` (required): User ID

**Response:** `200 OK`

```json
{
  "id": "usr_1234567890",
  "email": "john@example.com",
  "name": "John Doe",
  "role": "user",
  "profile": {
    "avatar_url": "https://cdn.yourproject.com/avatars/user_123.jpg",
    "bio": "Software developer",
    "location": "San Francisco, CA"
  },
  "created_at": "2025-01-15T10:30:00Z",
  "updated_at": "2025-01-16T14:20:00Z"
}
```

**Error Responses:**

- `404 Not Found` - User doesn't exist

---

### Get Current User

Retrieve the authenticated user's profile.

```http
GET /api/v1/users/me
Authorization: Bearer {access_token}
```

**Response:** `200 OK`

Same format as Get User endpoint.

---

### Update User

Update user profile information.

```http
PATCH /api/v1/users/{user_id}
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Request Body:**

```json
{
  "name": "John Updated",
  "profile": {
    "bio": "Senior Software Developer",
    "location": "New York, NY"
  }
}
```

**Response:** `200 OK`

Returns updated user object.

**Permissions:**
- Users can only update their own profile
- Admins can update any user

---

### Delete User

Delete a user account.

```http
DELETE /api/v1/users/{user_id}
Authorization: Bearer {access_token}
```

**Response:** `204 No Content`

**Permissions:**
- Users can delete their own account
- Admins can delete any user

---

## Orders

### List Orders

Retrieve a paginated list of orders.

```http
GET /api/v1/orders?page=1&limit=20
Authorization: Bearer {access_token}
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `status` | string | - | Filter by status (pending, confirmed, shipped, delivered, cancelled) |
| `user_id` | string | - | Filter by user ID |
| `from_date` | string | - | Filter orders after this date (ISO 8601) |
| `to_date` | string | - | Filter orders before this date |

**Response:** `200 OK`

```json
{
  "data": [
    {
      "id": "ord_1234567890",
      "user_id": "usr_123",
      "status": "confirmed",
      "items": [
        {
          "product_id": "prd_456",
          "product_name": "Widget Pro",
          "quantity": 2,
          "unit_price": 29.99,
          "total": 59.98
        }
      ],
      "subtotal": 59.98,
      "tax": 5.40,
      "shipping": 10.00,
      "total": 75.38,
      "created_at": "2025-01-15T10:30:00Z",
      "confirmed_at": "2025-01-15T10:31:00Z"
    }
  ],
  "pagination": {...}
}
```

---

### Create Order

Create a new order.

```http
POST /api/v1/orders
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Request Body:**

```json
{
  "items": [
    {
      "product_id": "prd_456",
      "quantity": 2
    },
    {
      "product_id": "prd_789",
      "quantity": 1
    }
  ],
  "shipping_address": {
    "line1": "123 Main St",
    "line2": "Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "US"
  },
  "payment_method": "card"
}
```

**Response:** `201 Created`

Returns created order object with payment instructions.

---

## SDKs

Official SDKs are available for popular languages:

### JavaScript/TypeScript

```bash
npm install @yourproject/sdk
```

```javascript
import { YourProjectClient } from '@yourproject/sdk';

const client = new YourProjectClient({
  apiKey: process.env.API_KEY,
});

const users = await client.users.list({ page: 1, limit: 20 });
```

[View JavaScript SDK Documentation](https://github.com/yourproject/sdk-javascript)

### Python

```bash
pip install yourproject
```

```python
from yourproject import Client

client = Client(api_key=os.environ['API_KEY'])
users = client.users.list(page=1, limit=20)
```

[View Python SDK Documentation](https://github.com/yourproject/sdk-python)

### PHP

```bash
composer require yourproject/sdk
```

```php
use YourProject\Client;

$client = new Client(['api_key' => getenv('API_KEY')]);
$users = $client->users->list(['page' => 1, 'limit' => 20]);
```

[View PHP SDK Documentation](https://github.com/yourproject/sdk-php)

---

## Changelog

### v1.2.0 - 2025-01-20

**Added:**
- New `GET /api/v1/users/search` endpoint for advanced user search
- Support for cursor-based pagination on large datasets
- Webhook event: `order.shipped`

**Changed:**
- Increased rate limit for Pro tier to 600 req/min
- Improved error messages with more actionable details

**Fixed:**
- Fixed timezone handling in date filters
- Fixed race condition in concurrent order updates

### v1.1.0 - 2024-12-01

**Added:**
- New `PATCH /api/v1/orders/{id}/cancel` endpoint
- Support for bulk operations

**Deprecated:**
- `GET /api/v1/legacy/users` endpoint (use `/api/v1/users` instead)

[View Full Changelog](CHANGELOG.md)

---

## Need Help?

- [Full Documentation](https://docs.yourproject.com)
- [Interactive API Explorer](https://api.yourproject.com/docs)
- [Discord Community](https://discord.gg/yourproject)
- [Support](mailto:support@yourproject.com)
