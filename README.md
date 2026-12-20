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

| Project | Finding | CVE |
|---|---|---|
| Laraadmin | [Cross-Module Information Disclosure via LA Logs content](findings/laraadmin/330-cross-module-information-disclosure-via-la-logs-content.md) | [CVE-2026-155913](https://www.cve.org/CVERecord?id=CVE-2026-155913) |
| Allegro-Ralph | [Cloud sync webhook accepts unauthenticated requests](findings/allegro-ralph/3989-cloud-sync-webhook-accepts-unauthenticated-requests.md) | ❌ |
| Allegro-Ralph | [Stored XSS Transition Error Message](findings/allegro-ralph/3990-stored-xss-transition-error-message.md) | [CVE-2026-155667](https://www.cve.org/CVERecord?id=CVE-2026-155667) |
| Allegro-Ralph | [CSV/Excel formula injection in report and admin exports](findings/allegro-ralph/3991-csv-excel-formula-injection-in-report-and-admin-exports.md) | [CVE-2026-155666](https://www.cve.org/CVERecord?id=CVE-2026-155666) |
| AureusERP | [Mass Assignment Leading to Cross-Company Data Creation & Modification](findings/aureuserp/1765-cross-company-mass-assignment.md) | [CVE-2026-142093](https://cve.org/CVERecord?id=CVE-2026-142093) |
| IDURAR ERP/CRM | [Forgot-Password User Enumeration, Email Bombing & No Rate Limiting](findings/idurar-erp-crm/1536-forgot-password-enumeration-rate-limiting.md) | ❌ |
| IDURAR ERP/CRM | [Predictable and Non-Expiring Password-Reset Token](findings/idurar-erp-crm/1537-password-reset-token.md) | ❌ |
| IDURAR ERP/CRM | [NoSQL Operator Injection in Generic CRUD Update Handler](findings/idurar-erp-crm/1535-nosql-operator-injection.md) | ❌ |
| IDURAR ERP/CRM | [CORS Misconfiguration - Reflected Origin with Credentials Enabled](findings/idurar-erp-crm/1538-cors-reflected-origin-credentials.md) | ❌ |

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
