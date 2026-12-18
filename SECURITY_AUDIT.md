# Security Audit Procedure

Run this before every launch, after any big feature, and at least once a month.
Trigger phrase for the agent: **"Run the security audit."**

---

## Ground rules for the agent (read first, follow always)

1. **Evidence or it didn't happen.** Every check gets one status: `PASS`, `FAIL`, `NOT VERIFIED`, or `N/A`, plus evidence (file:line, command output, config value). If you could not actually check something, mark it `NOT VERIFIED`. Never guess `PASS`.
2. **Never print a secret's full value.** Show the first 4 characters, then the length (`sk-p… (51 chars)`).
3. **Read-only first.** Produce the full report before changing anything. Then fix in small, separate commits, only after the human approves.
4. **Ask before:** rotating or revoking keys, rewriting git history, deleting files or data, running migrations, changing production config or DNS, or upgrading a dependency by a major version.
5. **Never attack what you don't own.** Run scanners and probes only against localhost, dev, or staging, never against production or third-party hosts.
6. **Never silence a check to pass it.** No blanket `eslint-disable`, `--force`, `--legacy-peer-deps`, `using (true)` policies, `Access-Control-Allow-Origin: *`, or disabled TLS verification as a "fix". If a real fix is hard, say so and leave it `FAIL`.
7. **Say what you could not see.** Provider dashboards (Vercel, Supabase, Firebase, AWS, Stripe, OpenAI) usually can't be reached from the repo. List those items under "Needs you".

---

## Phase 0 — Map the app (do this before any check)

Produce an inventory table:

- Stack: framework(s) and versions, language, hosting, database/BaaS, auth provider, file storage, payment provider, LLM/AI providers.
- **Every entry point:** pages, API routes, server actions, edge/cloud functions, webhooks, cron jobs, websockets, file uploads, OAuth callbacks, admin panels.
- For each entry point: is it public on purpose, or does it need login? Which role(s)?
- User roles that exist (anonymous, user, admin, org owner, and so on).
- Environments: local, preview, staging, production.

Every later phase checks against this inventory. An entry point missing from it is an automatic `FAIL`.

---

## Phase 1 — Secrets and environment variables

| Check | How | Pass when |
|---|---|---|
| No secrets in source | Search for `sk-`, `sk_live_`, `rk_live_`, `AKIA`, `AIza`, `ghp_`, `github_pat_`, `xox[abp]-`, `-----BEGIN`, `eyJhbGci`, `service_role`, `postgres://`, `mongodb+srv://`, `password\s*=`, `secret\s*=`, `api[_-]?key\s*=` | No real values in tracked files |
| `.env` files ignored | `git check-ignore .env .env.local .env.production`; `git ls-files \| grep -i env` | Only `.env.example` (placeholders) is tracked |
| Client-exposed vars are safe | List every var prefixed `NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_`, `PUBLIC_`, `NUXT_PUBLIC_`. **Everything with these prefixes ships to the browser.** | Only publishable values: Stripe `pk_`, Supabase anon/publishable key (only if RLS passes in Phase 4), Firebase web config (only if Security Rules pass) |
| No secrets in the built bundle | Build, then search `.next/static`, `dist/`, `build/`, `out/` with the Phase 1 patterns | Zero matches |
| Mobile apps | Anything inside an app binary is public | LLM, payment-secret, and DB keys are reached only through your backend |
| Env validated at startup | Look for zod/envalid/pydantic-settings env schema | App refuses to start if a required secret is missing (fails closed) |
| Environments separated | Hosting env settings (NEEDS YOU) | Preview/staging use different keys and DB from production |

---

## Phase 2 — Git history

- Run `gitleaks detect --source . --log-opts="--all"` (or `trufflehog git file://. --only-verified`).
- **Any secret that was ever committed is compromised**, even if it was deleted later or the repo is private.
- Correct fix order: (1) rotate or revoke the key at the provider (ask first), (2) update env vars, (3) optionally purge history with `git filter-repo` (ask first, as it rewrites history). Purging without rotating is not a fix.
- Add a pre-commit hook: `gitleaks protect --staged` (via husky, lefthook, or pre-commit).

---

## Phase 3 — Authentication

