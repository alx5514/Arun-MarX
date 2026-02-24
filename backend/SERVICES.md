# MarX Platform - Backend Services Documentation

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Technology:** Spring Boot 3.2.2, Java 17, Maven

---

## Overview

The MarX backend consists of 10 microservices built with Spring Boot, each responsible for a specific domain in the private equity and alternative investments lifecycle. All services follow a consistent architecture pattern and communicate via REST APIs and Kafka events.

---

## Service Inventory

### 1. API Gateway (Port 8080)

**Purpose**: Entry point for all client requests, routing, cross-cutting concerns

**Technology Stack**:
- Spring Cloud Gateway
- Spring Cloud LoadBalancer
- Resilience4j

**Key Responsibilities**:
- Request routing to appropriate microservices
- Load balancing across service instances
- CORS configuration
- Rate limiting
- Request/response logging
- Authentication token validation (JWT)
- Circuit breaker implementation

**Configuration**:
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: catalog-service
          uri: lb://CATALOG-SERVICE
          predicates:
            - Path=/api/catalog/**
          filters:
            - StripPrefix=1
```

**Health Check**: `GET http://localhost:8080/actuator/health`

---

### 2. Catalog Service (Port 8081)

**Purpose**: Fund and investment product catalog management

**Domain Model**:
- `Fund`: Core fund entities
- `ShareClass`: Different share classes per fund
- `Strategy`: Investment strategies
- `Geography`: Geographic focus areas

**Key APIs**:
- `GET /funds` - List all funds
- `GET /funds/{id}` - Get fund details
- `POST /funds` - Create new fund
- `PUT /funds/{id}` - Update fund
- `GET /funds/{id}/share-classes` - Get share classes

**Database Tables**:
- `funds`
- `share_classes`
- `strategies`
- `geographies`

**Kafka Events Published**:
- `fund.created`
- `fund.updated`
- `fund.closed`
- `shareclass.created`

**Business Logic**:
- Fund lifecycle management (Draft → Active → Closed)
- Share class configuration
- Minimum investment validation
- Currency conversion support

---

### 3. Onboarding Service (Port 8082)

**Purpose**: Investor KYC/AML onboarding and document management

**Domain Model**:
- `OnboardingCase`: Master case record
- `KycDocument`: KYC documentation
- `AmlCheck`: AML screening results
- `Questionnaire`: Investor questionnaires

**Key APIs**:
- `GET /onboarding` - List all cases
- `GET /onboarding/{id}` - Get case details
- `POST /onboarding` - Create new case
- `PUT /onboarding/{id}/status` - Update status
- `POST /onboarding/{id}/documents` - Upload documents
- `POST /onboarding/{id}/aml-check` - Run AML check

**Database Tables**:
- `onboarding_cases`
- `kyc_documents`
- `aml_checks`
- `questionnaire_responses`

**Kafka Events Published**:
- `onboarding.case.created`
- `onboarding.case.approved`
- `onboarding.case.rejected`
- `onboarding.document.uploaded`
- `aml.check.completed`

**Integrations**:
- Document storage (MinIO)
- AML screening providers (Refinitiv, ComplyAdvantage)
- Identity verification (Onfido, Jumio)

**Workflows**:
1. **New Investor Onboarding**:
   - Submit application
   - Upload identity documents
   - Complete questionnaire
   - AML screening
   - Manual review
   - Approval/Rejection
   - Account creation

---

### 4. Subscriptions Service (Port 8083)

**Purpose**: Investor subscriptions and commitment management

**Domain Model**:
- `Subscription`: Investor commitment to a fund
- `Investor`: Investor entity
- `Commitment`: Capital commitment
- `DrawdownSchedule`: Expected drawdown schedule

**Key APIs**:
- `GET /subscriptions` - List all subscriptions
- `GET /subscriptions/investor/{investorId}` - Get investor subscriptions
- `GET /subscriptions/fund/{fundId}` - Get fund subscriptions
- `POST /subscriptions` - Create subscription
- `PUT /subscriptions/{id}` - Update subscription
- `GET /subscriptions/investors/all` - Get all investors

**Database Tables**:
- `subscriptions`
- `investors`
- `commitments`
- `drawdown_schedules`

**Kafka Events Published**:
- `subscription.created`
- `subscription.confirmed`
- `subscription.cancelled`
- `commitment.increased`
- `commitment.decreased`

**Business Logic**:
- Commitment amount validation
- Minimum investment checks
- Accredited investor verification
- Subscription period validation
- Capital call eligibility

---

### 5. FundOps Service (Port 8084)

**Purpose**: Fund operations including capital calls, distributions, and investor transactions

**Domain Model**:
- `CapitalCall`: Capital call notices
- `Distribution`: Distributions to investors
- `Transaction`: All investor transactions
- `WireInstruction`: Banking instructions

**Key APIs**:
- `GET /capital-calls/all` - List all capital calls
- `GET /capital-calls/investor/{id}` - Get investor capital calls
- `GET /capital-calls/pending` - Get pending calls
- `POST /capital-calls` - Create capital call
- `PUT /capital-calls/{id}/status` - Update status
- `GET /distributions/investor/{id}` - Get distributions
- `POST /distributions` - Create distribution

**Database Tables**:
- `capital_calls`
- `capital_call_notices`
- `distributions`
- `transactions`
- `wire_instructions`

**Kafka Events Published**:
- `capitalcall.created`
- `capitalcall.sent`
- `capitalcall.paid`
- `capitalcall.overdue`
- `distribution.created`
- `distribution.processed`

**Business Logic**:
- Pro-rata capital call calculation
- Late payment fees
- Distribution waterfall integration
- Wire transfer validation
- Currency conversion

**Workflows**:
1. **Capital Call Process**:
   - GP initiates capital call
   - System calculates pro-rata amounts
   - Notices generated and sent
   - Payment tracking
   - Overdue handling
   - Receipt reconciliation

---

### 6. Waterfall Service (Port 8085)

**Purpose**: Distribution waterfall calculations and carried interest

**Domain Model**:
- `WaterfallStructure`: Waterfall tiers and thresholds
- `Distribution`: Distribution events
- `CarriedInterest`: GP carry calculations
- `HurdleRate`: Preferred returns

**Key APIs**:
- `GET /waterfall/{fundId}` - Get fund waterfall structure
- `POST /waterfall/calculate` - Calculate distributions
- `GET /carried-interest/{fundId}` - Get carry calculations
- `POST /waterfall/structure` - Define waterfall structure

**Database Tables**:
- `waterfall_structures`
- `waterfall_tiers`
- `distribution_allocations`
- `carried_interest_calculations`

**Kafka Events Published**:
- `waterfall.calculated`
- `carry.calculated`
- `distribution.allocated`

**Business Logic**:
- American vs. European waterfall
- Hurdle rate calculations (simple, compounded)
- Catch-up provisions
- Clawback calculations
- Tax withholding

**Calculation Formulas**:
- **Return of Capital**: 100% to LPs until capital returned
- **Preferred Return**: 8% annual hurdle to LPs
- **Catch-up**: 100% to GP until 20% carry achieved
- **Remaining**: 80% LP / 20% GP (carried interest)

---

### 7. NAV Service (Port 8086)

**Purpose**: Net Asset Value calculations, pricing, and accounting

**Domain Model**:
- `NavEntry`: NAV calculation record
- `ValuationInput`: Portfolio company valuations
- `AccountingEntry`: General ledger entries
- `NavSchedule`: NAV calculation schedule

**Key APIs**:
- `GET /nav/all` - List all NAV entries
- `GET /nav/pending` - Get pending NAVs
- `GET /nav/fund/{fundId}` - Get fund NAVs
- `POST /nav` - Create NAV entry
- `PUT /nav/{id}/approve` - Approve NAV
- `POST /nav/calculate` - Calculate NAV

**Database Tables**:
- `nav_entries`
- `valuation_inputs`
- `accounting_entries`
- `nav_schedules`

**Kafka Events Published**:
- `nav.draft.created`
- `nav.calculated`
- `nav.approved`
- `nav.published`

**Business Logic**:
- Fair value calculations
- Mark-to-market pricing
- Unrealized gains/losses
- Management fee accruals
- Expense allocations

**NAV Formula**:
```
NAV = Assets - Liabilities
    = (Cash + Investments + Accrued Income) - (Payables + Accrued Expenses)
NAV per Share = NAV / Total Shares Outstanding
```

---

### 8. Compliance Service (Port 8087)

**Purpose**: Regulatory compliance monitoring and exception management

**Domain Model**:
- `ComplianceException`: Compliance violations
- `ComplianceRule`: Rule definitions
- `AuditLog`: Audit trail
- `RegulatoryReport`: Periodic reports

**Key APIs**:
- `GET /compliance/exceptions` - List all exceptions
- `GET /compliance/exceptions/{id}` - Get exception details
- `POST /compliance/exceptions/{id}/resolve` - Resolve exception
- `GET /compliance/rules` - Get active rules
- `POST /compliance/audit` - Log audit event

**Database Tables**:
- `compliance_exceptions`
- `compliance_rules`
- `audit_logs`
- `regulatory_reports`

**Kafka Events Published**:
- `compliance.exception.created`
- `compliance.exception.resolved`
- `audit.event.logged`
- `regulatory.report.submitted`

**Compliance Checks**:
- **Concentration Limits**: Max 20% in single investment
- **Accredited Investor**: SEC Regulation D verification
- **AML Screening**: OFAC, sanctions lists
- **Know Your Customer**: Identity verification
- **Leverage Limits**: Max fund leverage ratios
- **Diversification**: Industry/geography limits

**Regulations Supported**:
- SEC Investment Advisers Act
- Investment Company Act 1940
- ERISA compliance
- AIFMD (Europe)
- MiFID II (Europe)

---

### 9. Reporting Service (Port 8088)

**Purpose**: Report generation, analytics, and data exports

**Domain Model**:
- `Report`: Report metadata
- `ReportTemplate`: Report templates
- `ReportSchedule`: Scheduled reports
- `DataExport`: Bulk data exports

**Key APIs**:
- `GET /reports` - List all reports
- `GET /reports/{id}` - Get report
- `POST /reports/generate` - Generate report
- `GET /reports/templates` - List templates
- `POST /reports/schedule` - Schedule recurring report

**Database Tables**:
- `reports`
- `report_templates`
- `report_schedules`
- `data_exports`

**Kafka Events Published**:
- `report.generated`
- `report.scheduled`
- `export.completed`

**Report Types**:
- **Investor Statements**: Quarterly holdings, transactions
- **Capital Account Statements**: Contributions, distributions, NAV
- **Performance Reports**: IRR, MOIC, DPI, RVPI, TVPI
- **Tax Reports**: K-1, 1099, Schedule K
- **Regulatory Reports**: Form PF, Form ADV
- **Portfolio Reports**: Company valuations, KPIs

**Export Formats**:
- PDF (investor-facing)
- Excel (detailed analytics)
- CSV (data integration)
- JSON (API exports)

---

### 10. AI Orchestrator (Port 8089)

**Purpose**: AI/ML model orchestration, predictions, and recommendations

**Domain Model**:
- `AiInferenceLog`: ML predictions log
- `AiModel`: Registered models
- `RecommendationEngine`: Personalized recommendations
- `RiskScore`: Risk assessment

**Key APIs**:
- `POST /ai/predict` - Run prediction
- `GET /ai/recommendations/investor/{id}` - Get recommendations
- `POST /ai/risk-score` - Calculate risk score
- `GET /ai/models` - List available models

**Database Tables**:
- `ai_inference_logs`
- `ai_models`
- `recommendations`
- `risk_scores`

**Kafka Events Published**:
- `ai.prediction.completed`
- `ai.recommendation.generated`
- `ai.model.trained`

**ML Use Cases**:
- **Product Recommendations**: Suggest funds based on investor profile
- **Risk Scoring**: Investor risk assessment
- **Fraud Detection**: Anomaly detection in transactions
- **Document Classification**: KYC document categorization
- **Portfolio Optimization**: Asset allocation suggestions
- **Churn Prediction**: Identify at-risk investors

**ML Models**:
- Collaborative Filtering (recommendations)
- Logistic Regression (risk scoring)
- Random Forest (fraud detection)
- NLP - BERT (document classification)

---

## Cross-Cutting Concerns

### Common Dependencies (All Services)

**Spring Boot Starters**:
- `spring-boot-starter-web` - REST APIs
- `spring-boot-starter-data-jpa` - Database access
- `spring-boot-starter-validation` - Input validation
- `spring-boot-starter-actuator` - Monitoring
- `spring-kafka` - Kafka integration

**Database**:
- PostgreSQL JDBC driver
- Flyway (database migrations)
- HikariCP (connection pooling)

**Utilities**:
- Lombok (code generation)
- MapStruct (object mapping)
- Slf4j + Logback (logging)
- Jackson (JSON serialization)

### Configuration Management

**Application Properties** (`application.yml`):
```yaml
spring:
  application:
    name: catalog-service
  datasource:
    url: jdbc:postgresql://localhost:5432/marx_db
    username: ${DB_USER:postgres}
    password: ${DB_PASSWORD:postgres}
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: ${spring.application.name}
```

**Environment Variables**:
- `DB_USER`, `DB_PASSWORD` - Database credentials
- `KAFKA_BOOTSTRAP_SERVERS` - Kafka brokers
- `REDIS_HOST`, `REDIS_PORT` - Redis connection
- `JWT_SECRET` - JWT signing key

### Multi-Tenancy Implementation

**Tenant Context**:
```java
public class TenantContext {
    private static final ThreadLocal<String> TENANT_ID = new ThreadLocal<>();
    
    public static void setTenantId(String tenantId) {
        TENANT_ID.set(tenantId);
    }
    
    public static String getTenantId() {
        return TENANT_ID.get();
    }
}
```

**Filter**:
```java
@Component
public class TenantFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, ...) {
        String tenantId = request.getHeader("X-Tenant-ID");
        TenantContext.setTenantId(tenantId);
        filterChain.doFilter(request, response);
        TenantContext.clear();
    }
}
```

**JPA Integration**:
```java
@Entity
@Table(name = "funds")
@FilterDef(name = "tenantFilter", parameters = @ParamDef(name = "tenantId", type = "string"))
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
public class Fund {
    @Column(name = "tenant_id")
    private String tenantId;
}
```

### Error Handling

**Global Exception Handler**:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(404).body(new ErrorResponse(ex.getMessage()));
    }
    
    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex) {
        return ResponseEntity.status(400).body(new ErrorResponse(ex.getMessage()));
    }
}
```

### Logging

**Structured Logging**:
```java
@Slf4j
public class FundService {
    public Fund createFund(FundDto fundDto) {
        log.info("Creating fund: fundCode={}, tenantId={}", 
                 fundDto.getFundCode(), 
                 TenantContext.getTenantId());
        // business logic
        log.info("Fund created: fundId={}", fund.getId());
        return fund;
    }
}
```

### Testing

**Unit Tests**:
```java
@ExtendWith(MockitoExtension.class)
class FundServiceTest {
    @Mock
    private FundRepository fundRepository;
    
    @InjectMocks
    private FundService fundService;
    
    @Test
    void shouldCreateFund() {
        // test logic
    }
}
```

**Integration Tests**:
```java
@SpringBootTest
@AutoConfigureTestDatabase
class FundControllerIntegrationTest {
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void shouldGetFunds() throws Exception {
        mockMvc.perform(get("/funds"))
               .andExpect(status().isOk());
    }
}
```

---

## Build & Deployment

### Build Process

**Maven Commands**:
```bash
# Clean build
mvn clean install

# Skip tests
mvn clean install -DskipTests

# Run specific service
cd catalog-service && mvn spring-boot:run

# Build Docker image
mvn spring-boot:build-image
```

**Maven Structure**:
```
backend/
├── pom.xml (parent)
├── shared-lib/ (common utilities)
├── api-gateway/
├── catalog-service/
├── onboarding-service/
└── ...
```

### Running Services

**Start All Services**:
```bash
./start-backend.sh
```

**Stop All Services**:
```bash
./stop-backend.sh
```

**Individual Service**:
```bash
cd backend/catalog-service
mvn spring-boot:run
```

---

## Monitoring & Operations

### Health Checks

**Actuator Endpoints**:
- `/actuator/health` - Overall health status
- `/actuator/info` - Application info
- `/actuator/metrics` - Metrics
- `/actuator/prometheus` - Prometheus metrics

### Metrics

**Key Metrics**:
- `http.server.requests` - HTTP request count/duration
- `jvm.memory.used` - JVM memory usage
- `database.connections.active` - DB connections
- `kafka.consumer.lag` - Kafka consumer lag

### Logging

**Log Locations**:
- Development: Console output
- Production: `/var/log/marx/{service-name}.log`
- Centralized: Elasticsearch (via Logstash)

---

## Troubleshooting

### Common Issues

**Service won't start**:
- Check database connectivity
- Verify Kafka is running
- Check port conflicts
- Review application logs

**Database connection errors**:
- Verify credentials in `application.yml`
- Check PostgreSQL is running: `docker ps | grep postgres`
- Test connection: `psql -h localhost -U postgres -d marx_db`

**Kafka errors**:
- Verify Kafka is running: `docker ps | grep kafka`
- Check topics exist: `kafka-topics.sh --list --bootstrap-server localhost:9092`

---

## API Standards

### Request/Response Format

**Success Response**:
```json
{
  "id": "uuid",
  "fundCode": "PE001",
  "fundName": "Growth Equity Fund I",
  "status": "ACTIVE"
}
```

**Error Response**:
```json
{
  "timestamp": "2026-02-24T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Fund code already exists",
  "path": "/api/catalog/funds"
}
```

### HTTP Status Codes

- `200 OK` - Successful GET/PUT
- `201 Created` - Successful POST
- `204 No Content` - Successful DELETE
- `400 Bad Request` - Validation error
- `401 Unauthorized` - Missing/invalid auth
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `409 Conflict` - Duplicate resource
- `500 Internal Server Error` - Server error

---

## References

- [API Documentation](../api/README.md)
- [Database Schema](../../database/SCHEMA.md)
- [Kafka Topics](../../infrastructure/kafka/topics.md)
- [Development Guide](../guides/DEVELOPMENT.md)

---

**Document Owner**: ArunL  
**Last Updated**: February 24, 2026
