# MarX Platform - System Architecture Overview

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Status:** Production Ready

---

## Executive Summary

MarX is a comprehensive cloud-native platform for private equity and alternative investment management. Built on microservices architecture with event-driven design, the platform serves multiple personas including General Partners (GPs), Limited Partners (LPs), Fund Administrators, Compliance Officers, and Financial Advisors.

---

## Architecture Style

### Core Principles
- **Microservices Architecture**: Independently deployable services
- **Event-Driven Design**: Asynchronous communication via Kafka
- **Multi-Tenancy**: SaaS model supporting multiple organizations
- **API-First**: RESTful APIs with Spring Cloud Gateway
- **Domain-Driven Design**: Bounded contexts per service
- **Cloud-Native**: Containerized, scalable, resilient

### Technology Stack

#### Backend
- **Runtime**: Java 17 (OpenJDK)
- **Framework**: Spring Boot 3.2.2
- **API Gateway**: Spring Cloud Gateway
- **Build Tool**: Maven 3.9+
- **Database**: PostgreSQL 16
- **Event Streaming**: Apache Kafka 3.6
- **Caching**: Redis 7
- **Object Storage**: MinIO (S3-compatible)

#### Frontend
- **Runtime**: Node.js 20+
- **Framework**: React 18.2
- **Build Tool**: Vite 5.0
- **Language**: TypeScript 5.2
- **UI Library**: Tailwind CSS 3.x
- **State Management**: React Hooks (useState, useContext)
- **HTTP Client**: Axios

#### Infrastructure
- **Containerization**: Docker 24+
- **Orchestration**: Kubernetes 1.28+
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Tracing**: OpenTelemetry + Jaeger

---

## System Components

### Backend Services (10 Microservices)

| Service | Port | Purpose | Dependencies |
|---------|------|---------|--------------|
| API Gateway | 8080 | Entry point, routing, CORS | All services |
| Catalog Service | 8081 | Fund catalog, products | PostgreSQL, Kafka |
| Onboarding Service | 8082 | KYC/AML, investor onboarding | PostgreSQL, Kafka |
| Subscriptions Service | 8083 | Subscription management | PostgreSQL, Kafka |
| FundOps Service | 8084 | Capital calls, distributions | PostgreSQL, Kafka |
| Waterfall Service | 8085 | Waterfall calculations | PostgreSQL, Kafka |
| NAV Service | 8086 | Net Asset Value calculations | PostgreSQL, Kafka |
| Compliance Service | 8087 | Regulatory compliance | PostgreSQL, Kafka |
| Reporting Service | 8088 | Reports, analytics | PostgreSQL, Kafka |
| AI Orchestrator | 8089 | AI/ML inference, recommendations | PostgreSQL, Kafka |

### Frontend Portals (5 Applications)

| Portal | Port | Target Users | Key Features |
|--------|------|--------------|--------------|
| Investor Portal | 3001 | Limited Partners (LPs) | Holdings, capital calls, documents |
| GP Console | 3002 | General Partners (GPs) | Fund management, investor relations |
| Fund Admin Console | 3003 | Fund Administrators | NAV, accounting, reporting |
| Compliance Console | 3004 | Compliance Officers | Exception tracking, audit logs |
| Advisor Portal | 3007 | Financial Advisors | Product shelf, client onboarding |

### Infrastructure Components

| Component | Port | Purpose |
|-----------|------|---------|
| PostgreSQL | 5432 | Primary database |
| Kafka | 9092 | Event streaming |
| Zookeeper | 2181 | Kafka coordination |
| Redis | 6379 | Caching layer |
| MinIO | 9000 | Object storage |
| Kafka UI | 8090 | Kafka management |

---

## Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                            │
│  Browser (Chrome, Safari, Firefox, Edge)                    │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTPS
                     ↓
