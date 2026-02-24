# MarX Platform - Infrastructure Documentation

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Infrastructure**: Docker, Kubernetes, PostgreSQL, Kafka

---

## Overview

The MarX platform runs on a cloud-native infrastructure stack using containerization, orchestration, and managed services for scalability, reliability, and operational excellence.

---

## Infrastructure Components

### 1. Docker Containers

All services run in Docker containers for consistency across environments.

**Container Registry**:
- Development: Local Docker
- Staging/Production: AWS ECR / Docker Hub

**Base Images**:
- Backend Services: `openjdk:17-slim`
- Frontend Portals: `node:20-alpine` (build), `nginx:alpine` (runtime)
- Infrastructure: Official images (postgres:16, confluentinc/cp-kafka:7.5.0)

---

### 2. Docker Compose (Development)

**File**: `infrastructure/docker/docker-compose.yml`

**Services Defined**:

#### PostgreSQL Database
```yaml
postgres:
  image: postgres:16
  container_name: marx-postgres
  ports:
    - "5432:5432"
  environment:
    POSTGRES_DB: marx_db
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: postgres
  volumes:
    - postgres-data:/var/lib/postgresql/data
    - ./init-databases.sql:/docker-entrypoint-initdb.d/init.sql
  networks:
    - marx-network
```

**Configuration**:
- Port: 5432
- Database: marx_db
- User: postgres
- Password: postgres (development only)
- Persistent Volume: postgres-data

**Initialization Script**: `init-databases.sql`
- Creates database schema
- Sets up multi-tenant tables
- Inserts seed data

---

#### Apache Kafka
```yaml
kafka:
  image: confluentinc/cp-kafka:7.5.0
  container_name: marx-kafka
  ports:
    - "9092:9092"
  environment:
    KAFKA_BROKER_ID: 1
    KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
    KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
  depends_on:
    - zookeeper
  networks:
    - marx-network
```

**Configuration**:
- Port: 9092
- Broker ID: 1
- Replication Factor: 1 (dev), 3 (prod)

---

#### Zookeeper
```yaml
zookeeper:
  image: confluentinc/cp-zookeeper:7.5.0
  container_name: marx-zookeeper
  ports:
    - "2181:2181"
  environment:
    ZOOKEEPER_CLIENT_PORT: 2181
    ZOOKEEPER_TICK_TIME: 2000
  networks:
    - marx-network
```

**Configuration**:
- Port: 2181
- Tick Time: 2000ms

---

#### Redis Cache
```yaml
redis:
  image: redis:7-alpine
  container_name: marx-redis
  ports:
    - "6379:6379"
  volumes:
    - redis-data:/data
  networks:
    - marx-network
```

**Configuration**:
- Port: 6379
- Persistence: RDB snapshots
- Memory Limit: 256MB (dev), 2GB (prod)

---

#### MinIO Object Storage
```yaml
minio:
  image: minio/minio:latest
  container_name: marx-minio
  ports:
    - "9000:9000"
    - "9001:9001"
  environment:
    MINIO_ROOT_USER: minioadmin
    MINIO_ROOT_PASSWORD: minioadmin
  command: server /data --console-address ":9001"
  volumes:
    - minio-data:/data
  networks:
    - marx-network
```

**Configuration**:
- API Port: 9000
- Console Port: 9001
- Access Key: minioadmin
- Secret Key: minioadmin

**Buckets**:
- `marx-documents` - KYC/AML documents
- `marx-reports` - Generated reports
- `marx-backups` - Database backups

---

#### Kafka UI
```yaml
kafka-ui:
  image: provectuslabs/kafka-ui:latest
  container_name: marx-kafka-ui
  ports:
    - "8090:8080"
  environment:
    KAFKA_CLUSTERS_0_NAME: local
    KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    KAFKA_CLUSTERS_0_ZOOKEEPER: zookeeper:2181
  depends_on:
    - kafka
  networks:
    - marx-network
```

**Configuration**:
- Port: 8090
- Access: http://localhost:8090

---

### Starting Infrastructure

