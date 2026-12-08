# Playwright Smoke Recipe

Canonical recipe for writing **Playwright smokes** for F2 scanner SPAs, backends, and auth flows. Covers the harness setup, per-flow patterns, HAR recording, authed-vs-anon fixtures, sid TTL handling, and the forensic-decode workflow for "it doesn't work" bug reports. Fleet-wide, scanner-agnostic, customer-agnostic.

**When to read this:** you're writing a new smoke OR debugging a HAR a user shared. Written 2026-12-08 after IT-F2-490 shipped the self-mint flow + Mike's "getting HARs is the purpose of Playwright" directive (c/5aeb82bf).

**When NOT to use:** you're running a unit test on a pure function — Vitest / jest-dom are lighter-weight. Playwright is for end-to-end flows that need a real browser.

---

## 1. Environment

Two hosts are pre-staged for Playwright:

### 1.1 pmo-srvr (recommended)

```
ubuntu@131.153.241.125:/tmp/f2-tracker-smoke/
  node_modules/     — @playwright/test + chromium + firefox binaries installed
  playwright.config.ts
  e2e/              — formal test specs
  *.mjs             — one-shot standalone scripts
~/.config/claude-tester-password  — shared tester password file
```

`npx playwright install` + system deps already landed. This is the primary smoke host.

### 1.2 WSL / local dev

Playwright npm-installs cleanly but `npx playwright install chromium` downloads the chromium BINARY, which then **fails at launch** with `libnspr4.so: cannot open shared object file` — the system deps (libnss3, libatk, etc.) require sudo via `npx playwright install --with-deps`, which WSL's unprivileged shell can't grant. **Fallback: run on pmo-srvr via ssh.**

### 1.3 Isolated spec dir pattern

The pre-staged `/tmp/f2-tracker-smoke/` has its own `playwright.config.ts` with a `globalSetup` that touches Cognito testers. For ad-hoc smokes that shouldn't trip that setup, create a sibling dir with a symlinked `node_modules`:

```bash
mkdir /tmp/<smoke-name>
ln -sfn /tmp/f2-tracker-smoke/node_modules /tmp/<smoke-name>/node_modules
cat > /tmp/<smoke-name>/playwright.config.mjs <<'EOF'
import { defineConfig, devices } from '@playwright/test';
export default defineConfig({
  testDir: '.',
  timeout: 45000,
  reporter: [['list']],
  use: { trace: 'off', screenshot: 'off' },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
EOF
```

Now `npx playwright test <spec>` runs in isolation.

---

## 2. Standard smoke scaffolding

Every scanner smoke follows this skeleton. Copy + adapt.

```js
import { test, expect } from '@playwright/test';

const URL = process.env.ACT_URL || 'https://<default-host>/scans/<slug>/';

test('<flow name>', async ({ page, context }) => {
  // Listeners BEFORE first navigate — captures console errors + page errors
  // + failed requests from the very first byte.
  const consoleErrors = [];
  const pageErrors = [];
  const failedReqs = [];
  page.on('console', (m) => { if (m.type() === 'error') consoleErrors.push(m.text()); });
  page.on('pageerror', (e) => pageErrors.push(e.message));
  page.on('requestfailed', (r) => {
    const u = r.url();
    // Filter noise — scanner /api/* 404s are expected until backend DNS
    // lands; only flag non-API failures.
    if (!/\/api\//.test(u)) failedReqs.push(`${r.method()} ${u} :: ${r.failure()?.errorText}`);
  });

  const resp = await page.goto(URL, { waitUntil: 'networkidle', timeout: 30_000 });
  expect(resp?.status()).toBeLessThan(400);

  // Verify key visible elements
  await expect(page.getByRole('button', { name: /Entry Signals/ })).toBeVisible({ timeout: 10_000 });

  // Capture the scanner-specific tickers / rows
  const body = await page.locator('body').innerText();
  const tickers = ['<tick-1>', '<tick-2>'].filter((t) => body.includes(t));
  expect(tickers.length).toBeGreaterThan(0);

  await page.screenshot({ path: '/tmp/<smoke>/result.png', fullPage: true });

  console.log('--- SMOKE PASS ---');
  console.log('tickers_seen:', tickers.join(','));
  console.log('console_errors:', consoleErrors.length);
  console.log('page_errors:', pageErrors.length);
  console.log('failed_requests:', failedReqs.length);

  expect(pageErrors).toEqual([]);
  expect(failedReqs).toEqual([]);
});
```

### 2.1 Why `waitUntil: 'networkidle'`

For a Vite SPA, `domcontentloaded` fires before the React app has mounted. `networkidle` waits for the bundle download + any first-paint fetches to settle. Scanner smokes need `networkidle` to see the rendered rows.

### 2.2 Why `getByRole` over CSS selectors

CSS class names change on Vite content-hashed rebuilds. Role + accessible-name selectors survive refactors + are what screen readers see — truer to user experience.

---

## 3. HAR recording — the forensic default

