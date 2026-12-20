# How To Build Component Lifecycle Toolkit

HarmonyOS smart watch codelab that makes ArkUI lifecycle callbacks visible on screen: the home page logs `onPageShow`, `onPageHide` and `onBackPress`; sub-pages show component callbacks (`aboutToAppear`, `onDidBuild`, `aboutToDisappear`), `@ReusableV2` reuse (`aboutToReuse`), theme changes (`onWillApplyTheme`) and two-way binding with `@Link`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; state management V1 (`@State`, `@Link`, `@Prop`, `@Provide`/`@Consume`) plus V2 in the reuse demo (`@ComponentV2`, `@ReusableV2`, `@Local`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcScrollBar`, `Navigation`), Ability Kit, Performance Analysis Kit (`hilog` in the ability) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_build_component_lifecycle_toolkit` |
| Tests | Template Hypium tests only (`entry/src/test/`, `entry/src/ohosTest/`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Only page in `main_pages.json`; `Navigation` with `@Provide('mainStack')` stack, page lifecycle log, four buttons, `ArcScrollBar` |
| `entry/src/main/ets/pages/LifecycleDemo.ets` | `aboutToAppear`, `onDidBuild`, `aboutToDisappear` pushed into an on-screen log |
| `entry/src/main/ets/pages/ReuseDemo.ets` | Toggles a `@ReusableV2` component in and out; shows `aboutToReuse()` when it comes back |
| `entry/src/main/ets/pages/ThemeDemo.ets` | `onWillApplyTheme` sets text and background colors from the theme |
| `entry/src/main/ets/pages/LinkDemo.ets` | Parent `@State count` shared with `ChildComponent` |
| `entry/src/main/ets/components/ChildComponent.ets` | `@Link count` with an Increase button |
| `entry/src/main/ets/components/NavigationButton.ets` | Styled button with a `@Prop title` |
| `entry/src/main/resources/base/profile/route_map.json` | `routerMap` entries (`LifecycleDemo`, `ReuseDemo`, `ThemeDemo`, `LinkDemo`) with their `*Builder` functions |

## How navigation works

- Sub-pages are `NavDestination`s registered in `route_map.json` (`"routerMap": "$profile:route_map"` in `module.json5`) and opened with `pathStack.pushPathByName(name, null)`. A new demo page needs a `@Builder` export and a `route_map.json` entry.
- Sub-pages get the stack through `@Consume('mainStack')`; back navigation is the system swipe (`hideBackButton(true)`).
- `ReuseDemo` and `ThemeDemo` carry a leftover `@Entry`; they are not in `main_pages.json` and load only through the route map.
- The log line for `aboutToDisappear` is written while the page is leaving, so it is only visible in `hilog`/console output.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
