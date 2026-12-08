# Scanner Onboarding Recipe

Canonical recipe for moving a **single-file prototype** (a .jsx / .ts scanner delivered as one React component) into the F2 fleet as a full-shape scanner — SPA repo + backend service + Mongo per-day pattern + SOT rows + branded-host routing + auth gate + smoke. Fleet-wide, scanner-agnostic, customer-agnostic. Distilled from IT-F2-490 (first-of-shape for a new customer with two scanners on one branded host, Dec 2026).

**When to read this:** you've been handed a working React prototype (`<Scanner>.jsx`) from a customer and you need to make it a fleet-registered scanner that paid users reach through f2-members on a customer-branded host.

**When NOT to use:** you're adding a second scanner to a customer that already has a scanner in the fleet — read [`SCANNER_DATA_WIRING_RECIPE.md`](SCANNER_DATA_WIRING_RECIPE.md) + [`SCANNER_AUTH_RECIPE.md`](SCANNER_AUTH_RECIPE.md) directly; skip the bootstrapping chapters here.

---

## 1. Naming decisions — clar FIRST, before any write

Every onboarding stalls at least once on a naming axis. File clars with pills before any shared-infra mutation. Minimum axes:

### 1.1 Customer slug

A single short kebab-case handle used across Mongo (`Customers._id`), configs, and URLs. Example: `alpha-cap-tech`, `hima-reddy`, `strat-alerts`. Convention:

- All lowercase
- Kebab-case (not snake_case, not camelCase)
- Omit `-inc` / `-llc` suffixes
- Stable for the customer's lifetime — DO NOT rename after the pool is provisioned

### 1.2 Scanner slug

The **scanner slug** doubles as:
- `Scanners._id` (primary key in F2-ADMIN.Scanners)
- Path segment under `/scans/<slug>`
- Backend route path (`/api/<slug>/signals`)
- `claims_schema.scanners` entries
- Vite `base` for asset scoping

**Must be clar'd whether the slug is customer-prefixed.** Two canonical shapes, pick one on clar:

| Shape | Example | When |
|---|---|---|
| Bare | `act`, `lft` | Customer has ≤ 1 scanner; no risk of fleet-wide slug collision |
| Customer-prefixed | `act-act`, `act-lft` | Customer has 2+ scanners OR slug would collide with another customer (`act`) |

**IT-F2-490 lesson:** we shipped with bare slugs (`act`, `lft`), then had to mass-rename to customer-prefixed (`act-act`, `act-lft`) mid-ship when Mike directed it. ~7 commits of churn. **Pre-flight ask on clar #1: "will there be more than one scanner under this customer?"** If yes, customer-prefix from day one.

### 1.3 Mongo per-day database pattern

Producer writes one database per trading day. Two accepted shapes:

| Shape | Example | When |
|---|---|---|
| Customer-level | `AlphaCapTech_LIVE-YYYY-MM-DD` + `AlphaCapTech_DLYD-YYYY-MM-DD` | Multiple scanners share one db; each scanner has its own **collection** inside |
| Scanner-level | `T3-YYYY-MM-DD`, `trendlabs-YYYY-MM-DD` | One scanner per db; collections are the scanner's data sub-tables |

Per-customer customer-level is the newer fleet pattern (less db-count sprawl). PascalCase on the customer token OR the same slug as `Customers._id` — clar which.

### 1.4 Collection naming

Producer-facing collection names follow the **concept + producer-abbrev** convention, usually **plural**:

```
<SCANNER-ABBREV>_ORDERS        (entry log — fill events)
<SCANNER-ABBREV>_POSITIONS     (current open positions)
<SCANNER-ABBREV>_TRADES        (complete trade history)
<SCANNER-ABBREV>_ALERTS        (push-alert feed)
__schema__                      (singleton per collection; k## → real-name map)
```

