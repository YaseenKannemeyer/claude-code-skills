# Expo and React Native implementation notes

Verified against the Expo SDK 58 docs and the React Native TextInput docs in November 2026. Check the `expo` version in `package.json`; if it differs, fetch the matching page under `https://docs.expo.dev/versions/v<major>.0.0/` before using an API below. Load the `expo-animation` skill (if installed) for gesture and animation implementation detail, and `expo-ui` for native sheets and controls.

## Item 2 and 3: optimistic updates, stale-while-revalidate (TanStack Query)

```ts
const mutation = useMutation({
  mutationFn: updateTodo,
  onMutate: async (next) => {
    await queryClient.cancelQueries({ queryKey: ['todos'] });
    const previous = queryClient.getQueryData(['todos']);
    queryClient.setQueryData(['todos'], (old) => applyLocally(old, next));
    return { previous };
  },
  onError: (_err, _next, ctx) => queryClient.setQueryData(['todos'], ctx?.previous),
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
});
```

For stale-while-revalidate set `staleTime` per query and `placeholderData: keepPreviousData` on paginated or filtered queries. Persist the cache for cold starts with `@tanstack/query-async-storage-persister` plus `persistQueryClient`.

## Item 5: blurhash placeholders (expo-image)

```tsx
import { Image } from 'expo-image';

<Image
  style={styles.image}
  source={uri}
  placeholder={{ blurhash, width: 16, height: 16 }}
  placeholderContentFit="cover"
  contentFit="cover"
  transition={{ duration: 300, skipOnCacheHit: 'all' }}
  alt="What the image shows"
/>
```

- `placeholder` accepts an `ImageSource` with a `blurhash` or `thumbhash` field. Provide `width` and `height` with a blurhash (they default to 16; higher values cost performance).
- `placeholderContentFit` defaults to `scale-down`, which differs from `contentFit`'s default `cover` and causes a flicker; set it to match.
- `transition` as a number is a cross-dissolve duration; as an object it takes `duration`, `effect`, `timing`, and `skipOnCacheHit` (`'none' | 'memory' | 'all'`). Android supports only cross-dissolve.
- `Image.generateThumbhashAsync(source)` generates a thumbhash on device; for blurhash, generate server-side at upload time and store it with the image record.
- `priority` (`'low' | 'normal' | 'high'`) and `cachePolicy` (`'disk'` default, `'memory-disk'` for hot images) tune loading. `alt` is an alias of `accessibilityLabel` and sets the web `alt` attribute.

## Item 7: interruptible animations (Reanimated 4)

Drive values with shared values and springs, not timed sequences:

```ts
const x = useSharedValue(0);
// Each new target retargets the running spring; no cancellation needed.
x.value = withSpring(target, { damping: 18, stiffness: 180 });
```

Gestures from `react-native-gesture-handler` write to the same shared value during the gesture and hand off to `withSpring` or `withDecay` on release. Avoid `withSequence` chains and `setTimeout`-driven state for anything the user can interrupt. Check `useReducedMotion()` from Reanimated and skip to the final value when true.

## Item 8: swipe-to-dismiss sheets (Expo Router native stack)

```tsx
<Stack.Screen
  name="filters"
  options={{
    presentation: 'formSheet',
    sheetAllowedDetents: [0.5, 1],   // fractions of screen height, or 'fitToContents'
    sheetInitialDetentIndex: 0,
    sheetGrabberVisible: true,        // iOS only
    sheetCornerRadius: 24,
  }}
/>
```

Presentation values: `card`, `modal`, `transparentModal`, `containedModal`, `containedTransparentModal`, `fullScreenModal`, `formSheet`. Android supports at most 3 detents. A standard iOS modal is dismissed by swiping down from the top. Expo Router modals doc: `https://docs.expo.dev/router/advanced/modals/`. For an in-screen sheet (not a route), the `expo-ui` skill's `BottomSheet` is the native option.

## Item 10: predictive back (Android 13+)

`app.json`:

```json
{ "expo": { "android": { "predictiveBackGestureEnabled": true } } }
```

Default is `false`. Then audit every `BackHandler.addEventListener` and custom header back button: each must perform a real navigation (`router.back()`), not swallow the event. Test on an Android 13+ device or emulator with the gesture.

## Item 11: hit slop

```tsx
<Pressable hitSlop={12} onPress={...}>  // or { top, bottom, left, right }
```

`hitSlop` is a core `Pressable`, `Touchable*`, and `View` prop and extends the touch area without changing layout. Keep the visual size consistent and let `hitSlop` close the gap to 44 points.

## Item 12: safe area insets (react-native-safe-area-context)

Expo Router sets up `SafeAreaProvider` automatically; do not add another one.

```tsx
import { SafeAreaView, useSafeAreaInsets } from 'react-native-safe-area-context';

<SafeAreaView edges={['top']}>...</SafeAreaView>            // preferred: native, no rotation lag
const insets = useSafeAreaInsets();                          // for custom math
<View style={{ paddingBottom: insets.bottom + 16 }} />       // floating bars, toasts, FABs
```

Web (SDK 58+): the router disables automatic safe-area measurement on web and the hooks return zeros there. Use CSS instead, in a stylesheet imported from the root `_layout.tsx` (or a `<style>` in `+html.tsx`):

```css
.safe-area-content {
  padding-top: env(safe-area-inset-top, 0px);
  padding-right: env(safe-area-inset-right, 0px);
  padding-bottom: env(safe-area-inset-bottom, 0px);
  padding-left: env(safe-area-inset-left, 0px);
}
```

## Item 13: one-time-code autofill (React Native TextInput)

```tsx
<TextInput
  keyboardType="number-pad"
  autoComplete="one-time-code"     // works on iOS and Android
  textContentType="oneTimeCode"    // iOS only; takes precedence over autoComplete when both are set
  maxLength={6}
/>
```

`autoComplete="one-time-code"` is cross-platform; `sms-otp` is Android-only. Avoid setting both `textContentType` and `autoComplete` unless you need the iOS-specific behavior. Use one field for the whole code so a pasted or auto-filled code lands at once.

## Item 14: continuous corners

```ts
{ borderRadius: 16, borderCurve: 'continuous' }   // iOS renders a continuous (squircle) curve
```

`borderCurve` is a core React Native view style (iOS); Android ignores it gracefully. Put it on the shared card, button, and sheet styles.

## Item 15: tabular numbers

```ts
{ fontVariant: ['tabular-nums'] }
```

Apply on the text styles for prices, timers, counters, and table cells. Confirm the loaded font family includes tabular figures (most system and Google Sans-style fonts do; check custom brand fonts).

## Item 16: balanced headlines

React Native has no `text-wrap: balance`. Options: `maxWidth` on the heading container, `adjustsFontSizeToFit` with `numberOfLines` for fixed headlines, or a manual `\n`. On web via React Native Web, add `textWrap: 'balance'` through a web-only style or a CSS class.

## Item 19: idempotency keys

Generate with `expo-crypto`: `Crypto.randomUUID()`. Keep the key for the lifetime of a pending mutation (including retries after app relaunch, so store it with the queued mutation) and send it as the `Idempotency-Key` header to your API or edge function.

## Success feedback

Pair successful optimistic actions with `expo-haptics` (`Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)`) and a brief check animation (lottie-animations skill).
