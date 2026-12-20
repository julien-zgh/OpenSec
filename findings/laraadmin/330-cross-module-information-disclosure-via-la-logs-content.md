# Cross-Module Information Disclosure via LA Logs content

* **Project:** [dwijitsolutions/laraadmin](https://github.com/dwijitsolutions/laraadmin)
* **Version tested:** 1.13.1 (`composer.json`), source review of `laraadmin-master.zip`
* **Component:** `app/Http/Controllers/LA/LALogsController.php` (`index()`, `get_lalog_details()`)
* **Routes:** `GET /admin/la_logs` (AJAX), `POST /admin/get_lalog_details/{id}`
* **Report type:** Security-related bug
* **CWE:** CWE-862, CWE-639, CWE-200
* **Suggested severity:** Medium / Low (CVSS 3.1 ~4.3: `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N`)
* **Required privileges:** Authenticated user with `ADMIN_PANEL` permission and `LA_logs` view access
* **Public Report:** [https://github.com/dwijitsolutions/laraadmin/issues/330](https://github.com/dwijitsolutions/laraadmin/issues/330)
- **CVE:** [CVE-2026-155913](https://cve.org/CVERecord?id=CVE-2026-155913)

## Summary

LaraAdmin stores serialized record snapshots in `la_logs.content` and returns them from `index()` (AJAX) and `get_lalog_details()` after checking only `LA_logs` access, without verifying view access to the underlying source module (`module_id`) or field-level ACLs.

## Security Impact

Users granted `LA_logs` view access without access to modules such as Employees, Customers, or Users can read historical and current PII or business records (including custom fields) from other modules. Password hashes are not exposed (`User::$hidden` excludes `password` and `remember_token`).

## Report and Disclosure

This entry summarizes a source-review finding for LaraAdmin 1.13.1 and omits full exploit details or unverified secondary leads beyond what is appropriate for a high-level advisory.

## Status

Unverified in a live runtime environment during review; remediation requires checking `LAModule::hasAccess($lalog->module_id, 'view')` (returning `null` for `content` or `404` for missing logs) in both endpoints and adding regression coverage.

## References

* [CWE-862](https://cwe.mitre.org/data/definitions/862.html)
* [CWE-639](https://cwe.mitre.org/data/definitions/639.html)
* [CWE-200](https://cwe.mitre.org/data/definitions/200.html)
* [OWASP Top 10 2021 - A01: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)