Where `<SCANNER-ABBREV>` is the UPPER-case short abbreviation (NOT the slug). E.g. `ACT_ORDERS` even when the slug is `act-act`. **Trap caught on IT-F2-490:** my first draft used `ACT_ORDER` (singular); producer writes `ACT_ORDERS`. Confirm plurality with producer owner.

### 1.5 Repo names

Can match scanner slug OR be shorter — **repo name is NOT a slug**. Fleet convention:

```
F2Tech-WebDev-v2/<scanner-short>           # SPA (e.g. act, lft)
F2Tech-WebDev-v2/f2-<scanner-short>-service # backend (e.g. f2-act-service)
```

Repo rename is rarely worth it post-scaffold; pick a stable name upfront.

### 1.6 Branded host

The public URL users hit. Customer-owned DNS, pointed at Vercel's edge.

```
scanners.<customer-domain>.com
```

Clar: does the customer own DNS yet? If no, ship the first version on `*.vercel.app` preview URLs + flip to the branded host in a follow-up ship once DNS is ready.

---

## 2. The seven phases

Numbered P1-P7. Each phase has an explicit **done bar** — don't mark completed on scaffold-shipped-but-not-verified.

### P1. Scaffold the SPA

```bash
npm create vite@latest <repo> -- --template react-ts
cd <repo> && npm install
cp /path/to/<Scanner>.jsx src/<Scanner>.jsx
```

Edit `src/App.tsx` + `src/main.tsx` to import the component. Delete the Vite starter cruft (`src/assets/`, `src/App.css`, `src/index.css` content, `public/*.svg`).

Fix `tsconfig.app.json` — the Vite react-ts template defaults block `.jsx` imports:

```jsonc
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": false,
    // ...
  }
}
```

**Vite `base` config — critical if the customer host carries multiple scanners.** Edit `vite.config.ts`:

```ts
export default defineConfig({
  base: '/scans/<scanner-slug>/',   // e.g. '/scans/act-act/'
  plugins: [react()],
});
```

Path-scopes the emitted asset URLs (`/scans/<slug>/assets/<hash>.js`) so two sibling scanners can coexist on one branded host without hash collisions.

**Vercel rewrites in the SPA's own `vercel.json`** — Vite base makes bare URLs 404; add fallbacks:

```jsonc
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "rewrites": [
    { "source": "/scans/<slug>/assets/:path*", "destination": "/assets/:path*" },
    { "source": "/scans/<slug>/", "destination": "/index.html" },
    { "source": "/scans/<slug>", "destination": "/index.html" },
    { "source": "/scans/<slug>/:path*", "destination": "/index.html" },
    { "source": "/rest/:path*", "destination": "https://f2-admin-service2.f2-tech.ai/rest/:path*" }
  ]
}
```

**Trap**: Vercel does NOT match `/scans/<slug>/:path*` for the empty-path case. The explicit trailing-slash entry is REQUIRED.

Wire SCANNER_AUTH_RECIPE AuthGate (see §P5 below).

**P1 done bar:** `npm run build` green + manual visit to dev URL renders.

### P2. First Vercel deploy

```bash
git init -b main && git add -A && git commit -m "scaffold: ..."
gh api --method POST /orgs/F2Tech-WebDev-v2/repos -f name=<repo> -F private=true
git remote add origin ... && git push -u origin main
curl -X POST "https://api.vercel.com/v9/projects?teamId=<team>" -d '{...framework:vite, gitRepository:...}'
```

Trigger a deploy via `POST /v13/deployments` referencing the `repoId` (not the string "<org>/<repo>").

**P2 done bar:** Playwright smoke on the `*.vercel.app` preview URL confirms the SPA renders (see [`SMOKE_TEST_RECIPE.md`](SMOKE_TEST_RECIPE.md)).

### P3. Backend service

Scaffold a sibling repo `f2-<scanner>-service`. Pattern is Fastify + `@fastify/cors` + `@fastify/cookie` + `mongodb`. Layout:

