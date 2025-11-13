# ADR-0002: Choose PostgreSQL as Primary Database

**Status:** Accepted
**Date:** 2025-01-20
**Decision Makers:** CTO, Database Architect, Tech Lead
**Consulted:** Backend Team, DevOps Team

## Context

We need to select a primary database system for our microservices architecture. Each service will have its own database instance, but we want a consistent default choice to:
- Reduce operational complexity
- Leverage team expertise
- Share infrastructure and tooling
- Simplify disaster recovery and backup procedures

Our requirements:
- **ACID Transactions:** Strong consistency guarantees for financial data
- **Complex Queries:** Support for JOINs, aggregations, and analytics
- **JSON Support:** Store semi-structured data without schema migrations
- **Full-Text Search:** Search user-generated content
- **Scalability:** Handle millions of records per table
- **High Availability:** Support for replication and failover
- **Mature Ecosystem:** Battle-tested with good tooling

Data characteristics:
- Structured relational data (users, orders, products)
- Semi-structured data (user preferences, product metadata)
- Time-series data (analytics events, audit logs)
- Expected growth: 100GB → 10TB over 3 years
- Read-heavy workload (80% reads, 20% writes)
- Peak: 10,000 queries/second

Current pain points with previous database (MySQL 5.7):
- Weak JSON support (added in 5.7, but limited)
- Complex full-text search configuration
- Inconsistent handling of edge cases (NULL, empty strings)
- Replication lag issues during high write volumes

## Decision

We will use **PostgreSQL 15** as our primary relational database for all services unless there's a compelling reason to choose differently.

**Specifics:**
- **Version:** PostgreSQL 15 (latest stable at time of decision)
- **Deployment:** AWS RDS PostgreSQL with Multi-AZ for production
- **Connection Pooling:** PgBouncer in transaction mode
- **ORM:** TypeORM (Node.js), SQLAlchemy (Python), Gorm (Go)
- **Backup Strategy:** Automated daily backups with 30-day retention
- **Monitoring:** CloudWatch + pg_stat_statements

**Services that will use PostgreSQL:**
- User Service (user accounts, profiles, roles)
- Order Service (orders, order items, transactions)
- Product Service (products, categories, inventory)
- Payment Service (payment records, refunds)

**Exceptions:**
- Analytics Service → Use ClickHouse (time-series optimization)
- Cache → Use Redis (in-memory performance)
- Session Store → Use Redis (TTL support)
- Real-time features → Use Redis (pub/sub)

## Alternatives Considered

### Alternative 1: MySQL 8.0

**Pros:**
- Team has more experience with MySQL
- Widely adopted (largest market share)
- Good performance for simple queries
- Strong replication features
- Lower resource usage than PostgreSQL

**Cons:**
- Weaker JSON/JSONB support compared to PostgreSQL
- More limited window functions and CTEs
- MVCC implementation less sophisticated
- Full-text search less powerful
- Licensing concerns (Oracle ownership)

**Why Rejected:**
- PostgreSQL's JSON support is significantly better for our semi-structured data needs
- PostgreSQL's window functions crucial for analytics queries
- Concerns about Oracle's stewardship and potential licensing changes
- PostgreSQL catching up in popularity and ecosystem

### Alternative 2: MongoDB (NoSQL)

**Pros:**
- Excellent for semi-structured data
- Horizontal scaling built-in (sharding)
- Flexible schema (no migrations needed)
- Good for rapid prototyping
- High write throughput

**Cons:**
- **No ACID transactions** across documents (critical for financial data)
- No JOINs (must do client-side joins)
- Eventual consistency challenges
- Less mature tooling for analytics
- Significant learning curve for team
- More expensive at scale

**Why Rejected:**
- ACID requirements for orders and payments are non-negotiable
- Our data is inherently relational (users, orders, products)
- Team lacks MongoDB expertise (3-6 month learning curve)
- PostgreSQL's JSONB provides similar flexibility with ACID guarantees

### Alternative 3: AWS DynamoDB (NoSQL)

**Pros:**
- Fully managed (zero operations)
- Automatic scaling
- Single-digit millisecond latency
- Strong consistency available
- Integrated with AWS ecosystem

**Cons:**
- **Vendor lock-in** to AWS
- Limited query capabilities (no JOINs, limited filters)
- Expensive for large datasets and complex access patterns
- Requires careful design of partition keys
- No full-text search
- Migration difficulty if we change cloud providers

**Why Rejected:**
- Too restrictive for complex queries we need
- Vendor lock-in unacceptable (multi-cloud strategy)
- Cost prohibitive for our workload patterns
- Query limitations would require significant application complexity

### Alternative 4: CockroachDB (Distributed SQL)

**Pros:**
- PostgreSQL compatible (easy migration)
- Built-in horizontal scaling
- Strong consistency with geo-distribution
- Automatic sharding and replication
- Cloud-native design

**Cons:**
- Relatively new (less mature than PostgreSQL)
- More complex to operate
- Higher costs (compute and licensing)
- Overkill for current scale (100GB → 10TB)
- Team lacks expertise

**Why Rejected:**
- We don't need global distribution yet (single region deployment)
- Current scale doesn't justify distributed database complexity
- Can migrate to CockroachDB later if needed (PostgreSQL compatible)
- Cost not justified for current requirements

## Consequences

### Positive

1. **Strong ACID Guarantees:** Perfect for financial transactions
   - Ensures data consistency for orders and payments
   - Eliminates race conditions and data corruption risks

2. **Excellent JSON/JSONB Support:** Best-in-class for semi-structured data
   - Store user preferences without schema migrations
   - Query JSON fields with SQL syntax
   - Indexes on JSON fields for performance

