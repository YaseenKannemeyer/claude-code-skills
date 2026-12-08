---
name: seo-technical-audit
description: Technical and on-page SEO checklist for any website or web app (Expo Router web, Next.js, Vite or React SPA, Astro, plain HTML), worked through item by item and tracked in a file. Covers real page source via static or server rendering, a custom 404, unique titles and meta descriptions, canonical tags, one H1 per page, sitemap.xml, robots.txt, llms.txt, favicon, internal links, breadcrumbs, structured data including LocalBusiness schema, Open Graph share images, alt text, console errors, production source maps, oversized JavaScript bundles, and leftover "Vite + React" or placeholder content. Use whenever the user mentions SEO, ranking on Google, meta tags, sitemap, robots, schema or structured data, rich results, Open Graph, Lighthouse or PageSpeed, says the site "looks vibe coded", or wants a website audited or made production-ready, even if they never say "SEO". For keyword research, Search Console data, content plans, or Google Business Profile use seo-keyword-research.
---

# Technical SEO audit

Search engines and AI crawlers only rank what they can fetch, parse, and trust. A client-rendered app with an empty root `<div>`, a tab that says "Vite + React", no metadata, and the framework's default favicon reads as unfinished to Google and to visitors. This checklist turns that into a site that is crawlable, descriptive, fast, and free of template leftovers.

## How to run this checklist

1. **Scan the project.** Identify the framework and how HTML is produced (static export, server rendering, or client-only). Read `package.json`, the framework or app config, the root HTML template, the routes directory, the `public/` or static directory, and the build output if one exists.
2. **Write the tracker** at `docs/checklists/seo-technical-audit.md` (or the path the user names). List every numbered item below with status `[ ]`. Status key: `[x]` done, `[-]` not applicable with the reason, `[!]` needs the user with what you need from them.
3. **Work through the items in order.** For each: check, fix in the project's existing stack, verify, then update the tracker. Mark items one at a time after verifying, not in a batch from memory.
4. **Never ship a placeholder.** If an item needs a fact only the user has (business address, phone, legal name, social handles, a brand image), mark it `[!]` and leave it unfinished. Invented data in structured data or contact details is worse than missing data because Google and customers act on it.
5. **Finish** with lint, typecheck, a production build, and the verification tools in section G. Then report using the format at the end.

## The checklist

### A. Page source and rendering

1. **Real HTML in the page source.** Build for production and fetch a page with `curl -sL <url>`. If the body is an empty root element with a script tag, enable static rendering or server rendering for the framework (see Stack notes). Verify the fetched HTML contains the page's `<h1>` and text content.
2. **Custom 404 page.** A branded not-found page in the site's layout, with a link back home and to main sections, served with a real 404 status. A "soft 404" (a 200 that says "not found") confuses crawlers.
3. **Browser tab title.** No page may be titled "Vite + React", "React App", "Create Next App", "Expo", "Document", or the package name. The default comes from the root template or app config; fix it there, then set per-page titles in item 5.
4. **No template leftovers.** Search for default content and remove or replace it with real copy and assets:
   ```bash
   grep -rniE "vite \+ react|create react app|react app|edit src/|lorem ipsum|hello world|your name|example\.com|coming soon|placeholder" --include="*.{html,tsx,jsx,ts,js,md,json}" --exclude-dir=node_modules --exclude-dir=dist .
   ls public/*.svg public/*.ico 2>/dev/null
   ```
   Default logos (`vite.svg`, `react.svg`, the template's `favicon.ico`), sample images, counter demos, and "Welcome to" copy all go.

### B. Metadata on every page

5. **Unique `<title>` per page.** About 50 to 60 characters, primary topic first, brand last (`Topic | Brand`). Two pages must not share a title.
6. **Unique meta description per page.** About 120 to 160 characters, a real sentence stating what the page offers and for whom. It is the search result's ad copy.
7. **Canonical tag on every page.** Absolute URL, one scheme (https) and one host (www or not, pick one), consistent trailing slash, no query parameters. Self-referencing unless the page is a deliberate duplicate.
8. **One H1 per page** that matches the title's intent, followed by h2/h3 in order with no skipped levels. Logos and nav are not headings.
9. **Social share image and tags.** `og:title`, `og:description`, `og:image` (1200×630 PNG or JPG, absolute URL, must exist), `og:url`, `og:type`, `og:site_name`, and `twitter:card` set to `summary_large_image`. One site default plus per-page images for key pages. Verify by fetching the image URL.
10. **Favicon set.** A real brand mark, not the framework default: `favicon.ico` (16, 32, 48), an SVG or 32px PNG `<link rel="icon">`, `apple-touch-icon` at 180px, and manifest icons (192, 512) if there is a web manifest. Verification only: if no brand mark exists, mark `[!]` and run the logo-and-app-icons skill.
11. **Document basics.** `<html lang="…">`, `<meta charset="utf-8">`, a viewport meta tag, and `theme-color`.

### C. Crawl files at the site root

12. **`robots.txt`.** Allow public pages, disallow admin, API, auth, and private paths, and include an absolute `Sitemap:` line. Decide explicitly which AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended) are allowed; the default is allowed.
13. **`sitemap.xml`.** Every public canonical URL with `lastmod`, nothing that redirects, 404s, or is noindexed. Generate it at build time from the route list or the database rather than maintaining it by hand. Over 50,000 URLs needs a sitemap index.
14. **`llms.txt`.** Markdown: an H1 with the site name, a blockquote summary of what the site is, then sections of links to the most important pages, each with a one-line description. This is what AI assistants read first. Optionally `llms-full.txt` with the full text of key pages.
15. **Noindex what should not rank.** Auth, account, checkout, internal search results, thank-you pages, and staging get `<meta name="robots" content="noindex">`. Do not rely on robots.txt for this: it blocks crawling, not indexing.