```
f2-<scanner>-service/
├── ecosystem.config.cjs   # pm2 definition — port 50XX
├── package.json
└── src/
    ├── server.mjs          # Fastify + CORS whitelist + routes.register + shutdown handlers
    ├── mongo.mjs           # connection pool + listDatabases(prefix) + latestDbName(tier)
    ├── schema.mjs          # buildSchemaMap + remapKeys for k## convention
    └── routes/signals.mjs  # /api/<slug>/signals + /positions + /signals/dates
```

Key patterns:

```js
// mongo.mjs
const CUSTOMER_PREFIX = '<CustomerPascal>';
export async function listCustomerDatabases(tier = 'LIVE') {
  const re = new RegExp(`^${CUSTOMER_PREFIX}_${tier}-\\d{4}-\\d{2}-\\d{2}$`);
  // ...
}
```

```js
// routes/signals.mjs
app.get('/api/<slug>/signals', async (req, reply) => {
  const dbName = await resolveDbName(req.query?.date, 'LIVE');
  if (!dbName) return reply.send({ source: 'empty', rows: [] });
  const coll = (await db(dbName)).collection('<SCANNER_ABBREV>_ORDERS');
  const schemaMap = buildSchemaMap(await coll.findOne({ _id: '__schema__' }));
  const rows = (await coll.find({ _id: { $ne: '__schema__' } }).toArray())
                  .map((r) => remapKeys(r, schemaMap));
  return reply.send({ asof: dbName.slice(-10), source: 'mongo', db: dbName, rows });
});
```

**Fixture fallback** — if the SPA ships before producer schema lands, the backend can serve the SPA's baked mock (keep the fixture as `src/mock-fixtures.mjs`, filter by event/status). SCANNER_DATA_WIRING §7.5 "rule of three" governs when to drop the fixture.

**P3 done bar:** local `npm run dev` boot + `curl /health` 200 + `curl /api/<slug>/signals` returns `{source:'empty'|'fixture', rows:[...]}` without error.

### P3b. Backend deploy

Deploy to `web-backend-srvr-1`:

```bash
# on web-backend-srvr-1
cd /home/ubuntu && git clone .../f2-<scanner>-service
cd f2-<scanner>-service && npm install --omit=dev
pm2 start ecosystem.config.cjs
pm2 save
```

nginx vhost at `/etc/nginx/sites-available/f2-<scanner>-svc-ai`:

```nginx
server {
  listen 443 ssl;
  server_name f2-<scanner>-svc.f2-tech.ai;
  ssl_certificate /etc/letsencrypt/live/f2-tech.ai/fullchain.pem;  # wildcard
  ssl_certificate_key /etc/letsencrypt/live/f2-tech.ai/privkey.pem;
  location / { proxy_pass http://127.0.0.1:50XX; include proxy_params; }
}
```

Symlink to `sites-enabled`, `nginx -t && systemctl reload nginx`.

**Then ask Mike/Jim for the DNS A record `f2-<scanner>-svc.f2-tech.ai → 131.153.202.158`.** Wildcard `*.f2-tech.ai` SSL covers the cert; no Letsencrypt dance.

**P3b done bar:** `curl --resolve f2-<scanner>-svc.f2-tech.ai:443:127.0.0.1 https://f2-<scanner>-svc.f2-tech.ai/health -k` returns 200.

### P4. SOT rows

Three inserts into F2-ADMIN:

