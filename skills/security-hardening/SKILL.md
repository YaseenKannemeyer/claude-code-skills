---
name: security-hardening
description: Security hardening checklist for a web or mobile app and its backend, worked through item by item and tracked in a file. Covers hiding API keys and secrets, auditing environment variables (what ships to the client under EXPO_PUBLIC_, NEXT_PUBLIC_, VITE_), scanning git history for leaked keys, protecting admin routes, authentication, per-user permissions and database rules or row-level security, input validation, XSS and SQL injection, file uploads, rate limiting, spend caps on paid APIs, CSRF, CORS, HTTPS, security headers, secure cookies, debug mode off, and production settings. Use whenever the user says secure, security, harden, pentest, leaked key, "is this safe to launch", is about to go to production, adds auth or an admin page, exposes a new public endpoint, or asks about any single item above. For the planning documents (auth.md, security.md, rls-policies.md, env.md, threat-model.md) use security-docs; for privacy, consent, and legal items use legal-compliance.
---

# Security hardening

AI-written apps leak in a few predictable ways: a secret pasted into client code, an admin page that only hides a button, a database that trusts whatever the client sends, and an endpoint anyone can hammer or bill against. This list closes those holes in order of blast radius, and makes each fix verifiable.

## How to run this checklist

1. **Scan.** Identify the stack, auth provider, database, hosting, where environment variables are read, every route, endpoint, edge function, and webhook, every place that accepts user input or files, and every paid third-party API.
2. **Tracker** at `docs/checklists/security-hardening.md` with every numbered item at `[ ]`. Status key: `[x]` done and verified, `[-]` not applicable with reason, `[!]` needs the user (dashboard-only settings, key rotation, decisions).
3. **Audit first, then fix.** For each item: find, fix in the existing stack, verify, update the tracker. Record what you tested and the result, so the user can trust the `[x]`.
4. **Rules while working.**
   - Never commit a real secret, even to test. If a secret is found in code or git history, treat it as burned: tell the user to rotate it now, remove it from the current code, and only then raise history rewriting. Rewriting shared history is destructive and is the user's call.
   - Never weaken auth, a policy, or a header to make something work. Find the real cause.
   - Do not guess at hosted settings you cannot see. Mark `[!]` with exact click-by-click instructions.
5. **Finish** with lint, typecheck, tests, the attacker pass in section F, and the report.

## The checklist

### A. Secrets

1. **No secrets in code.** Search the repo and the built bundle for key patterns:
   ```bash
   grep -rnE "sk_(live|test)_|AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|ghp_[0-9A-Za-z]{36}|xox[bp]-|-----BEGIN|service_role|eyJ[A-Za-z0-9_-]{20,}\.|password\s*[:=]\s*['\"][^'\"]+|secret\s*[:=]\s*['\"][^'\"]+" --exclude-dir=node_modules --exclude-dir=.git .
   ```
   Move anything found to environment variables or the host's secret store, and add a server-side proxy (item 4) where the client was calling a secret-holding API directly.
2. **Environment variable hygiene.** `.env*` is in `.gitignore`; `.env.example` lists names only; every variable is documented (security-docs produces `env.md`). Know what ships to the client: anything prefixed `EXPO_PUBLIC_`, `NEXT_PUBLIC_`, `VITE_`, or `REACT_APP_` is bundled into the app and is public. Only publishable or anon keys belong there; service keys, API secrets, and database URLs never do. A mobile app bundle can be unpacked by anyone, so nothing in it is secret.
3. **Git history.** Run a secret scanner over the full history (`gitleaks git .` or `trufflehog git file://. --only-verified` if installed; otherwise `git log -p --all | grep -nE "<the patterns above>"`). Any hit is a rotation task first, a history-rewrite discussion second.
4. **Server-side proxies for third-party secrets.** The client calls your API route or edge function; the server holds the key, checks auth, applies rate limits and per-user quotas, and calls the provider.

### B. Authentication and access

5. **Authentication on everything non-public.** List every route, endpoint, and function as public, authenticated, or admin, and verify the check happens on the server, not just in the UI. Prefer the platform's auth (Supabase Auth, Clerk, Auth.js, Firebase) to hand-rolled; if self-managed, hash passwords with argon2 or bcrypt, expire sessions, rotate refresh tokens, and invalidate on logout and password change.
6. **Admin routes.** A server-side role check on every admin page and admin API, an audit log of admin actions, no shared admin credentials, and no "admin" decided by a client-side flag or a URL nobody is supposed to know.
7. **Authorization: who can touch what.** Every read and write is scoped to the current user or tenant on the server. Object IDs from the client are never trusted without an ownership check (this is IDOR, the most common real-world bug). Test: user A requests user B's record and gets 403 or 404.
8. **Database rules.** Postgres or Supabase: row-level security enabled on every table in an exposed schema, with a policy per operation, and the service-role key only on the server. Firebase: rules deny by default. ORM-only stacks: a data-access layer that always adds the user filter. Verify as an anonymous client and as a second user. Load the `supabase` skill for policy syntax and the security advisors if the project uses Supabase.

