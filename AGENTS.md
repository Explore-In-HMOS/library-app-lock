# AppLock

HarmonyOS library (HAR) that locks an app's UI behind system biometric authentication. The `AppLock` component wraps the app content and, while the lock is active and locked, shows a lock screen with an unlock button; `AppLockController` turns the feature on and off, locks on background and runs the user authentication widget (Face, Fingerprint or PIN at `ATL3`). Published on OHPM as `@explore-in-hmos/app_lock`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Type | HAR module `app_lock` (`type: "har"`, hvigor `harTasks`); the repo root is the module, not a full app project |
| Package | `@explore-in-hmos/app_lock` 1.0.0 (`oh-package.json5`, `main: Index.ets`) |
| Install | `ohpm install @explore-in-hmos/app_lock` |
| Platform | `deviceTypes: ["default", "tablet", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | Not set in the module; it follows the host project's `build-profile.json5` |
| Kits | User Authentication Kit (`userAuth`), Crypto Architecture Kit (random challenge), ArkUI (`display`, system symbols) |
| Permissions | `ohos.permission.ACCESS_BIOMETRIC` (merged into the host app) |
| Dependencies | None |

## Public API (`Index.ets`)

| Export | Members |
|---|---|
| `AppLock` (component) | `@BuilderParam page: () => void`; reads `@StorageLink('isAppLockActive')` and `@StorageLink('isAppLockLocked')`; calls `tryUnlock()` in `aboutToAppear` |
| `AppLockController` (static) | `init()` persists `isAppLockActive` with `PersistentStorage` (call after `windowStage.loadContent`); `setIsActive(boolean)`; `onBackground()` sets `isAppLockLocked` when active; `isAppLockActive(): boolean`; `isAppLockAvailable(): boolean` (Face, then Fingerprint, then PIN via `getAvailableStatus`); `tryUnlock()` starts `userAuth` with a 16-byte random challenge and clears `isAppLockLocked` on success |

## Layout

| Path | Role |
|---|---|
| `Index.ets` | Package entry, the two exports |
| `src/main/ets/components/AppLock.ets` | Wrapper component and lock screen |
| `src/main/ets/controller/AppLockController.ets` | State in `AppStorage` and authentication |
| `src/main/module.json5` | HAR module, device types, permission |
| `media/output.gif` | Demo GIF for the README |
| `CHANGELOG.md` | Release notes |
| `obfuscation-rules.txt`, `consumer-rules.txt` | Release obfuscation (disabled) and consumer rules |

## How the lock works

- State lives in two `AppStorage` keys: `isAppLockActive` (persisted) and `isAppLockLocked` (not persisted). The host app must call `onBackground()` (from `EntryAbility.onBackground` or a `windowStageEvent` listener) for the lock to engage.
- If no Face, Fingerprint or PIN is enrolled, `AppLock` shows the content unlocked.
- Keep the `AppStorage` key names stable; host apps may bind to them.

## Build and publish

1. Add the folder as a module of a host DevEco Studio project (or depend on it with a local `file:` path) and build with `hvigorw assembleHar --mode module -p module=app_lock@default`.
2. Bump `version` in `oh-package.json5` and add a `CHANGELOG.md` entry before publishing with `ohpm publish <har>`; OHPM package publisher is `wearable-advocate`.
3. Test in a host app on a device with a lock screen credential enrolled; the emulator may have no biometrics.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep the README install line and import path in step with the package name `@explore-in-hmos/app_lock`.
- Never commit signing material or OHPM publish credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
