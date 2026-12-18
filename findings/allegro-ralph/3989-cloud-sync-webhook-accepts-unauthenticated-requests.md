# Cloud sync webhook accepts unauthenticated requests

* **Project:** [allegro/ralph](https://github.com/allegro/ralph)
* **Version tested:** `ralph-20261216.1` (source tree review)
* **Component:** `ralph.virtual` (`src/ralph/virtual/cloudsync.py`, `cloud_sync_router`)
* **Route:** `POST /virtual/cloudsync/<id>/` (CSRF-exempt Django view)
* **Report type:** Security-related bug
* **CWE:** CWE-306, CWE-284
* **Suggested severity:** Medium (High if a side-effecting driver such as OpenStack is enabled; CVSS 3.1 ~`AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:L`)
* **Public Report:** [https://github.com/allegro/ralph/issues/3989](https://github.com/allegro/ralph/issues/3989)

## Summary

The cloud sync webhook view is CSRF-exempt and performs no authentication or authorization before dispatching attacker-supplied JSON to the configured cloud-sync driver, while exposing provider/driver enumeration via status codes (`204`, `404`, `501`).

## Security Impact

Unauthenticated callers can inject fabricated events into active cloud-sync drivers (potentially mutating CMDB objects, triggering upstream cloud API calls, or causing repeated sync work) and enumerate enabled provider IDs. Remote code execution is not demonstrated and depends on third-party driver implementations.

## Report and Disclosure

This entry summarizes a source-review finding for `ralph-20261216.1` and omits full exploit payloads or deployment-specific details beyond what is appropriate for a high-level advisory.

## Status

Unverified against a live instance during review; remediation requires authenticating and authorizing requests prior to database lookups (e.g., DRF token auth + permission check or per-provider HMAC secrets), normalizing enumeration responses, and adding unauthenticated regression tests.

## References

* [CWE-306](https://cwe.mitre.org/data/definitions/306.html)
* [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
* [OWASP Top 10 2021 - A01: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)