3. **Advanced Query Capabilities:**
   - Window functions for analytics
   - CTEs (Common Table Expressions) for complex queries
   - Full-text search built-in
   - Array and range types for specialized use cases

4. **Rich Extension Ecosystem:**
   - PostGIS for geospatial data (future maps feature)
   - pg_trgm for fuzzy text search
   - timescaledb for time-series optimization (if needed)
   - pg_stat_statements for query performance analysis

5. **Mature and Stable:** 30+ years of development
   - Battle-tested at scale (used by Instagram, Spotify, Reddit)
   - Excellent documentation and community
   - Regular releases with backward compatibility

6. **Strong Performance:**
   - Handles our workload (10K QPS) with headroom
   - Efficient indexing (B-tree, Hash, GiST, GIN)
   - Query optimizer handles complex queries well

7. **Operational Excellence:**
   - AWS RDS handles backups, patching, replication
   - Point-in-time recovery up to 35 days
   - Multi-AZ failover in <60 seconds
   - Read replicas for scaling reads

### Negative

1. **Vertical Scaling Limitations:** Single-server architecture
   - Cannot horizontally scale writes without sharding
   - Eventually will hit limits of largest instance size
   - **Mitigation:** RDS supports instances up to 128 vCPUs, sufficient for 5+ years. Can migrate to CockroachDB if needed.

2. **Higher Resource Usage:** More memory and CPU than MySQL
   - PostgreSQL typically uses 20-30% more RAM than MySQL
   - Estimated additional cost: $500/month per service initially
   - **Mitigation:** Cost justified by developer productivity and feature richness

3. **Replication Complexity:** Async replication can lag
   - Read replicas can be behind master during high write loads
   - **Mitigation:** Use synchronous replication for critical reads, or read from master

4. **Learning Curve for MySQL Experts:** Team needs to learn PostgreSQL differences
   - Different tooling (psql vs mysql CLI)
   - Different optimization techniques
   - Different quirks and edge cases
   - **Mitigation:** Training sessions scheduled, documentation provided, pair programming

5. **Migration Effort:** Existing MySQL databases need migration
   - Requires testing and validation
   - Potential downtime during cutover
   - **Mitigation:** Use AWS DMS (Database Migration Service) for minimal downtime migration

### Neutral

1. **AWS RDS Vendor Lock:** Tied to AWS RDS features
   - Can run PostgreSQL elsewhere if needed
   - Multi-cloud strategy still possible

2. **Connection Pooling Required:** PostgreSQL uses one process per connection
   - Must use PgBouncer or similar
   - Additional operational component

## Implementation Notes

### Database Naming Convention
```
service_name_environment
Examples:
- user_service_production
- order_service_staging
- product_service_development
```

### Instance Sizing (Production)
- **Initial:** db.r6g.xlarge (4 vCPUs, 32 GB RAM)
- **Read Replica:** 1 read replica in same AZ
- **Storage:** 500 GB GP3 SSD (3000 IOPS provisioned)
- **Auto-scaling:** Enable storage auto-scaling up to 2 TB

### Configuration Optimizations
```sql
-- Connection settings
max_connections = 200  -- PgBouncer handles pooling
shared_buffers = 8GB   -- 25% of RAM
work_mem = 32MB        -- For sorting/hashing
maintenance_work_mem = 1GB

-- Query optimization
effective_cache_size = 24GB  -- 75% of RAM
random_page_cost = 1.1       -- SSD storage
effective_io_concurrency = 200

-- Write-ahead log
wal_buffers = 16MB
checkpoint_timeout = 10min
checkpoint_completion_target = 0.9

-- Monitoring
shared_preload_libraries = 'pg_stat_statements'
track_activity_query_size = 2048
```

### Backup Strategy
- Automated daily backups at 3 AM UTC
- Retention: 30 days
- Point-in-time recovery enabled
- Manual snapshots before major deployments
- Quarterly disaster recovery drills

### Security
- Encryption at rest (AWS KMS)
- Encryption in transit (SSL/TLS required)
- Network isolation (private subnets only)
- Security groups restrict access to application servers
- Secrets Manager for database credentials
- IAM authentication for admin access

### Migration Plan
1. **Phase 1:** New services use PostgreSQL from day one
2. **Phase 2:** Migrate User Service (least complex)
3. **Phase 3:** Migrate Product Service
4. **Phase 4:** Migrate Order Service (most complex)
5. **Phase 5:** Decommission MySQL instances

### Monitoring & Alerting
- **Metrics to Monitor:**
  - Connection count (alert if > 80%)
  - Replication lag (alert if > 10 seconds)
  - Disk space (alert if > 80%)
  - Slow queries (alert if > 1 second)
  - Cache hit ratio (alert if < 95%)

- **Tools:**
  - CloudWatch for infrastructure metrics
  - pg_stat_statements for query analysis
  - Datadog for centralized monitoring
  - PagerDuty for critical alerts

## Success Metrics

After 6 months, evaluate success based on:
- **Performance:** 95th percentile query time < 50ms ✓
- **Availability:** 99.95% uptime (max 4.5 hours downtime/year) ✓
- **Reliability:** Zero data loss incidents ✓
- **Team Productivity:** Developers comfortable with PostgreSQL ✓
- **Cost:** Within 30% of budget projections ✓

## References

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Use The Index, Luke (SQL Performance)](https://use-the-index-luke.com/)
- [AWS RDS PostgreSQL Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)
- [PostgreSQL at Scale (Blog Series)](https://www.citusdata.com/blog/)
- [ADR-0001: Use Microservices Architecture](0001-use-microservices-architecture.md) - Context for database-per-service pattern

---

**Last Updated:** 2025-01-20
**Superseded By:** N/A
**Next Review:** 2026-01-20 (annual review)