Every smoke SHOULD record HAR. It's a one-line context option:

```js
const ctx = await b.newContext({
  recordHar: { path: `${OUT}/smoke.har`, content: 'embed' },
});
```

`content: 'embed'` includes response bodies — critical for decoding 4xx error diagnostics from the backend.

### 3.1 When a user reports "it doesn't work"

Mike c/5aeb82bf: *"getting HARs is the purpose of Storybook and Playwright correct?"* — yes. **Don't ask the user to Save-as-HAR in DevTools.** Run Playwright with HAR recording against the same URL (bypassing or inheriting their auth). Decode:

```python
import json
d = json.load(open('smoke.har'))
for e in d['log']['entries']:
  req, res = e['request'], e['response']
  print(f"{req['method']:6} {res['status']:3} {req['url'][:100]}")
  if '/rest/auth/redeem-session' in req['url']:
    body = res['content'].get('text', '')[:400]
    print(f"      body: {body}")
```

Backend 401 bodies carry specific `err_code` / `sid_classification` / `diagnosis` fields — that's the shortest path to root-cause.

### 3.2 Classifying redeem-session outcomes

| HTTP | sid_classification | Meaning |
|---|---|---|
| 200 | — | Success. `id_token` returned. SPA stashes + strips URL. |
| 401 | `stale` | sid minted > 90s ago. User bookmarked or retried a dead link. |
| 401 | `never_minted` | sid is garbage / wrong format / typoed. |
| 401 | `wrong_scanner` | sid was minted for a different scannerId. |
| 404 | — | `/rest/auth/redeem-session` not rewritten — Vercel rewrite missing OR DNS NXDOMAIN on the branded host. |

---

## 4. AuthGate-aware fixtures

A scanner SPA with the `SCANNER_AUTH_RECIPE` ladder in place redirects anonymous visitors to `/login`. A naive smoke that expects `.scanner .brand` to render will fail. Three patterns:

### 4.1 Stored-token inject (for UI smokes)

Prime `localStorage.f2_auth_token` with a benign admin-shaped token before first paint via `context.addInitScript`:

```js
const FAKE_ADMIN_TOKEN = [
  'eyJhbGciOiJIUzI1NiJ9',
  Buffer.from(JSON.stringify({
    'custom:role': 'admin',
    'custom:scanners': '<slug-1>,<slug-2>',
    sub: 'playwright-smoke',
  })).toString('base64url'),
  'sig',
].join('.');

await context.addInitScript((tok) => {
  try { localStorage.setItem('f2_auth_token', tok); } catch {}
}, FAKE_ADMIN_TOKEN);
```

The AuthGate's "stored token → pass-through" branch picks it up and renders. **The token is NOT verified client-side** (admin bypass + `custom:scanners` matching are claim reads, not signature checks). This is fine for render-correctness smokes; it is NOT fine for backend-integration smokes (backend WILL verify the sig).

### 4.2 Self-mint (for backend integration smokes)

Log in as a real tester via `/rest/auth/login`, mint a real sid via `/rest/auth/mint-scanner-sid`, follow the URL through the ladder:

```js
import { request as pwRequest } from '@playwright/test';

const req = await pwRequest.newContext();

// 1. Login (slug='f2' for the legacy admin pool; other pools per customer)
const loginRes = await req.post('https://f2-admin-service2.f2-tech.ai/rest/auth/login', {
  data: { email: TESTER_EMAIL, password: TESTER_PASSWORD, slug: 'f2' },
});
const idToken = (await loginRes.json()).data.idToken;

// 2. Mint sid
const mintRes = await req.post('https://f2-admin-service2.f2-tech.ai/rest/auth/mint-scanner-sid', {
  data: { token: idToken, idToken, scannerId: '<scanner-slug>' },
});
const sidUrl = (await mintRes.json()).url;

// 3. Playwright consumes sid within 90s TTL
await page.goto(sidUrl, { waitUntil: 'networkidle', timeout: 30_000 });
```

See `pmo-srvr:/tmp/act-pw/act-self-mint.mjs` for a complete reference implementation.

### 4.3 Tester enable/disable brackets

The legacy pool's tester accounts (claude-admin / claude-client / claude-member) are **disabled by default** for security. Enable them around the smoke run:

```js
// Before test — PUT /rest/admin/users/<email>/enable {enabled:true}
// Run smoke
// After test — PUT /rest/admin/users/<email>/enable {enabled:false}
```

The narrow exchange-tracker-token bearer carries `PUT /rest/admin/users/*/enable` authorization — see [`reference_exchange_tracker_token_endpoint`](../memory) in MEMORY. Mike authorized agent-driven enable+disable on IT-F2-490 c/8ab1f820 for recurring smoke runs.

---

## 5. Branded-host DNS workarounds

When the customer DNS CNAME hasn't landed yet, the branded URL (e.g. `scanners.<customer-domain>.com`) returns NXDOMAIN publicly. Two Playwright-side workarounds:

