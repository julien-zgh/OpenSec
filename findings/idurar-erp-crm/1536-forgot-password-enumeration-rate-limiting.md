# IDURAR ERP/CRM: Forgot-Password User Enumeration, Email Bombing, and Missing Rate Limiting

- **Project:** [idurar/idurar-erp-crm](https://github.com/idurar/idurar-erp-crm)
- **Public report:** [Issue #1536](https://github.com/idurar/idurar-erp-crm/issues/1536)
- **Report type:** Security issue
- **CVE:** ❌
- **Public status:** Backlog
- **Reported by:** [julien-zgh](https://github.com/julien-zgh)

## Summary

I reported security concerns in the forgot-password flow involving user enumeration, the potential for repeated email triggering, and the absence of effective rate limiting.

## Security Impact

Depending on the behavior and deployment configuration, these weaknesses may expose account-existence information and allow the password-recovery mechanism to be abused to generate excessive email requests.

## Report and Disclosure

The full report and any discussion are available in the linked GitHub issue. This OpenSec entry summarizes the public issue and does not reproduce private communications or undisclosed technical details.

## Status

The issue is currently listed as **Backlog** on GitHub. This entry does not claim that the maintainers have confirmed or fixed the findings.

## References

- [GitHub issue #1536](https://github.com/idurar/idurar-erp-crm/issues/1536)
