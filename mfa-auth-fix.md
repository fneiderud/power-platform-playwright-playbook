# MFA Authentication Fix for Power Platform Playwright Tests

## Problem

The default `npm run auth:headful` command uses `playwright-ms-auth` to automate the
full sign-in flow. When an org requires MFA, the browser closes before the user can
respond to the MFA prompt — authentication fails.

## Solution

Add a `--manual` mode to `scripts/authenticate.ts` that opens a headed browser,
lets the user complete the full sign-in (including MFA) themselves, then saves the
storage state automatically once login is done.

---

## Changes

### 1. `packages/e2e-tests/scripts/authenticate.ts`

Update the file comment block at the top to document the new flag:

```typescript
/*!
 * Authentication setup script for Power Apps
 * Run this before tests to authenticate to Microsoft/Power Apps
 *
 * Usage:
 *   npm run auth:headful              # Authenticate to Power Apps maker portal
 *   npm run auth:headful -- --mda     # Authenticate to Model-Driven App (CRM domain)
 *   npm run auth:headful -- --manual  # Manual sign-in (use when MFA is required)
 */
```

Add the `authenticateManual()` function. Place it just before `authenticatePowerApps()`:

```typescript
async function authenticateManual(url: string, storageStatePath: string, label: string) {
  console.log(`\n🖐️  Manual authentication mode — ${label}`);
  console.log('='.repeat(50));
  console.log(`\n📧 Sign in as: ${process.env.MS_AUTH_EMAIL}`);
  console.log('🌐 Browser will open. Complete the full sign-in (including MFA).');
  console.log('✅ Storage state will be saved automatically once you are signed in.\n');

  const browser = await chromium.launch({ headless: false, channel: 'msedge' });
  const context = await browser.newContext({
    ignoreHTTPSErrors: true,
    viewport: { width: 1920, height: 1080 },
  });
  const page = await context.newPage();

  // Use 'load' so scripts execute and JS-triggered auth redirects have time to fire
  await page.goto(url, { waitUntil: 'load', timeout: 90000 });

  // Give JavaScript-triggered auth redirects a moment to kick in before we start polling
  await page.waitForTimeout(3000);

  console.log('⏳ Waiting for sign-in to complete (up to 5 minutes)...');
  console.log('   Complete sign-in (including MFA) in the browser window.\n');

  // Wait until the URL is back on the original target host.
  // This works regardless of which Microsoft auth domain handles MFA.
  const targetHostname = new URL(url).hostname;
  await page.waitForFunction(
    (host) => window.location.hostname === host,
    targetHostname,
    { timeout: 300_000 }
  );

  // Allow MSAL tokens and cookies to settle
  await page.waitForTimeout(5000);

  await context.storageState({ path: storageStatePath });
  console.log(`\n💾 Storage state saved: ${storageStatePath}`);

  await browser.close();
  console.log(`✅ Manual authentication complete — ${label}`);
}
```

Update the `authenticate()` dispatcher to handle `--manual`:

```typescript
async function authenticate() {
  try {
    const isMDA = process.argv.includes('--mda');
    const isManual = process.argv.includes('--manual');

    if (isManual) {
      const email = process.env.MS_AUTH_EMAIL;
      if (!email) throw new Error('MS_AUTH_EMAIL environment variable is required');

      if (isMDA) {
        const modelDrivenAppUrl = process.env.MODEL_DRIVEN_APP_URL;
        if (!modelDrivenAppUrl) throw new Error('MODEL_DRIVEN_APP_URL environment variable is required');
        const baseStorageStatePath = getStorageStatePath(email);
        const mdaStorageStatePath = path.join(path.dirname(baseStorageStatePath), `state-mda-${email}.json`);
        await authenticateManual(modelDrivenAppUrl, mdaStorageStatePath, 'Model-Driven App');
      } else {
        const powerAppsUrl = ConfigHelper.buildUrl(ConfigHelper.getDefaultUrl());
        await authenticateManual(powerAppsUrl, getStorageStatePath(email), 'Power Apps');
      }
    } else if (isMDA) {
      await authenticateModelDriven();
    } else {
      await authenticatePowerApps();
    }

    process.exit(0);
  } catch (error: any) {
    // ... existing error handling unchanged
  }
}
```

### 2. `packages/e2e-tests/package.json`

Add two new scripts alongside the existing auth scripts:

```json
"auth:manual":     "tsx scripts/authenticate.ts --manual",
"auth:mda:manual": "tsx scripts/authenticate.ts --manual --mda"
```

---

## Usage

```bash
cd packages/e2e-tests

# Canvas App / Power Apps maker portal (MFA-friendly)
npm run auth:manual

# Model-Driven App / CRM domain (MFA-friendly)
npm run auth:mda:manual
```

The browser opens and navigates to the target URL. Sign in as normal — enter your
email, password, and complete the MFA prompt. Once the browser returns to the target
domain, the script waits 5 seconds for tokens to settle, saves the storage state
file, and closes the browser.

No credentials need to be stored in `.env`.

---

## Notes

- The storage state is saved to the same paths as the automated flow, so existing
  test configuration requires no changes.
- The 5-minute timeout (`300_000 ms`) gives ample time for slow MFA methods
  (authenticator app, SMS, etc.).
- The existing `auth:headful` / `auth:mda:headful` scripts are unchanged and still
  work for environments without MFA.
- **Why `waitUntil: 'load'` and not `'domcontentloaded'`:** Power Apps redirects to
  the Microsoft login page via JavaScript after the initial DOM loads. Using
  `'domcontentloaded'` returns control too early — the redirect hasn't fired yet, so
  the URL is still `make.powerapps.com`, and `waitForFunction` resolves immediately
  and saves an empty storage state before the user can sign in. `'load'` waits for
  all scripts to execute, giving the redirect time to happen.
- **Why check `hostname === targetHostname` instead of `!url.includes('login.microsoftonline.com')`:**
  Microsoft uses multiple auth domains (`login.microsoft.com`, `login.live.com`,
  `aadcdn.msftauth.net`, etc.) depending on the org and MFA method. A negative check
  on a single domain fails silently when a different auth domain is used. Waiting for
  the URL to return to the known target hostname is unambiguous and domain-agnostic.
