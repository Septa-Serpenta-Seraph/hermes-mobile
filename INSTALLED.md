# Build / install tracker (Adora's phone)

Track exactly which build is on the device and which is built-and-available.
Update this whenever a new build is sideloaded, so we always know what the
phone is running and what we have ready for it.

## Currently installed on the device

- **Version:** 3.7.1 (upstream F-Droid release)
- **Package:** `com.m57.hermescontrol` (production, no `.dev` suffix)
- **Source:** maker's F-Droid channel (`Hy4ri/hermes-mobile`)
- **Installed:** on or before 2026-11-29
- **Note:** the device has NOT been switched to a fork build yet. This section
  changes only when a fork APK is actually sideloaded.

## Built and available (not yet installed)

### v4.0.0 fork debug — current, 2026-12-03

- **Version:** `1.0-dev-dev`, package `com.m57.hermescontrol.dev` (installs
  alongside the production app, does not overwrite it)
- **Upstream base:** v4.0.0 (pinch-to-zoom transcript text size, explicit HTTP
  gateway connections, opt-in cron alerts across gateways, Play distribution
  flavor, Kotlin warning cleanup)
- **Built from:** this fork, merge commit `431fff39`
- **Build:** GitHub Actions run `47177272761`, `Fork Debug Build` workflow,
  conclusion `success`. `assembleDebug` still works despite the new
  `app/src/play/` source dir (no productFlavors added).
- **APK:** `app-debug.apk`, 46,717,337 bytes, 347 entries, v2 signature
  (committed debug keystore). Verified by parsing APK bytes: package
  `com.m57.hermescontrol.dev`, versionName `1.0-dev-dev`, and
  `CronGatewayNotificationActivity` present in the manifest (confirms the new
  cron-alert code actually compiled in).
- **Release asset (verified HTTP 200):**
  https://github.com/Septa-Serpenta-Seraph/hermes-mobile/releases/download/v4.0.0-fork-debug/app-debug.apk
- **Release page:**
  https://github.com/Septa-Serpenta-Seraph/hermes-mobile/releases/tag/v4.0.0-fork-debug
- **Review notes:** no new permissions (new activity is `exported=false`), no new
  external endpoints, no credential-handling changes, Play variant removes
  `REQUEST_INSTALL_PACKAGES`. `usesCleartextTraffic` became hardcoded `true` but
  `network_security_config` already permitted cleartext globally, so no practical
  change. Upstream CI green at `c81f739f`.

### v3.8.0 fork debug — superseded, 2026-12-01

- **Version:** `1.0-dev-dev`, package `com.m57.hermescontrol.dev` (installs
  alongside the production app, does not overwrite it)
- **Upstream base:** v3.8.0 (provider usage chip above composer, Gradle wrapper
  9.9.2 → 9.9.3, gateway contract snapshot)
- **Built from:** this fork, merge commit `e98a808e`
- **Build:** GitHub Actions run `46736880435`, `Fork Debug Build` workflow,
  conclusion `success`
- **APK:** `app-debug.apk`, 46,524,621 bytes, 347 entries, v2 signature
  (committed debug keystore). Verified by parsing APK bytes: package
  `com.m57.hermescontrol.dev`, versionName `1.0-dev-dev`
- **Release asset (verified HTTP 200):**
  https://github.com/Septa-Serpenta-Seraph/hermes-mobile/releases/download/v3.8.0-fork-debug/app-debug.apk
- **Release page:**
  https://github.com/Septa-Serpenta-Seraph/hermes-mobile/releases/tag/v3.8.0-fork-debug
- **Review notes:** no AndroidManifest change (no new permissions), no new
  network endpoints, no credential/keystore handling in the diff. Upstream CI
  passed at the release commit.

### v3.7.1 fork debug — superseded, 2026-11-29

- Built from `b1924494`, run `46358044056`, 46,491,853 bytes, verified HTTP 200.
  Kept for rollback.

## Install caveats

Debug builds enable cleartext traffic and carry a `-dev` version suffix. Treat
this as a test build, not the daily driver, until we decide to produce a proper
signed release from the fork. The `.dev` package means it appears as a second
app icon; both can coexist.