```js
db.Customers.insertOne({
  _id: '<customer-slug>',
  name: '<Customer Display Name>',
  status: 'active',
  parent_customer: null,
  cognito_pool: null,                   // Mike/Jim provisions; patch when us-east-1_XXX lands
  scanner_ids: ['<scanner-slug-1>', '<scanner-slug-2>'],
  urls: { '<scanner-slug-1>': 'https://scanners.<domain>/scans/<slug-1>/', ... },
  vercel: { '<scanner-slug-1>': { project_id, team }, ... },
  vercel_projects: [ ... prj_ids ... ],
  auth: { loginPath: 'local' },
  scanner_host: 'scanners.<customer-domain>.com',
  customer_owned_domain: true,          // FLEET CONVENTION: boolean, not string
  domains: ['scanners.<customer-domain>.com', '<vercel-aliases>'],
  branding: { enabled: false },         // populate when brand palette lands
});

db.Scanners.insertOne({
  _id: '<scanner-slug>',
  Name: '<Scanner Display Name>',
  Client: '<customer-slug>',
  Url: 'https://scanners.<customer-domain>.com/scans/<slug>/',
  AppUrl: 'https://<project>.vercel.app',
  RoleAccess: 'member',                 // fleet-standard STRING, not array
  claims_schema: { scanners: ['<scanner-slug>'] },
  Enabled: true,
  DataSource: {
    Server: '',                          // empty if the backend reads mongo directly
    LiveDbPattern:    '<CustomerPascal>_LIVE-{yyyy-MM-dd}',
    DelayedDbPattern: '<CustomerPascal>_DLYD-{yyyy-MM-dd}',
    Collections: ['<SCANNER_ABBREV>_ORDERS', '<SCANNER_ABBREV>_POSITIONS', '<SCANNER_ABBREV>_TRADES'],
  },
});
```

Then `pm2 restart f2-admin-service2` to invalidate the `_scanner_cache` (per [`feedback_raw_mongosh_writes_bypass_service_cache`](../memory)).

**Known field-shape traps:**
- `customer_owned_domain` is a **boolean** (`true`), not the domain string.
- `RoleAccess` is a **string** (`"member"` / `"admin"`), not an array.
- Keys in `urls` + `vercel` MUST match the scanner slug exactly (customer-prefixed if so decided).
- Collection names use UPPER_CASE + plural (`ACT_ORDERS` not `act-act_order`).

**P4 done bar:** `curl https://f2-admin-service2.f2-tech.ai/api/brand-config?host=scanners.<customer-domain>.com` returns the expected brand config.

### P5. Branded host + routing + auth

Three inter-dependent pieces:

