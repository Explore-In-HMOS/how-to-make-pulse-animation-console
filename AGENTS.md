# How To Make Pulse Animation Console

Smart wearable (HarmonyOS watch) demo of low-level ArkUI animation and appearance APIs, built as a "pulse console". The main page shows a pulsing ring (tap to start or pause an `Animator`), a BPM value, FPS and idle time from a `FrameCallback`, a status line and a short runtime log. A Details page shows frame statistics, a `matrix4.setPolyToPoly()` warp demo with a slider, and the system font config. An Appearance page shows the system dark mode, four accent themes applied with `ThemeControl.setDefaultTheme`, and a custom font preview. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` (stack mode) with a `navDestination` builder, state management V1 (`AppStorage`, `@StorageLink`/`@StorageProp`) plus one V2 `AppStorageV2.connect` call |
| SDK | HarmonyOS 6.0.0(20), compatible only; no `targetSdkVersion` in `build-profile.json5` |
| APIs | `UIContext.createAnimator` (`@ohos.animator` types), `FrameCallback` and `postFrameCallback`, `UIContext.getFont().registerFont`, `font.getUIFontConfig`, `matrix4.setPolyToPoly`, `uiAppearance.getDarkMode`, `ThemeControl` / `CustomTheme` (`@ohos.arkui.theme`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_make_pulse_animation_console` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Seeds `AppStorage` keys, applies the default `CustomTheme`, connects the unused `ConsoleState` via `AppStorageV2` |
| `entry/src/main/ets/pages/Index.ets` | Main console: animator, frame callback and FPS interval, ring transform, log, navigation to the two views |
| `entry/src/main/ets/views/PulseDetailView.ets` | `NavDestination` "PulseDetail": frame stats, warp slider, font config text |
| `entry/src/main/ets/views/AppearanceView.ets` | `NavDestination` "Appearance": dark mode, accent themes, font registration and preview |
| `entry/src/main/resources/rawfile/*.svg` | Ring, waveform, grid and palette decorations |
| `entry/src/main/resources/rawfile/PulseMono.ttf` | 4-byte placeholder, not a real font; registration falls back to the system font |

## How state and animation flow

- Shared values live in `AppStorage` under `pulseRate`, `isAnimating`, `isDarkMode`, `fpsValue`, `totalFrames`, `idleTimeMs`, `fontConfig`, `themeAccentColor`. `Index` writes them through `@StorageLink`; `PulseDetailView` reads them with `@StorageProp`; `AppearanceView` writes `themeAccentColor`.
- `pulseRate` is set to 72 once and never changes; the BPM display is static.
- The animator runs from 0.82 to 1.18 in 1500 ms, alternate, infinite, and drives `pulseScale`/`pulseOpacity`. Pause and play go through `togglePulse()`; `aboutToDisappear` cancels it and clears the FPS interval.
- A `FrameCallback` runs once per `postFrameCallback`; the page re-posts it only from the 1 s FPS interval, so the FPS figure counts posts, not real frames. Post it again inside `onFrame` if you need a true frame rate.
- Routes are the strings `'PulseDetail'` and `'Appearance'` in `navMap`; there is no `route_map.json`. Both destinations hide the title bar and back button, so going back relies on the system back gesture.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK API 20); the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch with HarmonyOS 6 or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep new shared values in `AppStorage` with a seed in `EntryAbility.onCreate`; do not mix in more V2 state unless the page is migrated.
- Replace `PulseMono.ttf` with a real, redistributable font file if the custom font must render.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
