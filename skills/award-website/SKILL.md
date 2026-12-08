---
name: award-website
description: Builds a website from a one-line brief to an award-worthy result, as a checklist with a self-review loop tracked in a file. From "portfolio, my name is Anna" or "landing page for my budgeting app" it picks one strong concept, a real color and type system, adds motion only where it matters, builds the site in the project's stack, screenshots it on desktop and mobile, scores it on ten criteria, and fixes the lowest scores until every criterion is at least 8 out of 10, then gates on build, Lighthouse, and the SEO checklist. Use whenever the user asks for a website, landing page, portfolio, marketing site, product page, or homepage, asks to make a site look award-worthy, premium, or not vibe-coded, or wants a site reviewed against a quality bar, even from a very short brief. Pair with design-taste-frontend, impeccable, or high-end-visual-design (if installed) for craft rules; this skill owns the process, the scoring loop, and the gate.
---

# Award-worthy website

Most generated sites fail the same way: three concepts half-applied, a palette picked per section, motion everywhere, and no one ever looked at the result on a phone. The fix is a process: one concept, one system, motion on a budget, then a loop where the site is actually screenshotted and scored, and the lowest score gets fixed first. Nothing ships under 8 out of 10 on any criterion.

## How to run this checklist

1. **Tracker** at `docs/checklists/award-website.md` with the nine items at `[ ]` and a Scores table (one row per review round). Status key: `[x]` done, `[-]` not applicable with reason, `[!]` needs the user.
2. **Craft rules.** If a design skill is installed (`design-taste-frontend`, `impeccable`, `high-end-visual-design`, `minimalist-ui`, or the `brandkit` skill), load it now for typography, spacing, and anti-template rules. This skill does not replace them; it makes sure the result is checked.
3. **Stack.** Build in the project's existing stack. New project with no stack: pick the simplest that supports static output for the framework the user knows (Expo Router web for an Expo team, Astro or Next.js otherwise).
4. **Screenshots are mandatory.** Use Playwright (`npx playwright install chromium` once, then `npx playwright screenshot --viewport-size=1440,900 --full-page <url> desktop.png` and `--viewport-size=390,844` for mobile), or the project's own browser tooling. Look at the images with the Read tool before scoring. A score given without looking is not a score.
5. **Finish** with the gate (item 9), the final Scores row, and the report.

## The checklist

1. **Brief to intent.** From the one-liner extract: who the site is for, the one action a visitor should take, the tone (three adjectives), and the proof available (work samples, numbers, testimonials, screenshots). Ask only for what is missing and material (name spelling, real links, real images); otherwise proceed with stated assumptions.
2. **One concept.** Write one sentence: the visual idea that organizes the whole site ("a field notebook: paper texture, monospace labels, photos pinned at slight angles"). Everything else answers to it. If two ideas compete, pick one and write down the rejected one so it does not creep back in.
3. **Color and type system.** Palette with roles: background, surface, text, muted text, one accent, one accent-contrast, plus their dark-mode values, all as tokens. Choose the set from `design-taste-frontend/references/accent-palettes.md` (the user's collected base-pair-plus-accent combinations) unless the brief names colours, record which set in the tracker, and make sure the accent is doing visible work on the page (primary action, hover, one signature element). Type: one display face and one body face (or one family with two weights), a scale of 5 to 6 sizes, line heights set per size, measure between 55 and 75 characters. Fonts with licenses that allow web embedding (Google Fonts, or a licensed file). Contrast checked at 4.5:1 for text.
4. **Motion budget.** At most five places where motion carries meaning: hero entrance, one scroll-reveal pattern reused, hover or press feedback, a page or section transition, and one signature moment. Durations 200 to 600 ms, eased, and all of it disabled under reduced motion. Anything else is removed.
5. **Build.** Sections in service of the action: hero with the one message and the one action; proof; what it is or does; detail or work; about or team; the action again; footer with real contact details. Real copy, no lorem ipsum, no placeholder images, no stock-photo clichés. Mobile-first layout, 16 px side gutters, no horizontal scroll, images with dimensions and alt text.
6. **Screenshot.** Desktop at 1440 and mobile at 390, full page, light and dark if both are supported. Save under `docs/checklists/award-website-rounds/round-<n>/` and open them.
7. **Score, 1 to 10 each**, with one line of evidence per score, in the tracker:
   1. Concept clarity (can you say what the idea is from the hero alone)
   2. Typography (hierarchy, scale, measure, rhythm)
   3. Color (system applied, contrast, accent used sparingly)
   4. Layout and spacing (consistent rhythm, alignment, whitespace earns its place)
   5. Hierarchy and message (the one action is obvious in 3 seconds)
   6. Motion (meaningful, restrained, smooth, reduced-motion respected)
   7. Responsiveness (mobile screenshot is as considered as desktop)
   8. Performance (Lighthouse Performance, LCP, CLS)
   9. Accessibility (Lighthouse Accessibility, keyboard, focus, alt)
   10. Polish and originality (no template smell, no default components left visible)
8. **Fix the lowest first, repeat.** Take the lowest two scores, fix the specific evidence, re-screenshot, re-score the whole table as a new round. Stop when every criterion is 8 or above, or after five rounds, in which case report what is still under 8 and why.
9. **Gate.** Lint and typecheck pass; production build succeeds; Lighthouse at 90 or above in all four categories on the home page; console clean; then run the seo-technical-audit checklist (titles, descriptions, canonical, favicon, Open Graph image, sitemap, robots, 404) before calling it done. If the site has forms, accounts, or analytics, also run security-hardening and legal-compliance. If the user supplied design images or image-to-code is in use, build from those; this skill supplies the scoring and the gate.

## Report format

```
## Award website: <site>
Concept: <one sentence>
System: <palette roles, fonts>
Scores: round 1 → round <n> (table)
Gate: lint/typecheck/build <ok>, Lighthouse <P/A/BP/SEO>, SEO checklist <done / open items>
Needs you (<n>): <real assets, copy decisions, domain>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