### C. Input

9. **Validate every input at the boundary.** Schema validation (zod, valibot, yup) on the server for type, length, format, and allowed values; reject unknown fields; validate again on the server even when the client validates.
10. **SQL injection.** Parameterized queries or a query builder only. Search for raw SQL (`$queryRaw`, `sql\``, `.rpc(`, `execute(`) built with string concatenation or template literals containing user values, and convert them to bound parameters.
11. **XSS.** No `dangerouslySetInnerHTML`, `innerHTML`, or `v-html` with user content unless sanitized with DOMPurify; URL fields validated so `javascript:` is rejected; markdown rendered by a safe renderer; a Content-Security-Policy header (item 18). A React Native `WebView` given `source={{ html }}` with user content carries the same risk.
12. **File uploads.** Allow-list extensions and MIME types checked by magic bytes, size limits, random server-generated filenames, storage in object storage with private ACL and signed URLs (never under the web root), images re-encoded, SVG never rendered inline unsanitized, malware scan for documents, and the upload endpoint authenticated and rate limited.

### D. Abuse and cross-origin

13. **Rate limiting on anything public.** Login, signup, password reset, OTP send and verify, contact forms, search, AI endpoints, webhooks. Limit per IP and per account, return 429, back off on repeated auth failures, add a CAPTCHA or Turnstile to signup and forms if they are abused. Use the platform limiter (Upstash, Vercel, Cloudflare, nginx) or middleware.
14. **Spend cap.** Every paid API (LLM providers, SMS, email, maps, storage, the cloud project itself) has a hard budget or usage limit plus an alert, and AI features have per-user quotas in code. Supabase, Vercel, and similar have spend caps or budget alerts in their dashboards. Dashboard-only steps are `[!]` with instructions.
15. **CSRF.** Cookie-based sessions need `SameSite=Lax` or `Strict` plus a CSRF token (or double-submit cookie) on state-changing requests, and an Origin or Referer check on POST. Bearer-token APIs are not CSRF-vulnerable but must not also accept the session cookie. Webhooks verify the provider's signature.
16. **CORS.** No wildcard origin with credentials; an explicit origin allow-list; only the methods and headers needed; API routes check `Origin`.

### E. Transport, headers, cookies, configuration

17. **HTTPS only.** HSTS, http redirected to https, no mixed content. Mobile: cleartext traffic disabled, App Transport Security left on.
18. **Security headers.** Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, X-Frame-Options or `frame-ancestors`, Referrer-Policy, Permissions-Policy, Cross-Origin-Opener-Policy. Values and where to set them per host are in `references/security-headers.md`. Verify with `curl -I <url>` or securityheaders.com.
19. **Cookies.** `Secure`, `HttpOnly`, `SameSite`, a `__Host-` prefix where possible, short-lived sessions with rotation, no sensitive data in cookies or `localStorage`. Mobile: tokens in SecureStore or Keychain, never AsyncStorage.
20. **Debug mode off in production.** No debug flags, verbose error pages, stack traces in responses, open GraphQL playground or introspection, open Swagger, served source maps, seeded test accounts, default credentials, or logging of secrets and personal data.
21. **Production settings review.** `NODE_ENV=production`; `npm audit` clean of high or critical and automated dependency updates on; lockfile committed; secrets in the host's secret store; database not publicly reachable (or IP-restricted) with backups and point-in-time recovery on; logging and alerting on; error tracker scrubbing personal data; two-factor auth on hosting, DNS, registrar, and store accounts; API keys scoped to least privilege.
22. **Dependencies.** Pin versions, review each new package's maintainer and install scripts, remove unused packages.

### F. Verify like an attacker

23. **Manual pass**, recorded in the tracker: admin and API routes while logged out and as a normal user; another user's record by changing the ID; `<script>alert(1)</script>` and `'; DROP TABLE` in text fields; an `.html` file renamed `.png` through upload; 50 rapid login attempts expecting 429; a request from a disallowed origin.
24. **Automated pass.** `npm audit`, the secret scanner from item 3, platform advisors (Supabase security advisors if available), and optionally an OWASP ZAP baseline scan against staging.

## Report format

```
## Security hardening: <app>
Fixed (<n>): <item>: <what changed, how verified>
Already fine (<n>): <item>: <evidence>
Needs you (<n>): <item>: <exact action, e.g. "rotate OPENAI_API_KEY, found in commit abc123">
Not applicable (<n>): <item>: <reason>
Attacker pass: <results of item 23>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
