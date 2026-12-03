# SkyFin Pvt Ltd: Key Facts

> **Fictional company.** SkyFin is a case study created for portfolio purposes. Any resemblance to a real company is unintended.
>
> This file is the single source of truth for every artifact in this repo. If a number or name changes here, update it everywhere else.

## At a glance

| Item | Value |
| --- | --- |
| Legal name | SkyFin Private Limited |
| Founded | 2021 |
| Business | Digital lending platform: small personal loans and "pay later" credit for salaried people |
| Regulatory role | Lending Service Provider (LSP). Loans are issued by 2 partner NBFCs regulated by RBI. SkyFin does not lend from its own books. |
| Head office | Navi Mumbai (Vashi) |
| Other office | Mumbai (BKC): sales and partnerships, 10 people |
| Employees | 160 (plus 12 contractors) |
| Customers | 1.2 million registered users, about 3.5 lakh active borrowers |
| Volume | About 40,000 loans disbursed per month |
| Average loan | ₹25,000, tenure 3–12 months |
| Revenue (FY 2025–26) | ₹85 crore (platform and service fees from partner NBFCs) |
| Hosting | AWS only. Primary: Mumbai (ap-south-1). Disaster recovery: Hyderabad (ap-south-2) |
| Certifications held | None yet |

## Products

1. **SkyFin app** (Android and iOS): customers apply, complete KYC, accept the loan offer, and repay.
2. **SkyFin Pay Later**: a credit line used at partner merchants' online checkouts.
3. **SkyFin Lending API**: a B2B API that lets partner apps (e.g. salary-advance or HR platforms) offer SkyFin loans inside their own product.

## Why SkyFin wants ISO 27001 now

- Both partner NBFCs must follow RBI rules on outsourcing and IT risk, and have asked SkyFin for evidence of a working security programme at the next contract renewal (**June 2027**).
- A US-based HR software company wants to embed the Lending API and has asked for **ISO 27001 or SOC 2**.
- The **DPDP Act** obligations on Data Fiduciaries apply from **13 May 2027**. SkyFin holds a lot of personal and financial data.
- Two security incidents in the last 18 months (below) worried the board.

## Recent incidents

| When | What happened | Impact |
| --- | --- | --- |
| Mar 2025 | An S3 bucket with exported loan reports was left publicly readable for 6 days | About 2,300 customer records exposed; found by an external security researcher |
| Nov 2025 | A former support agent's account was still active 3 weeks after they left and was used to view customer profiles | No data taken out as far as logs show; logs for that period were incomplete |

## Key people

| Role | Name (fictional) | Notes |
| --- | --- | --- |
| CEO and co-founder | Arjun Mehta | ISMS sponsor |
| CTO and co-founder | Neha Kulkarni | Owns engineering and infrastructure |
| CFO | Rakesh Iyer | Owns finance, vendor payments |
| Head of Risk & Compliance | Priya Deshpande | Will act as ISMS Manager; also Grievance Redressal Officer |
| Head of Information Security | Vikram Rao | Joined 2025; team of 3; reports to the CTO |
| Head of People (HR) | Sana Shaikh | Joiners and leavers, background checks |
| Head of Customer Support | Rohan Pillai | 30-person support team |
| Head of Credit & Collections | Meera Joshi | Credit policy, collections team |

## Key suppliers

| Supplier | What they do | Data they touch |
| --- | --- | --- |
| Amazon Web Services | All hosting | Everything (encrypted) |
| Partner NBFC A and B | Regulated lenders who issue the loans | Borrower KYC, loan and repayment data |
| QuickKYC Pvt Ltd (fictional) | Video KYC, PAN and Aadhaar checks | Identity documents, selfie |
| PayBridge (fictional) | Payment gateway for repayments and e-mandates | Bank account and payment data |
| Credit bureaus (CICs) | Credit reports and scores | PAN, name, date of birth |
| CallConnect (fictional) | Cloud call centre and call recording | Call recordings, phone numbers |
| Google Workspace | Email, documents, SSO | Internal and some customer data |
| HelpLoop (fictional) | Customer support ticketing | Customer contact details, complaint content |
