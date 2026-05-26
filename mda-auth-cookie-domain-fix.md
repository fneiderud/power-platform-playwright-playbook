# MDA Authentication Cookie Domain Fix

This note documents the fix for a false-negative MDA auth validation when the saved state file contains CRM cookies for a regional Dynamics domain such as `crm4.dynamics.com`.

## Problem

The `packages/e2e-tests/utils/validate-auth-state.ts` script previously only checked for cookies whose `domain` contained `crm.dynamics.com`.

That caused `npm run auth:mda:headful` to appear to generate invalid state while a valid regional CRM cookie domain was actually present, for example:

- `fredriksalesdemo.crm4.dynamics.com`
- `.crm4.dynamics.com`

## Fix

The validation now accepts CRM cookie domains matching the pattern:

- `*.crm.dynamics.com`
- `*.crm4.dynamics.com`
- `*.crm5.dynamics.com`
- etc.

This was implemented by updating `packages/e2e-tests/utils/validate-auth-state.ts` to use a regex that matches `crm` plus optional numeric region suffix.

### Relevant code change

```ts
const crmCookies = (stateData.cookies || []).filter((c: any) => {
  if (!c.domain) {
    return false;
  }

  const normalizedDomain = c.domain.replace(/^\./, '');
  return /(^|\.)crm\d*\.dynamics\.com$/.test(normalizedDomain);
});
```

## Re-run steps

1. Open the e2e-tests package:

   ```bash
   cd packages/e2e-tests
   ```

2. Run the MDA auth script again:

   ```bash
   npm run auth:mda:headful
   ```

3. Re-run the Model-Driven App test:

   ```bash
   npx playwright test --project=model-driven-app --grep "Model-Driven App - Account and Contact workflow" --headed
   ```

## Notes

- The issue is specific to regional CRM hostnames such as `crm4.dynamics.com`.
- If the same problem appears again, verify the generated `.playwright-ms-auth/state-mda-<email>.json` file contains cookies for a `crm*.dynamics.com` domain.
- This fix is in `packages/e2e-tests/utils/validate-auth-state.ts`.