### D. Links and structure

16. **Internal links.** Every important page is reachable within three clicks from home, via nav or footer plus contextual links in body copy. Anchor text describes the target ("pricing for teams", not "click here"). No orphan pages, no broken internal links.
17. **Breadcrumbs.** A visible trail on every nested page (`Home › Section › Page`) plus `BreadcrumbList` JSON-LD that matches it.
18. **Structured data (JSON-LD).** Sitewide `Organization` (or `Person`) and `WebSite`. Per page type where relevant: `Article`, `Product` with `Offer` and `AggregateRating` (this is what produces star snippets), `FAQPage`, `HowTo`, `SoftwareApplication`, `Event`. Mark up only content visible on the page. Never invent ratings or reviews; that is a manual-action penalty and a legal problem (see legal-compliance).
19. **LocalBusiness schema** when there is a physical location or service area. `@type` `LocalBusiness` or a subtype (`Restaurant`, `Dentist`, `Store`), `name`, `address` as `PostalAddress`, `telephone`, `openingHoursSpecification`, `geo`, `url`, `image`, `priceRange`, `sameAs` links. Name, address, and phone must match the Google Business Profile exactly. Missing facts make this `[!]`.

### E. Images

20. **Alt text on every content image.** Describe what the image shows and why it is on the page, in one sentence, without "image of" or keyword lists. Decorative images get `alt=""`. In Expo Image and React Native Web the `alt` prop sets the attribute. Verify: no `<img>` without `alt` in the built HTML.
21. **Image delivery.** Modern formats (WebP or AVIF), explicit `width` and `height` to prevent layout shift, lazy loading below the fold, responsive `srcset` or sizes. Follow performance-quick-wins for delivery; here only verify width/height and alt.

### F. Build hygiene

22. **Console errors.** Open the production build in a browser and read the console on each main page. Fix every error. Fix warnings that signal real problems: hydration mismatches, missing list keys, failed network requests, mixed content, deprecated APIs.
23. **No production source maps.** After the production build, check `find dist -name "*.map"` and `grep -rl sourceMappingURL dist`. Remove them from the build config unless they are uploaded privately to an error tracker and not served. See security-hardening item 20.
24. **Smaller JavaScript bundles.** Analyze the bundle (Stack notes), then: split by route, lazy-load heavy components (editors, charts, maps, modals), swap large dependencies for smaller ones (`moment` → `Intl` or `date-fns`, whole `lodash` → per-method imports, full icon packs → individual icons), exclude dev-only tools, and check nothing imports a server library into the client. Target initial JavaScript under about 200 KB gzipped on landing pages.
25. **Core Web Vitals.** LCP under 2.5 s, INP under 200 ms, CLS under 0.1. Preload the LCP image and primary font, use `font-display: swap`, defer non-critical scripts, reserve space for anything that loads late.
26. **One https host.** Redirect http to https and the non-canonical host (www or bare) to the canonical one with a 301. Security headers are covered by security-hardening.

### G. Verify

27. **PageSpeed Insights or Lighthouse** on the home page and two key pages. Fix anything under 90 in Performance, SEO, Accessibility, and Best Practices.
28. **Rich Results Test** (search.google.com/test/rich-results) or the Schema.org validator on each page with JSON-LD: zero errors, warnings reviewed.
29. **Crawl the site** with Screaming Frog, or a script, or `wget --spider -r -nd -o crawl.log <url>`: no 404s, no redirect chains, no missing or duplicate titles and descriptions, no missing H1 or alt.
30. **Search Console.** Submit the sitemap and request indexing for key pages. This needs the user's account, so mark `[!]` with the exact steps.

## Stack notes

- **Expo Router web:** read `references/expo-router-web.md` before changing metadata, the 404 route, static export, public files, or analyzing the bundle. The APIs changed in SDK 58 and memory is unreliable here.
- **Next.js (app router):** `metadata` or `generateMetadata` per route, `app/not-found.tsx`, `app/sitemap.ts`, `app/robots.ts`, static files in `public/`, `@next/bundle-analyzer`.
- **Vite or React SPA:** per-route head managers only update after JavaScript runs. Add pre-rendering (a prerender plugin, or Vike) or move to a framework with static generation. Analyze with `rollup-plugin-visualizer`.
- **Astro, Hugo, plain HTML:** metadata lives in the layout; keep one shared head partial and fill it from frontmatter.

## Report format

End with this in chat and at the top of the tracker:

```
## SEO technical audit: <site>
Done (<n>): <item numbers and one-line notes>
Not applicable (<n>): <item>: <reason>
Needs you (<n>): <item>: <exactly what to provide or do>
Verification: Lighthouse <scores per page>, Rich Results <errors>, crawl <404s / missing titles>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
