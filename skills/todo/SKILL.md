---
name: todo
description: Creates and drives a project todo.md at any point in a project. Invoked as /todo with an instruction ("ship the web version", "fix security before launch", "add a dark mode toggle") or with nothing, in which case it audits the project and proposes the list. Writes todo.md at the repo root with tasks grouped into phases, each phase labelled with the skill that handles it (security-docs, security-hardening, performance-quick-wins, app-polish, lottie-animations, logo-and-app-icons, award-website, seo-technical-audit, seo-keyword-research, legal-compliance, expo or supabase skills, or plain work), then works through the phases in order, invoking that skill per phase, marking items done, and keeping todo.md as the single record of progress across sessions. Use whenever the user types /todo, says todo, to-do, task list, backlog, "what's left", "make a plan and do it", "work through this", "resume", or "pick up where we left off", even with no description of what to do.
---

# Project todo

A `todo.md` is the handoff between sessions and between the user and the agent. Grouping its tasks into phases by the skill that handles them means each phase runs with the right checklist and the right verification instead of one long undifferentiated list. The file is the source of truth: the user can edit it at any time, and the skill re-reads it at every phase boundary.

## Which use case is this

Read the arguments and the repo, then pick one:

| Situation | What to do |
| --- | --- |
| `/todo <instruction>` and no `todo.md` | Scope the list to the instruction. Create `todo.md`, present it in one short message, start phase 1. |
| `/todo` with nothing and no `todo.md` | Audit the project (below), propose a prioritized list, create `todo.md`, present it, start phase 1. |
| `todo.md` exists, no instruction | Resume. Re-read it, find the first item that is not `[x]` or `[-]`, continue from there. |
| `todo.md` exists, with an instruction | Add the instruction as new item(s) in the right phase (or a new phase), then resume. |
| Instruction is `status`, `what's left`, or similar | Report progress from the file; change nothing. |
| Instruction is `add <text>` | Append the item(s) to the right phase; do not start work. |
| Instruction is a single bug or feature that matches no skill | A one-phase list, skill: none. Still write the file; the record matters even for small work. |

If the session is interactive and the generated list is large (more than about 15 items) or the audit found something surprising, present the list and continue; the user can stop or edit the file. Do not ask "shall I proceed" in a non-interactive run.

## The project audit (when no instruction is given)

Spend a few minutes reading before writing anything:

1. `package.json`, the app or framework config, the routes directory, `README`, `AGENTS.md` or `CLAUDE.md`, and any `docs/` folder.
2. Existing trackers in `docs/checklists/`: every open `[ ]` or `[!]` item there is a todo candidate.
3. `git log --oneline -20` and `git status` for what is in flight.
4. Lint, typecheck, and the test suite: failures are phase 1.
5. Grep for `TODO`, `FIXME`, `HACK`, and `XXX` in source.
6. Gaps by presence: no `docs/security/` (security-docs), no privacy policy or terms (legal-compliance), no sitemap, robots, or per-page metadata on a web build (seo-technical-audit), default favicon or icon (logo-and-app-icons), spinners and blank empty states (app-polish, lottie-animations), N+1 patterns and missing indexes (performance-quick-wins).

Turn findings into tasks. Each task is one verifiable change, written as an outcome ("sitemap.xml generated at build and linked from robots.txt"), not an activity ("look at SEO").

## Routing tasks to skills and ordering phases

Assign each task to the skill that owns it. Only invoke a skill that is actually installed (check the available skills list); otherwise the phase runs as plain work with the task text as the guide.

