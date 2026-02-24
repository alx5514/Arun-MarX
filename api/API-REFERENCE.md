# MarX Platform - API Reference Guide

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Base URL**: `http://localhost:8080` (Development) | `https://api.marx.com` (Production)

---

## API Overview

The MarX platform exposes RESTful APIs through a centralized API Gateway. All APIs follow consistent conventions for authentication, request/response formats, error handling, and multi-tenancy.

---

## General Information

### Base URL
- **Development**: `http://localhost:8080`
- **Staging**: `https://staging-api.marx.com`
- **Production**: `https://api.marx.com`

### API Gateway Port
- **Port**: 8080 (routes to backend microservices on ports 8081-8089)

### Content Type
- **Request**: `application/json`
- **Response**: `application/json`

### Authentication
- **Method**: Bearer Token (JWT)
- **Header**: `Authorization: Bearer {token}`
- **Coming Soon**: OAuth 2.0 implementation

### Multi-Tenancy
- **Header**: `X-Tenant-ID: {tenant-id}`
- **Required**: Yes (for all tenant-scoped endpoints)
- **Example**: `X-Tenant-ID: demo-tenant`

---

## Common Headers

```http
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
X-Tenant-ID: demo-tenant
X-Request-ID: unique-request-id-for-tracing
```

---

## Response Format

### Success Response
```json
{
  "data": { ... },
  "timestamp": "2026-02-24T10:30:00Z"
}
```

### Error Response
```json
{
  "timestamp": "2026-02-24T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed: fundCode is required",
  "path": "/api/catalog/funds",
  "errors": [
    {
      "field": "fundCode",
      "message": "must not be blank"
    }
  ]
}
```

---

## HTTP Status Codes

| Code | Description | Usage |
|------|-------------|-------|
| 200 | OK | Successful GET, PUT request |
| 201 | Created | Successful POST request |
| 204 | No Content | Successful DELETE request |
| 400 | Bad Request | Validation error, malformed request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Resource already exists, duplicate |
| 422 | Unprocessable Entity | Business logic validation failed |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service temporarily down |

---

## API Endpoints by Service

---

## 1. Catalog Service (Port 8081)

### Fund Management

#### List All Funds
```http
GET /api/catalog/funds
```

**Headers**:
```
X-Tenant-ID: demo-tenant
```

**Response** (200 OK):
```json
[
  {
    "id": "fb985363-468e-4358-80c2-34ffee9dc44d",
    "fundCode": "PE001",
    "fundName": "Growth Equity Fund I",
    "description": "A premier growth equity fund",
    "strategy": "GROWTH_EQUITY",
    "geography": "NORTH_AMERICA",
    "status": "ACTIVE",
    "inceptionDate": "2024-01-15",
    "targetSize": 500000000,
    "hardCap": 600000000,
    "currency": "USD",
    "managementFee": 2.0,
    "performanceFee": 20.0
  }
]
```

---

#### Get Fund by ID
```http
GET /api/catalog/funds/{fundId}
```

**Path Parameters**:
- `fundId` (UUID) - Fund identifier

**Response** (200 OK):
```json
{
  "id": "fb985363-468e-4358-80c2-34ffee9dc44d",
  "fundCode": "PE001",
  "fundName": "Growth Equity Fund I",
  "description": "A premier growth equity fund",
  "strategy": "GROWTH_EQUITY",
  "status": "ACTIVE"
}
```

---

#### Create Fund
```http
POST /api/catalog/funds
```

**Request Body**:
```json
{
  "fundCode": "PE003",
  "fundName": "Venture Capital Fund III",
  "description": "Early-stage venture capital fund",
  "strategy": "VENTURE_CAPITAL",
  "geography": "GLOBAL",
  "targetSize": 250000000,
  "hardCap": 300000000,
  "currency": "USD",
  "managementFee": 2.0,
  "performanceFee": 20.0,
  "inceptionDate": "2026-03-01"
}
```

**Response** (201 Created):
```json
{
  "id": "new-fund-uuid",
  "fundCode": "PE003",
  "fundName": "Venture Capital Fund III",
  "status": "DRAFT"
}
```

---

#### Update Fund
```http
PUT /api/catalog/funds/{fundId}
```

**Request Body**:
```json
{
  "fundName": "Venture Capital Fund III (Updated)",
  "description": "Updated description"
}
```

**Response** (200 OK):
```json
{
  "id": "fund-uuid",
  "fundCode": "PE003",
  "fundName": "Venture Capital Fund III (Updated)",
  "description": "Updated description"
}
```

