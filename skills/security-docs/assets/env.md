# Environment variables and secrets

Names and locations only. A value written in this file, in code, in a commit, or in a chat is already leaked.

Rule: client-bundled prefixes (`EXPO_PUBLIC_`, `NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`) are public. See security-hardening item 2 for the full rule.

## Inventory
| Name | Purpose | Public or secret | Used by | Local | Preview or staging | Production | Owner | Rotation | Last rotated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EXPO_PUBLIC_SUPABASE_URL | API base URL | public | app | .env | EAS env | EAS env | <name> | n/a | n/a |
| SUPABASE_SERVICE_ROLE_KEY | server-only DB access | secret | edge functions | never local | Supabase secrets | Supabase secrets | <name> | dashboard → regenerate → update secrets → redeploy | <date> |

## Where secrets live per environment
- Local development: `.env` (git-ignored); `.env.example` has names only
- CI: <GitHub Actions secrets>
- Mobile builds: <EAS environment variables / secrets>
- Web hosting: <Vercel / Netlify / EAS Hosting env>
- Backend: <Supabase secrets / Vault>

## Rotation procedure (generic)
1. Create the new credential at the provider.
2. Add it to every environment above.
3. Deploy or restart.
4. Revoke the old credential.
5. Update "Last rotated".

## Checks
- `.env*` is in `.gitignore`: <yes/no>
- `.env.example` matches this inventory: <yes/no>
- Secret scan of git history run on <date>: <clean / findings>
