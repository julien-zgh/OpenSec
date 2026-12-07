# IDURAR ERP/CRM: NoSQL Operator Injection in Generic CRUD Update Handler

- **Project:** [idurar/idurar-erp-crm](https://github.com/idurar/idurar-erp-crm)
- **Public report:** [Issue #1535](https://github.com/idurar/idurar-erp-crm/issues/1535)
- **Report type:** Security issue
- **CVE:** ❌
- **Public status:** Done
- **Reported by:** [julien-zgh](https://github.com/julien-zgh)

## Summary

I reported that the generic CRUD update handler passes the client-controlled request body directly to Mongoose's `findOneAndUpdate()` without explicitly sanitizing MongoDB update operators or constructing an allowlisted update document.

## Security Impact

Depending on the model, endpoint, and user's permissions, this behavior may allow authenticated users to modify fields beyond those intended by the application, including sensitive properties that should be controlled by the backend.

## Recommended Remediation

The report recommends validating client input and constructing updates from an explicit allowlist of permitted fields. Sensitive ownership, authorization, and deletion-state properties should not be directly modifiable through arbitrary client input.

## Report and Disclosure

The full report, technical details, and discussion are available in the public GitHub issue.

## Status

The issue is currently marked **Done** on GitHub. This status reflects the issue's current public state; refer to the project issue for details of any remediation.

## References

- [GitHub issue #1535](https://github.com/idurar/idurar-erp-crm/issues/1535)
