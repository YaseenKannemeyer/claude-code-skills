---
name: app-polish
description: The twenty details that separate a basic app from a premium one, as a checklist worked through item by item and tracked in a file. Skeleton loaders, optimistic updates, a command menu, shortcut hints, undo toasts, stale-while-revalidate, pre-rendering and prefetching, blurhash image placeholders, view transitions, swipe-to-dismiss sheets, interruptible animations, predictive back, bigger tap targets (hit slop), safe area insets, one-time-code autofill, tabular numbers, balanced headlines, continuous (smooth) corners, idempotency keys, and the Amazon safe triangle for hover menus. Applies to React Native and Expo apps, web apps, and desktop. Use whenever the user says the app feels basic, cheap, janky, slow, or "vibe coded", asks to polish, make it feel premium or native, improve perceived performance, or mentions any item above by name, even one. For animations with personality (Lottie) use lottie-animations; for backend speed use performance-quick-wins.
---

# App polish

The difference between an app that feels basic and one that feels premium is rarely a redesign. It is twenty small decisions about what happens in the first 300 milliseconds, what the thumb can hit, what happens when the network is slow, and whether the UI ever fights the user. Each item below is a known pattern with a known implementation. Work through them in order; the first ten matter most on every app.

Before polishing, every screen needs its basic states: loading, empty, error, and success, and lists need pull-to-refresh. Add missing ones first, then polish. The lottie-animations skill gives those states personality.

## How to run this checklist

1. **Scan.** Platform (native, web, both), the data layer (TanStack Query, SWR, Apollo, plain fetch), the animation and gesture libraries, the navigation library, and the main screens: list, detail, form, auth, settings, checkout.
2. **Tracker** at `docs/checklists/app-polish.md` with every numbered item at `[ ]`. Status key: `[x]` done, `[-]` not applicable with the reason (web-only patterns on a native app, and the reverse), `[!]` needs the user (design decisions, backend changes).
3. **For each item**: find every place it applies, implement it once as a reusable piece (a component, hook, or helper), apply it everywhere, verify on a real device or browser, update the tracker.
4. **Read the stack reference** before writing platform code: `references/expo-react-native.md` for Expo and React Native (APIs verified against SDK 58). Do not rely on memory for Expo APIs; they change every release.
5. **Honor reduced motion** in every animated item: check the OS setting and fall back to instant or cross-fade.
6. **Finish** with lint, typecheck, tests, a device run of each changed screen, and the report.

## The checklist

### Feels instant

1. **Skeleton loaders.** Show the shape of the coming content (card outlines, text bars) instead of a spinner for anything that takes more than about 300 ms. The skeleton matches the final layout so nothing jumps when data lands. Spinners stay for short in-button actions only. Verify with a throttled network: no layout shift.
2. **Optimistic updates.** For mutations whose result is predictable (like, toggle, add to list, rename, reorder, mark done), update local state immediately, send the request, and roll back with a short message if it fails. With TanStack Query: snapshot in `onMutate`, write with `setQueryData`, restore in `onError`, invalidate in `onSettled`. Pair with item 19 so retries are safe.
3. **Stale-while-revalidate.** Render cached data instantly, refetch in the background, swap silently. Set a sensible `staleTime`, use `placeholderData: keepPreviousData` for paginated or filtered lists so results do not flash empty, and persist the cache so a cold launch shows the last known data.
4. **Pre-rendering and prefetching.** Web: static or server rendering for public pages (seo-technical-audit), and prefetch the next route's code and data on hover or when the link enters the viewport. Native: prefetch the likely next screen's data on press-in and warm images for the next screen.
5. **Blurhash placeholders.** Store a blurhash or thumbhash per image at upload time (the server generates it) and render it until the image loads, with a short cross-fade. Expo Image takes `placeholder={{ blurhash }}` plus `transition`; on the web decode the hash to a tiny canvas or use a low-res inline image. Match the placeholder's fit to the image's fit to avoid a flicker.

### Never fights the user

