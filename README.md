# todo-skills for Claude Code

Eleven [Claude Code](https://claude.com/claude-code) skills that take a project from "it works" to "it's ready to launch".

`/todo` is the entry point. It reads your repo, writes a `todo.md` with the work grouped into phases, and labels each phase with the skill that handles it. Then it works through the phases in order, ticking items off as it goes. The file is the record of progress, so you can stop at any point, edit the list yourself, and run `/todo` again in a later session to pick up where it left off.

Each of the other ten skills is a checklist on one topic that Claude works through item by item. It records findings and before-and-after results in a file, so you can review the work afterwards.

## The skills

| Skill | What it does |
| --- | --- |
| `todo` | Plans the project as phases, each handled by one skill, and drives them to done. Run it with an instruction (`/todo ship the web version`) or with nothing to audit the project and propose a list |
| `security-docs` | Writes five security planning documents from your code and a short interview: `auth.md`, `security.md`, `rls-policies.md`, `env.md` and `threat-model.md` |
| `security-hardening` | Covers secrets and env vars (including what ships to the client), keys leaked in git history, auth and permissions, row-level security, input validation, rate limiting, CORS, CSP and security headers |
| `performance-quick-wins` | Five fixes for a slow app: N+1 queries, missing indexes, caching hot data, lazy-loaded images and optimistic updates. Each fix is measured before and after |
| `app-polish` | Twenty details that make an app feel premium, including skeleton loaders, optimistic updates, undo toasts, view transitions, safe areas and tabular numbers |
| `lottie-animations` | Small Lottie animations for loading, empty states, success and pull-to-refresh, with licence checks and reduced-motion fallbacks |
| `logo-and-app-icons` | Turns a brand brief into a few logo concepts to pick from, then exports favicons and iOS, Android and web app icons and wires them into the app |
| `award-website` | Builds a site from a one-line brief, screenshots it, scores it on ten criteria and keeps fixing the lowest scores until every criterion reaches 8/10 |
| `seo-technical-audit` | Checks titles, meta descriptions, canonicals, sitemap, robots.txt, llms.txt, structured data, Open Graph images, alt text and bundle size |
| `seo-keyword-research` | Uses Search Console, Keyword Planner, Trends and similar tools to build a keyword map and an action plan, including local SEO and being cited by AI assistants |
| `legal-compliance` | Covers privacy policy, terms, cookie consent, data deletion, auto-renewal rules, accessibility and licences (GDPR, POPIA, CCPA, COPPA) |

## Install

As a plugin, from inside Claude Code:

```
/plugin marketplace add YaseenKannemeyer/claude-code-skills
/plugin install todo-skills@yaseen-kannemeyer
```

Or copy the skills you want into your personal skills folder:

```sh
git clone https://github.com/YaseenKannemeyer/claude-code-skills
cp -R claude-code-skills/skills/* ~/.claude/skills/
```

## Use

```
/todo                              # audit the project and propose a plan
/todo fix security before launch   # a plan scoped to one goal
/todo                              # in a later session: resume from todo.md
/todo status                       # report progress, change nothing
```

You can also call any checklist skill on its own: ask Claude to "harden security", "make the app faster", "audit the SEO" and so on, and the matching skill loads.

## Evals

Every skill has eval cases in `skills/<name>/evals/`: a prompt, and graders that check the skill did the right thing. For example, `todo` is tested on auditing with no instruction, a scoped instruction, and resuming an existing `todo.md`. Run them with:

```sh
claude plugin eval .
```

## Licence

MIT. See [LICENSE](LICENSE).