- Uses a proven library or provider (Supabase Auth, Clerk, Auth.js, Firebase Auth, Better Auth, Django auth, etc.). No hand-rolled session or crypto code.
- **If passwords are stored by you:** Argon2id (OWASP minimum: m=19 MiB, t=2, p=1) or bcrypt with cost ≥ 12. Never MD5, SHA-1, SHA-256, unsalted, or reversible encryption. Note bcrypt's 72-byte input limit.
- Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`), sensible expiry. Session ID rotates on login. Logout invalidates the session on the server.
- JWTs: signature verified server-side with a pinned algorithm; `alg: none` rejected; no sensitive data in the payload. Never trust a decoded-but-unverified token. (Supabase: on the server use `getUser()` / `getClaims()`, not `getSession()`.)
- Password reset and magic-link tokens: single-use, expire in ≤ 1 hour, invalidated after a password change.
- Generic errors ("Invalid email or password"). Signup and reset don't reveal whether an email exists.
- MFA available, and ideally required, for admin accounts.

---

## Phase 4 — Authorization (where most AI-built apps actually get breached)

For **every** non-public entry point in the inventory, verify on the server:
1. **Authenticated**: there is a valid session.
2. **Allowed**: this role may perform this action.
3. **Owns it**: this user may touch *this specific record* (`where id = ? and owner_id = session.user.id`).

Identity and role come from the verified session, **never** from a `userId`, `role`, or `isAdmin` value sent by the client.

| Check | How | Pass when |
|---|---|---|
| IDOR | For each route that takes an ID: log in as user A, request user B's resource (locally/staging) | 403 or 404 every time |
| Admin routes | Every admin API/action checks role in the handler or data layer. Middleware alone is not enough (see Next.js CVE-2025-29927). | Non-admin gets 403 when calling the API directly, not just a hidden button |
| "Hidden" admin URL | Obscure paths are an extra layer only, never the protection | Admin still requires server-side role check + MFA |
| Mass assignment | Update handlers whitelist fields | Users can't set `role`, `is_admin`, `plan`, `credits`, `owner_id`, `org_id`, `verified` |
| Supabase | RLS **enabled** on every table in exposed schemas; policies use `auth.uid()`; no `using (true)` on private data; storage bucket policies set; Security Advisor clean (NEEDS YOU for dashboard) | All pass |
| Firebase | Firestore/Storage rules aren't `allow read, write: if true` or expiring test mode | Rules scoped to `request.auth.uid` |
| Default deny | New routes/tables start closed | Nothing is open by accident |

---

## Phase 5 — Input handling and injection

- **Server-side schema validation** (zod, valibot, pydantic) on every input: body, query, params, headers you use. Client-side validation is UX only.
- **SQL injection:** parameterized queries/ORM only. Flag `$queryRawUnsafe`, `sql.raw`, `knex.raw` with interpolation, f-strings or template strings in SQL.
- **XSS:** no `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `{@html}` with user data unless sanitized with DOMPurify. Markdown renderers have raw HTML disabled or sanitized. **Treat LLM output as untrusted user input.** Reject `javascript:` URLs in user-supplied links.
- **CSRF:** if auth uses cookies, state-changing requests need `SameSite` cookies plus a CSRF token or Origin check. No state changes on GET.
- **Open redirect:** `?next=` / `?redirect=` only allows relative paths or an allowlist.
- **SSRF:** server-side fetches of user URLs use an allowlist and block private IPs and cloud metadata (`169.254.169.254`).
- **Command and path injection:** no `exec`/`spawn` with user input; file paths are normalized and confined to a base directory.
- **File uploads:** size limit, type checked by content (not extension), random filenames, stored in a bucket outside the web root, SVG/HTML never served inline from your main domain.
- **LLM features:** prompt injection is assumed. Model output never authorizes an action by itself; tools the model can call are limited to the current user's permissions; no secrets in system prompts.
- **Static analysis:** run `semgrep scan --config auto` and triage the findings.

---

## Phase 6 — Rate limiting and abuse

- Rate limited per IP **and** per account: login, signup, password reset, OTP/magic link, contact forms, anything that sends email/SMS, anything that costs money (LLM, maps, SMS, image generation).
- Works in serverless: uses a shared store (Upstash Redis, Cloudflare, Vercel WAF, API gateway). **In-memory counters don't work across serverless instances.**
- Returns `429` with `Retry-After`. Request body size capped. Pagination has a max page size. Timeouts set on outbound calls.
- **AI cost protection:** per-user quotas, `max_tokens` set, provider-side spend limits and alerts enabled (NEEDS YOU).
- Bot protection (Turnstile/hCaptcha) on public forms that are abused.

---

## Phase 7 — API endpoints

- Every route in the inventory is either deliberately public (documented why) or protected.
- Responses return only needed fields: no password hashes, tokens, internal IDs of other users, or other users' emails. Flag `select *` and returning whole ORM objects.
- Production errors are generic; no stack traces, SQL errors, or file paths to the client.
- Webhooks (Stripe, Razorpay, GitHub, etc.) verify signatures against the **raw** body and are idempotent.
- GraphQL: introspection off in production, depth/complexity limits on.
- Test, debug, seed, and "temp" endpoints removed.

---

## Phase 8 — CORS

- No `Access-Control-Allow-Origin: *` on any endpoint that uses cookies or returns private data.
- Never reflect the request's `Origin` back together with `Access-Control-Allow-Credentials: true`.
- Explicit allowlist of exact origins per environment. Watch regexes: `.*yourdomain.com` also matches `evilyourdomain.com`.
- Remember: CORS only restricts browsers. `curl` ignores it. Authorization (Phase 4) still has to hold.

---

## Phase 9 — Security headers

Verify on staging with `curl -sI https://<staging-url>` and securityheaders.com or Mozilla Observatory.

