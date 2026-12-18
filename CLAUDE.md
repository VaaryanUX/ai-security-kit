# Security rules (always on)

<!-- Paste this section into the project's existing CLAUDE.md, or use this file as-is if there isn't one. -->

These rules apply to every change in this project. Never break one to make something "work". If a rule blocks you, stop and tell me why.

## Secrets
- Never hardcode secrets, API keys, tokens, passwords, or connection strings. Read them from env vars.
- Never put a secret in a client-exposed env var (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_`, `PUBLIC_`, `NUXT_PUBLIC_`). Those ship to the browser.
- LLM, payment-secret, and database keys are only ever used on the server. Mobile and frontend code calls my backend instead.
- Never log secrets, tokens, sessions, or personal data. Never print a full secret in chat.
- When you add an env var, add it to `.env.example` with a placeholder value, never the real one.

## Every new endpoint, server action, function, or webhook
Before you call it done, it must have, on the server:
1. Authentication (unless deliberately public, and you say so).
2. Authorization: role check for the action.
3. Ownership check for the specific record (`owner_id = session user`). Never trust `userId`, `role`, or `isAdmin` from the client.
4. Schema validation of all input (zod/valibot/pydantic).
5. Rate limiting if it is public, sends email/SMS, handles login/reset/OTP, or calls a paid API (LLM, maps).
6. A response that returns only the fields needed.

In your reply, list which of the six you added. If any are missing, say so.

## Data and database
- Default deny. A new Supabase table gets RLS enabled and policies in the same migration. Firebase rules are never `if true`.
- Parameterized queries / ORM only. No string-built SQL.
- Admin checks live in the handler or data layer, not only in middleware or hidden UI.

## Frontend
- No `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, or `{@html}` with user or LLM content unless sanitized with DOMPurify.
- No state changes on GET requests.

## Auth and crypto
- Use the project's auth provider/library. Never write custom auth, session, or crypto code.
- If passwords are stored by us: Argon2id or bcrypt (cost ≥ 12) via a maintained library.

## Dependencies
- Before adding a package, confirm it exists, is the intended one, and is maintained. Tell me every package you add.

## Never do these without asking me first
- Disable or weaken RLS, auth checks, CSRF protection, CORS restrictions, TLS verification, or a security header.
- Use `Access-Control-Allow-Origin: *`, `using (true)`, `--force`, or blanket lint disables to get past an error.
- Rotate keys, rewrite git history, delete data, run migrations on production, or upgrade a major version.

## When unsure
Say you're unsure. Don't guess and present it as secure.

# Full security audit

When I say "run the security audit" (or "security check", "pre-launch review"), follow @SECURITY_AUDIT.md exactly: every phase, the report format, and the ground rules. Read-only first; report before fixing. Mark anything you couldn't check as NOT VERIFIED.
