# Our fork — update review protocol

This is our fork of `Hy4ri/hermes-mobile` (Apache-2.0). We run a build from this
fork, not straight from upstream, so that updates are reviewed before they touch
the device that holds our dashboard credentials and SSH tunnel.

## Remotes

- `origin`  = `Septa-Serpenta-Seraph/hermes-mobile` (our fork; we push here)
- `upstream` = `Hy4ri/hermes-mobile` (the maker's repo; read-only)

## Reviewing an update (do this before building/installing)

1. Fetch without merging:
   ```bash
   git fetch upstream
   ```
2. See what changed and how far behind we are:
   ```bash
   git log --oneline HEAD..upstream/main
   git diff --stat HEAD..upstream/main
   ```
3. Read the full diff, focusing on anything that touches credentials, auth,
   networking, the SSH tunnel, WebView/JS, dependency bumps, or new permissions:
   ```bash
   git diff HEAD..upstream/main
   ```
   Red flags: new network endpoints, changed `EncryptedSharedPreferences` /
   keystore use, added Android permissions, dependency or Gradle plugin bumps,
   obfuscated blobs, new native code.
4. If clean, merge and push to our fork:
   ```bash
   git checkout main
   git merge --ff-only upstream/main
   git push origin main
   ```
5. Only then build/install from our fork.

## Install path

Do not switch the device to the maker's release channel. Build from this fork
and sideload. Track what is installed and what is available in `INSTALLED.md`.

### Why not the maker's `release.yml`

The upstream signed-release workflow needs four secrets (`KEYSTORE_BASE64`,
`KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) plus a
`RELEASE_CERTIFICATE_SHA256` variable. GitHub forks do not inherit secrets, so
that path cannot run here and should not be forced.

### Secret-free build (what we use)

The repo commits a stable debug keystore at `app/debug.keystore` (passwords
`android`, alias `androiddebugkey`) precisely so CI debug builds stay
installable across machines. `.github/workflows/fork-debug-build.yml` is a
manual `workflow_dispatch` job that runs `./gradlew :app:assembleDebug`,
verifies the APK, and uploads it as `hermes-mobile-fork-debug`. No secrets.

Producing a build:

1. Push reviewed changes to `main` on our fork.
2. Run the `Fork Debug Build` workflow manually:
   `gh workflow run 'Fork Debug Build' -R Septa-Serpenta-Seraph/hermes-mobile`
3. Wait for success, then download the artifact:
   `gh api repos/Septa-Serpenta-Seraph/hermes-mobile/actions/runs/<RUN>/artifacts/<ID>/zip > artifact.zip`
   (`gh run view <RUN>` gives the ID). Actions artifact URLs need auth and will
   404 in a plain browser or on the phone.
4. Extract `app-debug.apk` from the zip. For a shareable public link, attach the
   APK to a GitHub release asset, whose `browser_download_url` is public and
   stable (example tag: `v3.7.1-fork-debug`).
5. Verify identity before installing. With no local Android SDK, decode the
   binary `AndroidManifest.xml` UTF-16 strings: package must be
   `com.m57.hermescontrol.dev` and the v2 signature block (`APK Sig Block 42`)
   must be present.

Debug builds enable cleartext and use the `.dev` package, so they install
alongside the production app rather than replacing it. Treat as a test build.

## Provenance

Forked 2026-11-29 from `Hy4ri/hermes-mobile` at commit `fdbcdef5`
(release `3.7.1`). Fork: https://github.com/Septa-Serpenta-Seraph/hermes-mobile
