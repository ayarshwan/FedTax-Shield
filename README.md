# FedTax Shield

**A security-focused federal tax filing and case-review platform, built as an independent research project on synthetic data.**

![Citizen dashboard](docs/images/citizen-dashboard.jpg)

> All taxpayers, cases and evidence are synthetic. FedTax Shield is an independent research project, not a government service.
>
> The source code lives in a private repository. This page documents the security design of the platform and how it was verified.

## Overview

FedTax Shield is a multi-role web platform where citizens prepare returns and upload documents, state auditors review cases, and administrators oversee staff access and platform activity. Because it handles tax identities, financial documents and case evidence, the project treats security as a first-class feature rather than an add-on. I designed and implemented the security layer.

| Layer | Technology |
|---|---|
| Website | React, Vite |
| Platform API | FastAPI |
| Supporting services | Separate document and retrieval services behind service-to-service authentication |
| Data | Synthetic TaxSyn tax-data release (100,000 tax units, five state codes) |

## Security architecture

### 1. Identity and sign-in
Account-based sign-in and registration with separate citizen and staff populations. Citizens register themselves and are never listed through the staff API.

![Sign-in](docs/images/sign-in.jpg)

### 2. Authorization and access boundaries
Three roles with different permissions: **citizen**, **auditor** and **super administrator**. Authorization is enforced on the server side at three levels:

- **Role-based access control (RBAC)** for every feature area
- **Object-level authorization**, so a user can only open records that belong to them or to their assignment
- **State scoping (ABAC):** an auditor only sees cases in their assigned state, and reassigning an auditor to another state automatically unassigns their cases in the previous one

![State-scoped user management](docs/images/state-scoped-user-management.jpg)

### 3. Encryption and service trust
- Encryption of sensitive data and documents
- Signed service tokens for calls between the API and its supporting services
- Services bound to loopback by default, so internal components are not exposed to the network

### 4. Audit logging and traceability
Every sensitive action is recorded as an audit event (for example case viewed, report exported, case chat) with the acting user, role and timestamp. Documents carry content hashes and cases carry provenance, so a result can be traced back to its source.

![Administration dashboard with audit activity](docs/images/admin-audit-activity.jpg)

### 5. Data loss prevention
- Identity fields are redacted before any text leaves the platform boundary
- Outbound calls to third-party hosted services can be blocked entirely, so sensitive context stays inside the deployment
- File-type and content checks on uploads

### 6. Protection for language-model features
Prompt-injection defenses and minimized context for any component that processes untrusted text, so user-supplied content cannot be used to override instructions or pull data across role boundaries.

### 7. Supply-chain and artifact integrity
SHA-256 pinning of model and data artifacts, so a tampered file is detected before use.

### 8. Privacy-preserving collaboration (research)
A separate security proof of concept explores how multiple parties can contribute to a shared model without sharing raw data: differential privacy, secure aggregation, certificate-based client authentication, model signing and watermarking. It is kept separate from the application.

## Security documentation

The project includes more than 80 security architecture documents and diagrams covering authentication, database protection, trust boundaries, monitoring, PKI and certificate lifecycle, mutual-TLS authentication flow, and key management with envelope encryption. Each control is tracked by status (implemented, proposed or research) so the roadmap stays honest.

## Verification

- **29/29 direct-API security checks** passed in the v0 GO/NO-GO run
- **795 + 140 backend tests** passed, and all three role journeys passed
- A continuous-integration workflow runs the test suites, content and artifact integrity checks and the production build on every change

## Related work

- [Federated XGBoost for tax-fraud research](https://github.com/ayarshwan/Federated-XGBoost-Tax-Fraud)

## Status

Research prototype for coursework and portfolio purposes. Not a production system and not intended for real taxpayer data.
