---
name: redesign-expo-screen
description: Use when redesigning or shipping a screen, dependency, or navigation change in a React Native / Expo app — the Expo-specific companion to /redesign-screen. Catches the failures unit tests miss: Metro "getOrCreateMap / Cannot read properties of undefined (reading 'get')", "createScreenFactory is not a function", react-native-svg / native-module version drift, duplicate Metro, safe-area under the nav bar, "expo tunnel failed" — plus the real-bundle + on-device verification.
argument-hint: "[--platform ios|android]"
allowed-tools: Bash, Read, Grep, Glob, Edit, Write
effort: medium
---

# /redesign-expo-screen — React Native / Expo Redesign & Ship Checks

**The React Native / Expo companion to `/redesign-screen`.** Run the generic redesign workflow there (scope → map → mockup approval → implement → Rex review → CEO merge gate); this skill is the Expo *layer* — the dependency-alignment, single-Metro, safe-area, and real-bundle verification that React Native / Expo needs so a green test suite doesn't ship a red screen.

## Core principle

**Green unit tests do not mean an Expo app works.** RN/Expo unit tests (jest-expo) mock navigation and the service layer, so they never load the real module graph, the native modules, the dependency *versions*, or the **Metro bundler** — which is exactly where React Native apps break at runtime. CI usually lints/typechecks/tests but never runs a Metro bundle, so it stays green while the device shows a red screen. The only checks that catch this class are a **real bundle** and an **on-device smoke** — do them before you call an Expo change "ready".

## When to use

- You're on Phase 6 (Verify) of `/redesign-screen` and the target is React Native / Expo
- Unit tests pass but Expo Go / the dev build shows a red error screen
- You added or bumped an RN/Expo dependency (a navigation lib, `react-native-svg`, any native module)
- You changed navigation structure (added tabs/stacks/drawers)
- Any of the exact errors in the table below

## The failure signatures → fixes

| Red-screen / bundler error | Root cause | Fix |
|---|---|---|
| `TypeError: ...createScreenFactory is not a function (it is undefined)` | `@react-navigation/*` packages out of lockstep — e.g. `bottom-tabs@7.18` peer-requires `native ^7.3.x`, but `native@7.2.x` is installed | Bump `@react-navigation/native` (and native-stack) so the peer range is satisfied; keep the whole react-navigation family compatible |
| `Metro has encountered an error: Cannot read properties of undefined (reading 'get')` in `metro/src/node-haste/DependencyGraph.js` (`getOrCreateMap`) | **Two Metro versions** in the tree — `@expo/metro` pins metro *exactly* (e.g. `0.83.3`) while another dep's `^0.83.1` range resolves a newer patch (`0.83.7`). Metro can't run split across versions | Pin the whole metro family to the Expo-pinned version via overrides (see below) |
| Native crash / logo·icons·SVG misrender in Expo Go; `expo install --check` fails | A native module's JS version ≠ the version bundled in the Expo Go / SDK runtime (`react-native-svg`, camera, etc.) | `npx expo install <pkg>` (pins the SDK version) — never `pnpm/npm add <pkg>@latest` for native modules |
| Custom bottom bar sits **under** the Android nav bar / iOS home indicator | A custom tab bar / footer with a fixed `height` overrides react-navigation's automatic bottom safe-area inset | `useSafeAreaInsets()`; `height = row + insets.bottom`, `paddingBottom: insets.bottom` |
| `CommandError: failed to start tunnel` / `remote gone away` | ngrok (Expo tunnel) outage or drop — not your app | Use `--lan` when the phone shares the laptop's Wi-Fi (`exp://<LAN-IP>:8081`); reserve `--tunnel` for cellular/off-LAN |
| Fix landed but the device still crashes on reload | The dev server / Metro cache still holds the corrupted graph from before the fix | Restart the server with `npx expo start -c` (clear cache) — a plain reload re-requests the *same* broken bundle; a server started pre-fix keeps serving it |

## Pinning Metro to one version (pnpm)

`@expo/metro` pins metro exactly; a transitive `^0.83.1` pulls a newer patch → duplicate. Force one version in `pnpm-workspace.yaml` (pnpm 10 canonical location) — pin the *whole* family, since the metro packages must all match:

```yaml
overrides:
  metro: 0.83.3
  metro-resolver: 0.83.3
  metro-config: 0.83.3
  metro-core: 0.83.3
  metro-cache: 0.83.3
  metro-file-map: 0.83.3
  metro-runtime: 0.83.3
  metro-source-map: 0.83.3
  metro-transform-worker: 0.83.3
  metro-babel-transformer: 0.83.3
  # ...the rest of the metro-* family, all the same version
```

Find the correct version: it's whatever `@expo/metro` depends on for your SDK (`node -e "console.log(require('@expo/metro/package.json').dependencies.metro)"`). Then `pnpm install` and confirm a single version resolves: `pnpm why metro` shows no stray version. (npm/yarn: use `resolutions`/`overrides`.)

## The preflight checklist

Run these before declaring an Expo screen/dependency change ready — especially if it touched deps or navigation:

```
[ ] npx expo install --check           # native modules match the SDK (no drift)
[ ] ls node_modules/.pnpm/metro@*       # exactly ONE metro version
[ ] pnpm why @react-navigation/native   # family versions satisfy each other's peers
[ ] npx expo export --platform ios      # a REAL Metro bundle succeeds (exit 0, N modules)
[ ]   (and/or --platform android)
[ ] custom bars use insets.bottom       # not a fixed height
[ ] npx expo start -c                    # cleared cache, fresh server (after any dep change)
[ ] on-device smoke in Expo Go           # the check unit tests can't do
```

**Add a real-navigation smoke test** so CI catches version drift next time — import the navigator *without* mocking `@react-navigation`, so `createBottomTabNavigator()` (which calls the version-sensitive `createScreenFactory`) actually runs:

```ts
it('constructs the bottom-tab navigator against the installed @react-navigation', () => {
  expect(() => {
    // eslint-disable-next-line @typescript-eslint/no-require-imports
    const { createBottomTabNavigator } = require('@react-navigation/bottom-tabs');
    createBottomTabNavigator();
  }).not.toThrow();
});
```

## Common mistakes

- **`pnpm add react-native-svg@latest`** → installs a version the Expo Go runtime doesn't ship → drift. Use `npx expo install`.
- **`pnpm add`/`pnpm install` then trusting it** → the reconcile can leave a second Metro (or an unmet peer) that unit tests never touch. Bundle-verify after every dependency change.
- **"I cleared the cache" but only pressed `r`** → reload ≠ restart; and a server started before the fix serves the old graph. Kill the server, `expo start -c`.
- **Fixing a red screen by patching app code** when the real cause is a version mismatch in `node_modules` → align the dependency, don't work around the bundler.

## Cross-references

- `/redesign-screen` — the generic workflow; this skill is its React Native / Expo verification layer (Phase 6)
- `/decide` — record an AgDR when you add/pin a dependency (nav lib, SVG lib, Metro override)

---

*Part of [ApexYard](https://github.com/me2resh/apexyard) — multi-project SDLC framework for Claude Code · MIT.*
