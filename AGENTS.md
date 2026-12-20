# How to Build System Health Monitor

HarmonyOS smart watch codelab with a single dashboard page: a circular gauge and metric tiles driven by `systemLoad` (level query plus `systemLoadChange` listener), a cache card for `cacheDownload` (size limits, forced download of one URL, success/error listeners, download info, clear), the distributed account status from `distributedAccount` (after a runtime permission request) and the channel id from `customConfig`. Four buttons: Refresh, Cache, Reset, Account; the page also refreshes every 15 seconds. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`) |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Basic Services Kit (`systemLoad`, `cacheDownload`, `distributedAccount`, `customConfig`), Ability Kit (`abilityAccessCtrl`), Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.DISTRIBUTED_DATASYNC` (user_grant, reason `permission_account_reason`) |
| Dependencies | None (no OHPM packages) |
| Tested on | Huawei Watch 5, HarmonyOS wearable emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | The whole app: listeners, timer, permission request, gauge, tiles, action dock |
| `entry/src/main/module.json5` | Permissions and abilities |
| `entry/src/main/resources/base/element/string.json` | Strings, including the permission reason |

## Before it runs

- `CACHE_URL` in `Index.ets` points to a public Huawei developer docs page; the Cache button needs internet access on the watch. Change the constant to cache another resource.
- The Account button asks for `DISTRIBUTED_DATASYNC` at runtime before calling `getOsAccountDistributedInfo`.
- If `cacheDownload` configuration throws (emulator or unsupported device), `cacheAvailable` turns false and the cache actions only log "Unavailable".

## How it works

- `systemLoad` gives one coarse level (clamped to 0..7); the CPU, memory and thermal tiles all show that same level with different accents. There is no per-resource reading.
- `aboutToDisappear` clears the 15 s timer and calls `systemLoad.off` and `cacheDownload.offDownloadSuccess/offDownloadError` with the same listener references; keep that pairing when adding listeners.
- Every call is wrapped in try/catch and logged through `logInfo`/`logError` under tag `SystemMonitor`.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (API 24 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
