# Stored XSS: transition error message builds HTML from object names and marks it `mark_safe`

* **Project:** [allegro/ralph](https://github.com/allegro/ralph)
* **Version tested:** `ralph-20261216.1` (source tree review)
* **Component:** `ralph.lib.transitions` (`src/ralph/lib/transitions/views.py`, `TransitionViewMixin._is_valid()`)
* **Report type:** Security-related bug
* **CWE:** CWE-79, CWE-116
* **Suggested severity:** Medium (higher if targeting superusers; CVSS 3.1 ~`AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N`, 5.4)
* **Public Report:** [https://github.com/allegro/ralph/issues/3990](https://github.com/allegro/ralph/issues/3990)
* **CVE:** [CVE-2026-155667](https://www.cve.org/CVERecord?id=CVE-2026-155667)

## Summary

`TransitionViewMixin._is_valid()` constructs an HTML error list from unescaped object representations (`str(obj)`), URLs, and transition error messages, then marks the combined string with `mark_safe()` for rendering in Django messages.

## Security Impact

An authenticated user who can edit asset fields reflected in `str(obj)` (such as `hostname`, `barcode`, or `sn`) can trigger stored XSS in the session of an administrator or other user who runs a failing transition, allowing actions in that user's session and CSRF context.

## Report and Disclosure

This entry summarizes a source-review finding for `ralph-20261216.1` and omits full exploit payloads or broader `mark_safe` audit notes beyond what is appropriate for a high-level advisory.

## Status

Unverified against a live instance during review; remediation requires replacing string concatenation and `mark_safe()` with Django HTML helpers (`format_html` / `format_html_join`), adding regression tests, and considering model-level validation and CSP hardening.

## References

* [CWE-79](https://cwe.mitre.org/data/definitions/79.html)
* [CWE-116](https://cwe.mitre.org/data/definitions/116.html)
* [Django `format_html` documentation](https://www.google.com/search?q=https://docs.djangoproject.com/en/stable/ref/utils/%23django.utils.html.format_html)