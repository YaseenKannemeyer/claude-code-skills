# Threat model

What we protect, from whom, and how we prevent the two outcomes that would hurt most: a data leak and an account takeover.

## Assets (ranked by damage if exposed or altered)
1. <user personal data: emails, names, ...>
2. <financial or sensitive records>
3. <credentials and sessions>
4. <secrets: API keys, service keys>
5. <availability of the service>

## Adversaries
| Who | Capability | Motive | Likelihood |
| --- | --- | --- | --- |
| Opportunistic scanner or bot | automated, finds exposed keys and open endpoints | money, spam | high |
| Malicious user | has an account, tampers with requests | access to others' data | medium |
| Credential-stuffing attacker | leaked password lists | account takeover | medium |
| Insider or compromised laptop | repo and secrets access | varies | low |

## Entry points
- <public web routes, API routes, edge functions, webhooks, auth endpoints, uploads, mobile app bundle, admin UI, CI, hosting dashboards>

## Worst outcome 1: leaked data
| Path | Control | Status |
| --- | --- | --- |
| Missing or wrong RLS policy exposes other users' rows | RLS on every table, tested as two users | <ok / open> |
| Service key in client bundle | public-prefix rule, secret scan, bundle grep | <ok / open> |
| IDOR on an API route | ownership check on server | <ok / open> |
| Verbose errors or debug mode | debug off in production | <ok / open> |
| Backups or exports exposed | private storage, signed URLs | <ok / open> |

## Worst outcome 2: account takeover
| Path | Control | Status |
| --- | --- | --- |
| Credential stuffing | rate limit, breached-password check, MFA for admins | <ok / open> |
| Password reset token reuse or long life | single-use, short-lived, revokes sessions | <ok / open> |
| Session token theft (XSS, insecure storage) | httpOnly cookies / SecureStore, CSP | <ok / open> |
| OAuth misconfiguration (redirect URI) | exact redirect allow-list | <ok / open> |
| Admin role assigned client-side | server-side role, audit log | <ok / open> |

## Accepted risks
| Risk | Why accepted | Owner | Revisit |
| --- | --- | --- | --- |

## Review
- Last reviewed: <date>
- Next review: <date or trigger, e.g. before launch, after adding payments>