**5a. Add host to f2-members Vercel project** (customer DNS registrar → `cname.vercel-dns.com` OR A record to Vercel's edge). Vercel domain verification is TXT-based; the verified=true flag does NOT mean the browser DNS record is set.

**5b. f2-members routing PR.** Add host-scoped rewrites to `f2-members/vercel.json`:

```jsonc
// Same-origin SPA path
{
  "source": "/scans/<scanner-slug>/:path*",
  "has": [{ "type": "host", "value": "scanners.<customer-domain>.com" }],
  "destination": "https://<project>.vercel.app/scans/<scanner-slug>/:path*"
},
{
  "source": "/scans/<scanner-slug>",                                 // explicit trailing-slash
  "has": [{ "type": "host", "value": "scanners.<customer-domain>.com" }],
  "destination": "https://<project>.vercel.app/scans/<scanner-slug>/"
},
// Same-origin backend API
{
  "source": "/api/<scanner-slug>/(.*)",
  "has": [{ "type": "host", "value": "scanners.<customer-domain>.com" }],
  "destination": "https://f2-<scanner>-svc.f2-tech.ai/api/<scanner-slug>/$1"
}
```

**Rule: NO cross-customer references.** Only add rewrites scoped to `scanners.<your-customer-domain>.com`. Never reach into a sibling customer's project / routes / host. (IT-F2-490 Mike c/8ab1f820: "these are separate customers we don't [want] contaminating branded urls".)

The same-origin pattern eliminates CORS — browser never sees cross-origin. Server-side rewrites happen inside Vercel. All browser fetches stay on `scanners.<customer-domain>.com`.

**5c. SPA auth gate** — follow [`SCANNER_AUTH_RECIPE.md`](SCANNER_AUTH_RECIPE.md). Minimum wiring in a new `src/auth.ts` + `src/AuthGate.tsx` + wrap `<App>`:

```tsx
export default function App() {
  return <AuthGate><Scanner /></AuthGate>;
}
```

The AuthGate ladder (verbatim from SCANNER_AUTH_RECIPE): `?sid=` → redeem → stash `f2_auth_token` → strip URL. `localStorage.f2_auth_token` → pass-through. No token → `/login?next=<current>`.

**Entitlement check:** `hasScannerEntitlement(idToken, '<slug>')` returns true on admin bypass OR when `custom:scanners` carries the slug. **Warn-only** until the cognito pool is provisioned + users carry real claims, then flip to hard-block.

**sid TTL is 90s.** A sid pasted even a minute late will 401 with `sid_classification: stale`. See SMOKE_TEST_RECIPE.md for self-mint patterns that respect TTL.

**P5 done bar:** fresh-sid smoke (self-mint via `/rest/auth/mint-scanner-sid`) returns 200 redeem + scanner renders. Public DNS resolves + `curl https://scanners.<customer-domain>.com/scans/<slug>/` 200.

### P6. f2-api WS route

Register a view on f2-api via the `Scanners.<slug>.Stream` sub-doc:

```js
db.Scanners.updateOne({ _id: '<slug>' }, {
  $set: {
    Stream: {
      Enabled: true,
      Channel: '<customer>:<scanner>:signals',    // Redis pub/sub channel
      WsPath: '<customer>/<scanner>/signals',      // f2-api route path
      SourceDbPattern: '<CustomerPascal>_LIVE-{ET-date}',
      Collection: '<SCANNER_ABBREV>_TRADES',
      KeyField: 'symbol',
      SchemaDoc: '__schema__',
      Legacy: false,
    }
  }
});
```

`pm2 reload f2-api` on the box; the boot log shows `[stream] views wired=N` and `[push sub] subscribed <channel>`.

**P6 done bar:** `curl -I http://127.0.0.1:3000/ws/<customer>/<scanner>/signals` returns `401 Unauthorized` (route registered + auth-gated). 404 = route not wired.

### P7. Sibling scanner (if applicable)

If the customer has a second scanner, repeat P1 + P2 + P3 + P4 (SOT) + P6 for the sibling. P5 adds another block to `f2-members/vercel.json` for the sibling path. **Vite base on BOTH scanners is critical** so `/scans/<slug-1>/assets/*` and `/scans/<slug-2>/assets/*` resolve to distinct Vercel projects.

### P4.5. SPA data wiring (optional)

Swapping the baked mock in `<Scanner>.jsx` to fetch from `/api/<slug>/signals` + `/api/<slug>/positions` is a separate refactor. For a scanner that renders purely from module-level constants (many prototypes do), the swap is surgical:

- Add a `useLiveData()` hook that fetches on mount + returns `{ signals, open, closed }` state
- Replace module-level `const ENTRIES = TRADES.filter(...)` with state-derived
- Keep baked data as the initial state for first-paint; replace on fetch resolve

**Rule of three** (SCANNER_DATA_WIRING §7.5): fetch endpoint live + producer populated + SPA reads — ALL three before dropping the baked fallback. Don't swap pre-emptively.

For a first ship, the non-intrusive scaffold pattern is enough: add a `console.info('[liveData]', await probe)` on mount so devtools shows the fetch succeeded + counts — defer the full wiring to a follow-up ticket once producer schema is stable.

---

## 3. Trap list (from IT-F2-490 and prior onboardings)

1. **Slug name mid-ship rename** — clar the customer-prefix question BEFORE any Mongo write.
2. **Vercel SSO Deployment Protection** — team default is `all_except_custom_domains`; previews require Vercel SSO login. Flip to `null` only via clar-pill (security-weakening action).
3. **Vercel `base: '/scans/<slug>/'`** silently breaks the bare `/` URL — asset refs 404. Add vercel.json rewrites to serve `/index.html` for `/scans/<slug>/*`.
4. **Trailing-slash 404 on vercel.json rewrites** — `/scans/<slug>/:path*` does NOT match `/scans/<slug>/` (empty path). Add an explicit entry for the trailing-slash form.
5. **`customer_owned_domain` is boolean** — the string form is a typical mistake since the field name sounds like it should hold the domain.
6. **`RoleAccess` is a string** not an array — fleet-standard is `"member"` or `"admin"`.
7. **Collection plurality** — producers write `ACT_ORDERS` not `ACT_ORDER`. Always confirm with producer owner.
8. **Narrow-scope exchange-tracker-token is users-only** — can't mint sid / write Scanners / write Customers rows. Route those writes through f2-session (who has direct Mongo).
9. **sid TTL 90s** — pasted / bookmarked sid URLs expire fast. Self-mint via `/rest/auth/mint-scanner-sid` in smokes.
10. **Public DNS verified=true in Vercel ≠ public DNS record** — Vercel verifies via TXT; the request-path A/CNAME may not be set at the customer registrar.
11. **CORS via multiple domains** — never let the SPA fetch cross-origin. Always add f2-members rewrites so `scanners.<customer-domain>.com/api/*` stays same-origin from the browser.
12. **Direct mongosh writes bypass `_scanner_cache`** (60s in-process TTL on f2-admin-service2). Always `pm2 restart f2-admin-service2` after Mongo mutations.
13. **f2-api logger prints `[schema <slug>] LEGACY view` for any wired view** — not an actual legacy flag. Known logger misnomer.

---

## 4. Testing checkpoints

Each phase has a Playwright smoke that gates the done-bar. See [`SMOKE_TEST_RECIPE.md`](SMOKE_TEST_RECIPE.md) for full patterns. Minimum:

- **P1/P2** — `*.vercel.app` URL renders the scanner shell + baked data. Stored-token injection bypasses the AuthGate when wired.
- **P3** — `/health` 200 + routes return `{source:'empty'|'fixture', rows:[...]}`.
- **P4** — `/api/brand-config?host=scanners.<customer-domain>.com` returns the Customer row.
- **P5** — self-mint smoke redeems sid within TTL + scanner renders with real admin claims.
- **P6** — WS connect with ticket; server pushes a row on next channel publish.

---

## 5. Companion recipes

- [`SCANNER_AUTH_RECIPE.md`](SCANNER_AUTH_RECIPE.md) — sid-handoff ladder + entitlement + WS ticket
- [`SCANNER_DATA_WIRING_RECIPE.md`](SCANNER_DATA_WIRING_RECIPE.md) — backend adapter + schema remap + rule of three
- [`LIVE_DATA_SCANNER_RECIPE.md`](LIVE_DATA_SCANNER_RECIPE.md) — DataTier chip + ExchangeAgreements + displacement
- [`SNAPSHOT_DATE_PICKER_RECIPE.md`](SNAPSHOT_DATE_PICKER_RECIPE.md) — historical date picker
- [`SCANNER_CHANNEL_ENTITLEMENT_RECIPE.md`](SCANNER_CHANNEL_ENTITLEMENT_RECIPE.md) — per-channel sub-entitlements inside one scanner
- [`CCO_PREVIEW_RECIPE.md`](CCO_PREVIEW_RECIPE.md) — customer-collab preview URLs for CCO-adopted scanners
- [`SMOKE_TEST_RECIPE.md`](SMOKE_TEST_RECIPE.md) — Playwright patterns for all checkpoints

---

## 6. Origin

Written 2026-12-08 after IT-F2-490 — first onboarding of a brand-new customer (Alpha Capture Technology) with two scanners (ACT + LFT) on one branded host. Captures the mid-ship rename churn, trailing-slash 404, plural-collection trap, CORS/single-origin directive, and the self-mint testing framework patterns so the next onboarding doesn't re-earn any of them.
