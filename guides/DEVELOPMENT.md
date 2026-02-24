# MarX Platform - Development Guide

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Target Audience:** Developers

---

## Getting Started

### Prerequisites

**Required Software**:
- **Java**: OpenJDK 17 or higher
- **Node.js**: 20.x or higher
- **Maven**: 3.9.x or higher
- **Docker**: 24.x or higher
- **Docker Compose**: 2.x or higher
- **Git**: 2.x or higher

**Optional Tools**:
- **IntelliJ IDEA** / **VS Code** - IDE
- **Postman** - API testing
- **DBeaver** / **pgAdmin** - Database client
- **Kafka Tool** - Kafka management

### Verify Installation

```bash
# Java
java -version
# Output: openjdk version "17.x.x"

# Node.js
node --version
# Output: v20.x.x

# Maven
mvn --version
# Output: Apache Maven 3.9.x

# Docker
docker --version
# Output: Docker version 24.x.x

# Docker Compose
docker-compose --version
# Output: Docker Compose version 2.x.x
```

---

## Project Setup

### Clone Repository

```bash
git clone https://github.com/your-org/marx-platform.git
cd marx-platform
```

### Project Structure

```
marx-platform/
├── backend/               # Backend microservices
│   ├── pom.xml           # Parent POM
│   ├── shared-lib/       # Shared utilities
│   ├── api-gateway/      # API Gateway
│   ├── catalog-service/  # Catalog Service
│   └── ...               # Other services
├── frontend/             # Frontend portals
│   ├── package.json      # Root package.json
│   └── packages/         # Individual portals
│       ├── investor-portal/
│       ├── gp-console/
│       └── ...
├── infrastructure/       # Infrastructure configs
│   ├── docker/          # Docker Compose
│   └── kubernetes/      # K8s manifests
├── database/            # Database schemas
├── docs/                # Documentation
├── start-backend.sh     # Start backend services
├── start-all.sh         # Start entire platform
└── README.md
```

---

## Development Environment Setup

### Step 1: Start Infrastructure Services

```bash
cd infrastructure/docker
docker-compose up -d

# Verify all containers running
docker-compose ps

# Expected output:
# marx-postgres    running    5432
# marx-kafka       running    9092
# marx-zookeeper   running    2181
# marx-redis       running    6379
# marx-minio       running    9000, 9001
# marx-kafka-ui    running    8090
```

**Wait 30-60 seconds for Kafka to fully initialize before starting services.**

---

### Step 2: Build Backend Services

```bash
cd backend
mvn clean install -DskipTests

# This will:
# - Compile all Java code
# - Run checkstyle
# - Package JARs
# - Install to local Maven repo
# 
# Expected: BUILD SUCCESS
```

**Troubleshooting**:
- If build fails, check Java version: `java -version`
- Clear Maven cache: `rm -rf ~/.m2/repository/com/privatemarx`
- Try again: `mvn clean install -DskipTests`

---

### Step 3: Start Backend Services

**Option A: Start All Services at Once**
```bash
./start-backend.sh

# Starts all 10 microservices in background
# Logs: /tmp/marx-*.log
```

**Option B: Start Individual Service**
```bash
cd backend/catalog-service
mvn spring-boot:run

# Service will start on port 8081
# Access: http://localhost:8081/actuator/health
```

**Verify Services Running**:
```bash
# Check health endpoints
curl http://localhost:8080/actuator/health  # API Gateway
curl http://localhost:8081/actuator/health  # Catalog Service
curl http://localhost:8083/actuator/health  # Subscriptions Service

# Expected response:
# {"status":"UP"}
```

---

### Step 4: Install Frontend Dependencies

```bash
cd frontend/packages/investor-portal
npm install

# Repeat for each portal:
cd ../gp-console && npm install
cd ../fund-admin-console && npm install
cd ../compliance-console && npm install
cd ../advisor-portal && npm install
```

---

### Step 5: Start Frontend Portals

**Option A: Start All Portals**
```bash
./start-all.sh

# Starts all 5 portals on ports 3001-3004, 3007
```

