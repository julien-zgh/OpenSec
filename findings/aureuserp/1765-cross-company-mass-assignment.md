# AureusERP: Mass Assignment Leading to Cross-Company Data Creation and Modification

- **Project:** [aureuserp/aureuserp](https://github.com/aureuserp/aureuserp)
- **Public report:** [Issue #1765](https://github.com/aureuserp/aureuserp/issues/1765)
- **Report type:** Security-related bug
- **CVE:** [CVE-2026-142093](https://cve.org/CVERecord?id=CVE-2026-142093)
- **Public status:** In review; bug fix proposed
- **Reported by:** [julien-zgh](https://github.com/julien-zgh)

## Summary

I reported a mass-assignment issue that may allow cross-company data creation or modification through company-related fields.

## Security Impact

In a multi-company application, insufficient control over tenant ownership fields can undermine separation between companies and may allow data to be created or modified under an unintended company context.

## Report and Disclosure

The public GitHub issue contains the report and discussion. This entry provides a high-level summary and avoids duplicating details beyond what is appropriate for public disclosure.

## Status

The issue is marked **In review**, with a bug fix proposed. A proposed fix is not the same as a released or verified remediation.

## References

- [GitHub issue #1765](https://github.com/aureuserp/aureuserp/issues/1765)