**Commands**:
```bash
# Start all infrastructure services
cd infrastructure/docker
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f kafka

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

---

## Kafka Topics

**File**: `infrastructure/kafka/topics.md`

### Topic List (24 Topics)

#### Catalog Service Topics
1. **fund.created** - New fund created
2. **fund.updated** - Fund details updated
3. **fund.closed** - Fund closed to new investments
4. **shareclass.created** - New share class added

#### Onboarding Service Topics
5. **onboarding.case.created** - New onboarding case submitted
6. **onboarding.case.approved** - Case approved
7. **onboarding.case.rejected** - Case rejected
8. **onboarding.document.uploaded** - Document uploaded
9. **aml.check.completed** - AML screening completed

#### Subscriptions Service Topics
10. **subscription.created** - New subscription created
11. **subscription.confirmed** - Subscription confirmed by investor
12. **subscription.cancelled** - Subscription cancelled
13. **commitment.changed** - Commitment amount changed

#### FundOps Service Topics
14. **capitalcall.created** - Capital call initiated
15. **capitalcall.sent** - Capital call notices sent
16. **capitalcall.paid** - Capital call payment received
17. **capitalcall.overdue** - Capital call payment overdue
18. **distribution.created** - Distribution initiated
19. **distribution.processed** - Distribution completed

#### NAV Service Topics
20. **nav.calculated** - NAV calculation completed
21. **nav.approved** - NAV approved
22. **nav.published** - NAV published to investors

#### Compliance Service Topics
23. **compliance.exception.created** - Exception detected
24. **compliance.exception.resolved** - Exception resolved

### Topic Configuration

**Default Settings**:
```properties
num.partitions=3
replication.factor=3 (production)
retention.ms=604800000 (7 days)
compression.type=snappy
```

### Creating Topics

**Script**: `infrastructure/kafka/create-topics.sh`

```bash
#!/bin/bash

KAFKA_CONTAINER="marx-kafka"

# Create all topics
docker exec $KAFKA_CONTAINER kafka-topics \
  --create \
  --bootstrap-server localhost:9092 \
  --topic fund.created \
  --partitions 3 \
  --replication-factor 1

# Repeat for all 24 topics...
```

**Run Script**:
```bash
cd infrastructure/kafka
chmod +x create-topics.sh
./create-topics.sh
```

### Viewing Topics

```bash
# List all topics
docker exec marx-kafka kafka-topics \
  --list \
  --bootstrap-server localhost:9092

# Describe topic
docker exec marx-kafka kafka-topics \
  --describe \
  --topic fund.created \
  --bootstrap-server localhost:9092

# Consume messages
docker exec marx-kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic fund.created \
  --from-beginning
```

---

## Database Schema

**File**: `database/SCHEMA.md`

### Schema Organization

**Multi-Tenant Design**:
- All tables include `tenant_id` column
- Row-Level Security (RLS) enforced
- Indexes on `tenant_id` for performance

### Core Tables

#### Funds Table
```sql
CREATE TABLE funds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id VARCHAR(50) NOT NULL,
    fund_code VARCHAR(20) NOT NULL UNIQUE,
    fund_name VARCHAR(255) NOT NULL,
    description TEXT,
    strategy VARCHAR(50) NOT NULL,
    geography VARCHAR(50),
    status VARCHAR(20) NOT NULL,
    inception_date DATE,
    target_size DECIMAL(18,2),
    hard_cap DECIMAL(18,2),
    currency VARCHAR(3) DEFAULT 'USD',
    management_fee DECIMAL(5,2),
    performance_fee DECIMAL(5,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100),
    updated_by VARCHAR(100)
);

CREATE INDEX idx_funds_tenant ON funds(tenant_id);
CREATE INDEX idx_funds_status ON funds(status);
```

#### Investors Table
```sql
CREATE TABLE investors (
    id VARCHAR(50) PRIMARY KEY,
    tenant_id VARCHAR(50) NOT NULL,
    investor_name VARCHAR(255) NOT NULL,
    investor_type VARCHAR(50) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    country_of_residence VARCHAR(50),
    accredited_investor BOOLEAN DEFAULT false,
    status VARCHAR(20) NOT NULL,
    onboarding_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_investors_tenant ON investors(tenant_id);
```

#### Subscriptions Table
```sql
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id VARCHAR(50) NOT NULL,
    investor_id VARCHAR(50) NOT NULL,
    fund_id UUID NOT NULL,
    share_class_id UUID,
    commitment_amount DECIMAL(18,2) NOT NULL,
    called_amount DECIMAL(18,2) DEFAULT 0,
    distributed_amount DECIMAL(18,2) DEFAULT 0,
    status VARCHAR(20) NOT NULL,
    subscription_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (fund_id) REFERENCES funds(id),
    FOREIGN KEY (investor_id) REFERENCES investors(id)
);

