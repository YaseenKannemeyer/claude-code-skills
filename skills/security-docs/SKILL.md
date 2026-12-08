---
name: security-docs
description: Writes the five security planning documents an app should have before (or while) being vibe-coded, from the real codebase plus a short interview, into docs/security/, namely auth.md (how sign up, logins, sessions, and password resets work, and who may access what), security.md (rules the coding agent must never break, such as no secrets in code, every input validated, everything public rate limited), rls-policies.md (which rows each user or role can see and touch, per table), env.md (every key and secret the app needs and where each lives, names only, never values), and threat-model.md (what you protect, from whom, and how you prevent leaked data and account takeover). Use whenever the user says "before I build", "set up security docs", asks for auth.md, security.md, RLS policies, an env doc, a threat model, wants rules so the AI stops leaking keys or breaking auth, or starts an app with auth or a database and no docs/security folder. For auditing and fixing the running app use security-hardening.
---

# Security docs

A coding agent follows whatever is written down. Without these documents, each session re-decides how auth works, puts a key wherever is convenient, and writes a database policy that fits the feature instead of the rule. Writing them once, from the real codebase, gives every future session the same ground truth, and turns "never commit a secret" from a hope into an instruction the agent reads at the start of every task.

## How to run this checklist

1. **Tracker** at `docs/checklists/security-docs.md` with the seven items below at `[ ]`.
2. **Scan the codebase** before asking anything: the auth provider and every flow (sign up, each login method, OAuth, magic link, MFA), the session mechanism (cookies, JWT, refresh), password reset and email change, roles; the database schema (tables, owner columns, existing policies or rules); every environment variable read anywhere (`process.env`, `EXPO_PUBLIC_`, `import.meta.env`, `Deno.env`), CI secrets, hosting config; third-party services.
3. **Interview in one message** for what code cannot tell you: the roles and what each may do, the classes of data held (personal, payment, health, children's), compliance obligations, where secrets live today, who owns rotation. Then continue with sensible defaults, labelled.
4. **Fill the templates** in `assets/` into `docs/security/`. Facts come from the code. Anything you had to assume is prefixed `ASSUMPTION:`; anything missing is `TODO (owner):`. Never write a secret's value, only its name and location.
5. **Wire the docs in.** Add a "Security" section to the project's `AGENTS.md` or `CLAUDE.md` that points at `docs/security/security.md` and restates its five non-negotiable rules in one line each, so every future session loads them without being asked.
6. **Verify against reality.** Each rule in `security.md` either holds today or becomes an open item in `docs/checklists/security-hardening.md`. Recommend running security-hardening next.

## The checklist

1. **`auth.md`** (template `assets/auth.md`). Must answer: how a user signs up; every login method; how a session is created, stored, expired, refreshed, and revoked; how password reset and email change work (token lifetime, single use, what gets invalidated); MFA; the access matrix (role × resource × action); where each check runs (server route, middleware, database policy); what is deliberately public.
2. **`security.md`** (template `assets/security.md`). The rules the agent may not break: no secrets in code or client bundles, every input validated on the server, everything public rate limited, authorization on the server for every data access, no string-built SQL, no unsanitized HTML from users, dependencies reviewed. Plus what to do on finding a leaked secret, and the "ask the user before changing" list (auth flows, policies, CORS, headers, upload rules, spend limits).
3. **`rls-policies.md`** (template `assets/rls-policies.md`). Per table: purpose, owner or tenant column, who may select, insert, update, delete, the actual policy expressions (SQL for Postgres or Supabase, rules for Firebase), tables reachable only with the service role, and how to test each policy as anonymous, as user A, and as user B. The invariant "row-level security enabled on every exposed table" is stated at the top. If the project uses Supabase, load the `supabase` skill for policy syntax and the advisors.
4. **`env.md`** (template `assets/env.md`). A table of every variable: name, purpose, public or secret, where it lives per environment (local `.env`, EAS secrets, Vercel, Supabase vault, GitHub Actions), owner, rotation steps, last rotated. The public-prefix rule (`EXPO_PUBLIC_`, `NEXT_PUBLIC_`, `VITE_` values ship to clients) is stated at the top. Update `.env.example` to match.
5. **`threat-model.md`** (template `assets/threat-model.md`). Assets ranked by damage if exposed; adversaries with capability and motive; entry points; the two worst outcomes (data leak, account takeover) each with every path that leads there and the control for each path; accepted risks with an owner; a review date.
6. **`AGENTS.md` or `CLAUDE.md` pointer** added as in step 5.
7. **Cross-check** done: every rule or claim the code does not yet satisfy is listed as an open item for security-hardening.

## Report

List the five files written, every `ASSUMPTION:` and `TODO (owner):` line, and the open items handed to security-hardening.

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
