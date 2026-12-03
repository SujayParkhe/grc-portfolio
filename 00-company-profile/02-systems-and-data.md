# SkyFin Case Study, Part 2: Systems and Data

> **Fictional company**, created for portfolio purposes. Facts come from [skyfin-key-facts.md](skyfin-key-facts.md).

## 1. Architecture

```mermaid
flowchart LR
    U[Customers: Android / iOS app] --> CF[CloudFront + AWS WAF]
    P[Partner apps] -->|Lending API, API keys| AG[API Gateway]
    CF --> ALB[Load balancer]
    AG --> ALB
    ALB --> EKS[EKS cluster: Node.js microservices]
    EKS --> RDS[(PostgreSQL on RDS)]
    EKS --> S3[(S3: documents, reports)]
    EKS --> RED[(Redis: sessions, cache)]
    EKS --> EXT[QuickKYC, PayBridge, credit bureaus, NBFC APIs]
    ADM[Internal admin panel] --> EKS
    STAFF[Staff: Google SSO] --> ADM
    EKS --> DW[(Redshift data warehouse)]
    DW --> BI[Metabase dashboards]
```

**Environments:** production, staging and development, each in a separate AWS account. Staging sometimes gets a copy of production data for testing, without masking.

## 2. Main systems

| # | System | What it does | Hosted | Owner | Criticality |
| --- | --- | --- | --- | --- | --- |
| S1 | Customer app (Android, iOS) | Loan application, KYC, repayments | App stores + AWS backend | Head of Product | High |
| S2 | Loan origination service | Applications, eligibility, offers, loan files to NBFCs | AWS EKS | CTO | High |
| S3 | KYC service | Calls QuickKYC, stores documents and selfie | AWS EKS + S3 | CTO | High |
| S4 | Repayment & mandate service | E-mandates, repayment tracking via PayBridge | AWS EKS | CTO | High |
| S5 | Lending API | B2B access for partner apps | AWS API Gateway + EKS | CTO | High |
| S6 | Admin panel | Support and collections staff view customer profiles | AWS EKS | Head of Customer Support | High |
| S7 | Core database | All customer, loan and repayment records | AWS RDS PostgreSQL | CTO | High |
| S8 | Document store | KYC images, bank statements, salary slips, loan agreements | AWS S3 | CTO | High |
| S9 | Data warehouse + dashboards | Reporting, credit models, business metrics | AWS Redshift + Metabase | Head of Data | Medium |
| S10 | Source code + CI/CD | Code, build and deploy pipelines | GitHub + GitHub Actions | CTO | High |
| S11 | Google Workspace | Email, documents, SSO | Google cloud | Head of InfoSec | Medium |
| S12 | Helpdesk (HelpLoop) | Customer tickets and complaints | Vendor SaaS | Head of Customer Support | Medium |
| S13 | Call centre (CallConnect) | Calls and recordings | Vendor SaaS | Head of Customer Support | Medium |
| S14 | HR system | Employee records, payroll | Vendor SaaS | Head of People | Medium |
| S15 | Laptops | 172 company laptops (macOS and Windows) | Office and home | Head of InfoSec | Medium |

## 3. Data SkyFin holds

| Data category | Examples | Whose | Where | Sensitivity |
| --- | --- | --- | --- | --- |
| Identity and KYC | PAN, masked Aadhaar, photo, video KYC recording, address | Customers | S3, S7, QuickKYC | Very high |
| Financial | Bank statements, salary slips, bank account and IFSC, e-mandate details | Customers | S3, S7, PayBridge | Very high |
| Credit | Credit bureau reports, scores, internal risk score | Customers | S7, S9 | Very high |
| Loan and repayment | Loan amounts, schedule, missed payments, collections notes | Customers | S7, S9, NBFCs | High |
| Contact and device | Phone, email, device ID, IP address, location at application time | Customers | S7, S9 | High |
| Support records | Tickets, complaint details, call recordings | Customers | S12, S13 | High |
| Partner data | API keys, partner user references | Partners | S5, S7 | High |
| Employee data | ID proofs, bank details, salary, background checks | Employees, contractors | S14, Google Drive | High |
| Business data | Credit model, pricing, financials, contracts | SkyFin | S9, Google Drive | High |
| Source code and secrets | Application code, infrastructure code, API keys | SkyFin | S10, AWS | Very high |

**Not collected:** phone contacts, photos and media, call logs. Location is taken once, during the application only.

**Where data is stored:** all production data is in AWS Mumbai, with backups in AWS Hyderabad. Two vendors (HelpLoop and CallConnect) store data outside India. Nobody has checked this against RBI or DPDP requirements.

## 4. One loan, start to finish

1. The customer downloads the app and signs up with mobile number and OTP.
2. They enter PAN and give consent. SkyFin pulls a credit report from a bureau.
3. QuickKYC runs video KYC and checks Aadhaar (masked). Documents are saved to S3.
4. The customer uploads bank statements (or shares them through the Account Aggregator framework).
5. The credit model scores the application, and the offer is shown with a Key Fact Statement.
6. The customer accepts. The loan file goes to the partner NBFC's API.
7. The NBFC disburses money directly to the customer's bank account.
8. An e-mandate is set up through PayBridge. Repayments are collected and settled to the NBFC.
9. If payments are missed, the collections team contacts the customer using the admin panel and call centre.
10. After closure, the data stays in the database. There is no retention or deletion rule.

## 5. Known issues (inputs for the risk register, audit and DPDP gap work)

1. Production data copied unmasked into staging.
2. Some engineers use long-lived AWS IAM user keys instead of SSO.
3. The admin panel shows full PAN and bank details to all 30 support agents.
4. Two vendors store customer data outside India without a documented check.
5. No data retention or deletion schedule.
6. Application logs kept only 30 days; no central monitoring.
7. 3 contractors have production access without background checks.
8. Backups have never been test-restored.
