---
name: lottie-animations
description: Gives an app personality with small Lottie animations at the four moments that matter (loading, empty states, success checks, pull-to-refresh), as a checklist worked through item by item and tracked in a file. Covers mapping screens to moments, choosing on-brand animations on LottieFiles, downloading the tiny JSON or .lottie file instead of a video, checking and recording the license before shipping, installing lottie-react-native in an Expo app (or the web player), building one reusable animation component with reduced-motion fallbacks, wiring each moment, and verifying performance and bundle size on a device. Use whenever the user says the app looks basic or lacks personality, asks for animations, micro-interactions, an animated loader, empty state illustration, success animation, confetti, or mentions Lottie or LottieFiles, even when they do not name the library. For motion that is not a Lottie file (springs, gestures, transitions) use the expo:expo-animation skill or app-polish.
---

# Lottie animations

An app with a plain spinner, a blank empty state, and a silent success feels unfinished even when it works. The cheapest fix is a handful of small vector animations at the moments users notice: waiting, nothing-here, done, and refreshing. Lottie files are tiny JSON (or `.lottie`) exports that play natively, so they cost almost nothing in bundle size compared to a video or GIF. The only trap is licensing, so that is a checklist item, not a footnote.

## How to run this checklist

1. **Tracker** at `docs/checklists/lottie-animations.md` with the eight items at `[ ]`. Status key: `[x]` done, `[-]` not applicable with reason, `[!]` needs the user (picking the animation, confirming a license, brand colors).
2. **Scan.** Platform and framework, the Expo SDK version in `package.json`, whether the app runs in Expo Go or a development build, the existing loading, empty, success, and refresh UI, brand colors, and any animation already in use.
3. **Expo rule.** Before installing or writing any Expo or React Native code, fetch the current docs: the Expo page for Lottie no longer exists in the SDK 58 docs, so read the library's README at `https://github.com/lottie-react-native/lottie-react-native` and `https://docs.expo.dev/llms.txt` for anything Expo-specific. The library currently requires React Native 0.84 or newer and the New Architecture.
4. **The user picks.** You can shortlist animations, but the pick is a brand decision: present 2 or 3 candidates per moment with links, file sizes, and license names, then wait if the user is available; otherwise choose the simplest, mark `[!]`, and make swapping trivial (item 5).
5. **Finish** with a device run of every wired moment, lint, typecheck, and the report.

## The checklist

1. **Map the moments.** List every screen and which of the four moments it has: loading (initial fetch over about 300 ms), empty (no data yet, no results, all done), success (after a create, send, pay, or complete), and pull-to-refresh on lists. Add onboarding, error, and celebration only if they recur. Keep the total to 4 to 6 distinct animations; more than that stops being personality and becomes noise.
2. **Choose on LottieFiles.** Search `lottiefiles.com` for each moment with the brand's tone in the query (for example "minimal loading dots", "empty box line", "success check"). Prefer simple shapes with few layers, a transparent background, 1 to 3 seconds, and colors that can be changed to the brand palette in the LottieFiles editor before downloading. Reject anything with text baked in, photos, or heavy effects.
3. **Download the small file.** Export as Lottie JSON or `.lottie` (dotLottie), never MP4 or GIF. Aim for under 100 KB per file; optimize in the editor if larger. Put files in `assets/animations/` with descriptive names (`loading-dots.json`, `empty-inbox.json`, `success-check.json`, `refresh-pull.json`).
4. **Check and record the license.** Open each asset's page and read its license before shipping. Free assets on LottieFiles typically carry the Lottie Simple License, which allows commercial use without attribution; marketplace and some community assets carry their own terms, and some require attribution or forbid redistribution. Record every file in `docs/licenses.md` (or `CREDITS.md`): file name, source URL, author, license name and URL, attribution text if required. Anything with an unclear license is replaced, not shipped. (The legal-compliance skill treats this as a launch blocker.)
5. **Install and build one component.** Expo: `npx expo install lottie-react-native`. If the app runs in Expo Go, confirm the module is bundled in this SDK's Expo Go; otherwise make a development build. Web needs the web player dependency named in the README; `.lottie` files need `lottie` added to `assetExts` in `metro.config.js`. Then build a single `AppAnimation` component that:
   - takes a `name` from a typed registry mapping to the files in `assets/animations/`, plus `size`, `loop`, `autoPlay`, and `onFinish`;
   - sets an explicit `style` width and height (the view renders nothing without one);
   - checks the OS reduced-motion setting and renders a static fallback (an icon or the last frame) when it is on;
   - never blocks interaction: it is decorative, so touches pass through and it has `accessibilityElementsHidden` or an appropriate label.
6. **Wire the moments.**
   - Loading: replace full-screen and empty-area spinners; keep skeletons for lists (app-polish item 1); loop.
   - Empty states: animation above a one-line explanation and one clear call to action; loop slowly or play once and hold.
   - Success: play once (about one second) after the mutation resolves, then continue; pair with a success haptic; do not make the user wait for it to finish before they can act (app-polish item 7).
   - Pull-to-refresh: drive the animation's progress from the pull distance when the list library exposes it, or play it while `refreshing` is true with the native refresh control hidden.
7. **Verify on device.** Each moment on iOS and Android (and web if shipped): smooth at 60 fps, correct in light and dark theme, reduced motion honored, no layout shift when the animation mounts, and the bundle size increase recorded (`EXPO_ATLAS=true npx expo export` then `npx expo-atlas .expo/atlas.jsonl` on Expo).
8. **Keep it swappable.** Changing an animation means replacing a file and one registry line; document that in the component's header comment so the user can iterate on taste without touching screens.

## Report format

```
## Lottie animations: <app>
Wired (<n>): <moment>: <screen(s)>, <file>, <license>
Needs you (<n>): <moment>: <candidates to choose from, or license to confirm>
Not applicable (<n>): <moment>: <reason>
Bundle impact: <before → after>
Licenses recorded in: docs/licenses.md
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
