# MarX Platform - Business Overview

**Version:** 1.0  
**Last Updated:** February 24, 2026  
**Document Type:** Business & Functional Overview

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Purpose & Value Proposition](#business-purpose--value-proposition)
3. [Market Problem & Solution](#market-problem--solution)
4. [Target Market & Users](#target-market--users)
5. [Core Business Functions](#core-business-functions)
6. [Platform Capabilities](#platform-capabilities)
7. [Portal Functionality](#portal-functionality)
8. [Key Business Workflows](#key-business-workflows)
9. [Business Benefits](#business-benefits)
10. [Competitive Advantages](#competitive-advantages)
11. [Technology Architecture](#technology-architecture)
12. [Data Management & Compliance](#data-management--compliance)

---

## Executive Summary

**Private MarX** is a comprehensive, cloud-native SaaS platform designed to digitize and automate the entire private markets lifecycle—from fund distribution and investor onboarding through ongoing fund operations, compliance, and reporting.

### What It Does
MarX serves as the central operating system for the private equity, venture capital, and alternative investments ecosystem, connecting General Partners (fund managers), Limited Partners (investors), Fund Administrators, Compliance Officers, and Financial Advisors on a single integrated platform.

### Key Statistics
- **10 Microservices**: Specialized backend services managing distinct business domains
- **5 User Portals**: Role-specific interfaces for different user personas
- **24+ Event Streams**: Real-time event-driven architecture via Kafka
- **Multi-Tenant SaaS**: Supporting unlimited organizations on shared infrastructure
- **AI-Powered**: Integrated Claude Sonnet for intelligent automation and insights

### Core Business Domains
1. **Fund Distribution** - Product catalog, marketing, and sales enablement
2. **Investor Onboarding** - KYC/AML, accreditation verification, suitability assessment
3. **Subscription Management** - Capital commitments and subscription workflows
4. **Fund Operations** - Capital calls, distributions, cash management
5. **Portfolio Management** - Portfolio company tracking and performance
6. **NAV & Accounting** - Net asset value calculations and general ledger
7. **Waterfall Calculations** - LP/GP profit splits and carried interest
8. **Compliance & Risk** - Regulatory compliance, exception management
9. **Reporting & Analytics** - Investor reports, regulatory filings, performance dashboards
10. **AI-Powered Intelligence** - Automated document processing, insights, and recommendations

---

## Business Purpose & Value Proposition

### Mission
To transform the fragmented, manual, and paper-intensive private markets industry into a streamlined, digital, and compliant ecosystem that reduces operational costs, minimizes errors, and accelerates time-to-market for fund managers and their investors.

### Value Proposition

#### For General Partners (Fund Managers)
- **Faster Fundraising**: Reduce investor onboarding time from weeks to days
- **Lower Operating Costs**: Automate capital calls, distributions, and reporting (60-80% cost reduction)
- **Better Investor Experience**: Self-service portal, instant access to documents and performance data
- **Regulatory Compliance**: Built-in compliance rules engine, audit trail, and exception management
- **Scalability**: Manage multiple funds and thousands of investors on one platform

#### For Limited Partners (Investors)
- **Portfolio Visibility**: Real-time view of all private market holdings across multiple GPs
- **Self-Service**: Access documents, capital call notices, and tax forms 24/7
- **Transparency**: Track NAV, performance, and cash flows in real-time
- **Simplified Tax Reporting**: Consolidated K-1s and capital account statements

#### For Financial Advisors
- **Product Shelf**: Curated catalog of vetted alternative investment products
- **Client Onboarding**: Streamlined suitability and accreditation workflows
- **Model Portfolios**: Pre-built alternative allocation strategies
- **Compliance Support**: Integrated suitability checks and audit documentation

#### For Fund Administrators
- **Automated NAV**: Daily/monthly NAV calculations with approval workflows
- **Reconciliation**: Automated bank reconciliation and cash management
- **Accounting**: General ledger, trial balance, and financial statements
- **Tax Processing**: K-1 generation, tax lot tracking, and distribution analysis

#### For Compliance Officers
- **Exception Management**: Real-time alerts for compliance breaches
- **Audit Trail**: Complete system-wide audit log of all activities
- **Regulatory Reporting**: Automated Form PF, Form D, and other regulatory filings
- **Risk Monitoring**: Concentration limits, investor eligibility, and portfolio constraints

---

## Market Problem & Solution

### Industry Challenges

#### 1. **Manual, Paper-Based Processes**
**Problem**: 
- Capital calls sent via DocuSign/email
- Manual tracking of investor responses
- Paper subscription documents
- Spreadsheet-based waterfall calculations

**MarX Solution**:
- Fully digital subscription and capital call workflows
- Automated investor communications with tracking
- Digital document vault with e-signature integration
- Automated waterfall engine with audit trail

#### 2. **Fragmented Technology Stack**
**Problem**: 
- Investor CRM (Salesforce)
- Fund accounting (Investran, eFront)
- Document management (Dropbox, SharePoint)
- Capital calls (separate system)
- Reporting (PowerPoint/Excel)
- No integration between systems

**MarX Solution**:
- Single integrated platform covering entire lifecycle
- Real-time event-driven architecture
- Central data repository (Apache Iceberg)
- Unified API for third-party integrations

#### 3. **Limited Investor Transparency**
**Problem**: 
- Investors receive quarterly PDF reports
- No access to real-time portfolio data
- Manual requests for documents and information
- Slow response times from fund managers

**MarX Solution**:
- Self-service Investor Portal with 24/7 access
- Real-time NAV and performance dashboards
- Document library with instant access
- Automated notifications and alerts

#### 4. **Regulatory Compliance Complexity**
**Problem**: 
- Manual tracking of accreditation status
- Spreadsheet-based compliance monitoring
- Risk of missed regulatory filings
- Limited audit trail

**MarX Solution**:
- Automated accreditation verification
- Rules engine for compliance monitoring
- Automated regulatory report generation
- Complete system-wide audit log

#### 5. **High Operating Costs**
**Problem**: 
- Large back-office teams for manual processing
- Errors requiring costly remediation
- Delayed distributions due to waterfall calculation complexity
- High fund administrator fees

**MarX Solution**:
- 60-80% reduction in operational headcount
- Automated workflows reducing human error
- Real-time waterfall calculations
- In-house fund administration capabilities

---

## Target Market & Users

### Primary Users (5 Personas)

#### 1. **General Partners (GPs) / Fund Managers**
**Who They Are**: Private equity, venture capital, and alternative asset management firms

**Their Needs**:
- Raise capital efficiently
- Manage investor relationships
- Automate fund operations
- Generate investor reports
- Ensure regulatory compliance
- Scale operations without linear cost growth

**What They Use**: GP Console (Port 3002)

**Key Jobs to Be Done**:
- Create and launch new funds
- Onboard and manage investors
- Execute capital calls and distributions
- Track portfolio company performance
- Generate quarterly investor reports
- Monitor fund-level metrics (AUM, IRR, MOIC)

---

#### 2. **Limited Partners (LPs) / Investors**
**Who They Are**: Institutional investors (pension funds, endowments), family offices, high-net-worth individuals

**Their Needs**:
- Monitor portfolio performance
- Access documents on-demand
- Respond to capital calls
- Track tax information
- View consolidated private markets exposure

**What They Use**: Investor Portal (Port 3001)

**Key Jobs to Be Done**:
- View holdings across multiple funds/GPs
- Download capital call notices and distribution statements
- Access K-1s and tax documents
- Track capital account balance
- Review quarterly fund reports
- Update banking and contact information

---

#### 3. **Financial Advisors / Wealth Managers**
**Who They Are**: RIAs, wirehouses, independent advisors serving high-net-worth clients

**Their Needs**:
- Recommend alternative investments to clients
- Simplify client onboarding into funds
- Track client allocations
- Generate consolidated reporting
- Ensure suitability and compliance

**What They Use**: Advisor Portal (Port 3007)

**Key Jobs to Be Done**:
- Browse vetted alternative investment products
- Check client suitability for specific investments
- Submit client subscription applications
- Build model portfolios with alt allocations
- Generate client proposals and reports
- Track compensation and referral fees

---

#### 4. **Fund Administrators**
**Who They Are**: Back-office teams handling NAV calculations, accounting, and investor servicing

**Their Needs**:
- Calculate NAV accurately and efficiently
- Maintain general ledger
- Reconcile cash accounts
- Process subscriptions and redemptions
- Generate financial statements
- Support audits

**What They Use**: Fund Admin Console (Port 3003)

**Key Jobs to Be Done**:
- Calculate daily/monthly NAV
- Post journal entries
- Reconcile bank accounts
- Process expense allocations
- Generate trial balance and financial statements
- Prepare K-1 tax packages
- Support year-end audit

---

#### 5. **Compliance Officers / Risk Managers**
**Who They Are**: Compliance professionals ensuring regulatory adherence and risk management

**Their Needs**:
- Monitor compliance breaches
- Track accreditation status
- File regulatory reports
- Maintain audit trail
- Manage exceptions

**What They Use**: Compliance Console (Port 3004)

**Key Jobs to Be Done**:
- Review investor accreditation documents
- Monitor concentration limits
- Track exception resolution
- Prepare Form PF and Form D filings
- Review system audit logs
- Investigate suspicious activity (AML)

---

## Core Business Functions

### 1. Fund Distribution & Marketing

**Purpose**: Enable fund managers to market and distribute investment products to investors and advisors

**Capabilities**:
- **Fund Catalog Management**: Create and maintain fund profiles with detailed terms, strategies, and performance data
- **Share Class Configuration**: Set up multiple share classes with different fee structures and minimums
- **Marketing Materials**: Store and distribute pitch decks, fact sheets, and offering documents
- **Product Shelf**: Curated marketplace for advisors to discover and recommend funds
- **Due Diligence**: Track advisor due diligence questionnaires and approvals

**Business Rules**:
- Funds must have approved prospectus before showing to advisors
- Accreditation and suitability requirements must be clearly disclosed
- Performance data must be net-of-fees and time-weighted
- Marketing materials must comply with SEC advertising rules

---

### 2. Investor Onboarding (KYC/AML)

**Purpose**: Digitize and automate the investor verification, accreditation, and suitability process

**Capabilities**:
- **Identity Verification**: Integration with Onfido, Jumio for document verification
- **Accreditation Verification**: Upload and verify income/net worth documentation
- **AML Screening**: Automated sanctions, PEP, and adverse media screening (Refinitiv, ComplyAdvantage)
- **Suitability Questionnaire**: Risk tolerance, investment objectives, concentration limits
- **Document Collection**: Secure upload and storage of KYC documents
- **Status Tracking**: Real-time visibility into onboarding workflow
- **Approval Workflows**: Multi-level review and approval process

**Business Process**:
1. Investor submits application
2. Upload identity documents (passport, driver's license)
3. Complete investor questionnaire
4. Upload accreditation documents (tax returns, broker statements)
5. System runs AML screening
6. Compliance officer reviews case
7. Approve/Reject decision
8. Investor account created (if approved)

**Typical Timeline**: 3-7 days (vs. 2-4 weeks manual)

---

### 3. Subscription Management

**Purpose**: Manage investor commitments and subscription workflows

**Capabilities**:
- **Subscription Agreement**: Digital subscription documents with e-signature (DocuSign integration)
- **Commitment Tracking**: Track unfunded commitments by investor
- **Subscription Acceptance**: GP reviews and accepts/rejects subscriptions
- **Capital Account Setup**: Initialize investor capital accounts
- **Waitlist Management**: Manage oversubscribed funds
- **Side Letter Management**: Track investor-specific terms and rights

**Business Rules**:
- Investor must complete KYC/AML before subscribing
- Subscription amount must meet fund/share class minimum
- Total commitments cannot exceed fund maximum size (unless oversubscribed)
- Side letters require GP approval
- Subscriptions are binding once accepted by GP

**Metrics Tracked**:
- Total commitments secured
- Subscription pipeline (pending, accepted, rejected)
- Fundraising progress (% of target reached)
- Average subscription size
- Time from initial interest to closed subscription

---

### 4. Fund Operations (Capital Calls & Distributions)

**Purpose**: Automate the process of calling capital from investors and distributing proceeds

#### Capital Calls
**Capabilities**:
- **Call Notice Creation**: Generate capital call notices with amounts, due dates, and wire instructions
- **Pro-Rata Calculation**: Automatically calculate each investor's share based on commitment percentage
- **Delivery**: Send notices via email/portal with acknowledgment tracking
- **Payment Tracking**: Mark payments received and reconcile against expected amounts
- **Reminder Automation**: Send reminders for unpaid calls
- **Default Handling**: Flag late/missed payments and calculate default interest

**Business Process**:
1. GP determines capital need (e.g., $10M for new investment)
2. System calculates pro-rata amounts per investor
3. GP reviews and approves call notice
4. System sends notices to all investors (email + portal)
5. Investors receive email with wire instructions
6. Payments arrive and are marked as received
7. System sends reminder for unpaid amounts
8. GP reviews payment status and follows up on defaults

**Typical Timeline**: 10-30 business days from notice to full payment

#### Distributions
**Capabilities**:
- **Distribution Waterfall**: Calculate LP/GP splits based on fund waterfall terms
- **Tax Withholding**: Calculate FDAP and state tax withholding
- **Distribution Notices**: Generate distribution statements with tax breakdown
- **Payment Processing**: Generate wire transfer files
- **Tax Reporting**: Track distributions for K-1 generation

**Business Process**:
1. Portfolio company exit generates proceeds
2. System calculates waterfall allocation (return of capital, preferred return, catch-up, carried interest)
3. Apply tax withholding rules
4. Generate distribution statements
5. Process wire transfers
6. Update capital account balances
7. Record for K-1 tax reporting

---

### 5. Waterfall Calculations

**Purpose**: Calculate profit splits between LPs and GPs according to fund terms

**Capabilities**:
- **Waterfall Models**: Support for American, European, and hybrid waterfalls
- **Tiered Structures**: Handle multiple tiers of carried interest
- **Hurdle Rates**: Preferred return calculations
- **Catch-Up Provisions**: GP catch-up calculations
- **Clawback Tracking**: Monitor GP clawback obligations
- **Scenario Analysis**: Model different exit scenarios

**Common Waterfall Example**:
1. **Return of Capital**: Return 100% of LP invested capital first
2. **Preferred Return**: Pay LPs 8% annual preferred return on invested capital
3. **Catch-Up**: Next 80% to GP until GP has received 20% of total profits
4. **Carried Interest**: Remaining 80/20 split (LP/GP)

**Calculation Frequency**: 
- Transaction-level (on each exit)
- Fund-level quarterly revaluation
- Final calculation at fund liquidation

---

### 6. NAV (Net Asset Value) Management

**Purpose**: Calculate and publish the fair value of fund portfolios

**Capabilities**:
- **Valuation Input**: Record portfolio company valuations
- **NAV Calculation**: Calculate total NAV (assets - liabilities)
- **Per-Share NAV**: Calculate NAV per share for open-ended funds
- **Approval Workflow**: Multi-level review and approval process
- **Publication**: Publish NAV to investor portal
- **Historical Tracking**: Maintain NAV history and time-series analysis
- **Reconciliation**: Reconcile NAV with accounting records

**NAV Calculation Formula**:
```
NAV = Fair Value of Investments 
      + Cash and Cash Equivalents 
      + Other Assets 
      - Accrued Expenses 
      - Management Fees Payable 
      - Other Liabilities
```

**Calculation Frequency**:
- Daily (for liquid strategies)
- Monthly (most private equity funds)
- Quarterly (some closed-end funds)

**Business Process**:
1. Portfolio managers submit valuations
2. Fund administrator calculates NAV
3. CFO reviews and approves
4. Auditor reviews (annually)
5. NAV published to investors

---

### 7. Compliance & Risk Management

**Purpose**: Ensure regulatory compliance and manage risk across the platform

**Capabilities**:

#### Regulatory Compliance
- **Form PF**: Prepare and file Form PF regulatory reports
- **Form D**: Blue sky and Form D registration tracking
- **AIFMD**: Alternative Investment Fund Managers Directive reporting (EU)
- **SEC Compliance**: Investment Advisers Act compliance monitoring
- **ERISA**: Track ERISA investor concentration

#### Investor Compliance
- **Accreditation Tracking**: Monitor expiration of accreditation documents
- **Concentration Limits**: Alert if investor exceeds concentration thresholds
- **Investment Suitability**: Continuous suitability monitoring
- **Beneficial Ownership**: Track beneficial owners and related parties

#### Operational Compliance
- **AML Monitoring**: Ongoing sanctions and PEP screening
- **Transaction Monitoring**: Flag suspicious transactions
- **Audit Trail**: Complete system-wide audit log
- **Exception Management**: Track and resolve compliance exceptions
- **Policy Enforcement**: Enforce investment policies and restrictions

**Exception Workflow**:
1. System detects compliance breach
2. Create exception case
3. Assign to compliance officer
4. Investigate and document resolution
5. Take corrective action
6. Close exception with approval
7. Report to regulators if required

---

### 8. Reporting & Analytics

**Purpose**: Generate investor reports, regulatory filings, and management dashboards

**Capabilities**:

#### Investor Reporting
- **Quarterly Reports**: Portfolio holdings, performance, valuations
- **Capital Statements**: Life-to-date capital contributions and distributions
- **K-1 Tax Packages**: Partnership tax forms and supporting schedules
- **Distribution Notices**: Distribution statements with tax breakdown
- **Annual Financial Statements**: Audited fund financials

#### Performance Reporting
- **IRR Calculations**: Time-weighted returns since inception
- **MOIC**: Multiple on Invested Capital
- **TVPI/DPI/RVPI**: Standard private markets metrics
- **Benchmark Comparison**: Compare against Cambridge Associates, Preqin benchmarks
- **Attribution Analysis**: Performance drivers by investment, sector, vintage

#### Management Reporting
- **AUM Dashboard**: Assets under management by fund, strategy, vintage
- **Fundraising Pipeline**: Capital raised vs. target
- **Deployment Pace**: Rate of capital deployment
- **Cash Management**: Projected capital calls and distributions
- **Portfolio Analytics**: Exposure by sector, geography, stage

#### Regulatory Reporting
- **Form PF**: Private fund regulatory filing
- **Form ADV**: Investment adviser registration
- **Form D**: Securities offering notice
- **State Filings**: Blue sky registrations

**Report Generation**:
- **Automated**: Scheduled reports sent via email
- **On-Demand**: Generate custom reports as needed
- **Interactive**: Drill-down dashboards in portals
- **API Access**: Programmatic report retrieval

---

### 9. Document Management

**Purpose**: Centralized repository for all fund and investor documents

**Capabilities**:
- **Document Upload**: Drag-and-drop document upload
- **Categorization**: Organize by document type (subscription docs, K-1s, reports, etc.)
- **Version Control**: Track document versions and changes
- **Access Control**: Role-based permissions
- **Search**: Full-text search across documents
- **E-Signature**: DocuSign integration for digital signatures
- **Retention Policies**: Automated retention and deletion policies
- **Audit Trail**: Track who accessed which documents when

**Document Types**:
- **Fund Documents**: Prospectus, LPA, offering memorandum, financial statements
- **Investor Documents**: Subscription agreements, side letters, KYC documents
- **Tax Documents**: K-1s, 1099s, tax certifications
- **Reports**: Quarterly reports, annual reports, special updates
- **Legal Documents**: Contracts, amendments, resolutions

**Storage**: MinIO (S3-compatible object storage) with encryption at rest

---

### 10. AI-Powered Intelligence

**Purpose**: Leverage artificial intelligence to automate tasks and generate insights

**Capabilities**:

#### Document Processing
- **OCR**: Extract data from scanned documents
- **Document Classification**: Automatically categorize uploaded documents
- **Data Extraction**: Pull key fields from subscription docs, tax forms, etc.

#### Intelligent Search
- **Semantic Search**: Natural language search across documents and data
- **RAG (Retrieval Augmented Generation)**: AI answers questions using fund data
- **Recommendation Engine**: Suggest relevant documents and insights

#### Report Generation
- **Automated Narratives**: Generate written commentary for investor reports
- **Performance Summaries**: Summarize quarter's key events and performance
- **Risk Alerts**: Flag potential issues requiring attention

#### Investment Analysis
- **Due Diligence**: Summarize investment memos and due diligence reports
- **Market Research**: Analyze market trends and competitive landscape
- **Portfolio Insights**: Identify investment themes and correlations

**AI Model**: Claude Sonnet (Anthropic) via AI Orchestrator microservice

---

## Platform Capabilities

### Technical Capabilities

#### 1. Multi-Tenancy
- **Tenant Isolation**: Complete data isolation between organizations
- **Shared Infrastructure**: All tenants run on shared platform (cost efficiency)
- **Tenant Header**: Every API request includes `X-Tenant-ID` header
- **Database Per Service**: Each microservice has its own database per tenant

#### 2. Event-Driven Architecture
- **Apache Kafka**: 24+ event topics for inter-service communication
- **Event Sourcing**: Complete audit trail of all system events
- **Async Processing**: Non-blocking operations for better performance
- **Event Replay**: Ability to rebuild state from event log

#### 3. API-First Design
- **RESTful APIs**: Standard HTTP/JSON APIs for all operations
- **API Gateway**: Central entry point with routing, auth, and rate limiting
- **Swagger Documentation**: Auto-generated API documentation
- **Versioning**: Support for multiple API versions (backward compatibility)

#### 4. Real-Time Updates
- **WebSocket Support**: Push notifications to frontend portals
- **Live Dashboards**: Real-time updates without page refresh
- **Activity Feeds**: Live feed of platform activity

#### 5. Scalability
- **Horizontal Scaling**: Add more instances to handle increased load
- **Load Balancing**: Distribute requests across service instances
- **Caching**: Redis caching for frequently accessed data
- **Database Connection Pooling**: Efficient database access

#### 6. Security
- **JWT Authentication**: Token-based authentication
- **Role-Based Access Control**: Granular permissions by user role
- **Data Encryption**: TLS in transit, AES-256 at rest
- **Audit Logging**: Complete audit trail of all system actions
- **MFA Support**: Multi-factor authentication for sensitive operations

#### 7. Integration
- **Third-Party APIs**: Integration with DocuSign, AML providers, identity verification
- **Webhooks**: Outbound webhooks for external system notifications
- **File Import/Export**: CSV, Excel, JSON import/export
- **SFTP**: Secure file transfer for bulk operations

---

## Portal Functionality

### 1. Investor Portal (Port 3001)

**Target Users**: Limited Partners (individual and institutional investors)

#### Dashboard
- **Portfolio Overview**: Total investment value, unrealized gains/losses
- **Recent Activity**: Recent capital calls, distributions, documents
- **Pending Actions**: Capital calls requiring payment, documents requiring signature
- **Performance Chart**: Portfolio value over time

#### My Holdings
- **Fund List**: All funds invested in with current values
- **Fund Details**: Commitment, funded amount, NAV, distributions, IRR
- **Share Class**: Share class details and terms
- **Documents**: Fund-specific documents (quarterly reports, K-1s)

#### Capital Calls
- **Pending Calls**: Upcoming capital calls requiring payment
- **Payment Status**: Track payment submission
- **Wire Instructions**: Bank details for payment
- **Call History**: Historical capital calls and payments
- **Download Notices**: PDF capital call notices

#### Distributions
- **Distribution History**: All distributions received from all funds
- **Tax Breakdown**: Return of capital, capital gains, ordinary income
- **Reinvestment**: Option to reinvest distributions (if available)
- **Payment Details**: Bank account where funds were sent

#### Documents
- **Document Library**: All documents organized by type and fund
- **K-1 Tax Forms**: Annual tax forms
- **Financial Statements**: Audited fund financials
- **Quarterly Reports**: Performance and portfolio updates
- **Subscription Documents**: Original subscription agreements
- **Search**: Full-text search across all documents

#### Profile & Settings
- **Contact Information**: Update email, phone, address
- **Banking Details**: Update wire transfer bank account
- **Tax Information**: Update tax forms (W-9, W-8BEN)
- **Communication Preferences**: Email notification settings
- **Password & Security**: Change password, enable MFA

---

### 2. GP Console (Port 3002)

**Target Users**: General Partners (fund managers, investor relations, investment professionals)

#### Dashboard
- **Fund Overview**: AUM, number of funds, number of investors
- **Pending Tasks**: Capital calls to send, onboarding approvals, reports due
- **Recent Activity**: Recent subscriptions, capital calls, distributions
- **Performance Summary**: Fund-level IRR, MOIC, DPI

#### Fund Management
- **Fund List**: All funds managed
- **Fund Details**: Terms, strategies, status, share classes
- **Create Fund**: Launch new fund with terms
- **Edit Fund**: Update fund details, close fund
- **Share Classes**: Create and manage multiple share classes

#### Investor Management
- **Investor Database**: All investors across all funds
- **Investor Details**: Contact info, holdings, capital account, documents
- **Onboarding Queue**: Pending onboarding cases requiring review
- **Investor Search**: Search investors by name, email, fund
- **Communication History**: Log of all investor communications

#### Capital Calls
- **Create Capital Call**: Specify amount, due date, notice text
- **Schedule Call**: Schedule future capital calls
- **Payment Tracking**: Track which investors have paid
- **Send Reminders**: Automated reminders for unpaid amounts
- **Default Management**: Flag and manage defaulted investors
- **Call History**: Historical capital calls across all funds

#### Distributions
- **Create Distribution**: Record exit or interim distribution
- **Waterfall Calculation**: View waterfall breakdown (LP/GP split)
- **Generate Notices**: Create distribution statements
- **Process Payments**: Initiate wire transfers
- **Distribution History**: Historical distributions by fund
- **Tax Reporting**: Track distributions for K-1s

#### Portfolio Management
- **Portfolio Companies**: List of all portfolio investments
- **Valuations**: Update quarterly valuations
- **Add Investment**: Record new investment
- **Mark Exit**: Record realization/exit
- **Performance Tracking**: Track IRR and MOIC by investment

#### Reporting
- **Generate Reports**: Create quarterly investor reports
- **Report Templates**: Customize report templates
- **Approval Workflow**: Review and approve reports before sending
- **Distribution**: Send reports to investors via email/portal
- **Report History**: Archive of all reports generated

#### Analytics
- **Performance Dashboard**: Fund-level performance metrics
- **Investor Analytics**: Investor concentration, demographics
- **Pipeline**: Fundraising pipeline and commitments
- **Cash Flow**: Projected capital calls and distributions
- **Deployment**: Capital deployment pace and dry powder

---

### 3. Fund Admin Console (Port 3003)

**Target Users**: Fund administrators, accountants, back-office operations

#### Dashboard
- **Pending NAVs**: NAV calculations requiring completion/approval
- **Reconciliation Items**: Outstanding reconciliation items
- **Task Queue**: Accounting tasks requiring attention
- **Period Status**: Current accounting period status

#### NAV Management
- **Calculate NAV**: Input portfolio valuations and calculate NAV
- **Review NAV**: Review NAV calculations and supporting schedules
- **Approve NAV**: Multi-level approval workflow
- **Publish NAV**: Publish NAV to investor portal
- **NAV History**: Historical NAV time series
- **NAV Reconciliation**: Reconcile NAV to general ledger

#### Accounting
- **General Ledger**: Chart of accounts and account balances
- **Journal Entries**: Post manual journal entries
- **Trial Balance**: Generate trial balance report
- **Financial Statements**: Balance sheet, P&L, cash flow
- **Period Close**: Month-end and year-end close procedures

#### Cash Management
- **Bank Reconciliation**: Import bank statements and reconcile
- **Cash Position**: Current cash balances by fund
- **Cash Flow Forecast**: Projected cash inflows/outflows
- **Wire Transfers**: Initiate and track wire transfers

#### Capital Events
- **Process Subscriptions**: Record new investor subscriptions
- **Process Redemptions**: Process investor redemptions (open-ended funds)
- **Transfers**: Process investor transfers
- **Capital Calls**: Record capital contributions
- **Distributions**: Record distributions paid

#### Expense Management
- **Record Expenses**: Post fund expenses (management fees, audit, legal)
- **Expense Allocation**: Allocate expenses across share classes
- **Fee Calculations**: Calculate management and performance fees
- **Accruals**: Manage expense accruals

#### Tax Reporting
- **K-1 Generation**: Generate partnership K-1 tax forms
- **Tax Lot Tracking**: Track tax lots for distributions
- **Withholding**: Calculate and report tax withholding
- **Tax Packages**: Assemble complete investor tax packages

#### Audit Support
- **Audit Trail**: Complete transaction history
- **Supporting Documents**: Attach documentation to transactions
- **Confirmations**: Generate investor confirmations
- **Audit Reports**: Generate reports for auditors

---

### 4. Compliance Console (Port 3004)

**Target Users**: Compliance officers, risk managers, legal counsel

#### Dashboard
- **Open Exceptions**: Active compliance exceptions
- **Recent Alerts**: Recent compliance alerts
- **Upcoming Deadlines**: Regulatory filings due
- **Risk Metrics**: Key risk indicators

#### Investor Compliance
- **Accreditation Tracking**: Monitor accreditation document expiration
- **Review Queue**: Documents waiting for compliance review
- **Approve/Reject**: Approve or reject onboarding cases
- **Accreditation Reports**: Report of investor accreditation status

#### Exception Management
- **Exception List**: All compliance exceptions
- **Exception Details**: Breach description, affected parties, status
- **Assign Cases**: Assign exceptions to team members
- **Investigation**: Document investigation and resolution
- **Close Exception**: Close exception with approval
- **Exception Reports**: Summary reports for management

#### Regulatory Filings
- **Form PF**: Prepare and file Form PF
- **Form D**: Track blue sky registrations
- **State Filings**: Track state-by-state registrations
- **Filing Calendar**: Calendar of filing deadlines
- **Filing History**: Archive of all filings submitted

#### AML Monitoring
- **AML Screening**: Run sanctions and PEP screening
- **Adverse Media**: Review adverse media hits
- **Transaction Monitoring**: Review flagged transactions
- **SAR Filings**: File Suspicious Activity Reports

#### Audit Trail
- **Activity Log**: Complete system-wide audit log
- **User Actions**: Filter by user, action type, date range
- **Data Changes**: Track all data modifications
- **Export Logs**: Export logs for audit purposes

#### Policy Management
- **Investment Policies**: Define and enforce investment policies
- **Concentration Limits**: Set and monitor concentration limits
- **Restricted Lists**: Maintain restricted investor/company lists
- **Approval Rules**: Configure multi-level approval workflows

---

### 5. Advisor Portal (Port 3007)

**Target Users**: Financial advisors, wealth managers, registered investment advisors (RIAs)

#### Dashboard
- **Client Overview**: Total clients, total AUM in alternatives
- **Recent Activity**: Recent client subscriptions and activity
- **Pending Items**: Client onboardings pending, proposals awaiting signature
- **Performance**: Advisor-level performance metrics

#### Product Shelf
- **Fund Catalog**: Browse all available alternative investments
- **Fund Details**: Performance, terms, strategies, minimums, fees
- **Due Diligence**: Access due diligence questionnaires (DDQs)
- **Documents**: Prospectus, fact sheets, offering memorandum
- **Compare Products**: Side-by-side comparison of funds
- **Favorites**: Save favorite products for quick access

#### Client Management
- **Client List**: All clients with alternative investments
- **Client Profile**: Client contact info, risk profile, holdings
- **Add Client**: Onboard new client
- **Client Dashboard**: Client-specific portfolio view
- **Communication Log**: History of client interactions

#### Client Onboarding
- **Suitability Questionnaire**: Risk tolerance and investment objectives
- **Accreditation Check**: Verify accredited investor status
- **Document Collection**: Collect required KYC documents
- **Subscription Submission**: Submit client subscription
- **Status Tracking**: Track onboarding progress

#### Model Portfolios
- **Pre-Built Models**: Access pre-built alternative allocation models
- **Create Model**: Build custom model portfolio
- **Recommended Allocations**: 5%, 10%, 15%, 20% alternative allocations
- **Rebalancing**: Model portfolio rebalancing recommendations

#### Proposals
- **Create Proposal**: Build client proposal with recommended investments
- **Customize**: Add narrative, disclosures, marketing materials
- **Send to Client**: Email proposal to client
- **E-Signature**: Collect client signature (DocuSign)
- **Proposal Tracking**: Track proposal status (sent, viewed, signed)

#### Reporting Hub
- **Client Reports**: Generate client-facing reports
- **Consolidated Views**: Aggregate across multiple GPs
- **Performance Reports**: Track client alternative performance
- **Tax Reports**: Access client K-1s and tax documents

#### Service Center
- **Support Tickets**: Submit support tickets to platform or GPs
- **Help Center**: Knowledge base and FAQs
- **Contact Info**: Contact information for GPs and administrators

#### Compensation
- **Commission Tracking**: Track referral fees and commissions
- **Payment History**: Historical commission payments
- **Commission Reports**: Export commission reports

---

## Key Business Workflows

### Workflow 1: Investor Onboarding & Subscription

**Actors**: Investor, Financial Advisor, Compliance Officer, GP

**Trigger**: Investor expresses interest in subscribing to a fund

**Steps**:
1. **Investor Discovery** (Advisor Portal)
   - Advisor searches product shelf
   - Reviews fund details and due diligence materials
   - Determines suitability for client

2. **Suitability Assessment** (Advisor Portal)
   - Client completes risk tolerance questionnaire
   - Advisor reviews suitability
   - System flags any suitability concerns

3. **Accreditation Verification** (Onboarding Service)
   - Client uploads accreditation documents (tax returns, brokerage statements)
   - System validates documents meet accreditation thresholds
   - Advisor or compliance officer reviews and approves

4. **KYC/AML** (Onboarding Service)
   - Client uploads identity documents (passport, driver's license)
   - System runs identity verification (Onfido/Jumio)
   - System runs AML screening (sanctions, PEP, adverse media)
   - Compliance officer reviews results

5. **Subscription Document** (Subscriptions Service)
   - Client completes digital subscription agreement
   - System validates subscription meets fund minimum
   - Client e-signs document (DocuSign)
   - System generates PDF and stores in document vault

6. **Compliance Review** (Compliance Console)
   - Compliance officer reviews complete onboarding case
   - Checks all documents complete and verified
   - Approves or rejects case
   - If rejected, system notifies investor with reason

7. **GP Acceptance** (GP Console)
   - GP reviews subscription request
   - Verifies fund capacity available
   - Accepts subscription
   - System creates investor capital account

8. **Confirmation** (Investor Portal)
   - Investor receives confirmation email
   - Can login to Investor Portal to view investment
   - Awaits first capital call

**Timeline**: 3-7 days (vs. 2-4 weeks with manual process)

**Outcome**: Investor is fully onboarded and subscribed to fund

---

### Workflow 2: Capital Call Execution

**Actors**: GP, Investors, Fund Administrator

**Trigger**: GP needs to call capital from investors (e.g., for new investment)

**Steps**:
1. **Determine Capital Need** (GP Console)
   - GP determines amount needed (e.g., $10M for new acquisition)
   - Specifies funds to call from (can be multiple funds)

2. **Create Capital Call** (GP Console → FundOps Service)
   - GP specifies total amount to call
   - System calculates pro-rata amounts per investor
   - GP sets due date (typically 10-30 business days notice)
   - GP enters call purpose and wire instructions
   - GP reviews calculated amounts for each investor

3. **Approve Capital Call** (GP Console)
   - GP approves capital call notice
   - System locks in amounts and due date

4. **Distribute Notice** (FundOps Service)
   - System sends email to all investors with notice
   - Email includes amount due, due date, wire instructions, call notice PDF
   - Notice also appears in Investor Portal
   - System sets reminder schedule

5. **Investor Response** (Investor Portal)
   - Investor logs into portal
   - Views capital call notice
   - Downloads wire instructions
   - Initiates wire transfer from bank

6. **Payment Reception** (Fund Admin Console)
   - Bank wires arrive in fund bank account
   - Fund administrator imports bank statement
   - System matches payments to capital call line items
   - Administrator confirms payment received

7. **Track Outstanding** (GP Console)
   - GP monitors payment status dashboard
   - System shows paid, pending, overdue amounts
   - System sends automated reminders to non-responders
   - GP follows up personally on late payments

8. **Handle Defaults** (GP Console)
   - System flags payments overdue by X days
   - GP initiates default process if needed
   - System calculates default interest
   - Legal process initiated for serious defaults

9. **Accounting** (Fund Admin Console)
   - Fund administrator posts capital contributions to general ledger
   - Updates investor capital account balances
   - Reconciles total received to capital call amount

10. **Close Capital Call** (FundOps Service)
    - Once 100% collected (or GP closes with exceptions), mark complete
    - System archives capital call
    - Updates fund metrics (% called, dry powder remaining)

**Timeline**: 10-30 days from notice to full collection

**Outcome**: GP has collected capital needed for investment

---

### Workflow 3: Portfolio Company Exit & Distribution

**Actors**: GP, Fund Administrator, Investors

**Trigger**: Portfolio company exit generates proceeds

**Steps**:
1. **Record Exit** (GP Console)
   - GP records portfolio company exit
   - Enters gross proceeds amount
   - Enters any transaction costs
   - System calculates net proceeds to fund

2. **Waterfall Calculation** (Waterfall Service)
   - System pulls fund waterfall terms from catalog
   - Calculates LP vs. GP allocation
   - Applies waterfall tiers:
     - Return of capital to LPs
     - Preferred return (8% hurdle) to LPs
     - GP catch-up
     - Carried interest split (80/20 LP/GP)
   - Generates detailed waterfall schedule

3. **Tax Calculation** (Fund Admin Console)
   - Fund administrator determines character of distribution:
     - Return of capital (non-taxable)
     - Capital gain (long-term, short-term)
     - Ordinary income
   - Applies tax withholding for foreign investors
   - Calculates state tax withholding if required

4. **Generate Distribution Statement** (Reporting Service)
   - System generates distribution statement for each investor
   - Includes: amount, tax breakdown, wire date
   - Generates PDF notice

5. **Approve Distribution** (GP Console)
   - GP reviews waterfall and investor allocations
   - Approves distribution for processing

6. **Process Payments** (Fund Admin Console)
   - Fund administrator generates wire transfer file
   - Uploads to bank for processing
   - Bank executes wire transfers to investors

7. **Investor Notification** (Investor Portal)
   - System sends distribution notice to investors
   - Notice appears in Investor Portal
   - Investors can download distribution statement

8. **Accounting** (Fund Admin Console)
   - Fund administrator posts distribution to general ledger
   - Updates investor capital account balances
   - Records for K-1 tax preparation

9. **Performance Update** (NAV Service)
   - System recalculates fund NAV post-distribution
   - Updates fund IRR, MOIC, DPI metrics
   - Publishes to dashboards

**Timeline**: 5-10 business days from exit close to investor payment

**Outcome**: Investors receive their share of portfolio company proceeds

---

### Workflow 4: Quarterly NAV Calculation & Reporting

**Actors**: Fund Administrator, GP, Auditor

**Trigger**: End of accounting quarter

**Steps**:
1. **Collect Valuations** (GP Console)
   - GP submits quarterly valuations for each portfolio company
   - Provides valuation methodology and supporting documentation
   - Enters via web form or uploads CSV

2. **Calculate NAV** (Fund Admin Console)
   - Fund administrator enters valuations into system
   - System sums fair value of all investments
   - Adds: cash, interest receivable, other assets
   - Subtracts: accrued expenses, management fees payable, liabilities
   - Formula: NAV = Assets - Liabilities

3. **Review & Reconcile** (Fund Admin Console)
   - Fund administrator reconciles NAV to general ledger
   - Checks for discrepancies
   - Investigates and resolves any differences
   - Documents assumptions and judgments

4. **Approval Workflow** (Fund Admin Console)
   - Fund administrator submits NAV for approval
   - CFO reviews and approves
   - GP investment committee reviews and approves
   - Auditor reviews (annual or semi-annual)

5. **Publish NAV** (NAV Service)
   - Once approved, system publishes NAV
   - Updates investor portal with new NAV
   - Investors receive email notification

6. **Generate Reports** (Reporting Service)
   - System generates quarterly investor report:
     - Performance overview (IRR, MOIC, TVPI, DPI, RVPI)
     - Portfolio holdings list with valuations
     - Capital activity (calls, distributions)
     - Market commentary and outlook
   - GP can customize narrative sections
   - System generates PDF report

7. **Review Reports** (GP Console)
   - GP reviews draft reports
   - Makes edits to commentary
   - Approves reports for distribution

8. **Distribute Reports** (Reporting Service)
   - System sends reports to investors via email
   - Reports also available in Investor Portal
   - Notifications sent

9. **Performance Analytics** (GP Console)
   - System updates performance dashboards
   - Benchmarks against industry (Cambridge Associates, Preqin)
   - Attribution analysis by investment

**Timeline**: 45-60 days after quarter-end

**Outcome**: Investors receive quarterly NAV and performance report

---

### Workflow 5: Year-End Tax Reporting (K-1 Generation)

**Actors**: Fund Administrator, Tax Accountant, Auditor, Investors

**Trigger**: End of tax year (December 31)

**Steps**:
1. **Close Books** (Fund Admin Console)
   - Fund administrator closes annual accounting period
   - Ensures all transactions posted
   - Reconciles all accounts
   - Prepares adjusting journal entries

2. **Audit** (External Process)
   - External auditor audits fund financial statements
   - Reviews NAV calculations, valuations
   - Tests internal controls
   - Issues audit opinion

3. **Tax Preparation** (Fund Admin Console)
   - Tax accountant prepares partnership tax return (Form 1065)
   - Calculates each partner's share of income, gains, losses
   - Allocates income items by tax character:
     - Ordinary income
     - Capital gains (short-term, long-term)
     - Interest income
     - Return of capital

4. **K-1 Generation** (Reporting Service)
   - System generates Schedule K-1 for each investor
   - Includes all required tax information:
     - Partner's share of income/loss
     - Separately stated items
     - Capital account activity
     - Basis calculations
   - Generates PDF K-1s

5. **Review K-1s** (Fund Admin Console)
   - Tax accountant reviews K-1s for accuracy
   - Cross-checks to tax return
   - Approves K-1s for distribution

6. **Distribute K-1s** (Reporting Service)
   - System sends K-1s to investors via email
   - K-1s available in Investor Portal
   - Some investors may require hard copy mailing

7. **Amended K-1s** (if needed)
   - If errors discovered, system tracks amended K-1s
   - Sends amended K-1s with clear labeling
   - Notifies investors of changes

8. **Tax Reporting** (Various)
   - File Form 1065 with IRS
   - File state tax returns
   - Issue 1099s for interest income (if applicable)

**Timeline**: K-1s due March 15 (or September 15 with extension)

**Outcome**: Investors receive K-1s to file their personal tax returns

---

## Business Benefits

### For General Partners

#### Operational Efficiency
- **60-80% reduction in back-office headcount**: Automate capital calls, distributions, and reporting
- **50% faster fundraising**: Digital onboarding cuts time from weeks to days
- **90% faster capital call processing**: Automated notices, payment tracking, and reminders
- **75% faster reporting**: Automated report generation vs. manual PowerPoint

#### Cost Savings
- **Reduce fund admin fees**: In-house NAV and accounting capabilities
- **Lower compliance costs**: Automated regulatory reporting and exception management
- **Eliminate paper/postage**: 100% digital document delivery
- **Reduce audit costs**: Complete audit trail and reconciliation tools

#### Investor Experience
- **24/7 self-service portal**: Investors access information anytime
- **Faster response times**: Automated answers to common questions (AI chatbot)
- **Transparency**: Real-time NAV and performance data
- **Better communication**: Automated notifications and alerts

#### Scale
- **Manage 10x more investors**: With same headcount
- **Launch funds faster**: Fund setup in hours vs. weeks
- **Multi-fund management**: Single platform for all funds
- **Global expansion**: Multi-currency, multi-language support

#### Compliance & Risk
- **Automated regulatory reporting**: Form PF, Form D, state filings
- **Complete audit trail**: Never lose documentation
- **Real-time risk monitoring**: Concentration limits, investor eligibility
- **Reduced errors**: Eliminate manual calculation errors

---

### For Limited Partners

#### Transparency
- **Real-time portfolio access**: View holdings 24/7
- **Performance tracking**: Daily/monthly NAV updates
- **Transaction history**: Complete audit trail
- **Document access**: Instant access to all documents

#### Convenience
- **Self-service portal**: No need to call/email GP for information
- **Consolidated view**: All private market holdings in one place
- **Mobile access**: Access on phone/tablet
- **Paperless**: All documents digital

#### Tax Time
- **Easy K-1 access**: Download K-1s as soon as available
- **Historical statements**: Access prior year documents
- **Distribution tracking**: Track return of capital vs. gains
- **Capital account statements**: Life-to-date capital activity

---

### For Financial Advisors

#### Client Service
- **Better client experience**: Modern, digital onboarding
- **Transparency**: Clients get same level of reporting as direct investors
- **Simplified onboarding**: Submit client subscriptions in minutes
- **Consolidated reporting**: View all client alternative holdings

#### Business Growth
- **More alternative allocations**: Easier to recommend alternatives
- **Faster onboarding**: Close subscriptions faster
- **Client retention**: Better service = happier clients
- **Referral fees**: Track and receive referral compensation

#### Efficiency
- **Product research**: All due diligence materials in one place
- **Suitability documentation**: Automated suitability checks
- **Compliance**: Built-in compliance safeguards
- **Time savings**: Less administrative work

---

### For Fund Administrators

#### Operational Efficiency
- **Automated NAV calculations**: 50% faster NAV process
- **Reconciliation tools**: Automated bank reconciliation
- **Workflow automation**: Approval workflows and task queues
- **Reduced manual entry**: Bulk import of data

#### Accuracy
- **Calculation engines**: Eliminate spreadsheet errors
- **Validation rules**: Catch errors before they become problems
- **Reconciliation**: Ensure ledger balances to NAV
- **Audit trail**: Support for year-end audit

#### Client Service
- **Faster deliverables**: Meet tight reporting deadlines
- **Better reporting**: Professional, automated reports
- **Transparency**: Clients can self-serve for many requests
- **Less rework**: Fewer client questions and corrections

---

### For Compliance Officers

#### Risk Management
- **Real-time monitoring**: Continuous compliance monitoring
- **Automated alerts**: Flagged exceptions immediately
- **Centralized dashboard**: See all compliance issues in one place
- **Historical tracking**: Trend analysis of compliance metrics

#### Regulatory Compliance
- **Automated filings**: Generate Form PF, Form D, state filings
- **Filing calendar**: Never miss a deadline
- **Documentation**: Complete records for regulators
- **AML monitoring**: Continuous sanctions/PEP screening

#### Audit Support
- **Audit trail**: Complete system-wide audit log
- **Export capabilities**: Provide data to auditors/regulators
- **Retention policies**: Automatic document retention
- **Access reports**: Who accessed what, when

---

## Competitive Advantages

### 1. Integrated Platform
**vs. Legacy Point Solutions**: 
- Traditional: Separate systems for fund accounting, investor portal, capital calls, reporting
- MarX: Single integrated platform covering entire lifecycle

**Benefits**:
- Data consistency across modules
- No duplicate data entry
- Real-time updates across system
- Lower total cost of ownership

---

### 2. Modern Technology Stack
**vs. Legacy Systems**:
- Traditional: Monolithic applications, client-server architecture, desktop software
- MarX: Cloud-native, microservices, mobile-friendly web apps

**Benefits**:
- Better performance and scalability
- Mobile accessibility
- No software installation required
- Automatic updates

---

### 3. SaaS Model
**vs. On-Premise Software**:
- Traditional: Large upfront license fees, IT infrastructure required, manual upgrades
- MarX: Subscription pricing, cloud-hosted, automatic updates

**Benefits**:
- Lower upfront costs
- Predictable monthly pricing
- No IT infrastructure needed
- Always on latest version

---

### 4. AI-Powered
**vs. Manual Processes**:
- Traditional: Manual document review, manual data entry, spreadsheet analysis
- MarX: AI document extraction, automated insights, predictive analytics

**Benefits**:
- 10x faster document processing
- Intelligent search and recommendations
- Automated report generation
- Proactive alerts and insights

---

### 5. Event-Driven Architecture
**vs. Batch Processing**:
- Traditional: Nightly batch jobs, delayed data updates, polling for changes
- MarX: Real-time event streaming, instant updates, push notifications

**Benefits**:
- Real-time dashboards
- Instant notifications
- Better performance
- Easier integrations

---

### 6. Multi-Tenant SaaS
**vs. Single-Tenant**:
- Traditional: Dedicated instance per customer, higher costs, slower updates
- MarX: Shared infrastructure, lower costs, instant updates for all

**Benefits**:
- Lower costs (shared infrastructure)
- Faster feature releases
- Better security (centralized patching)
- Network effects (aggregated data insights)

---

## Technology Architecture

### Backend Architecture

#### Microservices Design
- **10 independent services**: Each owns specific business domain
- **Domain-Driven Design**: Services aligned to bounded contexts
- **Independent deployment**: Deploy services independently
- **Technology flexibility**: Each service can use different tools if needed

#### API Gateway Pattern
- **Single entry point**: All client requests through gateway
- **Cross-cutting concerns**: Auth, CORS, rate limiting, logging
- **Service routing**: Route requests to appropriate backend service
- **Load balancing**: Distribute load across service instances

#### Event-Driven Architecture
- **Apache Kafka**: Event streaming backbone
- **24+ topics**: Granular event types per business event
- **Async communication**: Services communicate via events
- **Event sourcing**: Complete history of all events

#### Data Architecture
- **Database per service**: Each service has its own PostgreSQL database
- **No shared databases**: Ensures service independence
- **Eventual consistency**: Accept eventual consistency for better scalability
- **API-based data access**: Services expose data via APIs (no direct DB access)

---

### Frontend Architecture

#### React Single-Page Apps
- **5 separate apps**: One per user persona
- **React 18.2**: Modern React with hooks
- **TypeScript**: Type safety and better IDE support
- **Vite**: Fast build tool and dev server

#### Shared Design System
- **Tailwind CSS**: Utility-first CSS framework
- **Shared components**: Reusable UI components across portals
- **Consistent UX**: Same look and feel across all portals
- **Theme support**: Customizable branding

#### State Management
- **React Hooks**: useState, useEffect, useContext
- **Local state**: Component-level state for UI
- **API state**: Server state via API calls
- **No Redux**: Keep it simple with hooks

---

### Infrastructure

#### Containerization
- **Docker**: All services containerized
- **Container images**: Separate image per service
- **Docker Compose**: Local development environment
- **Reproducible**: Identical environment dev to prod

#### Kubernetes (Production)
- **Orchestration**: Automated deployment, scaling, management
- **High availability**: Multiple replicas per service
- **Auto-scaling**: Scale up/down based on load
- **Self-healing**: Automatic restart of failed containers

#### Cloud-Native
- **Cloud-agnostic**: Runs on AWS, Azure, GCP
- **Object storage**: MinIO (S3-compatible)
- **Managed databases**: Cloud-provided PostgreSQL
- **Managed Kafka**: Cloud-provided Kafka (MSK, Confluent)

---

### Security Architecture

#### Authentication
- **JWT tokens**: Stateless authentication
- **OAuth 2.0**: Industry-standard protocol
- **SSO support**: Integration with corporate identity providers
- **Multi-factor authentication**: Optional MFA for sensitive operations

#### Authorization
- **Role-Based Access Control (RBAC)**: Permissions by user role
- **Tenant isolation**: Complete data isolation between tenants
- **Row-level security**: Database-level tenant isolation
- **API-level security**: Every API checks permissions

#### Data Security
- **Encryption in transit**: TLS 1.3 for all API calls
- **Encryption at rest**: AES-256 encryption in databases and object storage
- **Key management**: Cloud KMS for key rotation
- **Data masking**: PII data masked in logs

#### Compliance
- **SOC 2 Type II**: Security, availability, confidentiality
- **GDPR**: Data privacy and right to deletion
- **CCPA**: California privacy law compliance
- **Audit logging**: Complete audit trail of all actions

---

## Data Management & Compliance

### Data Model

#### Core Entities
- **Tenant**: Top-level organization (GP firm)
- **Fund**: Investment fund with terms and status
- **ShareClass**: Different classes per fund
- **Investor**: Individual or institutional investor
- **Subscription**: Investor commitment to fund
- **CapitalCall**: Request for capital from investors
- **Distribution**: Payment of proceeds to investors
- **PortfolioCompany**: Investment in underlying company
- **NAV**: Net asset value snapshot
- **Document**: Files (PDFs, spreadsheets, images)

#### Relationships
- Tenant has many Funds
- Fund has many ShareClasses
- Fund has many Investors (via Subscriptions)
- Subscription has many CapitalCalls
- Subscription has many Distributions
- Fund has many PortfolioCompanies
- Fund has many NAVs
- Many-to-Many: Investors can invest in multiple Funds

---

### Data Flow

#### Data Ingestion
- **API**: Frontend posts data via REST APIs
- **File upload**: CSV, Excel imports via file upload
- **Integrations**: Third-party data via webhooks/APIs
- **Events**: Data changes published as Kafka events

#### Data Processing
- **Validation**: API layer validates all inputs
- **Business logic**: Services apply business rules
- **Calculations**: Automated calculations (waterfall, NAV)
- **Events**: Publish events for downstream processing

#### Data Storage
- **Operational databases**: PostgreSQL per service
- **Object storage**: MinIO/S3 for documents
- **Event log**: Kafka for event history
- **Cache**: Redis for frequently accessed data

#### Data Distribution
- **API responses**: Real-time data via APIs
- **Portal UIs**: Frontend displays data in user interfaces
- **Reports**: PDF/Excel reports generated on-demand
- **Exports**: Bulk data exports via CSV/Excel

---

### Data Governance

#### Data Ownership
- **Tenant owns their data**: Complete ownership model
- **No cross-tenant access**: Strict tenant isolation
- **Data portability**: Export all data at any time
- **Right to deletion**: Delete all data on request (GDPR)

#### Data Quality
- **Validation rules**: Input validation on all fields
- **Referential integrity**: Foreign key constraints
- **Business rules**: Domain-specific validation
- **Data cleansing**: Automated cleanup and normalization

#### Data Retention
- **Retention policies**: Configurable per document type
- **Automatic archival**: Move old data to archive storage
- **Legal hold**: Ability to prevent deletion for legal matters
- **Secure deletion**: Secure wipe when deleted

---

### Compliance & Regulatory

#### Regulatory Requirements

**United States**:
- **Investment Advisers Act**: Required for investment advisers
- **Form PF**: Private fund reporting
- **Form D**: Securities offering notice
- **Blue Sky Laws**: State-by-state registration
- **ERISA**: Rules for retirement plan investors
- **Patriot Act**: AML/KYC requirements

**Europe**:
- **AIFMD**: Alternative Investment Fund Managers Directive
- **MiFID II**: Markets in Financial Instruments Directive
- **GDPR**: General Data Protection Regulation

**Global**:
- **FATCA**: Foreign Account Tax Compliance Act
- **CRS**: Common Reporting Standard

#### Compliance Features

**Investor Compliance**:
- Accreditation verification and tracking
- Qualified purchaser status verification
- Beneficial ownership tracking (FinCEN)
- Concentration limit monitoring
- Investor eligibility checks

**Fund Compliance**:
- 3(c)(1) / 3(c)(7) status monitoring
- Investor count limits (99 / 499)
- Minimum investment enforcement
- Geographic/entity restrictions

**Transaction Compliance**:
- Suspicious activity monitoring (AML)
- Sanctions screening (OFAC)
- PEP screening
- Transaction limits and alerts

**Reporting Compliance**:
- Form PF preparation and filing
- Form D filing and amendments
- State notice filings
- AIFMD reporting (EU)

---

## Conclusion

Private MarX is a comprehensive, modern platform that brings the private markets industry into the digital age. By integrating fund distribution, investor onboarding, fund operations, compliance, and reporting into a single cloud-native SaaS platform, MarX delivers:

✅ **Operational efficiency**: 60-80% reduction in manual work  
✅ **Cost savings**: Lower operating costs and fund admin fees  
✅ **Better investor experience**: Self-service transparency and speed  
✅ **Regulatory compliance**: Automated compliance and audit trails  
✅ **Scalability**: Manage 10x more investors with same headcount  
✅ **Modern technology**: Cloud-native, mobile-friendly, AI-powered  

The platform serves all participants in the private markets ecosystem—GPs, LPs, advisors, fund administrators, and compliance officers—on a single integrated platform with role-specific interfaces and workflows tailored to each persona's needs.

---

**Document Version**: 1.0  
**Last Updated**: February 24, 2026  
**Maintained By**: ArunL  
**For Questions**: Contact ArunL
