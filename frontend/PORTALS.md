# MarX Platform - Frontend Portals Documentation

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Technology:** React 18.2, TypeScript 5.2, Vite 5.0

---

## Overview

The MarX frontend consists of 5 specialized portals built with React and TypeScript, each tailored to specific user personas in the private equity ecosystem. All portals share a common design system and communicate with backend microservices via REST APIs.

---

## Portal Inventory

### 1. Investor Portal (Port 3001)

**Target Users**: Limited Partners (individual and institutional investors)

**Purpose**: Self-service portal for investors to view holdings, track capital calls, access documents, and monitor investment performance

**Key Features**:
- **Dashboard**: Portfolio overview, performance metrics, pending actions
- **My Holdings**: Current investments, NAV, unrealized gains/losses
- **Capital Calls**: Pending and historical capital call notices
- **Distributions**: Distribution history and tax documents
- **Documents**: Fund reports, K-1s, offering documents
- **Transactions**: Complete transaction history
- **Statements**: Quarterly capital account statements
- **Profile**: Update contact info, banking details

**Technology Stack**:
- React 18.2.0
- TypeScript 5.2.2
- Vite 5.0.8
- Tailwind CSS 3.4.1
- Axios for API calls
- React Router for navigation

**Project Structure**:
```
packages/investor-portal/
├── src/
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── MyHoldings.tsx
│   │   ├── CapitalCalls.tsx
│   │   ├── Distributions.tsx
│   │   ├── Documents.tsx
│   │   └── Transactions.tsx
│   ├── components/
│   │   ├── Layout.tsx
│   │   ├── Sidebar.tsx
│   │   └── MetricCard.tsx
│   ├── App.tsx
│   └── main.tsx
├── vite.config.ts
└── package.json
```

**API Integrations**:
- `GET /api/subscriptions/investor/{investorId}` - Fetch holdings
- `GET /api/fundops/capital-calls/investor/{investorId}` - Fetch capital calls
- `GET /api/fundops/distributions/investor/{investorId}` - Fetch distributions
- `GET /api/reporting/documents/investor/{investorId}` - Fetch documents

**User Personas**:
- Individual high-net-worth investors
- Family offices
- Institutional LPs (pension funds, endowments, foundations)

**Screenshots**: (Coming soon)

---

### 2. GP Console (Port 3002)

**Target Users**: General Partners (fund managers, investment professionals)

**Purpose**: Comprehensive fund management platform for GPs to manage funds, investors, capital calls, and reporting

**Key Features**:
- **Dashboard**: Fund performance, AUM, pending tasks, alerts
- **Fund Management**: Create/edit funds, share classes, terms
- **Investors**: Investor database, onboarding status, commitments
- **Capital Calls**: Create and send capital call notices
- **Distributions**: Process and document distributions
- **Portfolio**: Portfolio companies, valuations, performance
- **Reporting**: Generate investor reports, regulatory filings
- **Analytics**: Performance attribution, fund analytics

**Project Structure**:
```
packages/gp-console/
├── src/
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── FundManagement.tsx
│   │   ├── Investors.tsx
│   │   ├── CapitalCalls.tsx
│   │   ├── Distributions.tsx
│   │   └── Portfolio.tsx
│   ├── components/
│   ├── App.tsx
│   └── main.tsx
├── vite.config.ts
└── package.json
```

**API Integrations**:
- `GET /api/catalog/funds` - Fetch funds
- `GET /api/subscriptions/investors/all` - Fetch investors
- `GET /api/fundops/capital-calls/all` - Fetch capital calls
- `POST /api/fundops/capital-calls` - Create capital call
- `POST /api/fundops/distributions` - Create distribution
- `GET /api/reporting/performance/{fundId}` - Fetch performance data

**User Personas**:
- Fund managers
- Investment committee members
- Investor relations professionals

---

### 3. Fund Admin Console (Port 3003)

**Target Users**: Fund administrators (back-office operations)

**Purpose**: Operational platform for fund administrators to manage NAV calculations, accounting, reconciliation, and compliance reporting

**Key Features**:
- **Dashboard**: Pending NAVs, reconciliation items, task queue
- **NAV Management**: NAV calculation, approval workflow, publication
- **Accounting**: General ledger, journal entries, trial balance
- **Reconciliation**: Bank reconciliation, cash management
- **Capital Events**: Process subscriptions, redemptions, transfers
- **Expense Management**: Fee calculations, expense allocation
- **Tax Reporting**: K-1 generation, tax lot tracking
- **Audit Trail**: Complete audit log of all transactions

**Project Structure**:
```
packages/fund-admin-console/
├── src/
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── NAVManagement.tsx
│   │   ├── Accounting.tsx
│   │   ├── Reconciliation.tsx
│   │   └── TaxReporting.tsx
│   ├── components/
│   ├── App.tsx
│   └── main.tsx
└── package.json
```