| Task is about | Skill |
| --- | --- |
| Build, lint, typecheck, or test failures; crashes | none (fix directly) |
| No `docs/security/`, no auth or RLS documentation | security-docs |
| Secrets, env vars, auth, admin routes, permissions, RLS, input validation, rate limits, headers, cookies, production settings | security-hardening |
| Slow queries, N+1, indexes, caching, heavy images | performance-quick-wins |
| Loading, empty, success states; optimistic updates; sheets; safe areas; tap targets; OTP autofill; feel | app-polish |
| Animated loaders, empty-state illustrations, success animations, Lottie | lottie-animations |
| Logo, favicon, app icons, splash icon | logo-and-app-icons |
| Building or reviewing a website, landing page, or portfolio | award-website |
| Titles, meta, canonical, sitemap, robots, llms.txt, schema, 404, bundle size, console errors | seo-technical-audit |
| Keywords, content plan, Search Console, local or AI search | seo-keyword-research |
| Privacy policy, terms, cookie consent, licenses, contrast and keyboard accessibility, store requirements (alt text goes to seo-technical-audit) | legal-compliance |
| Brand boards, identity decks, visual worlds | brandkit |
| Redesign or critique of existing UI, dashboards, product UI | impeccable |
| New landing page or portfolio with no stated style | design-taste-frontend |
| Expo, EAS, Expo Router, native modules | expo:expo-overview first, then the expo:* skill it routes to |
| Supabase schema, migrations, policies, edge functions | supabase skills if installed (otherwise plain work) |
| Everything else (features, refactors, bugs) | none |

Note: the `Detail:` path may differ (seo-technical-audit lets the user name it, security-docs writes to docs/security/, seo-keyword-research to docs/seo/). If an instruction names a scope, pass it to the skill and have it mark out-of-scope items `[-] out of scope`. A website build runs SEO inside award-website's gate, not as a separate later phase.

Phase order, unless the instruction dictates otherwise: broken things first, then security, then data and performance, then features and general work, then polish and personality, then SEO and growth, then legal and launch. Within a phase, order by blast radius and dependency. Keep phases to what the instruction asked for; a `/todo add dark mode` run does not grow a security phase.

## `todo.md` format

```markdown
# Todo: <project name>

Updated: <YYYY-MM-DD> · Source: </todo "<instruction>" | project audit | resumed>
Status key: [ ] todo · [~] in progress · [x] done · [-] skipped (reason) · [!] needs you

## Phase 1: <short name> — skill: <skill name or none>
Goal: <one sentence>
- [ ] 1.1 <task as an outcome>
- [ ] 1.2 <task>
Done when: <the check that proves the phase is complete>
Detail: docs/checklists/<skill>.md   (only when a skill with its own tracker runs)

## Phase 2: <short name> — skill: <skill>
...

## Blocked / needs you
- [!] <item> — <exactly what is needed>

## Log
- <date> Created from <source>; <n> phases, <n> tasks
- <date> Phase 1 complete: <one line>
```

Number tasks `phase.item` so they can be referenced in chat. Keep the file short: phase-level tasks here, item-level detail in the skill's own tracker under `docs/checklists/`.

## Working through the phases

1. **Start a phase.** Mark its first task `[~]`, append a Log line, and give the user one line: "Phase 2: Security hardening (security-hardening), 6 tasks."
2. **Invoke the phase's skill** with the Skill tool, passing the phase's tasks as scope ("only secrets, env vars, and admin routes; skip the rest") so the skill does not run its entire checklist when only part is needed. The skill writes its own detailed tracker; link it from the phase.
3. **Mark as you go.** `[x]` only after the task's verification passed; `[-]` with a reason; `[!]` with what the user must do, copied into the Blocked section. Never batch-mark from memory.
4. **At each phase boundary:** re-read `todo.md` (the user may have edited it), run lint and typecheck, append a Log line, give a two-line progress message, then start the next phase.
5. **Blockers do not stop the run.** If a `[!]` item blocks the rest of its phase, move to the next phase that does not depend on it and collect the blockers for the final report.
6. **Ask before destructive or outward-facing actions** (history rewrites, deleting data, deploys, sending email, publishing), even mid-phase. Everything else proceeds.
7. **Finish** when every task is `[x]`, `[-]`, or `[!]`. Update the header date, write the final Log line, and report.

## Report format

```
## Todo: <project> — <n>/<total> done
Completed phases: <names>
Skipped (<n>): <item>: <reason>
Needs you (<n>): <item>: <exact action>
Next time: `/todo` resumes from <first open item>
```
