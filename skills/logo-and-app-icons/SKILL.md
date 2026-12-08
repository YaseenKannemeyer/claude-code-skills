---
name: logo-and-app-icons
description: Turns a brand description into a finished logo, favicon set, and iOS, Android, and web app icons, working like a designer. It asks the right questions, studies the category to avoid lookalikes, shows a few distinct concepts and stops so the user picks one, refines it, tests it at tiny sizes and in one color, then exports every icon size and wires them into the app config (app.json for Expo, the web manifest and head for sites). Use whenever the user asks for a logo, brand mark, wordmark, icon, favicon, app icon, adaptive icon, splash icon, or says the tab or home screen still shows the default or placeholder icon, even if they only mention one of those outputs. Pair with the brandkit skill (if installed) for generated imagery and brand boards; this skill owns the process, the tests, and the export.
---

# Logo and app icons

A logo is a decision, not a picture: the user has to pick it, and it has to survive being 16 pixels wide, one color, and on a dark background. So this process asks before it draws, shows a few genuinely different directions, stops for the pick, and only then refines and exports. Skipping the stop produces a logo nobody chose.

## How to run this checklist

1. **Tracker** at `docs/checklists/logo-and-app-icons.md` with the eight items at `[ ]`. Status key: `[x]` done, `[-]` not applicable with reason, `[!]` waiting on the user.
2. **Two hard stops.** After the brief questions (item 1) if answers are missing, and after presenting concepts (item 3). If the user is unavailable, proceed with the simplest concept, mark `[!]`, and keep every other concept in the repo so switching is a one-file change.
3. **Prefer vector.** Draw the mark as SVG (hand-written or generated) so it scales and recolors; raster exports come from the SVG. If an image-generation skill such as `brandkit` is installed, use it for exploration and mockups, then trace the chosen direction into SVG.
4. **Expo rule.** For an Expo app, read `https://docs.expo.dev/develop/user-interface/app-icons/` and the app config reference for the current SDK before writing `app.json`; keys and requirements are listed below as verified for SDK 58 but change between releases.
5. **Finish** with the exports in place, the config updated, a build or web preview check, and the report.

## The checklist

1. **Brief.** Ask, in one message: the name and how it is pronounced; what the product does in one sentence; who it is for; three adjectives for the feel; two or three brands they admire and two they must not resemble; color preferences or constraints; where the logo will live (app icon, favicon, header, print); whether they want a symbol only, a wordmark, or both. Then stop if the answers matter and are missing.
2. **Study the category.** List 5 to 8 direct competitors' marks (by description if you cannot view them) and the clichés of the category (budget apps: piggy banks and pie charts; fitness: lightning bolts). Write one line on what to avoid so the mark is not a lookalike, and one line on the single idea the mark should carry.
3. **Concepts, then stop.** Produce three distinct concepts (not three variations of one): for each, the SVG at 512 px, a one-sentence rationale, and a 48 px and 16 px preview. Different shapes, different ideas; at least one that is not literal. Present them side by side and ask the user to pick or combine. Do not continue until they do (or mark `[!]` and proceed with the simplest).
4. **Refine the pick.** Lock geometry to a grid, even stroke weights, optical (not mathematical) centering, generous counter spaces, no detail thinner than 1/32 of the width. Produce the wordmark pairing if asked, with a licensed font (record the license per legal-compliance item 34).
5. **Test it.** Render and look at: 16, 32, 48, 180, 512, and 1024 px; a pure black and a pure white version on white, black, and the brand color; the mark inside a rounded square (iOS) and a circle (Android). If anything disappears, merges, or reads wrong at 16 px, simplify and test again. Record the test images in `assets/brand/tests/`.
6. **Export the set** into `assets/brand/` (and copy into the project's asset folders):
   - `logo.svg`, `logo-mono-black.svg`, `logo-mono-white.svg`, `wordmark.svg`;
   - favicon: `favicon.svg`, `favicon.ico` (16, 32, 48 combined), `favicon-32.png`, `apple-touch-icon.png` (180), `icon-192.png`, `icon-512.png` (web manifest, with a maskable variant with safe padding);
   - iOS app icon: `icon-ios.png`, 1024×1024, PNG, exactly square, no transparency and no rounded corners (the OS masks it);
   - Android adaptive icon: `adaptive-foreground.png` and optional `adaptive-background.png` at the same size (at least 512×512; 1024 recommended), key art within the center safe zone (about 66 percent of the canvas) because the launcher masks the edges; `adaptive-monochrome.png` for Android 13+ themed icons; a legacy `icon-android.png`;
   - a social share image `og-image.png` at 1200×630 using the mark (seo-technical-audit item 9).
   Use `sharp` (`npx -y sharp-cli` or a short Node script), ImageMagick, or `rsvg-convert` to rasterize from the SVG. Never upscale a raster.
7. **Wire it in.**
   - Expo `app.json`: `expo.icon` (1024 png), `expo.ios.icon` (a path, or `{ "light", "dark", "tinted" }` variants), `expo.android.adaptiveIcon.foregroundImage`, `backgroundImage` or `backgroundColor`, `monochromeImage`, `expo.android.icon` (legacy), `expo.web.favicon`. Also update the splash icon if the config uses one. Run `npx expo-doctor` and `npx expo prebuild --no-install` in a scratch check only if the project already uses prebuild; otherwise rely on `expo-doctor` and a dev build.
   - Web: `<link rel="icon" href="/favicon.svg" type="image/svg+xml">`, `<link rel="icon" href="/favicon.ico" sizes="any">`, `<link rel="apple-touch-icon" href="/apple-touch-icon.png">`, `<link rel="manifest">` with the 192 and 512 icons, `theme-color`. For Expo Router web these go in `+html.tsx` and `public/`.
   - Remove every default or placeholder icon file the template shipped.
8. **Record ownership.** Note in `docs/licenses.md` that the mark is original work created for the project (or its source if derived), and the font licenses used.

## Report format

```
## Logo and app icons: <brand>
Chosen concept: <name>, <one-line rationale>
Tests: <16 px / mono / dark results>
Exported: <list of files and sizes>
Wired: <app.json keys / head links / manifest>
Needs you (<n>): <pick, font license, brand color confirmation>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
