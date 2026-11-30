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

Build from this fork (locally with Android SDK, or via an F-Droid-style / CI
build) and sideload onto the device. Do not switch the device to the maker's
release channel. Track installed commit in `INSTALLED.md`.

## Provenance

Forked 2026-11-29 from `Hy4ri/hermes-mobile` at commit `fdbcdef5`
(release `3.7.1`). Fork: https://github.com/Septa-Serpenta-Seraph/hermes-mobile
