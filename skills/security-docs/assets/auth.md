# Authentication and access

Source of truth for how identity works in this app. Update this file whenever an auth flow, session rule, or role changes.

## Provider and libraries
- Provider: <Supabase Auth | Clerk | Auth.js | Firebase | custom>
- Client library and version: <package@version>
- Server-side verification: <how a request's identity is established: cookie, bearer JWT, session lookup>

## Sign up
- Methods: <email+password | OAuth providers | magic link | phone>
- Required fields and validation: <...>
- Email or phone verification: <required before access? token lifetime?>
- What is created on sign up: <auth user, profile row, default role, trial, etc.>
- Abuse controls: <rate limit, CAPTCHA, disposable-email policy>

## Login
- Methods: <...>
- Failure handling: <generic error message, lockout or backoff after N failures>
- MFA: <none | TOTP | SMS | passkeys>, enforced for <roles>

## Sessions
- Mechanism: <httpOnly cookie | access + refresh JWT | server session>
- Lifetime: access <n min>, refresh <n days>, idle timeout <n>
- Storage on client: <cookie flags | SecureStore/Keychain on mobile>
- Refresh and rotation: <how, and whether refresh tokens are single-use>
- Revocation: on logout, password change, email change, suspected compromise: <what gets invalidated>

## Password reset and email change
- Reset flow: <request → email → token → new password>
- Token: lifetime <n min>, single use, invalidates other tokens and sessions: <yes/no>
- Email change: confirmation to <old, new, both>; sessions revoked: <yes/no>

## Roles and access matrix
| Role | Who gets it | How assigned |
| --- | --- | --- |
| anonymous | not signed in | default |
| user | any verified account | default |
| admin | <...> | <manually in DB / admin UI / env allow-list> |

| Resource | anonymous | user | admin | Where enforced |
| --- | --- | --- | --- | --- |
| <table or route> | - | own rows | all | <RLS policy / route middleware / both> |

## Deliberately public
- <routes, endpoints, buckets, and data that are intentionally reachable without auth, and why>

## Known gaps
- TODO (owner): <...>
