# IDURAR ERP/CRM: CORS Misconfiguration - Reflected Origin with Credentials Enabled

- **Project:** [idurar/idurar-erp-crm](https://github.com/idurar/idurar-erp-crm)
- **Public report:** [Issue #1538](https://github.com/idurar/idurar-erp-crm/issues/1538)
- **Report type:** Security issue
- **CVE:** ❌
- **Public status:** Done
- **Reported by:** [julien-zgh](https://github.com/julien-zgh)

## Summary

I reported a CORS configuration that reflects arbitrary request origins while allowing credentials. The report identifies the configuration in `backend/src/app.ts`.

## Security Impact

The report explains that reflecting arbitrary origins with credential support weakens the browser origin boundary. The practical impact depends on the application's authentication mechanism and whether browser-attached credentials are available to cross-origin requests. The original report notes that the current Bearer-token flow limits direct exploitation through CORS alone.

## Report and Disclosure

The full technical details and discussion are available in the public GitHub issue. This entry summarizes the report and does not claim that the issue has been confirmed or remediated by the maintainers.

## Status

The issue is currently listed as **Done** on GitHub.

## References

- [GitHub issue #1538](https://github.com/idurar/idurar-erp-crm/issues/1538)
