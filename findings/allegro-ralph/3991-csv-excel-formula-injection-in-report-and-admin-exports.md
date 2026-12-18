# CSV/Excel Formula Injection in Report and Admin Exports

* **Project:** [allegro/ralph](https://github.com/allegro/ralph)
* **Version tested:** `ralph-20261216.1` (source tree review)
* **Component:** `ralph.reports` (`src/ralph/reports/views.py`, `CSVReportMixin.get_response()`) and `ralph.admin.mixins.RalphAdminImportExportMixin` (`src/ralph/admin/mixins.py`)
* **Dependencies:** `tablib` 3.5.0, `django-import-export` 4.0.2
* **Report type:** Security-related bug
* **CWE:** CWE-1236
* **Suggested severity:** Low (CVSS 3.1 ~`AV:N/AC:L/PR:L/UI:R/S:U/C:L/I:L/A:N`)
* **Public Report:** [https://github.com/allegro/ralph/issues/3991](https://github.com/allegro/ralph/issues/3991)
* **CVE:**: [CVE-2026-155666](https://www.cve.org/CVERecord?id=CVE-2026-155666)

## Summary

Ralph exports user-controlled fields to CSV and XLSX through both its report views (`tablib`) and admin export (`django-import-export`) without neutralizing cells beginning with spreadsheet formula prefixes (`=`, `+`, `-`, `@`, tab, or carriage return).

## Security Impact

An authenticated user who can edit exported fields (such as `hostname`, `barcode`, or `sn`) can embed formula payloads that execute on the workstation of an administrator or auditor when the exported file is opened in Excel, LibreOffice Calc, or Google Sheets—enabling phishing links, formula-based data exfiltration, or DDE-related risks depending on spreadsheet settings and user prompts.

## Report and Disclosure

This entry summarizes a source-review finding for `ralph-20261216.1` and omits full exploit payloads beyond what is appropriate for a high-level advisory.

## Status

Unverified against a live instance during review. Enabling `IMPORT_EXPORT_ESCAPE_FORMULAE_ON_EXPORT` alone is insufficient because `django-import-export` 4.0.2 only strips a leading `=` and does not cover the `tablib` report path. Remediation requires applying a shared prefix sanitizer (e.g., prefixing `'`) across both export paths along with regression tests.

## References

* [CWE-1236](https://cwe.mitre.org/data/definitions/1236.html)
* [OWASP: CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection)