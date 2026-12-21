# Sport Watch - Coffee Tracker

SportWatch app that logs caffeine intake. The index page shows today's total and a line chart of the last 7 days drawn on a `canvas`; the add page has four presets (espresso 80 mg, latte 120, americano 95, cappuccino 110), and a custom page sets an amount in steps of 10 mg. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12), compatible; no target set (`build-profile.json5`) |
| System modules | `@system.storage`, `@ohos.router` |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | Loads the 7 day data and draws the chart (`drawGraph`) |
| `entry/src/main/js/MainAbility/pages/addCaffeine/addCaffeine.js` | Preset drinks |
| `entry/src/main/js/MainAbility/pages/customCaffeine/customCaffeine.js` | Custom amount, plus and minus 10 mg |
| `entry/src/main/js/MainAbility/common/utils/storageManager.js` | `getLast7Days`, `storeCaffeine` and cleanup of old days |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## Before it runs

- Known issue from the README: the UI uses Canvas. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices.

## Data model

- One `@system.storage` key per day: `caffeine_usage_<YYYY-MM-DD>`, value is the total in mg as a string.
- The date key comes from `toISOString()`, so a day starts at UTC midnight, not local midnight.
- `getLast7Days` returns 7 numbers, oldest first; the last one is today.
- `storeCaffeine` adds to today's value, then deletes keys 14 to 56 days old.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator, where the chart renders. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Imports are `@system.storage` and `@ohos.router`.
- Keep the Canvas "Known issue" note in `README.md`, right below the index note.
- Every page must be listed in `module.js[].pages` of `config.json`; the route is that exact string, including case.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
