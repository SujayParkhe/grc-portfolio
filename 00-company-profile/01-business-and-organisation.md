# SkyFin Case Study, Part 1: Business and Organisation

> **Fictional company**, created for portfolio purposes. Facts come from [skyfin-key-facts.md](skyfin-key-facts.md).

## 1. How SkyFin makes money

SkyFin runs the customer-facing platform. Two RBI-regulated NBFCs lend the money and carry the credit risk. SkyFin earns a platform fee on each loan, plus a service fee for collections support.

```mermaid
flowchart LR
    C[Customer] -->|applies, KYC, accepts offer| APP[SkyFin app / Lending API]
    APP -->|credit data request| CIC[Credit bureaus]
    APP -->|loan file + recommendation| NBFC[Partner NBFC]
    NBFC -->|disburses directly| CB[Customer bank account]
    CB -->|repays via e-mandate| PG[PayBridge gateway]
    PG -->|settles to| NBFC
    NBFC -->|platform + service fees| SKY[SkyFin]
```

**What this means for security:**

- Money never passes through SkyFin's own accounts. Disbursal and repayment go directly between the borrower and the NBFC.
- SkyFin still holds most of the data: KYC, bank statements, credit reports, repayment history. A breach at SkyFin is a breach for the NBFCs too.
- SkyFin's business depends on the two NBFC contracts. If SkyFin fails their security review, revenue stops.

## 2. Organisation

```mermaid
flowchart TB
    BOARD[Board of Directors] --> CEO[CEO - Arjun Mehta]
    CEO --> CTO[CTO - Neha Kulkarni]
    CEO --> CFO[CFO - Rakesh Iyer]
    CEO --> RC[Head of Risk & Compliance - Priya Deshpande]
    CEO --> HR[Head of People - Sana Shaikh]
    CEO --> CS[Head of Customer Support - Rohan Pillai]
    CEO --> CR[Head of Credit & Collections - Meera Joshi]
    CTO --> ENG[Engineering - 68]
    CTO --> PROD[Product & Design - 12]
    CTO --> SEC[Information Security - Vikram Rao + 3]
```

| Team | People | Location | Handles sensitive data? |
| --- | --- | --- | --- |
| Engineering (incl. DevOps 6, data 8) | 68 | Navi Mumbai, hybrid | Yes: production access for DevOps and data teams |
| Product & Design | 12 | Navi Mumbai | Limited: masked data in analytics |
| Information Security | 4 | Navi Mumbai | Yes: logs, security tools |
| Customer Support | 30 | Navi Mumbai office, some work from home | Yes: full customer profiles in the admin panel |
| Credit & Collections | 18 | Navi Mumbai | Yes: credit reports, repayment data |
| Risk & Compliance | 4 | Navi Mumbai | Yes: complaints, audit evidence |
| Finance | 6 | Navi Mumbai | Yes: fees, vendor and payroll data |
| People (HR) | 4 | Navi Mumbai | Yes: employee records |
| Sales & Partnerships | 10 | Mumbai (BKC) | Limited: partner data |
| Leadership | 4 | Navi Mumbai | Varies |
| **Total employees** | **160** | | |
| Contractors (mostly engineering) | 12 | Remote | Yes: 3 have production access |

## 3. Security today

| Area | Current state |
| --- | --- |
| Security policy | One policy from 2023, never reviewed or formally approved |
| Risk management | No formal risk assessment. Risks are discussed when something goes wrong. |
| Security team | Head of Information Security plus 3 engineers since 2025, reporting to the CTO |
| Access management | Google SSO for most tools. AWS uses IAM users for some engineers. No regular access reviews. |
| Joiners and leavers | HR emails IT. No checklist; depends on people remembering (see the Nov 2025 incident). |
| Change management | Pull requests need 1 approval in GitHub. Hotfixes sometimes skip review. |
| Logging | CloudTrail on. Application logs kept 30 days. No central monitoring. |
| Backups | Automated RDS snapshots. Restore never tested. |
| Vendors | Contracts signed by Finance; no security review |
| Training | Security talk at onboarding only |
| Incident response | No written plan. Handled by the CTO and Head of InfoSec on calls. |
| Privacy | Consent text is part of the app's terms and conditions. No data inventory. |

## 4. What leadership wants

- ISO 27001 certification by **March 2027**, before the NBFC renewals in June 2027.
- A clear view of DPDP Act gaps and a plan to close them before **13 May 2027**.
- Readiness for a SOC 2 Type I in 2027 if the US partner insists.
- No growth slowdown. Security work has to fit around product releases.