---

### Share Classes

#### Get Fund Share Classes
```http
GET /api/catalog/funds/{fundId}/share-classes
```

**Response** (200 OK):
```json
[
  {
    "id": "shareclass-uuid",
    "fundId": "fund-uuid",
    "className": "Class A",
    "minimumInvestment": 250000,
    "managementFee": 2.0,
    "performanceFee": 20.0,
    "currency": "USD"
  }
]
```

---

## 2. Onboarding Service (Port 8082)

### Onboarding Case Management

#### List All Onboarding Cases
```http
GET /api/onboarding
```

**Query Parameters**:
- `status` (optional) - Filter by status: PENDING, IN_REVIEW, APPROVED, REJECTED
- `page` (optional) - Page number (default: 0)
- `size` (optional) - Page size (default: 20)

**Response** (200 OK):
```json
[
  {
    "id": "case-uuid",
    "investorName": "John Smith",
    "investorType": "INDIVIDUAL",
    "status": "IN_REVIEW",
    "submittedDate": "2026-02-20T10:00:00Z",
    "assignedTo": "compliance-officer-1",
    "kycStatus": "PENDING",
    "amlStatus": "PASSED"
  }
]
```

---

#### Get Onboarding Case Details
```http
GET /api/onboarding/{caseId}
```

**Response** (200 OK):
```json
{
  "id": "case-uuid",
  "investorName": "John Smith",
  "investorType": "INDIVIDUAL",
  "email": "john.smith@example.com",
  "status": "IN_REVIEW",
  "submittedDate": "2026-02-20T10:00:00Z",
  "documents": [
    {
      "id": "doc-uuid",
      "documentType": "PASSPORT",
      "uploadedDate": "2026-02-20T10:05:00Z",
      "status": "VERIFIED"
    }
  ],
  "amlChecks": [
    {
      "id": "aml-uuid",
      "checkDate": "2026-02-20T10:10:00Z",
      "status": "PASSED",
      "provider": "ComplyAdvantage"
    }
  ]
}
```

---

#### Create Onboarding Case
```http
POST /api/onboarding
```

**Request Body**:
```json
{
  "investorName": "Jane Doe",
  "investorType": "INDIVIDUAL",
  "email": "jane.doe@example.com",
  "phone": "+1-555-0123",
  "countryOfResidence": "USA",
  "accreditedInvestor": true
}
```

**Response** (201 Created):
```json
{
  "id": "new-case-uuid",
  "investorName": "Jane Doe",
  "status": "PENDING",
  "submittedDate": "2026-02-24T12:00:00Z"
}
```

---

#### Update Case Status
```http
PUT /api/onboarding/{caseId}/status
```

**Request Body**:
```json
{
  "status": "APPROVED",
  "notes": "All documents verified, AML check passed"
}
```

**Response** (200 OK):
```json
{
  "id": "case-uuid",
  "status": "APPROVED",
  "updatedDate": "2026-02-24T12:15:00Z"
}
```

---

#### Upload Document
```http
POST /api/onboarding/{caseId}/documents
Content-Type: multipart/form-data
```

**Form Data**:
- `file` - Document file (PDF, JPEG, PNG)
- `documentType` - PASSPORT, DRIVERS_LICENSE, UTILITY_BILL, etc.

**Response** (201 Created):
```json
{
  "id": "doc-uuid",
  "documentType": "PASSPORT",
  "fileName": "passport.pdf",
  "uploadedDate": "2026-02-24T12:20:00Z",
  "status": "PENDING_REVIEW"
}
```

---

## 3. Subscriptions Service (Port 8083)

### Subscription Management

#### Get Investor Subscriptions
```http
GET /api/subscriptions/investor/{investorId}
```

**Response** (200 OK):
```json
[
  {
    "id": "sub-uuid",
    "investorId": "INV-001",
    "investorName": "John Smith",
    "fundId": "fund-uuid",
    "fundName": "Growth Equity Fund I",
    "fundCode": "PE001",
    "commitmentAmount": 1000000,
    "calledAmount": 450000,
    "remainingCommitment": 550000,
    "distributionsReceived": 125000,
    "currentValue": 1250000,
    "status": "ACTIVE",
    "subscriptionDate": "2024-06-15"
  }
]
```

---

#### Get All Investors
```http
GET /api/subscriptions/investors/all
```