| Header | Target |
|---|---|
| `Content-Security-Policy` | Start with `Content-Security-Policy-Report-Only`, then enforce. Avoid `unsafe-inline`/`unsafe-eval` for scripts (use nonces). Include `frame-ancestors 'none'` (or `'self'`). |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` (add `preload` only when every subdomain is HTTPS) |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` (legacy backup for `frame-ancestors`) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Disable what you don't use, e.g. `camera=(), microphone=(), geolocation=()` |
| `X-Powered-By` | Removed (Next.js `poweredByHeader: false`; Express `helmet()` or `app.disable('x-powered-by')`) |

---

## Phase 10 — Debug mode and production config

- Production runs with `NODE_ENV=production`, Django `DEBUG=False`, Laravel `APP_DEBUG=false`, Flask debug off, FastAPI docs (`/docs`, `/redoc`) disabled or protected.
- Public source maps off (`productionBrowserSourceMaps: false`) unless that's intended; upload them privately to Sentry instead.
- No `console.log`/`print` of tokens, sessions, or personal data. The logger redacts secrets.
- No default credentials, demo accounts, or seeded admin users in production.
- Admin tools (Django admin, phpMyAdmin, Adminer, Bull Board, Prisma Studio) not publicly reachable.
- HTTPS everywhere; HTTP redirects to HTTPS.

---

## Phase 11 — Exposed files

On staging (and production, read-only GET requests by the human if needed), these must return 404/403:
`/.env`, `/.env.local`, `/.git/config`, `/.git/HEAD`, `/.DS_Store`, `/*.sql`, `/backup.*`, `/*.zip`, `/*.map`, `/config.json`, `/phpinfo.php`, `/storage/logs/`, `/docker-compose.yml`.

- `public/` (or `static/`) contains only intentionally public assets.
- Storage buckets aren't publicly listable; private files use short-lived signed URLs.
- `robots.txt` doesn't list secret paths (it advertises them).

---

## Phase 12 — Database access

- Database isn't open to the whole internet (private network or IP allowlist); SSL/TLS required. (NEEDS YOU for provider settings.)
- The app runs as a least-privilege DB user, not the owner/superuser. Migrations use a separate role.
- Connection strings exist only on the server.
- Backups enabled **and a restore has actually been tested**; point-in-time recovery on if available.
- Personal data minimized; highly sensitive fields encrypted at rest.

---

## Phase 13 — Dependencies

- Run `npm audit --omit=dev` / `pnpm audit --prod` / `yarn npm audit` / `pip-audit` / `osv-scanner -r .`.
- Fix all Critical and High. List Moderate/Low with a reason if deferred.
- Framework (Next.js, React, Express, Django, etc.) is on a supported, patched version. Check its security advisories page.
- Lockfile committed. CI uses `npm ci` (or equivalent).
- **Check every package added by an AI actually exists, is the one you meant, and is maintained.** AI tools sometimes invent package names, and attackers register them ("slopsquatting"). Look at weekly downloads, repo, and `postinstall` scripts.
- Dependabot or Renovate enabled.
- Major version upgrades are listed, not applied, during the audit.

---

## Phase 14 — Remove what you don't need

- Unused dependencies (`npx knip` or `npx depcheck`; `pip-autoremove` / `deptry` for Python).
- Dead routes, test pages, `/debug`, `/test`, sample data, seed users.
- API keys, OAuth apps, webhooks, storage buckets, and service accounts you no longer use. Revoke them at the provider (NEEDS YOU).
- Old feature flags and commented-out auth bypasses.

---

## Phase 15 — Logging and monitoring

- Logged (without secrets): login failures, password resets, permission denials, admin actions, payment events.
- Error monitoring in place (Sentry or similar).
- Alerts on unusual spend (cloud, LLM, SMS) and traffic spikes.

---

## Report format (the agent must output exactly this)

### 1. Summary
Stack · entry points found · counts: Critical / High / Medium / Low / Not verified.

### 2. Findings table
| # | Phase | Check | Status | Severity | Evidence (file:line or output) | Fix |
|---|---|---|---|---|---|---|

Severity:
- **Critical:** exploitable now (leaked live secret, missing authz on private data, RLS off, admin reachable by users, auth bypass).
- **High:** likely exploitable or serious exposure (no rate limit on login/AI endpoints, XSS, CORS `*` with credentials, known critical CVE).
- **Medium:** defence-in-depth gaps (missing CSP/HSTS, verbose errors, weak headers).
- **Low:** hygiene (unused deps, `X-Powered-By`).

### 3. Needs you
Things only the human can check or do: provider dashboards, key rotation, spend limits, backup restore test, production header check.

### 4. Fix plan
Ordered Critical → Low. One commit per fix. Wait for approval before starting.

### 5. Re-check
After fixes, re-run every `FAIL` item and show the new evidence.

---

## Honest limits

This procedure catches the common, high-impact mistakes. It is not a guarantee. Business-logic flaws, novel attacks, and anything in a dashboard the agent can't see can still slip through. For anything handling payments, health, or significant personal data, add a professional penetration test before launch.