CREATE INDEX idx_subscriptions_tenant ON subscriptions(tenant_id);
CREATE INDEX idx_subscriptions_investor ON subscriptions(investor_id);
CREATE INDEX idx_subscriptions_fund ON subscriptions(fund_id);
```

#### Capital Calls Table
```sql
CREATE TABLE capital_calls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id VARCHAR(50) NOT NULL,
    fund_id UUID NOT NULL,
    call_number INTEGER NOT NULL,
    call_date DATE NOT NULL,
    due_date DATE NOT NULL,
    total_amount DECIMAL(18,2) NOT NULL,
    purpose TEXT,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (fund_id) REFERENCES funds(id)
);

CREATE INDEX idx_capital_calls_tenant ON capital_calls(tenant_id);
CREATE INDEX idx_capital_calls_fund ON capital_calls(fund_id);
CREATE INDEX idx_capital_calls_due_date ON capital_calls(due_date);
```

#### NAV Entries Table
```sql
CREATE TABLE nav_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id VARCHAR(50) NOT NULL,
    fund_id UUID NOT NULL,
    nav_date DATE NOT NULL,
    total_assets DECIMAL(18,2) NOT NULL,
    total_liabilities DECIMAL(18,2) NOT NULL,
    total_nav DECIMAL(18,2) NOT NULL,
    nav_per_share DECIMAL(10,4),
    shares_outstanding DECIMAL(18,2),
    status VARCHAR(20) NOT NULL,
    approved_by VARCHAR(100),
    approved_date TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (fund_id) REFERENCES funds(id)
);