**Response** (200 OK):
```json
[
  {
    "id": "INV-001",
    "investorName": "John Smith",
    "investorType": "INDIVIDUAL",
    "email": "john.smith@example.com",
    "totalCommitments": 5000000,
    "totalSubscriptions": 3,
    "status": "ACTIVE",
    "onboardingDate": "2024-01-15"
  }
]
```

---

#### Create Subscription
```http
POST /api/subscriptions
```

**Request Body**:
```json
{
  "investorId": "INV-001",
  "fundId": "fund-uuid",
  "shareClassId": "shareclass-uuid",
  "commitmentAmount": 1000000,
  "subscriptionDate": "2026-02-24",
  "drawdownSchedule": [
    {
      "date": "2026-03-31",
      "percentage": 25
    },
    {
      "date": "2026-06-30",
      "percentage": 25
    }
  ]
}
```

**Response** (201 Created):
```json
{
  "id": "new-sub-uuid",
  "investorId": "INV-001",
  "fundId": "fund-uuid",
  "commitmentAmount": 1000000,
  "status": "PENDING_SIGNATURE"
}
```

---

## 4. FundOps Service (Port 8084)

### Capital Calls

#### Get All Capital Calls
```http
GET /api/fundops/capital-calls/all
```

**Query Parameters**:
- `status` (optional) - DRAFT, SENT, PAID, OVERDUE
- `fundId` (optional) - Filter by fund

**Response** (200 OK):
```json
[
  {
    "id": "cc-uuid",
    "fundId": "fund-uuid",
    "fundName": "Growth Equity Fund I",
    "callNumber": 3,
    "totalAmount": 25000000,
    "callDate": "2026-02-01",
    "dueDate": "2026-02-28",
    "status": "SENT",
    "paidAmount": 18500000,
    "unpaidAmount": 6500000
  }
]
```

---

#### Get Investor Capital Calls
```http
GET /api/fundops/capital-calls/investor/{investorId}
```

**Response** (200 OK):
```json
[
  {
    "id": "ccn-uuid",
    "capitalCallId": "cc-uuid",
    "investorId": "INV-001",
    "fundName": "Growth Equity Fund I",
    "callNumber": 3,
    "amountDue": 500000,
    "dueDate": "2026-02-28",
    "status": "PENDING",
    "wireInstructions": {
      "bankName": "JP Morgan Chase",
      "accountNumber": "****1234",
      "routingNumber": "021000021"
    }
  }
]
```

---

#### Get Pending Capital Calls
```http
GET /api/fundops/capital-calls/pending
```

**Response** (200 OK):
```json
[
  {
    "id": "cc-uuid",
    "fundName": "Growth Equity Fund I",
    "callNumber": 3,
    "totalAmount": 25000000,
    "dueDate": "2026-02-28",
    "status": "SENT"
  }
]
```

---

#### Create Capital Call
```http
POST /api/fundops/capital-calls
```

**Request Body**:
```json
{
  "fundId": "fund-uuid",
  "callNumber": 4,
  "callDate": "2026-03-01",
  "dueDate": "2026-03-31",
  "purpose": "Portfolio company investment",
  "totalAmount": 30000000,
  "investorAllocations": [
    {
      "investorId": "INV-001",
      "amount": 600000
    }
  ]
}
```

**Response** (201 Created):
```json
{
  "id": "new-cc-uuid",
  "fundId": "fund-uuid",
  "callNumber": 4,
  "status": "DRAFT",
  "totalAmount": 30000000
}
```

---

### Distributions

#### Get Investor Distributions
```http
GET /api/fundops/distributions/investor/{investorId}
```

**Response** (200 OK):
```json
[
  {
    "id": "dist-uuid",
    "investorId": "INV-001",
    "fundName": "Growth Equity Fund I",
    "distributionDate": "2025-12-31",
    "amount": 125000,
    "type": "RETURN_OF_CAPITAL",
    "status": "PAID",
    "taxYear": 2025
  }
]
```

---

## 5. NAV Service (Port 8086)

### NAV Management

#### Get All NAV Entries
```http
GET /api/nav/all
```

**Query Parameters**:
- `fundId` (optional) - Filter by fund
- `status` (optional) - DRAFT, PENDING, APPROVED, PUBLISHED

**Response** (200 OK):
```json
[
  {
    "id": "nav-uuid",
    "fundId": "fund-uuid",
    "fundName": "Growth Equity Fund I",
    "navDate": "2026-01-31",
    "navPerShare": 105.25,
    "totalNav": 525000000,
    "totalAssets": 550000000,
    "totalLiabilities": 25000000,
    "status": "APPROVED",
    "approvedBy": "fund-admin-1",
    "approvedDate": "2026-02-05"
  }
]
```