**Option B: Start Individual Portal**
```bash
cd frontend/packages/investor-portal
npm run dev

# Portal will start on port 3001
# Access: http://localhost:3001
```

**Available Portals**:
- Investor Portal: http://localhost:3001
- GP Console: http://localhost:3002
- Fund Admin Console: http://localhost:3003
- Compliance Console: http://localhost:3004
- Advisor Portal: http://localhost:3007

---

## Development Workflow

### Backend Development

#### Creating a New Service

1. **Add Module to Parent POM**:
```xml
<!-- backend/pom.xml -->
<modules>
    <module>new-service</module>
</modules>
```

2. **Create Service Structure**:
```bash
cd backend
mkdir -p new-service/src/main/java/com/privatemarx/newservice
mkdir -p new-service/src/main/resources
touch new-service/pom.xml
```

3. **Add Dependencies** (`new-service/pom.xml`):
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
</dependencies>
```

4. **Create Main Application Class**:
```java
package com.privatemarx.newservice;

@SpringBootApplication
public class NewServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(NewServiceApplication.class, args);
    }
}
```

5. **Add Configuration** (`application.yml`):
```yaml
spring:
  application:
    name: new-service
  datasource:
    url: jdbc:postgresql://localhost:5432/marx_db
server:
  port: 8090
```

---

#### Adding a New Endpoint

1. **Create Entity**:
```java
@Entity
@Table(name = "entities")
@Getter @Setter
public class MyEntity {
    @Id
    @GeneratedValue
    private UUID id;
    
    @Column(name = "tenant_id")
    private String tenantId;
    
    private String name;
}
```

2. **Create Repository**:
```java
public interface MyEntityRepository extends JpaRepository<MyEntity, UUID> {
    List<MyEntity> findByTenantId(String tenantId);
}
```

3. **Create Service**:
```java
@Service
@Slf4j
public class MyEntityService {
    private final MyEntityRepository repository;
    
    public List<MyEntity> findAll() {
        String tenantId = TenantContext.getTenantId();
        return repository.findByTenantId(tenantId);
    }
}
```

4. **Create Controller**:
```java
@RestController
@RequestMapping("/api/entities")
public class MyEntityController {
    private final MyEntityService service;
    
    @GetMapping
    public ResponseEntity<List<MyEntity>> getAll() {
        return ResponseEntity.ok(service.findAll());
    }
}
```

5. **Test Endpoint**:
```bash
curl -H "X-Tenant-ID: demo-tenant" http://localhost:8090/api/entities
```

---

### Frontend Development

#### Creating a New Page

1. **Create Page Component**:
```typescript
// src/pages/NewPage.tsx
import { useState, useEffect } from 'react'
import axios from 'axios'

export default function NewPage() {
  const [data, setData] = useState([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    axios.get('/api/entities', {
      headers: { 'X-Tenant-ID': 'demo-tenant' }
    })
      .then(response => {
        setData(response.data)
        setLoading(false)
      })
      .catch(error => {
        console.error('Error fetching data:', error)
        setLoading(false)
      })
  }, [])

  if (loading) return <div>Loading...</div>

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-4">New Page</h1>
      {/* Render data */}
    </div>
  )
}
```

2. **Add Route**:
```typescript
// src/App.tsx
import NewPage from './pages/NewPage'

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/new-page" element={<NewPage />} />
      </Routes>
    </Router>
  )
}
```

3. **Add Navigation Link**:
```typescript
// src/components/Sidebar.tsx
<Link to="/new-page" className="nav-link">
  New Page
</Link>
```

---

#### Adding a New Component

```typescript
// src/components/DataCard.tsx
interface DataCardProps {
  title: string
  value: string | number
  trend?: 'up' | 'down'
}

export default function DataCard({ title, value, trend }: DataCardProps) {
  return (
    <div className="bg-white p-6 rounded-lg shadow">
      <h3 className="text-gray-600 text-sm">{title}</h3>
      <p className="text-2xl font-bold mt-2">{value}</p>
      {trend && (
        <span className={trend === 'up' ? 'text-green-600' : 'text-red-600'}>
          {trend === 'up' ? '↑' : '↓'}
        </span>
      )}
    </div>
  )
}
```

**Usage**:
```typescript
<DataCard title="Total AUM" value="$2.5B" trend="up" />
```

---

## Testing

### Backend Testing

#### Unit Tests

```java
@ExtendWith(MockitoExtension.class)
class FundServiceTest {
    
