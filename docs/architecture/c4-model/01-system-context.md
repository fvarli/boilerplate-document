# Level 1: System Context Diagram

## Overview

The System Context diagram shows the big picture - how your system fits into the world around it. It shows the people who use it and the other systems it interacts with.

**Audience:** Technical and non-technical stakeholders

## System Context

```mermaid
graph TB
    %% External Actors
    USER[Customer/End User]
    ADMIN[System Administrator]
    DEV[Developer/API Consumer]

    %% The System
    SYSTEM[Your Application System<br/>------<br/>Description: Brief description of what your system does]

    %% External Systems
    PAYMENT[Payment Gateway<br/>Stripe/PayPal]
    EMAIL[Email Service<br/>SendGrid/AWS SES]
    ANALYTICS[Analytics Platform<br/>Google Analytics]
    AUTH[Identity Provider<br/>Auth0/Okta]

    %% Relationships
    USER -->|Uses web/mobile app| SYSTEM
    ADMIN -->|Manages and configures| SYSTEM
    DEV -->|Integrates via REST API| SYSTEM

    SYSTEM -->|Processes payments| PAYMENT
    SYSTEM -->|Sends transactional emails| EMAIL
    SYSTEM -->|Sends usage events| ANALYTICS
    SYSTEM -->|Authenticates users via| AUTH

    %% Styling
    classDef systemStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef personStyle fill:#08427b,stroke:#052e56,color:#ffffff
    classDef externalStyle fill:#999999,stroke:#6b6b6b,color:#ffffff

    class SYSTEM systemStyle
    class USER,ADMIN,DEV personStyle
    class PAYMENT,EMAIL,ANALYTICS,AUTH externalStyle
```

## Elements

### People

| Name | Description | Responsibilities |
|------|-------------|------------------|
| **Customer/End User** | End users of the application | Use the primary features of the system through web or mobile interfaces |
| **System Administrator** | IT staff managing the system | Configure system settings, manage users, monitor health |
| **Developer/API Consumer** | External developers | Integrate third-party applications via REST API |

### Software Systems

#### Your Application System (Focus)

**Purpose:** [Describe what your system does and its primary value proposition]

**Key Responsibilities:**
- User authentication and authorization
- Business logic processing
- Data management and persistence
- Third-party integrations
- API provisioning for external clients

#### External Systems

| System | Technology | Purpose | Integration Type |
|--------|-----------|---------|------------------|
| **Payment Gateway** | Stripe/PayPal | Process payments securely | REST API (HTTPS) |
| **Email Service** | SendGrid/AWS SES | Send transactional and marketing emails | REST API/SMTP |
| **Analytics Platform** | Google Analytics | Track user behavior and system usage | JavaScript SDK |
| **Identity Provider** | Auth0/Okta | Federated authentication (SSO) | OAuth 2.0/SAML |

## Key Interactions

### 1. User Authentication Flow
```
User → System → Identity Provider → System → User
```
Users authenticate through the Identity Provider, receive a token, and access the system.

### 2. Payment Processing
```
User → System → Payment Gateway → System → Email Service → User
```
Users initiate payments, system processes via payment gateway, sends confirmation email.

### 3. API Integration
```
Developer → System API → System → External System
```
Developers integrate via documented REST API to access system functionality.

## Security Boundaries

- **Public Internet:** Exposed web/mobile interfaces and public APIs
- **Secure Communication:** All external system integrations use HTTPS/TLS
- **Authentication Required:** All user and developer access requires authentication
- **API Keys/OAuth:** External systems authenticated via API keys or OAuth tokens

## Non-Functional Requirements

- **Availability:** 99.9% uptime (3 nines)
- **Performance:** API response time < 200ms for 95th percentile
- **Scalability:** Support 10,000+ concurrent users
- **Security:** SOC 2 Type II compliant
- **Data Residency:** Data stored in [specify regions]

## Constraints

- Must integrate with existing Identity Provider (cannot build custom auth)
- Payment processing must be PCI-DSS compliant (use certified gateway)
- Email delivery must comply with CAN-SPAM Act
- API rate limiting: 1000 requests/hour per API key

## Assumptions

- Users have internet connectivity
- Identity Provider has 99.99% uptime SLA
- Payment gateway processes transactions in real-time
- Email delivery within 5 minutes

## Future Considerations

- Integration with CRM system (Salesforce/HubSpot)
- SMS notification service
- Data warehouse for analytics
- Mobile app push notification service

---

**Last Updated:** 2025-01-15
**Maintained By:** Architecture Team
**Review Frequency:** Quarterly