**API Integrations**:
- `GET /api/nav/all` - Fetch NAV entries
- `GET /api/nav/pending` - Fetch pending NAVs
- `POST /api/nav` - Create NAV entry
- `PUT /api/nav/{id}/approve` - Approve NAV
- `GET /api/reporting/accounting/{fundId}` - Fetch accounting data

**User Personas**:
- Fund accountants
- NAV administrators
- Operations managers

---

### 4. Compliance Console (Port 3004)

**Target Users**: Compliance officers and legal teams

**Purpose**: Compliance monitoring and exception management platform

**Key Features**:
- **Dashboard**: Compliance health, open exceptions, alerts
- **Exception Queue**: Review and resolve compliance exceptions
- **Rule Management**: Configure compliance rules and thresholds
- **AML Monitoring**: Ongoing AML screening, sanctions checks
- **Audit Log**: Complete audit trail across all systems
- **Reporting**: Regulatory reports (Form PF, Form ADV)
- **Certifications**: Accredited investor certifications
- **Policies**: Document policies and procedures

**Project Structure**:
```
packages/compliance-console/
├── src/
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── ExceptionQueue.tsx
│   │   ├── RuleManagement.tsx
│   │   ├── AMLMonitoring.tsx
│   │   └── AuditLog.tsx
│   ├── components/
│   ├── App.tsx
│   └── main.tsx
└── package.json
```

**API Integrations**:
- `GET /api/compliance/exceptions` - Fetch exceptions
- `POST /api/compliance/exceptions/{id}/resolve` - Resolve exception
- `GET /api/compliance/rules` - Fetch rules
- `GET /api/compliance/audit-log` - Fetch audit logs
- `POST /api/onboarding/{id}/aml-check` - Run AML check

**User Personas**:
- Chief Compliance Officers (CCO)
- Compliance analysts
- Legal counsel

**Compliance Domains**:
- Investment limits (concentration, leverage)
- Investor eligibility (accredited investor status)
- AML/KYC compliance
- Regulatory reporting deadlines
- Custody rules
- Conflicts of interest

---

### 5. Advisor Portal (Port 3007)

**Target Users**: Financial advisors and wealth managers

**Purpose**: Product discovery and client onboarding platform for financial advisors

**Key Features**:
- **Product Shelf**: Browse investment products, compare funds
- **Client Onboarding**: Initiate client onboarding workflows
- **Subscriptions**: Submit and track client subscriptions
- **Due Diligence**: Access fund due diligence materials
- **Commission Tracking**: Track advisor compensation
- **Client Management**: Manage client relationships
- **Document Center**: Marketing materials, fact sheets

**Project Structure**:
```
packages/advisor-portal/
├── src/
│   ├── pages/
│   │   ├── ProductShelf.tsx
│   │   ├── ClientOnboarding.tsx
│   │   ├── Subscriptions.tsx
│   │   ├── DueDiligence.tsx
│   │   └── Clients.tsx
│   ├── components/
│   ├── App.tsx
│   └── main.tsx
└── package.json
```

**API Integrations**:
- `GET /api/catalog/funds` - Fetch product catalog
- `GET /api/onboarding` - Fetch onboarding cases
- `POST /api/onboarding` - Create onboarding case
- `GET /api/subscriptions` - Fetch subscriptions
- `POST /api/subscriptions` - Submit subscription

**User Personas**:
- Registered Investment Advisors (RIAs)
- Broker-dealers
- Wealth managers

---

## Shared Components & Design System

### Design System

**Color Palette**:
```css
/* Primary Colors */
--primary: #2563eb (blue)
--primary-dark: #1e40af
--primary-light: #3b82f6

/* Neutral Colors */
--gray-50: #f9fafb
--gray-100: #f3f4f6
--gray-600: #4b5563
--gray-900: #111827

/* Semantic Colors */
--success: #10b981 (green)
--warning: #f59e0b (amber)
--error: #ef4444 (red)
--info: #3b82f6 (blue)
```

**Typography**:
- **Font Family**: Inter (system fonts fallback)
- **Headings**: Bold, 24-32px
- **Body**: Regular, 14-16px
- **Captions**: Regular, 12-14px

**Components**:
- `Button`: Primary, secondary, ghost variants
- `Card`: Container with shadow and border
- `Table`: Responsive data tables with sorting
- `Modal`: Overlay dialogs
- `Form`: Input fields, selects, checkboxes
- `Badge`: Status indicators
- `Alert`: Notification messages

### Shared UI Components

Located in `packages/shared-ui/`:

**Layout Components**:
- `Layout`: Main app layout with header/sidebar/content
- `Sidebar`: Navigation sidebar with active states
- `Header`: Top navigation bar with user menu
- `Footer`: Footer with links and version

