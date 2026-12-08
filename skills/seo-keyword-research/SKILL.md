---
name: seo-keyword-research
description: Keyword research and ranking-strategy checklist for getting a site to rank, worked through item by item and tracked in a file. Covers Google Search Console exports (what ranks and what is in striking distance), Keyword Planner volumes, Google Trends (what is about to grow), AnswerThePublic (real questions), Ubersuggest, Ahrefs or Semrush (low-difficulty easy wins), Yoast-style on-page checks, Google Business Profile for local ranking, generative engine optimization so ChatGPT and Perplexity cite the site, programmatic SEO (one template plus data), and a blog plan graded for search. Produces a keyword map and prioritized action plan in docs/seo/. Use whenever the user wants to rank first or "rank number one", asks what keywords to target, mentions Search Console, Keyword Planner, Trends, AnswerThePublic, Ubersuggest, local SEO, Google Business Profile, a blog or content strategy, or being cited by AI assistants. For fixing the site itself (titles, sitemap, schema, speed) use seo-technical-audit.
---

# Keyword research and ranking plan

Technical SEO makes a site indexable. It does not decide what the site ranks for. Ranking comes from choosing terms people actually search, giving each term exactly one page, and answering better than what already ranks. Most tools in this list need the user's logins, so the job is to tell them precisely what to export, analyze it, and produce a plan that names pages and changes.

## How to run this checklist

1. **Tracker** at `docs/checklists/seo-keyword-research.md` with every numbered item at `[ ]`. Status key: `[x]` done, `[-]` not applicable with reason, `[!]` waiting on the user. **Output document** at `docs/seo/keyword-strategy.md`, structure at the end.
2. **Do what needs no login first.** Build the page inventory from the routes or a crawl, read any analytics exports already in the repo, and research competitors with web search if available.
3. **Ask for all exports in one message**, with exact menu paths and settings. Do not block on them: continue with what is available and leave data-dependent items at `[!]`.
4. **Every recommendation is concrete**: a URL, a primary keyword, and the change to make. "Improve content" is not a recommendation.

## The checklist

### A. Baseline: what already works

1. **Google Search Console.** Ask for: Performance → Search results, last 3 months, export with both Queries and Pages tabs (clicks, impressions, CTR, position). Analyze four buckets: queries at position 5 to 20 with meaningful impressions (striking distance, the fastest wins), high impressions with CTR under about 2 percent (rewrite title and description), pages with zero impressions (not indexed or targeting nothing), and queries the site ranks for without a dedicated page (create one). Also ask for the Pages (indexing) report to catch "Crawled, currently not indexed" and errors.
2. **Page inventory.** A table of every public URL with its current title, H1, word count, and the single query it should own. Flag cannibalization (two pages chasing the same term) and decide: merge, or differentiate the intent.

### B. Demand: what people search for

3. **Google Keyword Planner.** Ask for an export of "Discover new keywords" seeded with the site URL and 5 to 10 seed terms, with average monthly searches and competition. Group every keyword by intent: informational, commercial, transactional, navigational. Intent decides the page type.
4. **Google Trends.** For each seed topic, check the 12-month and 5-year lines, the "Rising" related queries, and regional interest. Record the direction (rising, flat, falling) next to each keyword in the map. Rising terms with low competition are where a new site can win first.
5. **AnswerThePublic.** Export the question wheel (who, what, how, why, which, versus, for, near) for each seed. Each real question becomes an FAQ entry, a section heading, or a post. Keep the raw list in `docs/seo/questions.md`.
6. **Ubersuggest** (or Ahrefs, Semrush). Export keyword ideas with difficulty, and the "keywords competitors rank for that you don't" report for 2 to 3 competitors. Easy wins: difficulty under about 30, volume over about 100, clear intent, and a page that can genuinely answer it.

### C. Decide: the keyword map

7. **One primary keyword per page**, plus 3 to 8 secondary and long-tail terms. Columns: URL, primary, secondaries, intent, volume, difficulty, trend, current position, action. No two pages share a primary.
8. **Content gaps → new pages.** Prioritize by volume × intent value ÷ difficulty. Group into landing pages, comparison pages ("X vs Y", "best X for Z"), how-to posts, and FAQ. Each new page gets a working title, primary keyword, and an outline.

### D. On-page content pass (Yoast-style, per page)

9. **Keyword placement.** Primary keyword in the title (near the front), H1, first 100 words, slug, meta description, at least one H2, and one image alt. Written naturally; stuffing reads badly to people and to Google.
10. **Readability.** Paragraphs of 2 to 4 sentences, a subheading every 200 to 300 words, lists where there are steps or options, mostly short sentences, active voice.
11. **Completeness over length.** Match or beat the top three results on what they cover; add what they miss (a worked example, a comparison table, current numbers). Do not pad.
12. **Internal links.** Two to five contextual links out to related pages with descriptive anchors, and links in from existing high-traffic pages to every new page. Yoast itself is a WordPress plugin; these checks apply to any stack.
13. **Freshness.** Update dated content with real changes and a visible updated date. Merge, improve, or redirect (301) thin and dead pages.

### E. Local ranking

14. **Google Business Profile.** Claim and verify; name, address, and phone exactly as on the site; primary category plus relevant secondaries; a description listing services and area; accurate hours; photos (logo, cover, exterior, interior, team, work); products or services with prices; a weekly post; seeded Q&A; a review link sent to customers and every review answered. This needs the owner's account, so write the exact text they should paste.
15. **Site side.** A page per location or service area with unique content, LocalBusiness schema matching the profile, an embedded map, NAP in the footer, and consistent listings on the main directories. Structured data details live in seo-technical-audit.

### F. AI search: being cited, not just ranked

16. **Answer-first pages.** Each page opens with a direct one or two sentence answer or definition; headings are phrased the way people ask; the body contains specific facts, numbers, dates, and comparisons an assistant can quote with attribution.
17. **Entity clarity.** One consistent brand name, author bios, an About page, Organization schema with `sameAs` links, and `llms.txt` at the root. `robots.txt` allows the AI crawlers you want (GPTBot, ClaudeBot, PerplexityBot, Google-Extended).
18. **Earn mentions where assistants look.** Original data or research, inclusion in third-party "best of" lists, answers on Reddit and Q&A sites, press. Produce a short outreach list with targets.

### G. Scale and content

19. **Programmatic SEO.** Only when there is a repeatable intent ("X in {city}", "{tool} vs {tool}", "{integration} with {product}") and real data per page. One template, unique data-driven content on each page (not swapped nouns), generated from a data file, indexed only where the page has real value, added to the sitemap, and interlinked through hub pages. Thin programmatic pages are penalized, so cap the count at what stays genuinely useful.
20. **Blog plan.** From B and C, a 12-post calendar: title, primary keyword, intent, outline with H2s drawn from the question list, internal links in and out, call to action. Before publishing each post, grade it against section D and against the top three ranking pages for completeness, and fix what fails.

### H. Measure

21. **Baseline and review.** Record clicks, impressions, average position, and the top 10 queries in the strategy document. Add a monthly step: re-export Search Console, update the map, and push the pages that moved into striking distance.

## Output: `docs/seo/keyword-strategy.md`

```
# Keyword strategy: <site>
## Baseline (Search Console, <date range>)
## Keyword map
| URL | Primary | Secondaries | Intent | Volume | Difficulty | Trend | Position | Action |
## Quick wins (striking distance), in order
## New pages and posts, in order, with outlines
## Local (Business Profile text + site changes)
## AI search
## Data still needed from you (exact exports and menu paths)
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
