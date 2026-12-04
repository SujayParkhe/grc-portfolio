> **Fictional company**, created for portfolio purposes. Facts come from Skyfin Key Facts.
> 

### Clause 4.1 Internal and External Issues

#### Internal Issues:

1. Security maturity is low. Several basic controls are missing or untested (key management, backup restores, data masking). The detailed list feeds the risk register.
2. Two security incidents in 18 months (the public S3 bucket and the leaver’s account that stayed active). The board is worried.
3. A small security team: 3 people under Vikram Rao, reporting to the CTO. That raises an independence question.
4. The Head of Risk & Compliance is also the ISMS Manager and the Grievance Officer. That’s a lot for one person.
5. Fast growth (about 40,000 loans a month) and no certifications yet.

#### External Issues:

1. Full dependence on AWS for hosting, An AWS regional outage or a change in AWS terms affects every service.
2. Both partner NBFCs must follow RBI outsourcing and IT-risk rules, and want evidence of a security programme by the June 2027 contract renenwal.
3. Changes to RBI digital lending directions affect how SkyFin collects, stores and shares borrowers data.
4. A US HR software company wants ISO 27001 or SOC 2 before it will embed the Lending API.
5. The DPDP Act obligations apply from 13 May 2027.

### Clause 4.2 Interested Parties

- **What they need:** what this party expects from SkyFin when it comes to information security. These come from laws, contracts, or plain expectations.
- **What the ISMS covers:** which of those needs SkyFin commits to meeting, and roughly how. Clause 4.2(c) asks which needs get handled through the ISMS. An auditor wants to see that you chose them on purpose.

| The Party | What They Need | Needs ISMS Covers |
| --- | --- | --- |
| Customers (borrowers) | Their banking and KYC details protected; told quickly if their data is breached; the app available when they need to repay | Data protection and access control for customer data; breach notification process; availability targets for the SkyFin app |
| RBI | Compliance with digital lending directions and IT governance rules. SkyFin is an LSP, so most RBI requirements reach it through the partner NBFCs | Legal and regulatory register; incident reporting procedure; audit trails and logs kept as evidence |
| Data Protection Board | Reasonable security safeguards for personal data; breach notification to the Board and affected users; data erased when its purpose is done | Breach response procedure; data retention and deletion schedule; security safeguards for personal data |
| AWS | SkyFin follows the AWS customer agreement and acceptable use policy | SkyFin secures what it builds and configures on AWS (IAM, S3, network) under the shared responsibility model. AWS's ISO 27001 and SOC 2 reports cover the infrastructure underneath |
| NBFC partners (A and B) | Availability and integrity of KYC, loan and repayment data; evidence of a working security programme by the June 2027 contract renewal (RBI outsourcing and IT-risk rules) | ISO 27001 certification as evidence; BCP/DR for availability; access control; breach notification as set out in the contract |
| Employees | Their own HR data protected; secure workplace and devices; clear security policies and training | Protection of HR data; physical security (CCTV, office access) and protected laptops; security policies and awareness training |
| Investors | Company value and reputation protected; no large regulatory penalties (DPDP penalties up to ₹250 crore); certification that helps win partner deals | ISMS reduces the chance of breaches and penalties; ISO 27001 certification supports partner and US deals. Business growth itself is outside ISMS scope |
| QuickKYC (KYC provider) | SkyFin sends identity documents and selfies securely and protects its API credentials | Secure data transfer to the KYC provider; API keys stored and rotated securely; supplier agreement with security clauses |
| Credit bureaus (CICs) | Correct, complete and timely data submissions (PAN, name, date of birth) so borrowers can be matched accurately | Secure transfer of bureau data; integrity checks before submission; access to bureau reports restricted to credit staff |