    @Mock
    private FundRepository fundRepository;
    
    @InjectMocks
    private FundService fundService;
    
    @Test
    void shouldCreateFund() {
        // Given
        FundDto fundDto = new FundDto();
        fundDto.setFundCode("TEST001");
        fundDto.setFundName("Test Fund");
        
        Fund savedFund = new Fund();
        savedFund.setId(UUID.randomUUID());
        savedFund.setFundCode("TEST001");
        
        when(fundRepository.save(any(Fund.class))).thenReturn(savedFund);
        
        // When
        Fund result = fundService.createFund(fundDto);
        
        // Then
        assertNotNull(result.getId());
        assertEquals("TEST001", result.getFundCode());
        verify(fundRepository).save(any(Fund.class));
    }
}
```

**Run Tests**:
```bash
mvn test

# Run specific test
mvn test -Dtest=FundServiceTest

# Skip tests
mvn install -DskipTests
```

---

#### Integration Tests

```java
@SpringBootTest
@AutoConfigureTestDatabase
@Transactional
class FundControllerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void shouldGetAllFunds() throws Exception {
        mockMvc.perform(get("/api/funds")
                .header("X-Tenant-ID", "test-tenant"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$").isArray());
    }
    
    @Test
    void shouldCreateFund() throws Exception {
        String fundJson = """
            {
                "fundCode": "TEST001",
                "fundName": "Test Fund"
            }
            """;
        
        mockMvc.perform(post("/api/funds")
                .header("X-Tenant-ID", "test-tenant")
                .contentType(MediaType.APPLICATION_JSON)
                .content(fundJson))
                .andExpect(status().isCreated());
    }
}
```

---

### Frontend Testing

#### Component Tests (Vitest + React Testing Library)

```typescript
import { render, screen } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import DataCard from './DataCard'

describe('DataCard', () => {
  it('renders title and value', () => {
    render(<DataCard title="AUM" value="$2.5B" />)
    
    expect(screen.getByText('AUM')).toBeInTheDocument()
    expect(screen.getByText('$2.5B')).toBeInTheDocument()
  })
  
  it('shows trend indicator when provided', () => {
    render(<DataCard title="AUM" value="$2.5B" trend="up" />)
    
    expect(screen.getByText('↑')).toHaveClass('text-green-600')
  })
})
```

**Run Tests**:
```bash
npm test

# Watch mode
npm test -- --watch

# Coverage
npm test -- --coverage
```

---

#### E2E Tests (Playwright)

```typescript
import { test, expect } from '@playwright/test'

test('investor can view holdings', async ({ page }) => {
  // Navigate to app
  await page.goto('http://localhost:3001')
  
  // Click on My Holdings
  await page.click('text=My Holdings')
  
  // Wait for data to load
  await page.waitForSelector('table')
  
  // Verify table has rows
  const rows = await page.locator('table tbody tr').count()
  expect(rows).toBeGreaterThan(0)
  
  // Verify column headers
  await expect(page.locator('th:has-text("Fund Name")')).toBeVisible()
  await expect(page.locator('th:has-text("Commitment")')).toBeVisible()
})
```

**Run E2E Tests**:
```bash
npx playwright test

# Run in headed mode
npx playwright test --headed

# Run specific test
npx playwright test holdings.spec.ts
```

---

## Debugging

### Backend Debugging

**IntelliJ IDEA**:
1. Open `backend` folder as project
2. Right-click on `CatalogServiceApplication`
3. Select "Debug 'CatalogServiceApplication.main()'"
4. Set breakpoints in code
5. Trigger API call
6. Debugger will pause at breakpoints

**Command Line (Java Debug Wire Protocol)**:
```bash
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"

# Connect IDE debugger to port 5005
```

---

### Frontend Debugging

**Browser DevTools**:
1. Open portal in browser (e.g., http://localhost:3001)
2. Press F12 to open DevTools
3. Go to **Sources** tab
4. Find your `.tsx` file in `src/`
5. Set breakpoints
6. Trigger action (e.g., button click)
7. Debugger will pause

**VS Code**:
1. Install "JavaScript Debugger" extension
2. Add `.vscode/launch.json`:
```json
{
  "type": "chrome",
  "request": "launch",
  "name": "Debug Investor Portal",
  "url": "http://localhost:3001",
  "webRoot": "${workspaceFolder}/frontend/packages/investor-portal"
}
```
3. Press F5 to start debugging

---

## Database Management

### Connecting to Database

**Command Line**:
```bash
# Using Docker
docker exec -it marx-postgres psql -U postgres -d marx_db

# Local psql
psql -h localhost -U postgres -d marx_db
```

**GUI Tools**:
- **DBeaver**: https://dbeaver.io/
- **pgAdmin**: https://www.pgadmin.org/

**Connection Details**:
- Host: localhost
- Port: 5432
- Database: marx_db
- User: postgres
- Password: postgres

---

### Running Queries

```sql
-- View all funds
SELECT * FROM funds WHERE tenant_id = 'demo-tenant';

-- View subscriptions
SELECT s.*, f.fund_name, i.investor_name
FROM subscriptions s
JOIN funds f ON s.fund_id = f.id
JOIN investors i ON s.investor_id = i.id
WHERE s.tenant_id = 'demo-tenant';

-- View capital calls
SELECT * FROM capital_calls
WHERE tenant_id = 'demo-tenant'
ORDER BY due_date DESC;
```

---

### Database Migrations

**Create Migration**:
```sql
-- backend/catalog-service/src/main/resources/db/migration/V4__add_fund_managers.sql
CREATE TABLE fund_managers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id VARCHAR(50) NOT NULL,
    fund_id UUID NOT NULL,
    manager_name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (fund_id) REFERENCES funds(id)
);