---

#### Get Pending NAVs
```http
GET /api/nav/pending
```

**Response** (200 OK):
```json
[
  {
    "id": "nav-uuid",
    "fundName": "Growth Equity Fund I",
    "navDate": "2026-02-29",
    "status": "PENDING",
    "submittedDate": "2026-02-24"
  }
]
```

---

#### Create NAV Entry
```http
POST /api/nav
```

**Request Body**:
```json
{
  "fundId": "fund-uuid",
  "navDate": "2026-02-29",
  "totalAssets": 560000000,
  "totalLiabilities": 26000000,
  "valuationInputs": [
    {
      "portfolioCompanyId": "company-uuid",
      "valuation": 50000000,
      "valuationMethod": "MARKET_COMPARABLE"
    }
  ]
}
```

**Response** (201 Created):
```json
{
  "id": "new-nav-uuid",
  "fundId": "fund-uuid",
  "navDate": "2026-02-29",
  "status": "DRAFT",
  "totalNav": 534000000,
  "navPerShare": 106.80
}
```

---

#### Approve NAV
```http
PUT /api/nav/{navId}/approve
```

**Request Body**:
```json
{
  "approverComments": "NAV calculation verified"
}
```

**Response** (200 OK):
```json
{
  "id": "nav-uuid",
  "status": "APPROVED",
  "approvedBy": "fund-admin-1",
  "approvedDate": "2026-02-24T14:00:00Z"
}
```

---

## 6. Compliance Service (Port 8087)

### Compliance Exception Management

#### Get All Exceptions
```http
GET /api/compliance/exceptions
```

**Query Parameters**:
- `status` (optional) - OPEN, IN_REVIEW, RESOLVED
- `severity` (optional) - LOW, MEDIUM, HIGH, CRITICAL
- `type` (optional) - AML, KYC, CONCENTRATION_LIMIT, etc.

**Response** (200 OK):
```json
[
  {
    "id": "exception-uuid",
    "type": "CONCENTRATION_LIMIT",
    "severity": "HIGH",
    "status": "OPEN",
    "fundId": "fund-uuid",
    "fundName": "Growth Equity Fund I",
    "description": "Portfolio concentration exceeds 20% limit",
    "detectedDate": "2026-02-23",
    "details": {
      "portfolioCompany": "Company XYZ",
      "currentConcentration": 23.5,
      "limit": 20.0
    }
  }
]
```

---

#### Resolve Exception
```http
POST /api/compliance/exceptions/{exceptionId}/resolve
```

**Request Body**:
```json
{
  "resolution": "Position reduced to comply with limit",
  "resolvedBy": "compliance-officer-1",
  "notes": "Sold 3.5% of position to bring within limits"
}
```

**Response** (200 OK):
```json
{
  "id": "exception-uuid",
  "status": "RESOLVED",
  "resolvedDate": "2026-02-24T15:00:00Z",
  "resolvedBy": "compliance-officer-1"
}
```

---

#### Get Compliance Rules
```http
GET /api/compliance/rules
```

**Response** (200 OK):
```json
[
  {
    "id": "rule-uuid",
    "ruleType": "CONCENTRATION_LIMIT",
    "description": "Maximum 20% in single portfolio company",
    "threshold": 20.0,
    "severity": "HIGH",
    "isActive": true
  }
]
```

---

## 7. Reporting Service (Port 8088)

### Report Generation

#### List Available Reports
```http
GET /api/reporting/reports
```

**Response** (200 OK):
```json
[
  {
    "id": "report-uuid",
    "reportType": "INVESTOR_STATEMENT",
    "reportName": "Q4 2025 Investor Statement",
    "fundName": "Growth Equity Fund I",
    "periodStart": "2025-10-01",
    "periodEnd": "2025-12-31",
    "generatedDate": "2026-01-15",
    "format": "PDF",
    "status": "COMPLETED"
  }
]
```

---

#### Generate Report
```http
POST /api/reporting/reports/generate
```

**Request Body**:
```json
{
  "reportType": "INVESTOR_STATEMENT",
  "fundId": "fund-uuid",
  "investorId": "INV-001",
  "periodStart": "2026-01-01",
  "periodEnd": "2026-03-31",
  "format": "PDF"
}
```

