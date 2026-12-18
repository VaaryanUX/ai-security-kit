# AI Coding Security Kit

Security rules and a full audit procedure for projects built with **Cursor** and **Claude Code**.

AI agents write code that *works*, but not always code that's *secure*. They put API keys in frontend code, skip ownership checks, and open CORS to everyone to make an error go away. This kit gives your agent:

- **Always-on rules** it follows while writing code.
- **A full security audit** it runs on demand, with evidence for every check.

## What's inside

| File | What it does |
|---|---|
| `.cursor/rules/security.mdc` | Always-on security rules for Cursor |
| `CLAUDE.md` | The same rules for Claude Code |
| `SECURITY_AUDIT.md` | The full 16-phase audit procedure and report format |

> `.cursor` starts with a dot, so it's hidden by default.
> Mac: `Cmd + Shift + .` in Finder. Windows: View → Show → Hidden items.

## Install

Copy the three files into the **root** of your project. They don't work inside a subfolder.

```
your-project/
├── .cursor/rules/security.mdc
├── CLAUDE.md
├── SECURITY_AUDIT.md
└── ...your code
```

**Mac / Linux** (from your project root):
```bash
git clone --depth 1 https://github.com/<your-username>/ai-security-kit.git /tmp/ai-security-kit
mkdir -p .cursor/rules
cp /tmp/ai-security-kit/.cursor/rules/security.mdc .cursor/rules/
cp /tmp/ai-security-kit/SECURITY_AUDIT.md .
cp -n /tmp/ai-security-kit/CLAUDE.md .   # -n: won't overwrite an existing CLAUDE.md
```

If your project already has a `CLAUDE.md`, paste this kit's `CLAUDE.md` contents at the end of yours.

**Check it works:** ask the agent, *"What security rules are you following in this project?"*

## Run the audit

In Cursor (Agent mode) or Claude Code, with the strongest model you have:

> Run the security audit. Follow SECURITY_AUDIT.md exactly, every phase, in order. Read-only: don't change any files until I approve the fix plan. Mark anything you couldn't actually check as NOT VERIFIED.

Then:
- Fix **Critical** findings first, one at a time, and test after each.
- Do the **"Needs you"** items yourself. These are dashboard settings the agent can't see.
- If the report is mostly PASS with no file:line evidence, ask: *"Show evidence for every PASS."*

## What it covers

Secrets and env vars · git history leaks · authentication · authorization and IDOR · Supabase RLS / Firebase rules · input validation and injection · XSS · CSRF · rate limiting and AI cost abuse · API endpoints · CORS · security headers · debug mode · exposed files · database access · dependencies · cleanup of unused code and keys · logging and monitoring.

## Don't commit your audit reports

The rules are safe to commit. The **report** is a map of your weak spots. Add this to `.gitignore`:

```
security-report*
SECURITY_REPORT*
audit-report*
```

## Limits

This catches common, high-impact mistakes. It is not a guarantee. Business-logic flaws, novel attacks, and anything in a dashboard the agent can't see can still slip through. If you handle payments, health data, or significant personal data, get a professional penetration test before launch.

## License

MIT. Use it, fork it, adapt it. Improvements welcome via pull request.
