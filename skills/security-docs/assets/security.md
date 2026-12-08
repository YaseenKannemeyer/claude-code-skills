# Security rules for this codebase

These rules apply to every change, by a person or by a coding agent. Read them before touching auth, data access, inputs, secrets, or network configuration.

## Never
1. **No secrets in code or client bundles.** Keys, tokens, passwords, connection strings, and private certificates live in environment variables or the host's secret store (see `env.md`). Anything prefixed `EXPO_PUBLIC_`, `NEXT_PUBLIC_`, or `VITE_` ships to users and is public.
2. **No unvalidated input.** Every request body, query parameter, path parameter, header, upload, and webhook payload is validated on the server with a schema before use. Unknown fields are rejected.
3. **No unlimited public endpoint.** Anything reachable without auth (and auth endpoints themselves) is rate limited per IP and per account.
4. **No client-side-only authorization.** Every read and write is scoped to the current user or tenant on the server or by a database policy. IDs from the client are checked for ownership.
5. **No string-built SQL and no unsanitized user HTML.** Parameterized queries only. `dangerouslySetInnerHTML` and `innerHTML` with user content only after DOMPurify.
6. **No weakening to make things work.** Do not disable RLS, widen CORS, drop a header, or bypass auth to fix a bug. Find the cause.
7. **No new dependency without a look.** Check the maintainer, downloads, install scripts, and license before adding a package.

## Always
- Log security-relevant events (login, failed login, password reset, role change, admin action) without logging secrets or personal data.
- Keep `npm audit` clean of high and critical issues.
- Keep `.env.example` in sync with `env.md`.

## If a secret leaks
1. Rotate it at the provider immediately; the old value is burned even if it was removed a minute later.
2. Remove it from the current code and move it to the secret store.
3. Tell the project owner which secret, where it was, and when. Rewriting git history is the owner's decision.

## Ask the owner before changing
- Any sign-up, login, session, or reset flow
- Any database policy or rule
- CORS origins, security headers, cookie flags
- Upload rules (types, sizes, storage)
- Spend limits or quotas on paid APIs