**Response** (202 Accepted):
```json
{
  "id": "new-report-uuid",
  "status": "PROCESSING",
  "estimatedCompletionTime": "2026-02-24T15:30:00Z"
}
```

---

#### Download Report
```http
GET /api/reporting/reports/{reportId}/download
```

**Response** (200 OK):
- Content-Type: application/pdf
- Binary PDF file

---

## 8. AI Orchestrator (Port 8089)

### AI Predictions & Recommendations

#### Get Investor Recommendations
```http
GET /api/ai/recommendations/investor/{investorId}
```

**Response** (200 OK):
```json
{
  "investorId": "INV-001",
  "recommendations": [
    {
      "fundId": "fund-uuid-2",
      "fundName": "Real Estate Fund II",
      "score": 0.85,
      "reason": "Matches risk profile and investment horizon",
      "confidence": "HIGH"
    }
  ],
  "generatedDate": "2026-02-24T16:00:00Z"
}
```

---

#### Calculate Risk Score
```http
POST /api/ai/risk-score
```

**Request Body**:
```json
{
  "investorId": "INV-001",
  "factors": {
    "age": 45,
    "investmentExperience": "HIGH",
    "netWorth": 5000000,
    "riskTolerance": "MODERATE"
  }
}
```

**Response** (200 OK):
```json
{
  "investorId": "INV-001",
  "riskScore": 65,
  "riskCategory": "MODERATE",
  "factors": {
    "age": 10,
    "experience": 15,
    "wealth": 20,
    "tolerance": 20
  },
  "calculatedDate": "2026-02-24T16:05:00Z"
}
```

---

## Pagination

### Standard Pagination Parameters

**Query Parameters**:
- `page` - Page number (0-indexed, default: 0)
- `size` - Page size (default: 20, max: 100)
- `sort` - Sort field and direction (e.g., `createdDate,desc`)

**Example**:
```http
GET /api/catalog/funds?page=0&size=20&sort=fundName,asc
```

**Paginated Response**:
```json
{
  "content": [...],
  "page": 0,
  "size": 20,
  "totalElements": 150,
  "totalPages": 8,
  "first": true,
  "last": false
}
```

---

## Filtering & Search

### Common Filter Parameters

**Example**:
```http
GET /api/catalog/funds?strategy=GROWTH_EQUITY&status=ACTIVE&geography=NORTH_AMERICA
```

**Search**:
```http
GET /api/catalog/funds/search?q=growth
```

---

## Rate Limiting

### Limits
- **Standard Users**: 100 requests/minute
- **Premium Users**: 500 requests/minute
- **System Integrations**: 1000 requests/minute

### Rate Limit Headers
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1710424800
```

### Rate Limit Exceeded Response (429)
```json
{
  "error": "Rate limit exceeded",
  "retryAfter": 60
}
```

---

## Webhooks (Coming Soon)

### Event Types
- `subscription.created`
- `capitalcall.sent`
- `distribution.processed`
- `nav.published`
- `compliance.exception.created`

---

## API Versioning

### Current Version
- **Version**: v1 (implicit, no version in URL)

### Future Versions
- URL-based versioning: `/api/v2/catalog/funds`
- Header-based: `Accept: application/vnd.marx.v2+json`

---

## Testing & Sandbox

### Sandbox Environment
- **Base URL**: `https://sandbox-api.marx.com`
- **Tenant ID**: `sandbox-tenant`
- **Test Data**: Pre-populated with sample funds, investors, transactions

### Test Mode Header
```http
X-Test-Mode: true
```

---

## SDK & Client Libraries

### Available SDKs
- **JavaScript/TypeScript**: `npm install @marx/api-client`
- **Python**: `pip install marx-api-client`
- **Java**: Maven dependency (coming soon)

### Example (JavaScript)
```javascript
import { MarxClient } from '@marx/api-client';

const client = new MarxClient({
  apiKey: 'your-api-key',
  tenantId: 'your-tenant-id'
});

const funds = await client.catalog.listFunds();
```

---

## Postman Collection

**Download**: [MarX API Postman Collection](https://api.marx.com/docs/postman-collection.json)

---

## OpenAPI Specification

**Swagger UI**: `http://localhost:8080/swagger-ui.html`  
**OpenAPI JSON**: `http://localhost:8080/v3/api-docs`

---

## Support

- **Developer Portal**: https://developers.marx.com
- **API Status**: https://status.marx.com
- **Support Email**: api-support@marx.com

---

**Document Owner**: ArunL  
**Last Updated**: February 24, 2026
