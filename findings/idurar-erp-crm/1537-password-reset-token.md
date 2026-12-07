# IDURAR ERP/CRM: Predictable and Non-Expiring Password-Reset Token

- **Project:** [idurar/idurar-erp-crm](https://github.com/idurar/idurar-erp-crm)
- **Public report:** [Issue #1537](https://github.com/idurar/idurar-erp-crm/issues/1537)
- **Report type:** Security issue
- **CVE:** ❌
- **Public status:** Backlog
- **Reported by:** [julien-zgh](https://github.com/julien-zgh)

## Summary

I reported a password-reset token weakness involving token predictability and a lack of expiration.

## Security Impact

If a password-reset token can be predicted or remains valid longer than intended, an attacker may be able to abuse the password recovery process to take over an account. The practical impact depends on the implementation and the conditions described in the original report.

## Report and Disclosure

The full report and any discussion are available in the linked GitHub issue. This entry summarizes the public issue and does not include any private or undisclosed exploit material.

## Status

The issue is currently listed as **Backlog** on GitHub. This entry does not claim that the maintainers have confirmed or fixed the finding.

## References

- [GitHub issue #1537](https://github.com/idurar/idurar-erp-crm/issues/1537)