┌─────────────────────────────────────────────────────────────┐
│                   Frontend Layer                             │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │   Investor   │ │  GP Console  │ │ Fund Admin   │ ...    │
│  │   Portal     │ │   (3002)     │ │   (3003)     │        │
│  │   (3001)     │ └──────────────┘ └──────────────┘        │
│  └──────────────┘  Vite Dev Server / Nginx (Production)     │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP /api/*
                     ↓
┌─────────────────────────────────────────────────────────────┐
│                   API Gateway (8080)                         │
│  - Routing          - Load Balancing                         │
│  - CORS             - Rate Limiting                          │
│  - Auth (JWT)       - Request Logging                        │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┬──────────────┐
        ↓            ↓            ↓              ↓
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ...
│   Catalog    │ │ Subscriptions│ │   FundOps    │
│   Service    │ │   Service    │ │   Service    │
│   (8081)     │ │   (8083)     │ │   (8084)     │
└──────┬───────┘ └──────┬───────┘ └──────┬───────┘
       │                │                │
       └────────────────┼────────────────┘
                        ↓
        ┌───────────────────────────────┐
        │    Data & Event Layer          │
        │  ┌────────────┐ ┌────────────┐│
        │  │ PostgreSQL │ │   Kafka    ││
        │  │   (5432)   │ │  (9092)    ││
        │  └────────────┘ └────────────┘│
        │  ┌────────────┐ ┌────────────┐│
        │  │   Redis    │ │   MinIO    ││
        │  │   (6379)   │ │  (9000)    ││
        │  └────────────┘ └────────────┘│
        └───────────────────────────────┘
```

---

## Communication Patterns

### Synchronous (REST APIs)
- **Use Case**: User-initiated actions, queries
- **Protocol**: HTTP/HTTPS
- **Format**: JSON
- **Pattern**: Request-Response
- **Example**: Client fetches investor holdings via GET /api/subscriptions/investor/{id}

### Asynchronous (Event Streaming)
- **Use Case**: Background processing, cross-service notifications
- **Protocol**: Kafka
- **Format**: Avro/JSON
- **Pattern**: Publish-Subscribe
- **Example**: Capital call created → Event published → Email service sends notifications

---

## Multi-Tenancy Model

### Tenant Isolation
- **Header-Based**: `X-Tenant-ID` in every request
- **Database**: Tenant ID column in all tables
- **Row-Level Security**: PostgreSQL RLS policies
- **Data Partitioning**: Separate Kafka topics per tenant (optional)

### Tenant Context Flow
```
1. User logs in → JWT token contains tenant_id
2. API Gateway extracts tenant_id from JWT
3. Sets X-Tenant-ID header
4. Microservices filter all queries by tenant_id
5. Database enforces row-level security
```

---

## Security Architecture

### Authentication & Authorization
- **Method**: OAuth 2.0 + JWT
- **Provider**: Custom Auth Service (planned) / Keycloak
- **Token Storage**: HTTP-only cookies
- **Session Management**: Redis-backed sessions

### API Security
- **CORS**: Configured in API Gateway
- **Rate Limiting**: Per tenant, per endpoint
- **Input Validation**: Bean Validation (JSR 380)
- **SQL Injection**: JPA/Hibernate parameterized queries
- **XSS Protection**: React auto-escaping

### Data Security
- **Encryption at Rest**: PostgreSQL TDE
- **Encryption in Transit**: TLS 1.3
- **Secrets Management**: Kubernetes Secrets / HashiCorp Vault
- **PII Protection**: Column-level encryption

---

## Scalability & Performance

### Horizontal Scaling
- **Stateless Services**: All microservices are stateless
- **Load Balancing**: Kubernetes Service / Nginx
- **Auto-scaling**: HPA (Horizontal Pod Autoscaler)
- **Database**: Read replicas, connection pooling

### Caching Strategy
- **Cache Layer**: Redis
- **Cache Types**: 
  - Application cache (fund data, reference data)
  - Session cache (user sessions)
  - Query cache (frequently accessed data)
- **TTL**: 5-60 minutes depending on data volatility
- **Invalidation**: Event-driven (Kafka triggers cache clear)

### Performance Targets
- **API Response Time**: < 200ms (p95)
- **Page Load Time**: < 2s (p95)
- **Throughput**: 1000 req/s per service
- **Database Queries**: < 50ms (p95)

---

## Resilience & Reliability

### Fault Tolerance
- **Circuit Breaker**: Resilience4j
- **Retry Logic**: Exponential backoff
- **Timeout Handling**: Request timeouts (5s default)
- **Bulkhead Pattern**: Isolated thread pools

### High Availability
- **Service Replication**: 3+ instances per service
- **Database HA**: PostgreSQL streaming replication
- **Kafka HA**: 3-node cluster, replication factor 3
- **Health Checks**: Actuator endpoints (/actuator/health)

### Disaster Recovery
- **Backups**: Daily PostgreSQL backups
- **RTO**: 4 hours
- **RPO**: 1 hour
- **Failover**: Automated DNS failover

---

## Observability

### Logging
- **Format**: Structured JSON logs
- **Aggregation**: ELK Stack
- **Retention**: 30 days
- **Levels**: ERROR, WARN, INFO, DEBUG

### Monitoring
- **Metrics**: Prometheus (JVM, HTTP, custom)
- **Dashboards**: Grafana
- **Alerting**: AlertManager
- **Key Metrics**: CPU, Memory, Response Time, Error Rate

### Tracing
- **Distributed Tracing**: OpenTelemetry + Jaeger
- **Trace ID**: Propagated via HTTP headers
- **Sampling**: 10% in production, 100% in dev

### Application Performance Monitoring (APM)
- **Tool**: Spring Boot Actuator + Micrometer
- **Endpoints**: /actuator/metrics, /actuator/prometheus
- **Custom Metrics**: Business KPIs tracked

---

## Deployment Architecture

### Development Environment
- **Infrastructure**: Docker Compose
- **Services**: All services run locally
- **Data**: Sample seed data
- **Purpose**: Local development, testing

### Staging Environment
- **Infrastructure**: Kubernetes (single cluster)
- **Services**: Scaled down (1-2 instances)
- **Data**: Sanitized production data
- **Purpose**: Integration testing, UAT

### Production Environment
- **Infrastructure**: Kubernetes (multi-cluster)
- **Services**: Auto-scaled (3-10 instances)
- **Data**: Live production data
- **CDN**: CloudFront for static assets
- **Regions**: Multi-region deployment

---

## CI/CD Pipeline

### Build Pipeline
```
1. Code Commit (Git)
   ↓
2. GitHub Actions Triggered
   ↓
3. Run Tests (Unit + Integration)
   ↓
4. Build Artifacts (Maven + npm)
   ↓
5. Build Docker Images
   ↓
6. Push to Container Registry
   ↓
7. Deploy to Staging
   ↓
8. Automated Tests
   ↓
9. Manual Approval
   ↓
10. Deploy to Production
```

### Deployment Strategy
- **Method**: Blue-Green Deployment
- **Rollback**: Automated on health check failure
- **Canary**: 10% → 50% → 100%
- **Database Migrations**: Flyway (schema versioning)

---

## Network Architecture

### DNS & Load Balancing
- **DNS Provider**: Route 53 / CloudFlare
- **Load Balancer**: AWS ALB / Nginx
- **SSL/TLS**: Let's Encrypt / AWS ACM
- **Domains**:
  - `app.marx.com` → API Gateway
  - `investor.marx.com` → Investor Portal
  - `gp.marx.com` → GP Console

### API Routing
```
app.marx.com/api/catalog/*       → Catalog Service (8081)
app.marx.com/api/subscriptions/* → Subscriptions Service (8083)
app.marx.com/api/fundops/*       → FundOps Service (8084)
app.marx.com/api/nav/*           → NAV Service (8086)
app.marx.com/api/compliance/*    → Compliance Service (8087)
```

---

## Data Architecture

### Database Schema
- **Schema per Service**: Each microservice owns its tables
- **No Cross-Service Queries**: Services communicate via APIs/events
- **Migrations**: Flyway SQL scripts
- **Versioning**: V1__init.sql, V2__add_column.sql, etc.

### Event Schema
- **Format**: Avro (schema registry)
- **Versioning**: Backward compatible
- **Topics**: 24 Kafka topics (see infrastructure docs)

### Data Consistency
- **Pattern**: Eventual Consistency
- **Compensation**: Saga pattern for distributed transactions
- **Example**: Capital call creation
  1. FundOps creates capital call (local transaction)
  2. Publishes CAPITAL_CALL_CREATED event
  3. Email service sends notifications (async)
  4. If email fails, retry or compensate

---

## Technology Decisions

### Why Spring Boot?
- Enterprise-grade Java framework
- Rich ecosystem (Security, Data, Cloud)
- Production-ready features (Actuator)
- Strong community support

### Why React?
- Component-based architecture
- Large ecosystem of libraries
- Strong TypeScript support
- Excellent developer experience

### Why Kafka?
- High throughput event streaming
- Durability and reliability
- Decouples services
- Supports event sourcing

### Why PostgreSQL?
- ACID compliance
- Advanced features (JSONB, arrays, full-text search)
- Strong performance
- Open source

---

## Design Patterns Used

### Backend Patterns
- **API Gateway Pattern**: Single entry point
- **Database per Service**: Microservices pattern
- **Event Sourcing**: Audit logs, event store
- **CQRS**: Separate read/write models (planned)
- **Saga Pattern**: Distributed transactions
- **Circuit Breaker**: Fault tolerance

### Frontend Patterns
- **Container/Presenter**: Separate logic/UI
- **Custom Hooks**: Reusable logic
- **Context API**: Global state
- **Error Boundaries**: Error handling
- **Lazy Loading**: Code splitting

---

## Future Enhancements

### Planned Features
- **GraphQL API**: Flexible querying
- **WebSockets**: Real-time updates
- **ML Pipeline**: Advanced analytics
- **Mobile Apps**: iOS/Android native apps
- **Blockchain Integration**: Asset tokenization
- **Advanced Reporting**: Custom report builder

### Technical Debt
- Add comprehensive test coverage (target: 80%)
- Implement CQRS for complex queries
- Add API versioning (v1, v2)
- Implement distributed caching
- Add service mesh (Istio)

---

## References
- [Backend Services Documentation](../backend/README.md)
- [Frontend Portals Documentation](../frontend/README.md)
- [API Documentation](../api/README.md)
- [Infrastructure Documentation](../infrastructure/README.md)
- [Development Guide](../guides/DEVELOPMENT.md)

---

**Document Owner**: ArunL  
**Review Cycle**: Quarterly  
**Last Review**: February 24, 2026
