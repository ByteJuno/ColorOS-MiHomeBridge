# ColorOS MiHome Bridge

[简体中文](README.md) | **English**

An LSPosed module that bridges selected Mi Home devices into ColorOS 17 **Control Center compact tiles and the My Devices (Device Space) main list large cards**, rendering toggle, brightness, temperature, and scene quick controls based on each device's capabilities (requires **Root + LSPosed + ColorOS 17**). Device state is supplied by Mi Home's official `ControlsProviderService`, and the full device controls panel remains available.

Downloads: [GitHub Releases](https://github.com/ByteJuno/ColorOS-MiHomeBridge/releases) (current preview: `0.5.0-preview`).

## Usage

1. Download and install the latest `ColorOS-MiHomeBridge-*.apk` from [Releases](https://github.com/ByteJuno/ColorOS-MiHomeBridge/releases) (currently `v0.5.0-preview`).
2. Enable **ColorOS MiHome Bridge** in LSPosed and select Mi Home (`com.xiaomi.smarthome`), System UI (`com.android.systemui`), and Device Space / My Devices (`com.heytap.mydevices`) in its scope. Users upgrading from older versions must additionally check My Devices.
3. Reboot your phone after first enabling or updating so the host processes load the new code. The module will not reboot your phone or restart SystemUI on its own.
4. Open Mi Home and confirm you are signed in. Inside the module, open **Select Devices / Open Full Panel**, choose Mi Home, and save the devices or manual scenes you want displayed. Selections saved in `0.1.2` continue to work.
5. Pull down Control Center and use the cards under **Device Space**. If Device Space is not shown, add it from the Control Center edit screen. The compact 2×1 layout displays 1 device, and the 4×1 layout displays up to 3 devices, prioritizing available devices; unavailable and remaining devices can be viewed in the My Devices main list or the full panel.

Tap the Device Space entry — or tap **Open Device Space** inside the module — to see your selected Mi Home devices appended after native cards such as tablets and earphones (up to 32 devices). Large cards display the name, official icon, online status, and status text. Devices with toggle support show a native power button right on the card; tapping the card opens quick controls for brightness, temperature, or scene actions exposed by the device, and long-pressing opens the Mi Home detail view. Status-only devices open details directly.

Under **Manage Device Cards / Room Grouping**, you can hide cards, reorder them up/down, group by room, or reset to defaults. Settings are stored per Android user; hiding a card does not remove it from Mi Home favorites, and canceling discards unsaved edits. Rooms come from the Mi Home Controls service and cannot be reassigned here.

Tapping a Control Center compact tile toggles power or runs a scene; long-pressing opens Mi Home details. Use Mi Home details or the full panel for fine-grained controls. Native square tiles display the icon (with name and state exposed to accessibility services), while rectangular tiles use the native text layout.

"Add Full Panel Quick Tile" is an optional standalone Quick Settings tile. Device Space integration does not depend on it.

If cards or the full panel remain stuck in a connecting / loading state, go to **Mi Home → App info → Battery usage** and choose **Allow background activity** (full background permission), then open Mi Home once. On-device testing showed that ColorOS Hans freezes the Mi Home Controls service; allowing background activity restores responsiveness. Note that this permits Mi Home to run in the background and may increase battery usage.

Under **Display & Interaction**, you can place Mi Home cards before or after native devices and choose whether tapping a card opens quick controls, toggles power directly, or opens Mi Home details. Existing tap settings are preserved on upgrade; new installs default to showing quick controls.

## What's New in 0.5.0-preview

- Automatic reconnection on device service disconnect, subscription errors, and initial connection timeout with 1, 2, 4, 8, and 16-second backoff; manual reconnect is available after retries are exhausted. Device control commands are never retried automatically.
- Retains the last known cards, status, and icons during pause, timeout, and reconnection while marking them as reconnecting and disabling controls; clears cached state when the bridge is disabled, the user switches, or favorites are confirmed empty.
- Main list uses state-change push plus a 10-second heartbeat, with content-hash icon deduplication so unchanged icons are not re-transferred; icon rendering, compression, hashing, and decoding run on bounded background queues. Clean exit releases connections immediately; abnormal exit releases leases within 30 seconds.
- Settings screen separately reports loaded versions and connection state for the device service, Control Center tiles, and Device Space, with reconnect triggers and push/heartbeat/image counter diagnostics.
- Adds native large-card power buttons and a quick-control sheet supporting `Toggle`, `ToggleRange`, `Range`, `Temperature`, and `Stateless` templates, with values validated against service-declared bounds and step sizes. Switches update only after confirmed state changes to prevent duplicate triggers and post-disconnect command replay.
- Adds hide, reorder, and room grouping saved per system user while preserving native OPPO cards and their persisted ordering.
- Decouples the device service from the two native UI adapters so an adaptation failure on one UI surface leaves the other surface and background service intact.
- Management UI waits for the LSPosed settings bridge to connect before opening, preventing dropped requests on cold start.

Carried over from earlier previews:

- Hooks My Devices native main list, device count, and card binding, keeping native devices first and Mi Home devices after without duplicates on repeated refreshes.
- Main list snapshots validate the real sender UID, package name, current Android user, and expiration timestamp; settings commands continue to require an independent signature permission.
- Releases subscriptions on page pause and auto-expires leases on crash; enforces per-image and total transfer limits and triggers native card rebinding when icons arrive.
- Excludes ephemeral Mi Home cards from native device deletion and persisted reorder paths; favorites continue to be chosen via the full controls panel.
- Cross-process callbacks inherit from the framework `ResultReceiver` base class so an outdated host process never fails to deserialize an anonymous callback class after an in-place upgrade.
- `0.2.2` fixes missing state updates when switching between native Device Space and the full panel by using a shared callback identity per user while preserving separate subscriptions and cancellations.
- Settings requests include version and expiration metadata, fixing restore failures caused by stale cached toggle values and rejecting expired or outdated requests.
- Settings page includes background activity guidance and notes that a full restore may require re-selecting Mi Home devices.
- Includes the `0.2.1` long-press detail fix and collapses Control Center after launching device details.
- Hooks ColorOS `PanelInfo` / `PanelDevice` native data and card binding paths, displaying devices in Mi Home's saved order without altering OPPO's own device favorites.
- Creates an independent subscription when expanding the panel and releases it upon collapse without stealing the full controls panel's subscription.
- Renders official Mi Home device icons along with online/unavailable, executing, and timeout states; toggle changes are confirmed only upon receiving the target state back from Mi Home.
- Blocks duplicate taps, requires unlocking on the lock screen, and discards stale state/callbacks on Android user switch.
- Caps the number of cards handed to the native layout to prevent layout calculation bugs when exceeding current grid size.
- Disabling the bridge clears injected cards and releases subscriptions while leaving native system cards untouched.

## Compatibility & Tested Baseline

Verified OnePlus 15 baseline: `PLK110_17.0.0.105(CN01)`, Android 17 / API 37; SystemUI `17.99.02`; MyDevices `17.25.10`; Mi Home `11.9.625`. Built against libxposed API 101 and attempts to load on API 37+ (frameworks on API 102 that provide API 101 are also supported).

`0.5.0` was tested via in-place upgrade and final UI verification: 54 JVM unit tests, 70 host-method checks, repository CI, and Lint (0 errors) all passed. On-device verification covered 4 native + 3 Mi Home devices, hiding/reordering/room grouping, disable/re-enable, live config reload, auto-reconnect, full-panel switching, and the final settings screen. All 24 Android mock-control checks passed; per test policy, no commands were sent to real physical appliances. See `docs/validation.md` (in Chinese) for validation records.

No Home Assistant, Mi account password, or external server is required. The module never reads Mi Home credentials and never forces lock-screen controls on. Available functionality depends on Mi Home's Controls service, your account, home, region, and device state.

## Restoring / Uninstalling

Tap **Disable and restore module changes** inside the module, wait for it to succeed, and then disable or uninstall the module in LSPosed. Disabling Mi Home's Controls service may clear its saved device selection, requiring you to re-select devices if you re-enable later (re-selecting the original 3 devices was verified on-device). To pause integration temporarily, simply turn off the bridge toggle.

- Card injection exists only in SystemUI and MyDevices memory; disabling restores the original lists without touching OPPO's persisted favorites.
- Restores the original enabled state of the Mi Home Controls service.
- Removes only the standalone `controls` quick tile added by this module, leaving other Quick Settings tiles intact.
- Device Space grid sizing customized in the system edit screen is managed by the OS; the module never overwrites the full Control Center layout.

To pause or roll back, prefer disabling the bridge toggle in settings rather than uninstalling and wiping app data.

## Building

Run **Actions → package → Run workflow** on `main` in GitHub to execute tests, build a Release signed with the original certificate, and publish the APK, source archive, SHA-256 checksums, and build metadata to **Releases**. Pushing a matching `v*` tag (such as `v0.5.0-preview`) also triggers packaging.

Release versions come from `versionName` / `versionCode` in `app/build.gradle.kts`. Each tag maps to a single commit — bump the version before cutting a new release. Re-running on the same commit preserves previously published assets.

Signing uses repository Actions Secrets: `ANDROID_SIGNING_KEYSTORE_BASE64`, `ANDROID_SIGNING_STORE_PASSWORD`, `ANDROID_SIGNING_KEY_ALIAS`, and `ANDROID_SIGNING_KEY_PASSWORD`. Cloud builds verify the original certificate and clean up temporary keystore files; source archives never include signing keys.

The `build` workflow validates regular commits and PRs and provides a `debug-apk` artifact. For daily installation, use the signed Release package produced by the `package` workflow.

Local builds require JDK 21 and Android SDK 37. Set `sdk.dir` in `local.properties` and run in PowerShell:

```powershell
$env:JAVA_HOME = 'path-to-your-JDK-21'
.\scripts\Build.ps1
```

The script runs unit tests, Debug Lint, and a Release build using the project keystore under `.local/signing/`. A keystore is generated on first build — back up the entire signing directory privately. Because source archives omit keys, third-party rebuilds cannot be installed over official releases without uninstalling first.

Verify host APK method signatures:

```powershell
python -X utf8 .\scripts\check_firmware.py --mihome .\MiHome.apk --systemui .\SystemUI.apk --mydevices .\MyDevices.apk --output .\.local\new-signatures.json
```

This checks interface signatures only and does not guarantee runtime compatibility on other firmware builds. This project does not redistribute Mi Home or system APKs.

Android regression tests use a standalone instrumentation APK with no UiAutomation required. `controls` mode exercises synthetic templates and local callbacks only; `layout` / `layout_restore` and `disable` / `enable_restore` run in pairs to restore state; `transport_start` / `transport_finish` verify real transport in stages to avoid background freezing. The test APK is not bundled into release packages.

Package source and update checksums (requires Python 3.11+):

```powershell
python -X utf8 .\scripts\package_source.py
```