### 5.1 Rewrite to direct Vercel URL in the smoke

```js
const u = new URL(sidUrl);
if (u.hostname.includes('<customer-domain>')) {
  sidUrl = `https://<project>.vercel.app${u.pathname}${u.search}`;
}
```

Simplest; works when the backend accepts the direct Vercel host origin (via CORS allow-list on `f2-admin-service2`'s `/rest/auth/redeem-session`).

### 5.2 Pin host to Vercel anycast via chromium flags

```js
const b = await chromium.launch({
  args: [
    '--host-resolver-rules=MAP scanners.<customer-domain>.com 76.76.21.21',
  ],
});
```

Keeps the URL identical in the browser's perspective → the SPA actually hits the branded host → tests the production routing + TLS exactly. **Preferred for production-parity smokes.**

### 5.3 Hosts file (for Mike / Jim on Windows)

```
C:\Windows\System32\drivers\etc\hosts
76.76.21.21 scanners.<customer-domain>.com
```

Not a Playwright thing but the obvious human-side workaround when manual browser-testing.

---

## 6. sid TTL protocol

sid TTL on `/rest/auth/mint-scanner-sid` is **90s**. A sid pasted even a minute late will 401 stale. Smoke patterns:

### 6.1 Live-mint, live-consume

Mint + consume inside the same script. Single run completes well under TTL. Standard self-mint flow above.

### 6.2 Operator-paste flow

Human mints via admin launcher → copies URL → pastes into comment / env var → Playwright runs within 60s. Fragile for anything but immediate single-run smokes.

### 6.3 Capture TTL in the body parser

```js
const diag = JSON.parse(res.body).errors?.[0]?.diagnosis || '';
const match = diag.match(/minted (\d+m\s*\d+s?) ago/);
if (match) console.log(`sid was ${match[1]} old at consume`);
```

Useful when diagnosing "why did this fail" after the fact.

---

## 7. Common smoke types + reference impls

| Smoke | Purpose | Reference |
|---|---|---|
| Render | SPA loads + draws key elements | `/tmp/act-pw/act.spec.mjs` |
| AuthGate behavior | No-sid redirects to /login; bad-sid shows error splash | `/tmp/act-pw/act-auth.spec.mjs` |
| Stored-token render | Admin injection bypasses AuthGate + renders | `/tmp/act-pw/act-authed.spec.mjs` |
| sid HAR capture | Capture full request chain for a given sid URL | `/tmp/act-pw/act-sid-har.mjs` |
| Self-mint | Login + mint + navigate end-to-end without human | `/tmp/act-pw/act-self-mint.mjs` |
| Deep user path | Login to admin SPA + click launcher tile + follow | `/tmp/f2-tracker-smoke/act_user_flow_smoke.mjs` |

---

## 8. Running via ssh (recommended invocation)

```bash
scp local-smoke.mjs ubuntu@131.153.241.125:/tmp/<smoke>/local-smoke.mjs
ssh ubuntu@131.153.241.125 \
  "cd /tmp/<smoke> && ACT_URL=... node local-smoke.mjs 2>&1 | tail -40"
scp ubuntu@131.153.241.125:/tmp/<smoke>/{result.png,smoke.har} /tmp/local-smoke/
```

Sanity rules:

- **Always make the script content visible in the transcript before running it remotely** — the sandbox classifier checks against exfil / auth-impersonation patterns; a Write + immediate ssh-and-exec without an intervening Read trips the "unverifiable script content" denial. Read the file after Write; THEN scp + execute.
- **Never exfiltrate tokens / passwords / HAR response bodies that contain PII** without an explicit user directive. Scanner trade data is OK to log; `custom:claims` payloads contain the user's email + sub — redact or omit when posting to a ticket.
- **Clean up tester state** — if the smoke enabled a Cognito user to log in, disable it after. `pm2 restart f2-admin-service2` to invalidate `_scanner_cache` if the smoke mutated F2-ADMIN.

---

## 9. Companion recipes

- [`SCANNER_AUTH_RECIPE.md`](SCANNER_AUTH_RECIPE.md) — the auth ladder these smokes exercise
- [`SCANNER_ONBOARDING_RECIPE.md`](SCANNER_ONBOARDING_RECIPE.md) — when these smokes are the done-bar for each phase
- `TEST_USER_LIFECYCLE_RECIPE.md` — tester identity provisioning (planned sibling)
- `SOT_WIRING_RECIPE.md` — the Mongo writes the self-mint flow exercises (planned sibling)

---

## 10. Origin

Written 2026-12-08 after IT-F2-490 shipped the self-mint HAR flow + Mike's explicit "use Playwright to catch HARs, not me manually" direction (c/5aeb82bf, c/47c77823, c/8ab1f820). Captures the forensic HAR pattern, the stored-token-vs-self-mint fixture split, the 90s sid TTL protocol, and the DNS-propagation workarounds so the next onboarding doesn't re-earn any of them.