**Data Display**:
- `DataTable`: Sortable, filterable tables
- `MetricCard`: KPI cards with trend indicators
- `Chart`: Recharts wrapper for consistent styling
- `Timeline`: Event timeline component

**Forms**:
- `FormField`: Labeled input with validation
- `Select`: Dropdown select with search
- `DatePicker`: Calendar date picker
- `FileUpload`: Drag-and-drop file upload

### Common Patterns

**API Call Pattern**:
```typescript
import { useState, useEffect } from 'react'
import axios from 'axios'

export default function Dashboard() {
  const [data, setData] = useState([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    axios.get('/api/endpoint', {
      headers: { 'X-Tenant-ID': 'demo-tenant' }
    })
      .then(response => {
        setData(response.data)
        setLoading(false)
      })
      .catch(error => {
        console.error('Error fetching data:', error)
        setError(error.message)
        setLoading(false)
      })
  }, [])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>

  return <div>{/* Render data */}</div>
}
```

**Navigation Pattern**:
```typescript
import { Link, useLocation } from 'react-router-dom'

export default function Sidebar() {
  const location = useLocation()
  
  const isActive = (path: string) => location.pathname === path

  return (
    <nav>
      <Link 
        to="/dashboard" 
        className={isActive('/dashboard') ? 'active' : ''}
      >
        Dashboard
      </Link>
    </nav>
  )
}
```

---

## Configuration

### Vite Configuration

**Common Config** (`vite.config.ts`):
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3001,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true
      }
    }
  }
})
```

**Port Assignments**:
- Investor Portal: 3001
- GP Console: 3002
- Fund Admin Console: 3003
- Compliance Console: 3004
- Advisor Portal: 3007

### Environment Variables

**Development** (`.env.development`):
```
VITE_API_URL=http://localhost:8080
VITE_TENANT_ID=demo-tenant
VITE_ENV=development
```

**Production** (`.env.production`):
```
VITE_API_URL=https://api.marx.com
VITE_TENANT_ID=
VITE_ENV=production
```

---

## Build & Deployment

### Development

**Install Dependencies**:
```bash
cd frontend/packages/investor-portal
npm install
```

**Run Development Server**:
```bash
npm run dev
```

**Start All Portals**:
```bash
# From project root
./start-all.sh
```

### Production Build

**Build Single Portal**:
```bash
cd frontend/packages/investor-portal
npm run build
```

**Build Output**: `dist/` directory with static assets

**Preview Production Build**:
```bash
npm run preview
```

### Deployment

**Static Hosting**:
- AWS S3 + CloudFront
- Netlify
- Vercel
- Nginx

**Docker**:
```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

## Testing

### Unit Tests

**Testing Library Stack**:
- Vitest (test runner)
- React Testing Library
- Jest DOM matchers

**Example Test**:
```typescript
import { render, screen } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import Dashboard from './Dashboard'

describe('Dashboard', () => {
  it('renders dashboard title', () => {
    render(<Dashboard />)
    expect(screen.getByText('Dashboard')).toBeInTheDocument()
  })
})
```

### E2E Tests

**Playwright**:
```typescript
import { test, expect } from '@playwright/test'

test('investor can view holdings', async ({ page }) => {
  await page.goto('http://localhost:3001')
  await page.click('text=My Holdings')
  await expect(page.locator('h1')).toHaveText('My Holdings')
})
```

---

## Performance Optimization

### Code Splitting

**Lazy Loading**:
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

### Bundle Size Optimization

**Strategies**:
- Tree shaking (Vite automatic)
- Code splitting by route
- Dynamic imports for large libraries
- Image optimization (WebP, lazy loading)
- Remove unused dependencies

**Bundle Analysis**:
```bash
npm run build -- --mode analyze
```

---

## Accessibility

### WCAG 2.1 AA Compliance

**Requirements**:
- Semantic HTML elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Color contrast ratios (4.5:1 minimum)
- Screen reader compatibility
- Focus indicators

**Example**:
```tsx
<button 
  aria-label="Submit capital call"
  onClick={handleSubmit}
>
  Submit
</button>
```

---

## Browser Support

**Supported Browsers**:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

**Polyfills**: Not required (ES2020+ features supported)

---

## Troubleshooting

### Common Issues

**Blank page on load**:
- Check browser console for errors
- Verify API Gateway is running
- Check network tab for failed requests

**CORS errors**:
- Verify Vite proxy configuration
- Check API Gateway CORS settings

**Hot reload not working**:
- Restart Vite dev server
- Clear `node_modules/.vite` cache

---

## References

- [Vite Documentation](https://vitejs.dev/)
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/)

---

**Document Owner**: ArunL  
**Last Updated**: February 24, 2026