CREATE INDEX idx_fund_managers_tenant ON fund_managers(tenant_id);
```

**Run Migration**:
```bash
# Migrations run automatically on service startup
cd backend/catalog-service
mvn spring-boot:run

# Or manually:
mvn flyway:migrate
```

---

## Kafka Management

### View Topics

```bash
docker exec marx-kafka kafka-topics \
  --list \
  --bootstrap-server localhost:9092
```

### Create Topic

```bash
docker exec marx-kafka kafka-topics \
  --create \
  --topic test.topic \
  --partitions 3 \
  --replication-factor 1 \
  --bootstrap-server localhost:9092
```

### Produce Messages

```bash
docker exec -it marx-kafka kafka-console-producer \
  --topic fund.created \
  --bootstrap-server localhost:9092

# Type messages and press Enter
# {"fundId":"123","fundCode":"PE001"}
```

### Consume Messages

```bash
docker exec marx-kafka kafka-console-consumer \
  --topic fund.created \
  --from-beginning \
  --bootstrap-server localhost:9092
```

### Kafka UI

Access http://localhost:8090 for visual Kafka management.

---

## API Testing

### cURL Examples

```bash
# Get all funds
curl -H "X-Tenant-ID: demo-tenant" \
     http://localhost:8080/api/catalog/funds

# Create fund
curl -X POST \
     -H "Content-Type: application/json" \
     -H "X-Tenant-ID: demo-tenant" \
     -d '{"fundCode":"PE005","fundName":"Test Fund"}' \
     http://localhost:8080/api/catalog/funds

# Get investor subscriptions
curl -H "X-Tenant-ID: demo-tenant" \
     http://localhost:8080/api/subscriptions/investor/INV-001
```

### Postman

1. Import collection from `docs/postman/MarX-API-Collection.json`
2. Set environment variables:
   - `base_url`: http://localhost:8080
   - `tenant_id`: demo-tenant
3. Run requests

---

## Code Style & Standards

### Backend (Java)

**Checkstyle**: Configured in parent POM
```bash
mvn checkstyle:check
```

**Formatting**:
- Indentation: 4 spaces
- Line length: 120 characters
- Braces: Same line (K&R style)

**Naming Conventions**:
- Classes: PascalCase (`FundService`)
- Methods: camelCase (`getFundById`)
- Constants: UPPER_SNAKE_CASE (`MAX_RETRIES`)

---

### Frontend (TypeScript)

**ESLint**: Configured in each portal
```bash
npm run lint