CREATE INDEX idx_nav_tenant ON nav_entries(tenant_id);
CREATE INDEX idx_nav_fund ON nav_entries(fund_id);
CREATE INDEX idx_nav_date ON nav_entries(nav_date);
```

### Database Migrations

**Tool**: Flyway

**Migration Files**: `backend/*/src/main/resources/db/migration/`

**Naming Convention**:
- `V1__init.sql` - Initial schema
- `V2__add_investors.sql` - Add investors table
- `V3__add_subscriptions.sql` - Add subscriptions table

**Running Migrations**:
```bash
# Migrations run automatically on service startup
mvn spring-boot:run

# Manual migration
mvn flyway:migrate
```

---

## Kubernetes Deployment

**File**: `infrastructure/kubernetes/deployments.yaml`

### Namespace
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: marx-platform
```

### ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: marx-config
  namespace: marx-platform
data:
  POSTGRES_HOST: "postgres-service"
  KAFKA_BOOTSTRAP_SERVERS: "kafka-service:9092"
  REDIS_HOST: "redis-service"
```

### Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: marx-secrets
  namespace: marx-platform
type: Opaque
data:
  POSTGRES_PASSWORD: cG9zdGdyZXM= # base64 encoded
  JWT_SECRET: c2VjcmV0a2V5 # base64 encoded
```

### Deployment Example (Catalog Service)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog-service
  namespace: marx-platform
spec:
  replicas: 3
  selector:
    matchLabels:
      app: catalog-service
  template:
    metadata:
      labels:
        app: catalog-service
    spec:
      containers:
      - name: catalog-service
        image: marx/catalog-service:latest
        ports:
        - containerPort: 8081
        env:
        - name: SPRING_DATASOURCE_URL
          value: jdbc:postgresql://$(POSTGRES_HOST):5432/marx_db
        - name: SPRING_DATASOURCE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: marx-secrets
              key: POSTGRES_PASSWORD
        - name: SPRING_KAFKA_BOOTSTRAP_SERVERS
          valueFrom:
            configMapKeyRef:
              name: marx-config
              key: KAFKA_BOOTSTRAP_SERVERS
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8081
          initialDelaySeconds: 60
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health
            port: 8081
          initialDelaySeconds: 30
          periodSeconds: 5
```

### Service Example
```yaml
apiVersion: v1
kind: Service
metadata:
  name: catalog-service
  namespace: marx-platform
spec:
  selector:
    app: catalog-service
  ports:
  - protocol: TCP
    port: 8081
    targetPort: 8081
  type: ClusterIP
```

### Ingress (API Gateway)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: marx-ingress
  namespace: marx-platform
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api.marx.com
    secretName: marx-tls
  rules:
  - host: api.marx.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-gateway
            port:
              number: 8080
```

### Horizontal Pod Autoscaler
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: catalog-service-hpa
  namespace: marx-platform
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: catalog-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Deploying to Kubernetes

```bash
# Apply all configurations
kubectl apply -f infrastructure/kubernetes/

# Check deployments
kubectl get deployments -n marx-platform

# Check pods
kubectl get pods -n marx-platform

# View logs
kubectl logs -f deployment/catalog-service -n marx-platform

# Scale deployment
kubectl scale deployment catalog-service --replicas=5 -n marx-platform
```

---

## Monitoring & Observability

### Prometheus

**Deployment**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
data:
  prometheus.yml: |
    scrape_configs:
      - job_name: 'marx-services'
        metrics_path: '/actuator/prometheus'
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_label_app]
            action: keep
            regex: .*-service
```

**Metrics Collected**:
- JVM metrics (heap, threads, GC)
- HTTP request metrics (rate, latency, errors)
- Database connection pool metrics
- Kafka consumer lag
- Custom business metrics

---

### Grafana

**Dashboards**:
- Service Health Dashboard
- API Performance Dashboard
- Database Performance Dashboard
- Kafka Monitoring Dashboard
- Business Metrics Dashboard

**Access**: http://localhost:3000 (dev)

---

### ELK Stack

**Components**:
- **Elasticsearch**: Log storage and search
- **Logstash**: Log aggregation and processing
- **Kibana**: Log visualization

**Log Format**:
```json
{
  "timestamp": "2026-02-24T10:30:00.000Z",
  "level": "INFO",
  "service": "catalog-service",
  "traceId": "abc123",
  "spanId": "def456",
  "tenantId": "demo-tenant",
  "message": "Fund created successfully",
  "fundId": "fund-uuid"
}
```

---

## Backup & Disaster Recovery

### Database Backups

**PostgreSQL Backup Script**:
```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="marx_db_backup_$DATE.sql"

docker exec marx-postgres pg_dump -U postgres marx_db > /backups/$BACKUP_FILE

# Upload to S3
aws s3 cp /backups/$BACKUP_FILE s3://marx-backups/database/
```

**Schedule**: Daily at 2 AM UTC (cron job)

**Retention**: 30 days

### Kafka Backup

**MirrorMaker 2**: Replicate to secondary cluster

**Retention**: All events retained for 7 days

---

## Security

### Network Security
- VPC with private subnets
- Security groups restricting access
- WAF for API Gateway
- DDoS protection

### Secrets Management
- Kubernetes Secrets (dev)
- HashiCorp Vault (production)
- AWS Secrets Manager
- Rotation policy: 90 days

### SSL/TLS
- Let's Encrypt certificates
- TLS 1.3 only
- Certificate auto-renewal

---

## Cost Optimization

### Strategies
- Right-size instances based on metrics
- Use spot instances for non-critical workloads
- Enable autoscaling to scale down during low traffic
- Use reserved instances for stable workloads
- Implement lifecycle policies for logs and backups

---

## Troubleshooting

### Common Issues

**Postgres Connection Refused**:
```bash
# Check if container is running
docker ps | grep postgres

# Check logs
docker logs marx-postgres

# Restart container
docker restart marx-postgres
```

**Kafka Not Accepting Connections**:
```bash
# Check Kafka and Zookeeper
docker ps | grep kafka
docker logs marx-kafka

# Verify topics exist
docker exec marx-kafka kafka-topics --list --bootstrap-server localhost:9092
```

**Out of Memory**:
```bash
# Check container resources
docker stats

# Increase memory limit in docker-compose.yml
deploy:
  resources:
    limits:
      memory: 2G
```

---

## Infrastructure as Code

### Terraform (Future)
- VPC and networking
- EKS cluster
- RDS PostgreSQL
- MSK (Managed Kafka)
- ElastiCache (Redis)
- S3 buckets

### Ansible (Future)
- Server configuration
- Application deployment
- Security hardening

---

## References

- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

---

**Document Owner**: ArunL  
**Last Updated**: February 24, 2026
