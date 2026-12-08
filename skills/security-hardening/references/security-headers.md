# Security headers: values and where to set them

Start Content-Security-Policy in report-only mode (`Content-Security-Policy-Report-Only`) for a few days, fix the violations the browser console shows, then enforce. Everything else can be enforced immediately.

## Recommended values

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-<per-request-nonce>'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob: https:; font-src 'self' https://fonts.gstatic.com; connect-src 'self' https://<your-api> https://<your-supabase-project>.supabase.co wss://<your-supabase-project>.supabase.co; frame-ancestors 'none'; base-uri 'self'; form-action 'self'; object-src 'none'; upgrade-insecure-requests
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Resource-Policy: same-site
```

Notes:
- Replace the placeholders with the real origins the app talks to; read them from the code (fetch calls, SDK clients, analytics, fonts, image CDNs).
- If a nonce is impractical (static hosting), use `'self'` plus hashed inline scripts, or move inline scripts into files. Avoid `'unsafe-inline'` for scripts.
- `frame-ancestors 'none'` supersedes `X-Frame-Options`; keep both for old browsers. Loosen only if the app is legitimately embedded somewhere.
- `Permissions-Policy`: list only the features the app actually uses; enable those with `(self)`.
- `Cross-Origin-Resource-Policy: same-site` can break assets loaded from a separate CDN domain; use `cross-origin` on the CDN's responses instead.

## Where to set them

| Host or framework | Where |
| --- | --- |
| Next.js | `headers()` in `next.config.js`, or `middleware.ts` for per-request nonces |
| Vercel (any static site) | `vercel.json` → `headers` |
| Netlify | `public/_headers` or `netlify.toml` |
| Cloudflare Pages | `_headers` file in the output directory |
| Express / Node | `helmet()` and set CSP explicitly |
| nginx | `add_header` in the server block, `always` flag |
| Supabase Edge Functions | Add headers to each `Response` (and to the CORS preflight response) |
| EAS Hosting (Expo) | Check the current eas-hosting docs or skill for a headers configuration; otherwise set headers from middleware or API routes |

## Verify

```bash
curl -sI https://<site> | grep -iE "strict-transport|content-security|x-content-type|x-frame|referrer-policy|permissions-policy|cross-origin"
```

Or run the site through securityheaders.com and the Mozilla Observatory and fix anything below an A.