# Auto-fix
npm run lint -- --fix
```

**Prettier**: Configured in root
```bash
npm run format
```

**Formatting**:
- Indentation: 2 spaces
- Quotes: Single quotes
- Semicolons: No semicolons
- Line length: 80 characters

**Naming Conventions**:
- Components: PascalCase (`DataCard.tsx`)
- Functions: camelCase (`fetchFunds`)
- Constants: UPPER_SNAKE_CASE (`API_BASE_URL`)

---

## Git Workflow

### Branch Strategy

**Main Branches**:
- `main` - Production-ready code
- `develop` - Integration branch

**Feature Branches**:
- `feature/add-waterfall-ui` - New features
- `bugfix/fix-nav-calculation` - Bug fixes
- `hotfix/security-patch` - Urgent production fixes

### Commit Messages

**Format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Build/tooling changes

**Examples**:
```
feat(catalog): add fund search functionality

Implement search API endpoint and UI component for searching funds by name, code, and strategy.

Closes #123
```

```
fix(nav): correct NAV calculation formula

Fix division by zero error when shares outstanding is 0.
```

---

### Pull Request Process

1. **Create Feature Branch**:
```bash
git checkout -b feature/add-fund-search
```

2. **Make Changes and Commit**:
```bash
git add .
git commit -m "feat(catalog): add fund search"
```

3. **Push to Remote**:
```bash
git push origin feature/add-fund-search
```

4. **Create Pull Request**:
   - Go to GitHub
   - Click "New Pull Request"
   - Select `develop` as base branch
   - Add description and reviewers

5. **Code Review**:
   - Address review comments
   - Push additional commits
   - Wait for approval

6. **Merge**:
   - Squash and merge to `develop`
   - Delete feature branch

---

## Performance Optimization

### Backend

**Database**:
- Add indexes on frequently queried columns
- Use pagination for large result sets
- Implement caching with Redis

**Caching Example**:
```java
@Service
public class FundService {
    
    @Cacheable(value = "funds", key = "#fundId")
    public Fund getFundById(UUID fundId) {
        return fundRepository.findById(fundId).orElseThrow();
    }
    
    @CacheEvict(value = "funds", key = "#fund.id")
    public Fund updateFund(Fund fund) {
        return fundRepository.save(fund);
    }
}
```

### Frontend

**Code Splitting**:
```typescript
import { lazy, Suspense } from 'react'

const MyHoldings = lazy(() => import('./pages/MyHoldings'))

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <MyHoldings />
    </Suspense>
  )
}
```

**Memoization**:
```typescript
import { useMemo } from 'react'

const sortedFunds = useMemo(() => {
  return funds.sort((a, b) => a.fundName.localeCompare(b.fundName))
}, [funds])
```

---

## Troubleshooting Common Issues

### Backend Won't Start

**Issue**: Port already in use
```
Port 8081 is already in use
```

**Solution**:
```bash
# Find process using port
lsof -i :8081

# Kill process
kill -9 <PID>
```

---

### Frontend Build Fails

**Issue**: Out of memory
```
FATAL ERROR: Reached heap limit
```

**Solution**:
```bash
# Increase Node memory
export NODE_OPTIONS="--max-old-space-size=4096"
npm run build
```

---

### Database Connection Error

**Issue**: Connection refused
```
Connection to localhost:5432 refused
```

**Solution**:
```bash
# Check if Postgres is running
docker ps | grep postgres

# Start if stopped
cd infrastructure/docker
docker-compose up -d postgres
```

---

## References

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Kafka Documentation](https://kafka.apache.org/documentation/)

---

## Getting Help

- **Slack**: #marx-dev channel
- **Email**: dev-team@marx.com
- **Wiki**: https://wiki.marx.com/dev
- **Issue Tracker**: GitHub Issues

---

**Document Owner**: ArunL  
**Last Updated**: February 24, 2026
