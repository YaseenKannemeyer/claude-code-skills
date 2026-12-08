# Expo Router on web: SEO-relevant facts

Verified against the SDK 58 docs (docs.expo.dev) in November 2026. Read the `expo` version in `package.json` first. If it differs, re-fetch `https://docs.expo.dev/router/web/static-rendering.md` and `https://docs.expo.dev/versions/v<major>.0.0/config/app/` before relying on anything below, because these APIs changed between SDK 57 and 58.

## Rendering mode (item 1)

- `app.json` → `expo.web.output`: `single` (default, a client-only SPA whose HTML is an empty root element), `static` (pre-rendered HTML per route at export time), or `server` (request-time rendering plus API routes). For SEO use `static`, or `server` when pages need request-time data.
- Dynamic routes under `static` need `export function generateStaticParams()` in the route file. It runs in Node at build time and cascades from parent layouts to children.
- Export with `npx expo export -p web` into `dist/`. Verify the source with `npx serve dist` and `curl`.

## Per-page title and description (items 3, 5, 6)

SDK 58 and later: export `generateMetadata()` from the route file.

```tsx
import type { Metadata } from 'expo-router/server';

export function generateMetadata(): Metadata {
  return { title: 'My Blog Website', description: 'This is my blog.' };
}
```

It may be async. Under static rendering it receives `undefined` as its first argument and the route params as the second; there is no request object.

`<Head>` from `expo-router/head` only updates metadata after hydration in SDK 58. Its tags are not in the initial static HTML, so crawlers that do not run JavaScript will not see them. In SDK 57 and earlier, `<Head>` was the way to set initial metadata.

Open the static-rendering docs page and read the `Metadata` type for the fields it supports (title and description are documented in the example). For anything it does not cover (canonical, Open Graph, JSON-LD), choose one of these and record the choice in the tracker:

1. Site-wide tags in `+html.tsx` (below) for defaults such as `og:site_name`, theme color, favicon links, and Organization JSON-LD.
2. Per-route tags via `<Head>` for post-hydration correctness (Google does render JavaScript, but slowly and not for every page).
3. A small post-export script that rewrites the `<head>` of each file in `dist/` from a route-to-metadata map. This is the only way to get per-route canonical and Open Graph into the initial HTML if `Metadata` does not support them.

## Root HTML template (items 10, 11, 18)

`src/app/+html.tsx` (or `app/+html.tsx`) exports a `Root({ children })` component. It runs only in Node at export time and wraps every route. It uses `useServerDocumentContext()` from `expo-router/html` to get `headNodes`, `bodyNodes`, `htmlAttributes`, and `bodyAttributes`; render `<html lang="en" {...htmlAttributes}>`, the charset and viewport metas, `ScrollViewStyleReset`, then `headNodes` in `<head>`, and `children` followed by `bodyNodes` in `<body>`. Add global `<head>` elements here: favicon links, `theme-color`, default Open Graph tags, site-wide JSON-LD, and the safe-area CSS. Do not import global CSS in this file; do that in the root `_layout.tsx`.

## Custom 404 (item 2)

`src/app/+not-found.tsx`. The default is:

```tsx
import { Unmatched } from 'expo-router';
export default Unmatched;
```

Replace it with a branded screen that includes a `<Link href="/">`. Not-found routes are served last, with a 404 status.

## Static root files (items 10, 12, 13, 14)

Put `robots.txt`, `sitemap.xml`, `llms.txt`, `favicon.ico`, and Open Graph images in `public/` at the project root. Expo CLI copies `public/` into `dist/` during export. Do not use `public/assets/`; that path is reserved.

Generate `sitemap.xml` with a build script: walk the routes directory, skip `_layout` files, `+` files, `(group)` segments, and API routes, expand dynamic routes from the same data `generateStaticParams` uses, and write the file into `public/` before `expo export`.

## Not an SEO sitemap

Expo Router injects a `/_sitemap` route that lists all app routes for debugging. Disable it for production in `app.json`:

```json
{ "plugins": [["expo-router", { "sitemap": false }]] }
```

## Tab title and favicon defaults (items 3, 10)

In `app.json` under `expo.web`: `name` defines the default document title (falls back to `expo.name`), `description`, `themeColor` (6-character hex), and `favicon` (relative image path). An unset `web.name` is why the tab shows the app or package name.

## Images (item 20)

The `expo-image` `alt` prop (an alias of `accessibilityLabel`) sets the `alt` attribute on web.

## Source maps and bundle size (items 23, 24)

- `npx expo export` does not emit source maps unless `--source-maps` is passed. Never pass it for a production export. Verify with `find dist -name "*.map"`.
- Bundle analysis: `EXPO_ATLAS=true npx expo export -p web`, then `npx expo-atlas .expo/atlas.jsonl`. The atlas file contains source code and inlined `EXPO_PUBLIC_` values, so do not share it.
- Scores: `npx serve dist`, then `npx lighthouse <url> --view`.
- Guides: `https://docs.expo.dev/guides/tree-shaking.md` and `https://docs.expo.dev/guides/minify.md`.

## Safe areas on web (SDK 58+)

Expo Router disables automatic safe-area measurement on web, and the safe-area hooks return zeros there. Use CSS `env(safe-area-inset-*)` and do not add another `SafeAreaProvider` (it can interrupt hydration). The app-polish skill's Expo reference has the pattern.