6. **Undo toasts.** Reversible actions (delete, archive, send later, move, bulk edits) happen immediately in the UI and show a toast with Undo for about five seconds; the server call is delayed until the window closes, or the server soft-deletes and can restore. Confirm dialogs stay only for the truly irreversible: payments, account deletion.
7. **Interruptible animations.** Any animation can be redirected mid-flight by new input: springs retarget to a new value, gestures drive values directly, and nothing waits for an animation to finish before responding or navigating. Test by tapping a toggle five times fast and swiping a sheet back and forth; it should never lock or snap.
8. **Swipe-to-dismiss sheets.** Bottom sheets and modals dismiss by dragging down and by tapping the scrim, with a visible grabber. Native: present the route as a form sheet with detents. Web: a sheet component with drag gestures. A sheet must never trap the user.
9. **View transitions.** Moving between list and detail, or between tabs, animates in a way that explains where the user went: shared element for the hero image, slide for drill-down, fade for tabs. Web: the View Transitions API with `view-transition-name`. Native: the stack's native transitions, with shared-element transitions only where they help. Keep durations between 200 and 350 ms.
10. **Predictive back.** Android 13+ shows the previous screen while the user drags back. Enable it in the app config, make sure every back action is a real navigation, and remove custom back handlers that swallow the gesture. On the web, sheets and modals push a history entry so the browser's back button closes them instead of leaving the page.

### Fits the hand and the device

11. **Bigger tap targets (hit slop).** Every tappable thing is at least 44×44 points on iOS and 48×48 dp on Android, with at least 8 points between neighbors. Small icons get `hitSlop` rather than a bigger drawing. On the web, pad the clickable element instead of adding margin around it. Verify with the platform's accessibility inspector or a temporary 44-point overlay.
12. **Safe area insets.** Nothing sits under the notch, status bar, home indicator, rounded corners, or the keyboard. Custom headers, bottom bars, floating buttons, toasts, and scroll content padding all read the insets. Web PWAs use the CSS safe-area environment variables.
13. **One-time-code autofill.** The OTP field announces itself to the OS so the code arriving by SMS or email fills in with one tap: one input that accepts the whole code (including paste), numeric keyboard, the platform's one-time-code autofill attributes. Verify on a device with a real message.
14. **Continuous (smooth) corners.** Cards, buttons, images, and sheets use the iOS-style continuous curve rather than a plain circular radius, on one consistent radius scale. React Native has a style property for this; on the web, use the newest CSS corner shaping where supported and a consistent radius scale elsewhere.

### Reads right

15. **Tabular numbers.** Any number that changes or lines up in a column (prices, timers, counters, tables, dashboards) uses tabular figures so digits do not jitter or misalign. Set the font feature on those text styles and confirm the font supports it.
16. **Balanced headlines.** No heading ends with a single stranded word. Web: `text-wrap: balance` on headings and `text-wrap: pretty` on body. Native: constrain the heading's maximum width, tighten the copy, or insert a deliberate line break for fixed headlines. Check at the narrowest supported width.

### Finds things fast (mostly desktop and web)

17. **Command menu.** A palette on Cmd/Ctrl+K listing navigation, actions, and recent items with fuzzy search. On mobile, the equivalent is a prominent search with quick actions and home-screen quick actions where the platform supports them. Mark `[-]` for tiny apps with fewer than a handful of destinations.
18. **Shortcut hints.** Keyboard shortcuts shown inline in menus, tooltips, and empty states (`⌘K`, `?` for help) so they are discoverable. On mobile, show a gesture once as a coach mark and mention it in the first empty state.
19. **Idempotency keys.** Every non-idempotent mutation (create order, send message, charge, submit form) sends a client-generated UUID as an `Idempotency-Key` header or field; the server stores the key with the user and the result under a unique index, returns the stored result on replay, and keeps keys for at least 24 hours. This makes double taps, retries, and flaky networks safe. Payment APIs accept the key natively.
20. **Amazon safe triangle.** For hover menus with submenus, do not switch or close the submenu while the pointer travels diagonally toward it. Track the triangle between the cursor and the submenu's near corners and hold the current submenu while the cursor stays inside it. Use a menu library that already implements it (Radix, React Aria) rather than hand-rolling. Mark `[-]` on touch-only apps.

## Report format

```
## App polish: <app>
Done (<n>): <item>: <where applied, what was built, how verified>
Not applicable (<n>): <item>: <reason>
Needs you (<n>): <item>: <decision or backend change needed>
Device check: <screens run on iOS / Android / web, reduced motion tested>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
