# OpenSec

**Open-Source Security Contributions**

OpenSec documents my contributions to improving the security, reliability, and usability of open-source software.

The repository brings together publicly available security reports, responsible vulnerability disclosures, and accepted contributions to open-source projects. It includes work beyond formal CVE publications, such as security issues reported directly to maintainers and pull requests that improve a project.

## Overview

- Security issues reported to open-source projects
- Responsible disclosure and coordinated reporting
- Merged project contributions
- Public issue and pull request tracking

## Contributions

### Security Reports

| Project | Finding | Status | CVE |
|---|---|---|---|
| AureusERP | [Mass Assignment Leading to Cross-Company Data Creation & Modification](findings/aureuserp/1765-cross-company-mass-assignment.md) | In review; bug fix proposed | [CVE-2026-142093](https://cve.org/CVERecord?id=CVE-2026-142093) |
| IDURAR ERP/CRM | [Forgot-Password User Enumeration, Email Bombing & No Rate Limiting](findings/idurar-erp-crm/1536-forgot-password-enumeration-rate-limiting.md) | Backlog | ❌ |
| IDURAR ERP/CRM | [Predictable and Non-Expiring Password-Reset Token](findings/idurar-erp-crm/1537-password-reset-token.md) | Backlog | ❌ |
| IDURAR ERP/CRM | [NoSQL Operator Injection in Generic CRUD Update Handler](findings/idurar-erp-crm/1535-nosql-operator-injection.md) | Done | ❌ |
| IDURAR ERP/CRM | [CORS Misconfiguration - Reflected Origin with Credentials Enabled](findings/idurar-erp-crm/1538-cors-reflected-origin-credentials.md) | Done | ❌ |

### Merged Pull Requests

| Project | Contribution | Status |
|---|---|---|
| Murex TCR | [Doc fix requirements](contributions/murex-tcr/1383-doc-fix-requirements.md) | Merged |
| Murex TCR | [Clarify Build Environment Prerequisites](contributions/murex-tcr/1382-build-environment-prerequisites.md) | Merged |


## Responsible Disclosure

Security findings are documented only to the extent that disclosure is permitted and the information is publicly available. Private communications, sensitive data, and details that could put users or systems at risk are not published.

I aim to report issues through the project's preferred security or issue-reporting channel, provide clear technical information, and allow maintainers reasonable time to investigate and remediate.

A report's presence in this repository does not mean the project has confirmed the issue, accepted it as a vulnerability, or released a fix. Statuses are based on the public issue or pull request information and may change.

## Scope and Disclaimer

This repository is intended for defensive security research, responsible disclosure, and documenting open-source contributions. Security testing is performed only within authorized scopes or environments.

The information is provided to help project maintainers and the security community improve software. It is not an invitation to access, disrupt, or exploit systems without authorization.
